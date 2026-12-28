# Fiche 07 — DHCP : le poste n'a pas d'adresse (`169.254.x.x`)

**Date** : 28 décembre 2026
**Environnement** : domaine `labo.internal`, `DC01` (Windows Server 2025, `192.168.100.10`) porte l'annuaire, le DNS et le DHCP ; poste `PC01` (Windows 11 Entreprise) en adresse automatique
**Objectif** : trouver pourquoi un poste ne reçoit pas de bail, à partir d'une panne réelle du labo.

✅ = commande exécutée dans le labo · 📖 = pas encore testée dans le labo.

---

## 1. Comprendre

Le DHCP prête une adresse au poste pour une durée limitée : c'est le **bail**. Le masque, la passerelle, le DNS et le nom de domaine arrivent **avec** lui.

| Ce que montre `ipconfig /all` | Sens | Où chercher |
|---|---|---|
| `169.254.x.x`, masque `255.255.0.0`, pas de passerelle | **aucun bail reçu** | le serveur DHCP, ou le chemin jusqu'à lui |
| adresse normale, mais Internet ou le domaine ne marche pas | bail reçu, **options fausses** | passerelle ou DNS de l'étendue |
| adresse normale, mais `Serveur DHCP` inconnu | un autre serveur a répondu | box ou routeur branché sur le réseau |

Une panne de DHCP ne se voit pas tout de suite : un poste garde normalement son adresse jusqu'à la fin du bail. Les postes tombent donc l'un après l'autre.

## 2. Diagnostiquer, dans l'ordre

**Avant tout** : un seul poste touché, ou plusieurs ? Un seul : câble, carte, Wi-Fi. Plusieurs : le serveur.

| Ordre | Machine | Commande | Ce qu'on cherche | Statut |
|---|---|---|---|---|
| 1 | poste | `ipconfig /all` | `169.254`, `Serveur DHCP`, dates du bail | ✅ |
| 2 | serveur | `Get-Service DHCPServer` | `Running` | ✅ |
| 3 | serveur | `Get-DhcpServerSetting \| Format-List IsAuthorized` | `True` | ✅ |
| 4 | serveur | `Get-DhcpServerInDC` | le bon nom et la bonne adresse | ✅ |
| 5 | serveur | `Get-DhcpServerv4Scope` | étendue active | 📖 |
| 6 | serveur | `Get-DhcpServerv4ScopeStatistics` | reste-t-il des adresses libres ? | 📖 |
| 7 | serveur | journal Système (ci-dessous) | la cause | ✅ |

```powershell
# Messages du serveur DHCP depuis ce matin, dans l'ordre
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-DHCP-Server'; StartTime=(Get-Date).Date} |
  Sort-Object TimeCreated | Format-List TimeCreated, Id, Message
```

| Id | Sens |
|---|---|
| `1059` | annuaire introuvable : l'autorisation n'a pas pu être vérifiée |
| `1046` | le serveur se considère non autorisé et ne sert plus personne |
| `1044` | autorisé, il sert les postes : **le message attendu** |

`ipconfig /renew` sert à **contrôler la réparation**. Lancé trop tôt, il peut réparer sans qu'on sache pourquoi.

## 3. La panne du 28 décembre : DHCP démarré avant l'annuaire

- **Symptôme** : `PC01` en `169.254.131.178`, masque `255.255.0.0`, sans bail.
- **Hypothèses** : service arrêté, serveur non autorisé, mauvaise adresse du serveur, étendue inactive.
- **Vérification** : service `Running`, adresse du serveur correcte, mais `IsAuthorized : False`. Pourtant, `Get-DhcpServerInDC` montre que l'autorisation existe, avec la bonne adresse. Journal : `1059` puis `1046`, au démarrage du serveur.
- **Cause** : sur `DC01`, le DHCP a démarré avant que l'annuaire soit prêt. Il n'a pas pu lire son autorisation et a cessé de servir les postes.
- **Dépannage**, sur `DC01` puis sur le poste :
  ```powershell
  # DC01 : le service relit son autorisation
  Restart-Service DHCPServer
  # Poste : demander un bail
  ipconfig /renew
  ```
- **Correction durable**, sur `DC01` : démarrer le DHCP environ deux minutes après les autres services.
  ```powershell
  # L'espace après « start= » est obligatoire ; « sc » seul est un alias de Set-Content
  sc.exe config DHCPServer start= delayed-auto
  # Contrôle : START_TYPE doit indiquer DELAYED
  sc.exe qc DHCPServer
  ```
- **Contrôle** : `IsAuthorized : True`, message `1044`, et sur le poste une adresse de l'étendue avec `Serveur DHCP : 192.168.100.10`. Au démarrage suivant de `DC01` : `1044` directement, sans `1059` ni `1046`.
- **Question ouverte** : `PC01` avait un bail du 26 décembre encore valable. Pourquoi l'avait-il perdu ?

## 4. Quelle réparation pour quelle cause ?

| Cause | Réparation | Statut |
|---|---|---|
| service arrêté | `Start-Service DHCPServer` | 📖 |
| autorisation présente, mais non lue (`1059`) | `Restart-Service DHCPServer` | ✅ |
| autorisation absente ou fausse | `Add-DhcpServerInDC -DnsName dc01.labo.internal -IPAddress 192.168.100.10` | ✅ |
| étendue inactive | `Set-DhcpServerv4Scope -ScopeId 192.168.100.0 -State Active` | 📖 |

`ScopeId` est l'adresse du **réseau** distribué (`192.168.100.0`), pas celle du serveur.

En support N1, on constate et on transmet ces éléments : agir sur le serveur DHCP relève en général du N2.

## 5. Les faux indices

- **Service `Running`, tuile DHCP verte** dans le Gestionnaire de serveur : le service tourne, cela ne dit pas s'il sert les postes.
- **Alerte jaune « Terminer la configuration DHCP »** : elle peut rester affichée quand tout a été configuré en PowerShell.
- **Messages `10020`** (adresse IPv6 non fixe) et **`1056`** (compte utilisé pour les inscriptions DNS) : sans lien avec cette panne.

## À retenir
- `169.254` = aucun bail : le DNS et le masque ne sont pas en cause.
- Un service qui tourne n'est pas forcément un service qui répond : vérifier `IsAuthorized`.
- Relever les indices **avant** de réparer, puis distinguer le dépannage de la correction durable.
- ⚠️ Jamais d'`ipconfig /release` sur un poste dépanné à distance : la connexion serait coupée.
