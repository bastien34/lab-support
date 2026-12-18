# Fiche 04 — Poste qui ne se connecte plus au réseau

**Date** : 17 décembre 2026
**Environnement** : VM Windows 11 Entreprise 26H2, IP fixe `192.168.100.50/24`, passerelle et DNS `192.168.100.1` (Ubuntu), box `192.168.1.254`
**Objectif** : localiser une panne réseau en partant du poste et en allant vers le plus loin. Trois pannes ont été provoquées dans le labo pour reconnaître leur signature.

## 1. Questions à l'utilisateur, avant toute commande
« Je n'ai plus de réseau » décrit un ressenti, pas la panne. Il faut mener une enquête pour délimiter le périmètre de la panne.

1. Qu'est-ce qui ne marche pas exactement ? Un site s'ouvre-t-il ? Le lecteur partagé ?
2. Vos collègues ont-ils le même problème ? Si oui, la panne n'est pas sur le poste : escalade probable.
3. Depuis quand ? Qu'est-ce qui a changé ?
4. Câble ou Wi-Fi ? Est-il branché, connecté ?

## 2. Lire la configuration : `ipconfig /all`

| Ligne | Ce qui doit alerter |
|---|---|
| État de la carte | « Média déconnecté » : câble, Wi-Fi ou carte désactivée |
| Adresse IPv4 | `169.254.x.x` : pas de réponse du DHCP |
| DHCP activé | « Non » sur un poste d'entreprise : adresse saisie à la main |
| Masque | différent de celui des postes voisins |
| Passerelle | vide, ou hors du réseau du poste |
| Serveurs DNS | vide, ou serveur inconnu |

## 3. Tester du plus proche au plus loin
La première étape qui échoue localise la panne.

| Ordre | Test | S'il échoue |
|---|---|---|
| 1 | `ping 192.168.100.1` (passerelle) | câble, carte, adresse, ou passerelle en panne |
| 2 | `ping 192.168.1.254` (machine d'un autre réseau interne) | passerelle absente, masque faux, ou machine visée éteinte |
| 3 | `ping 1.1.1.1` (Internet, sans DNS) | passerelle absente, ou accès Internet coupé |
| 4 | `nslookup microsoft.com` (DNS) | DNS ; confirmer avec `nslookup microsoft.com 1.1.1.1` |
| 5 | `Test-NetConnection microsoft.com -Port 443` | pare-feu ou proxy, si les étapes précédentes passent |

- Si l'étape 3 échoue, `tracert -d 1.1.1.1` montre jusqu'où va le paquet. Des `*` au milieu ne sont pas une panne si la suite répond.
- Certaines machines ignorent le `ping` : un échec isolé ne prouve rien.
- Si `nslookup` répond avec `1.1.1.1` mais pas sans, le serveur DNS du poste est en cause.

## 4. Lire les messages de `ping`

| Message | Sens | Où chercher |
|---|---|---|
| « n'a pas pu trouver l'hôte » | le nom n'est pas traduit | DNS |
| « Impossible de joindre l'hôte », répondu par son propre poste | aucune voisine n'a cette adresse | masque, adresse, machine éteinte |
| « Défaillance générale » | le paquet n'est jamais parti | passerelle absente, carte désactivée |
| « Délai d'attente dépassé » | parti, rien n'est revenu | pare-feu, route, machine muette |

## 5. Comprendre : voisine ou ailleurs ?
Le masque décide **comment** Windows envoie : si la destination est dans son réseau, il envoie directement ; sinon, il confie le paquet à la passerelle. La passerelle est toujours voisine du poste ; elle a toujours une adresse dans chacun des réseaux qu'elle relie.

Ce que fait le poste avant d'envoyer un paquet (ajouté le 18/12) :

```mermaid
flowchart TD
    A[Destination tapée] --> B["1. Nom → adresse IP<br/>cache, hosts, puis DNS<br/>(étape sautée si on tape une IP)"]
    B -- échec --> F1["Hôte introuvable<br/>→ DNS"]
    B --> C{"2. Même réseau ?<br/>IP comparée au masque"}
    C -- oui --> D1["3. Envoi direct<br/>ARP du destinataire"]
    C -- non --> D2["3. Vers la passerelle<br/>ARP de la passerelle"]
    D1 -- pas de réponse --> F3["Pas de réponse ARP<br/>« Impossible de joindre l'hôte »"]
    D1 --> V["Reçu par le voisin"]
    D2 -- absente --> F2["Pas de passerelle<br/>« Échec de la transmission »"]
    D2 --> E["La passerelle route<br/>vers l'autre réseau"]
    classDef ko fill:#FCEBEB,stroke:#A32D2D,color:#501313
    class F1,F2,F3 ko
```

- Une IP tapée à la main saute l'étape 1 ; un nom, une fois traduit, suit exactement le même chemin.
- La question DNS est elle-même un paquet : un DNS **voisin** est joint en direct, d'où un `nslookup` qui marche sans passerelle (panne n° 3).
- Masque trop large (panne n° 2) : l'étape 2 répond « oui » à tort, le poste cherche la machine en direct et personne ne répond.
- « Délai d'attente dépassé » survient **après** l'envoi : le paquet est parti, rien n'est revenu.

## 6. Les trois pannes provoquées

| Panne | Passerelle | `1.1.1.1` | `nslookup` | Box |
|---|---|---|---|---|
| 1. Mauvais DNS | oui | oui | **non** | oui |
| 2. Masque trop large | oui | oui | oui | **non** |
| 3. Passerelle absente | oui | **non** | oui | **non** |

Les réparations se font dans une console PowerShell **administrateur**.

### Panne n° 1 — mauvais serveur DNS
- **Symptôme** : « je n'ai plus Internet », alors que `ping 1.1.1.1` répond.
- **Vérification** : `nslookup microsoft.com` → `timed out` ; avec `1.1.1.1` en plus → réponse normale.
- **Solution** :
  ```powershell
  Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.100.1
  Clear-DnsClientCache
  ```
  En entreprise, rendre la main au DHCP : `-ResetServerAddresses` à la place de `-ServerAddresses …`.
- **Contrôle** : `nslookup microsoft.com`

### Panne n° 2 — masque trop large (`/16` au lieu de `/24`)
- **Symptôme** : Internet marche, mais pas une machine d'un autre réseau interne.
- **Vérification** : `ipconfig /all` → masque `255.255.0.0`.
- **Cause** : Windows prend `192.168.1.254` pour une voisine et ne passe pas par la passerelle.
- **Solution** : `Set-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.100.50 -PrefixLength 24`
- **Contrôle** : `ping 192.168.1.254`

### Panne n° 3 — passerelle absente
- **Symptôme** : seules les machines voisines répondent. `nslookup` marche encore, car le serveur DNS du labo est une voisine.
- **Vérification** : `ipconfig /all` → passerelle vide.
- **Solution** : `New-NetRoute -InterfaceAlias Ethernet -DestinationPrefix 0.0.0.0/0 -NextHop 192.168.100.1` (`0.0.0.0/0` = toutes les adresses, `NextHop` = prochain saut)
- **Contrôle** : `ping 192.168.1.254`

## À retenir
- Poser les questions avant de taper une commande.
- Relire l'adresse tapée avant de conclure : `162.168…` au lieu de `192.168…` ressemble à une panne.
- Un bon test de réparation est un test qui **échouait pendant la panne**.
- Avant de clore, faire vérifier par l'utilisateur ce qui ne marchait pas.
