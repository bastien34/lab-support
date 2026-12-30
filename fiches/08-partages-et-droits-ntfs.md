# Fiche 08 — « Je n'ai pas accès au dossier » : partages, droits NTFS et groupes

**Date** : 30 décembre 2026
**Environnement** : domaine `labo.internal`, `DC01` (Windows Server 2025, en français) porte le dossier partagé `\\DC01\Comptabilite` ; poste `PC01`. En entreprise, le partage serait sur un serveur de fichiers séparé.
**Comptes** : Claire Martin (`cmartin`, groupe `GG_Comptabilite`), Paul Durand (`pdurand`, groupe `GG_Technique`)
**Objectif** : trouver pourquoi un utilisateur ne peut pas ouvrir un dossier, ou pas y écrire, et lui donner l'accès proprement.

✅ = commande exécutée dans le labo · 📖 = pas encore testée dans le labo.

---

## 1. Comprendre : deux portes à franchir

| Porte | S'applique | Où la voir | Commande | Statut |
|---|---|---|---|---|
| **Droits de partage** (SMB) | seulement par le réseau, `\\DC01\…` | propriétés du dossier, onglet **Partage** | `Get-SmbShareAccess Comptabilite` | ✅ |
| **Droits NTFS** | toujours, en local comme par le réseau | propriétés du dossier, onglet **Sécurité** | `icacls C:\Partages\Comptabilite` | ✅ |

- Par le réseau, il faut passer **les deux** : la plus restrictive l'emporte.
- Usage courant : partage ouvert à « Tout le monde », tri fait par NTFS. Il n'y a alors qu'un endroit à régler.
- On donne les droits à un **groupe**, jamais à une personne.
- **SMB** est le protocole ; Samba est le logiciel qui le parle sous Linux.

## 2. Diagnostiquer, dans l'ordre

| Ordre | Question | Commande | Statut |
|---|---|---|---|
| 1 | Une seule personne, ou tout le service ? Lecture, écriture, ou les deux ? | à demander à l'utilisateur | |
| 2 | Est-il dans le bon groupe ? (sur `DC01`) | `Get-ADPrincipalGroupMembership cmartin \| Select-Object Name` | ✅ |
| 3 | Sa session connaît-elle ce groupe ? (sur son poste) | `whoami /groups \| findstr Comptabilite` | ✅ |
| 4 | Porte NTFS : le groupe a-t-il le bon droit ? | `icacls C:\Partages\Comptabilite` | ✅ |
| 5 | Porte du partage : même question | `Get-SmbShareAccess Comptabilite` | ✅ |

| Symptôme | Piste |
|---|---|
| « Accès refusé » dès l'ouverture | l'utilisateur n'est pas dans le groupe, ou sa session est plus ancienne que l'ajout |
| il lit, mais ne peut rien enregistrer | un droit trop faible sur l'une des **deux** portes |
| serveur ou dossier introuvable | réseau, DNS ou nom du partage : voir les fiches 04 et 07 |

**Tester avec le compte de l'utilisateur**, sans fermer sa propre session (son mot de passe est nécessaire : à réserver au labo) :

```powershell
runas /user:LABO\cmartin powershell
```

### Lire `icacls`

```
C:\Partages\Comptabilite LABO\GG_Comptabilite:(OI)(CI)(M)
                         BUILTIN\Administrateurs:(OI)(CI)(F)
                         AUTORITE NT\Système:(OI)(CI)(F)
```

| Code | Sens |
|---|---|
| `F` | *full* : contrôle total |
| `M` | *modify* : lire, écrire, supprimer |
| `RX` | *read and execute* : lecture seule |
| `(OI)` | les **fichiers** créés dedans héritent du droit |
| `(CI)` | les **sous-dossiers** héritent du droit |
| `(I)` | droit hérité du dossier parent |

## 3. Donner l'accès à quelqu'un

1. **Vérifier l'identité** : rappeler au numéro de l'annuaire.
2. **Obtenir l'accord** du responsable des données (ici, celui de la comptabilité).
3. **Demander la date de fin** si l'accès est temporaire, et la noter dans le ticket.
4. **Ajouter au groupe**, sur `DC01` ou un poste équipé de RSAT :
   ```powershell
   Add-ADGroupMember GG_Comptabilite -Members pdurand
   ```
5. **Faire fermer et rouvrir la session**, puis faire tester l'utilisateur.
6. **À la fin** : `Remove-ADGroupMember GG_Comptabilite -Members pdurand` (📖).

### Pourquoi fermer et rouvrir la session ?

Les groupes sont enregistrés à deux endroits, qui ne se mettent pas à jour au même moment :

| Où | Sert à | Mis à jour | Contrôle |
|---|---|---|---|
| **jeton de session** | droits sur le poste lui-même | à l'ouverture de session | `whoami /groups` ✅ |
| **ticket Kerberos** | accès réseau, `\\DC01\…` | à l'ouverture de session, et au déverrouillage avec le mot de passe | `klist` ✅ |

Constaté le 30 décembre : écran de Paul verrouillé puis déverrouillé après l'ajout au groupe. L'accès au dossier marchait, mais `whoami /groups` ignorait encore le groupe. `klist` montrait un ticket `krbtgt` délivré au moment du déverrouillage. Seule une nouvelle session met à jour les deux.

Même principe que `usermod -aG` sous Linux.

## 4. Les groupes et leurs noms en français

Windows **traduit** ses groupes intégrés selon la langue d'installation : un script écrit pour « Everyone » échoue sur un serveur français. Le **SID**, lui, ne change jamais.

| En français | En anglais | SID | Qui ? |
|---|---|---|---|
| Tout le monde | Everyone | `S-1-1-0` | tous, sans condition de compte du domaine |
| Utilisateurs authentifiés | Authenticated Users | `S-1-5-11` | tous ceux qui se sont identifiés |
| Système | SYSTEM | `S-1-5-18` | Windows lui-même |
| Administrateurs | Administrators | `S-1-5-32-544` | administrateurs de la machine |
| Utilisateurs | Users | `S-1-5-32-545` | utilisateurs de la machine |
| Utilisateurs du domaine | Domain Users | finit par `-513` | tous les comptes du domaine |
| Admins du domaine | Domain Admins | finit par `-512` | administrateurs du domaine |

- « Tout le monde », « Utilisateurs authentifiés » et « Système » sont des **identités spéciales** : pas de liste de membres, absentes des listes de groupes.
- Les groupes que l'on crée (`GG_Comptabilite`) gardent leur nom dans toutes les langues. `GG` = groupe global, une convention.

```powershell
# Groupes du domaine (DC01)
Get-ADGroup -Filter * | Sort-Object Name | Format-Table Name, GroupScope, SID
# Membres d'un groupe
Get-ADGroupMember GG_Comptabilite | Select-Object Name
# Groupes locaux d'un poste (PC01)
Get-LocalGroup | Format-Table Name, SID
# Nom local d'un SID : « Tout le monde » ou « Everyone » selon la langue
([Security.Principal.SecurityIdentifier]'S-1-1-0').Translate([Security.Principal.NTAccount]).Value
```

(Ces quatre commandes : 📖.)

## 5. Créer un dossier partagé (✅)

```powershell
# 1. Le dossier
New-Item -ItemType Directory C:\Partages\Comptabilite

# 2. La porte NTFS : couper l'héritage, puis Système et Administrateurs en contrôle total, le groupe en modification
icacls C:\Partages\Comptabilite /inheritance:r /grant:r "*S-1-5-18:(OI)(CI)F" "*S-1-5-32-544:(OI)(CI)F" "LABO\GG_Comptabilite:(OI)(CI)M"

# 3. La porte du partage : ouverte
New-SmbShare -Name Comptabilite -Path C:\Partages\Comptabilite -FullAccess 'Tout le monde'
```

- `/inheritance:r` : sans lui, le dossier hérite des droits de `C:\`, qui laissent lire tous les utilisateurs.
- Un SID est précédé de `*` dans `icacls`.
- Cette syntaxe se relit, elle ne s'apprend pas par cœur. À la souris : **Propriétés > Sécurité > Avancé**.

## 6. La panne du 30 décembre : lire, mais ne plus enregistrer

- **Symptôme** : Claire ouvre ses fichiers, mais « Accès refusé » quand elle enregistre. Le matin, cela marchait.
- **Vérification** : groupe présent dans sa session (`whoami /groups`), lecture possible, création refusée ; `icacls` donne bien `M` à son groupe. La porte NTFS est hors de cause : il ne reste que le partage.
- **Cause** : droit de partage de « Tout le monde » réduit à `Read`.
- **Réparation**, sur `DC01` :
  ```powershell
  Grant-SmbShareAccess -Name Comptabilite -AccountName 'Tout le monde' -AccessRight Full -Force
  ```
- **Contrôle** : `Get-SmbShareAccess Comptabilite` affiche `Full`, et Claire crée un fichier.

| Je veux… | Commande | Paramètres |
|---|---|---|
| **créer** un partage | `New-SmbShare` | `-Name`, `-Path`, `-FullAccess` |
| **modifier** les droits d'un partage existant | `Grant-SmbShareAccess` | `-Name`, `-AccountName`, `-AccessRight` |
| retrouver les paramètres d'une commande | `Get-Command Grant-SmbShareAccess -Syntax` | |

## À retenir
- Deux portes, partage et NTFS : la plus restrictive l'emporte. Toujours lire **les deux**.
- « Je lis, mais je n'écris pas » = droit trop faible, pas un problème de réseau.
- Un droit se donne à un groupe, avec l'accord du responsable des données.
- Après un ajout à un groupe : fermer et rouvrir la session.
- Les noms de groupes changent avec la langue, pas les SID.
