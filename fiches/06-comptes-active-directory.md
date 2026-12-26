# Fiche 06 — « Je n'arrive plus à me connecter » : gérer les comptes Active Directory

**Date** : 23 décembre 2026
**Environnement** : domaine `labo.internal` (NetBIOS `LABO`), contrôleur `DC01` sous Windows Server 2025, poste `PC01` sous Windows 11 Entreprise
**Objectif** : traiter les demandes courantes sur les comptes en support N1, de l'appel à la preuve que c'est réglé.

✅ = commande exécutée dans le labo · 📖 = pas encore testée dans le labo.
Comptes d'exemple : Claire Martin (`cmartin`), Paul Durand (`pdurand`).

---

## 1. Avant toute commande

1. **Vérifier l'identité** : rappeler au numéro de l'annuaire, ou suivre la procédure de l'entreprise. « Mot de passe oublié, c'est urgent » est un scénario classique d'usurpation.
2. **Faire lire le message exact** affiché à l'écran : il oriente presque toujours vers la cause (partie 3).
3. **Demander l'accord du responsable** pour tout ce qui donne ou retire un droit : groupe, création, départ.
4. **Ne pas toucher aux comptes d'administration** : escalade.

## 2. Les gestes à connaître par cœur

Repère : le verrouillage, l'activation et le mot de passe portent sur un **compte** (`ADAccount`) ; le nom, le service et les autres propriétés, sur un **utilisateur** (`ADUser`).

| Besoin | Commande | Statut |
|---|---|---|
| Constater l'état | `Get-ADUser cmartin -Properties LockedOut, BadLogonCount, PasswordExpired` | ✅ |
| Déverrouiller | `Unlock-ADAccount cmartin` | ✅ |
| Réinitialiser le mot de passe | `Set-ADAccountPassword cmartin -Reset -NewPassword $mdp` | 📖 |
| Imposer le changement | `Set-ADUser cmartin -ChangePasswordAtLogon $true` | 📖 |
| Désactiver / réactiver | `Disable-ADAccount cmartin` / `Enable-ADAccount cmartin` | 📖 |
| Voir ses groupes | `Get-ADPrincipalGroupMembership cmartin \| Select-Object Name` | ✅ |
| Ajouter à un groupe | `Add-ADGroupMember GG_Comptabilite -Members cmartin` | ✅ |
| Retirer d'un groupe | `Remove-ADGroupMember GG_Comptabilite -Members cmartin` | 📖 |

`$mdp` se saisit sans apparaître à l'écran ni dans l'historique :

```powershell
$mdp = Read-Host -AsSecureString 'Mot de passe provisoire'
```

**Dans la console** : `dsa.msc`, puis clic droit sur le compte (réinitialiser, désactiver) ou onglets *Compte* et *Membre de*. `F5` n'actualise que l'élément sélectionné.

**Où taper ces commandes** : sur `DC01`, ou sur un poste d'administration équipé des outils RSAT.

## 3. Lire le message de connexion

Le texte exact varie selon la version de Windows.

| Ce que dit l'écran | Cause probable | Aller en |
|---|---|---|
| nom d'utilisateur ou mot de passe incorrect | faute de frappe, Verr. Maj., disposition du clavier, mauvais domaine (`LABO\` ou `.\`) | 4.1 |
| compte verrouillé | trop d'essais ratés | 4.1, puis 4.2 si cela revient |
| mot de passe expiré, ou à changer | politique de mot de passe | 4.3 |
| compte désactivé | départ, absence ou erreur | 4.4 |
| compte expiré | date de fin de contrat dépassée | 4.5 |
| connexion impossible sur cet ordinateur, ou à cette heure | restriction posée sur le compte | 4.8 |
| relation d'approbation avec le domaine | le **poste** est en cause, pas le compte | 4.9 |
| domaine indisponible | réseau ou DNS du poste | fiche 04 |

## 4. Les situations courantes

### 4.1 Compte verrouillé et mot de passe oublié

Deux problèmes distincts : `Unlock-ADAccount` ne change pas le mot de passe, il rend seulement les essais possibles.

```powershell
# 1. Constater
Get-ADUser cmartin -Properties LockedOut, BadLogonCount, PasswordExpired
# 2. Réinitialiser, seulement si le mot de passe est oublié
$mdp = Read-Host -AsSecureString 'Mot de passe provisoire'
Set-ADAccountPassword cmartin -Reset -NewPassword $mdp
Set-ADUser cmartin -ChangePasswordAtLogon $true
# 3. Déverrouiller
Unlock-ADAccount cmartin
# 4. Contrôler : LockedOut doit être à False
Get-ADUser cmartin -Properties LockedOut
```

**Preuve** : l'utilisateur ouvre sa session avant de raccrocher.

- `BadLogonCount` = essais ratés **déjà commis**. Le nombre **autorisé** est `LockoutThreshold`, dans `Get-ADDefaultDomainPasswordPolicy` (5 dans le labo).
- `PasswordExpired` est en **lecture seule**. Il passe à `True` quand on impose le changement : c'est normal.
- `-ChangePasswordAtLogon $true` est refusé si le compte est réglé sur « le mot de passe n'expire jamais ».
- **Télétravail** : l'ordinateur portable garde l'ancien mot de passe en cache tant qu'il n'a pas joint le domaine. Le connecter au réseau ou au VPN.

### 4.2 Le compte se reverrouille tout seul

**Cause habituelle** : un ancien mot de passe est resté enregistré quelque part.

```powershell
# D'où viennent les essais ? (sur le contrôleur, console administrateur) 📖
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 5 |
  Format-List TimeCreated, Message
```

Le message nomme l'**ordinateur appelant**. Ce champ peut être vide ou trompeur : c'est une piste, pas une preuve. S'il y a plusieurs contrôleurs, commencer par l'émulateur PDC (`(Get-ADDomain).PDCEmulator`).

À vérifier ensuite sur ce poste et avec l'utilisateur :

- téléphone ou tablette (messagerie, Wi-Fi d'entreprise) ;
- gestionnaire d'identification de Windows (`control keymgr.dll`) ;
- lecteur réseau connecté avec un autre mot de passe (`net use`) ;
- session restée ouverte ailleurs (`quser` sur la machine) ;
- tâche planifiée ou service lancé avec ce compte.

Appareil inconnu, ou plusieurs comptes touchés en même temps : attaque possible, **escalade immédiate**.

### 4.3 Mot de passe expiré

L'utilisateur le change lui-même à l'ouverture de session, ou par `Ctrl+Alt+Suppr`. Ne réinitialiser que s'il ne connaît plus l'ancien.

```powershell
# Dates du mot de passe ; fonctionne depuis tout poste du domaine, sans RSAT 📖
net user cmartin /domain
# Règles du domaine : durée de vie, longueur, historique, verrouillage ✅
Get-ADDefaultDomainPasswordPolicy
```

**Nouveau mot de passe refusé** : trop court, pas assez complexe, déjà utilisé, ou changé trop récemment (`MinPasswordAge`).

**Bureau à distance** : la connexion est en général refusée quand le mot de passe doit être changé. Le faire changer d'abord sur un poste du domaine.

### 4.4 Compte désactivé

```powershell
Get-ADUser cmartin -Properties Enabled, Description   # désactivé ? une raison est-elle notée ?
Enable-ADAccount cmartin                              # après accord du responsable ou des RH
```

Un compte désactivé l'a souvent été **volontairement** : chercher pourquoi avant de réactiver.

### 4.5 Compte expiré : prestataire, stagiaire, CDD 📖

```powershell
Get-ADUser pdurand -Properties AccountExpirationDate
Set-ADAccountExpiration pdurand -DateTime '2027-04-01'   # dernier jour de travail : le 31 mars
Clear-ADAccountExpiration pdurand                        # plus de date de fin
```

**Piège** : la date est lue à minuit, en début de journée. Pour un accès jusqu'au 31 mars inclus, indiquer le 1er avril. À ne pas confondre : **mot de passe** expiré (4.3) et **compte** expiré.

### 4.6 Arrivée d'un utilisateur

```powershell
$ou  = 'OU=Comptabilite,OU=Utilisateurs,OU=Entreprise,DC=labo,DC=internal'
$mdp = Read-Host -AsSecureString 'Mot de passe provisoire'
$compte = @{
    Name                  = 'Julie Petit'
    GivenName             = 'Julie'
    Surname               = 'Petit'
    DisplayName           = 'Julie Petit'
    SamAccountName        = 'jpetit'
    UserPrincipalName     = 'jpetit@labo.internal'
    Path                  = $ou
    AccountPassword       = $mdp
    ChangePasswordAtLogon = $true
    Enabled               = $true
}
New-ADUser @compte
Add-ADGroupMember GG_Comptabilite -Members jpetit
# Contrôler
Get-ADUser jpetit -Properties Enabled | Format-List Name, Enabled, DistinguishedName
Get-ADPrincipalGroupMembership jpetit | Select-Object Name
```

- `@compte` passe la table comme arguments nommés : l'équivalent de `**kwargs` en Python.
- **OU** = où le compte est rangé (stratégies, délégation). **Groupe** = à quoi il a accès.
- Mot de passe refusé par la politique : le compte peut être créé quand même, mais **désactivé**. D'où le contrôle de `Enabled`.
- « Les mêmes droits que Paul » : lister les groupes de Paul et faire **valider la liste**. Il a pu en accumuler au fil des années.

### 4.7 Départ d'un utilisateur 📖

On **désactive**, on ne supprime pas : un compte recréé sous le même nom a un autre identifiant (SID) et ne retrouve pas ses droits.

```powershell
# 1. Couper l'accès
Disable-ADAccount pdurand
# 2. Garder la liste des groupes, avant de les retirer
Get-ADPrincipalGroupMembership pdurand | Select-Object Name | Export-Csv C:\Temp\pdurand-groupes.csv -NoTypeInformation
# 3. Noter la raison
Set-ADUser pdurand -Description 'Départ le 31/12/2026 - ticket 1234'
# 4. Retirer les accès
Remove-ADGroupMember GG_Technique -Members pdurand
# 5. Contrôler
Get-ADUser pdurand -Properties Enabled, Description
```

- Créer `C:\Temp` avant, s'il n'existe pas.
- La désactivation ne ferme pas une session **déjà ouverte** : la fermer aussi si le départ est conflictuel.
- Messagerie, fichiers et matériel : suivre la procédure de l'entreprise.
- ⚠️ `Remove-ADUser` supprime le compte. Hors du périmètre N1, sauf consigne écrite.

### 4.8 « Je n'ai pas accès au dossier », ou connexion refusée sur un poste

```powershell
# Groupes enregistrés dans l'annuaire
Get-ADPrincipalGroupMembership cmartin | Select-Object Name
# Groupes de la session en cours (à taper sur le poste de l'utilisateur)
whoami /groups
# Postes autorisés : vide = tous 📖
Get-ADUser cmartin -Properties LogonWorkstations
```

**Piège** : un ajout à un groupe ne prend effet qu'à la **prochaine ouverture de session**. Si le groupe est dans l'annuaire mais pas dans `whoami /groups`, fermer puis rouvrir la session. Même logique que `usermod -aG` sous Linux.

### 4.9 Relation d'approbation : c'est le poste

```powershell
# Sur le poste, avec un administrateur local (.\compte), console administrateur
Test-ComputerSecureChannel                                                  # ✅ True = lien correct
Test-ComputerSecureChannel -Repair -Credential LABO\Administrateur          # 📖 réparer sans quitter le domaine
```

Inutile de réinitialiser le mot de passe de l'utilisateur : son compte fonctionne sur un autre poste, et c'est le test qui le prouve.

### 4.10 Changement de nom 📖

```powershell
Set-ADUser cmartin -Surname 'Bernard' -DisplayName 'Claire Bernard'
Get-ADUser cmartin | Rename-ADObject -NewName 'Claire Bernard'
```

L'identifiant de connexion (`cmartin`) ne change pas. Le modifier touche la messagerie et les applications : à faire valider. Le dossier `C:\Users\cmartin` garde son nom dans tous les cas.

## 5. Chercher et surveiller

| Question | Commande | Statut |
|---|---|---|
| Qui est verrouillé ? | `Search-ADAccount -LockedOut -UsersOnly` | 📖 |
| Mots de passe expirés | `Search-ADAccount -PasswordExpired -UsersOnly` | 📖 |
| Comptes désactivés | `Search-ADAccount -AccountDisabled -UsersOnly` | 📖 |
| Comptes expirés | `Search-ADAccount -AccountExpired -UsersOnly` | 📖 |
| Inactifs depuis 90 jours (approximatif) | `Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -UsersOnly` | 📖 |
| Retrouver un identifiant | `Get-ADUser -Filter "Surname -like 'Mart*'"` | 📖 |
| Membres d'un groupe | `Get-ADGroupMember GG_Comptabilite \| Select-Object Name` | 📖 |

Ajouter `| Select-Object Name, SamAccountName` pour une liste lisible.

**Journal Sécurité du contrôleur** :

| Id | Événement |
|---|---|
| `4720` / `4726` | compte créé / supprimé |
| `4722` / `4725` | compte activé / désactivé |
| `4723` / `4724` | changement par l'utilisateur / réinitialisation par un administrateur |
| `4740` / `4767` | compte verrouillé / déverrouillé |

## 6. Quand escalader

- Compte d'administration ou compte de service.
- « Accès refusé » lors d'une réinitialisation : mes droits ne couvrent pas ce compte.
- Verrouillages répétés dont l'origine reste introuvable, ou plusieurs comptes touchés.
- Suppression, changement d'identifiant, accès demandé sans accord du responsable.

## À retenir

- Identité → constat → action → contrôle → l'utilisateur teste.
- `ADAccount` pour verrouiller, activer, mot de passe ; `ADUser` pour les propriétés.
- Verrouillé, désactivé, expiré et mot de passe expiré sont **quatre** états différents.
- Un nouveau groupe ne compte qu'après une nouvelle ouverture de session.
- Commande oubliée : `Get-Command *ADAccount*`.
