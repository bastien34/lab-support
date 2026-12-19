# Fiche 05 — Diagnostic système d'un poste Windows

**Date** : 18 décembre 2026
**Environnement** : VM `win11` (Windows 11 Entreprise 26H2, build 26300.10251) sous KVM/libvirt 12.0.0 et QEMU 10.2.1, hôte Ubuntu 26.04 LTS (Intel NUC10i7FNK). UEFI + Secure Boot, TPM 2.0 émulé (`swtpm`), disque et carte réseau VirtIO, carte graphique QXL.
**Objectif** : traiter les pannes « système » les plus courantes en support N1. Pour chacune : symptôme → hypothèse → vérification → solution → à retenir. Les pannes ont été **provoquées** dans le labo, après un instantané.

---

## 0. Avant toute manipulation risquée : un instantané

Une VM UEFI avec TPM, ce sont **trois éléments** à sauvegarder ensemble :

| Élément | Fichier | Pris en charge par `snapshot-create-as` ? |
|---|---|---|
| Disque | `/var/lib/libvirt/images/win11.qcow2` | oui (instantané interne au qcow2) |
| Variables UEFI (NVRAM) | `/var/lib/libvirt/qemu/nvram/win11_VARS.fd` (format **raw**) | non |
| État du TPM | `/var/lib/libvirt/swtpm/<uuid>/tpm2/tpm2-00.permall` | non (libvirt ne gère pas l'état de `swtpm`) |

Sans le TPM d'origine, Windows voit un changement de matériel : avec BitLocker, il demande la clé de récupération.

**Méthode retenue, VM éteinte** :

```bash
UUID=$(virsh -c qemu:///system domuuid win11)
mkdir -p ~/labo/sauvegardes/win11-avant-diag
sudo cp -a /var/lib/libvirt/qemu/nvram/win11_VARS.fd /var/lib/libvirt/swtpm/"$UUID" ~/labo/sauvegardes/win11-avant-diag/
virsh -c qemu:///system snapshot-create-as win11 avant-diag --description "Avant sfc, DISM et pilotes - 18/12/2026"
virsh -c qemu:///system snapshot-dumpxml win11 avant-diag | grep -E "snapshot='|<state"   # vda : internal
```

**Restauration** (⚠️ efface tout ce qui a été fait depuis l'instantané) :

Trois temps : **arrêter** la VM, **restaurer** les trois éléments, **redémarrer et prouver** que Windows fonctionne.

```bash
# 1. Arrêter : ne jamais recopier NVRAM et TPM sous une VM qui tourne
virsh -c qemu:///system domstate win11                      # état actuel (VM figée = souvent « en cours d'exécution »)
virsh -c qemu:///system destroy win11                       # ⚠️ arrêt brutal, sans risque ici : on restaure ensuite
virsh -c qemu:///system domstate win11                      # doit afficher « fermé »

# 2. Restaurer : d'abord le disque, puis les deux fichiers (ils sont les derniers écrits)
UUID=$(virsh -c qemu:///system domuuid win11)               # nom de la VM obligatoire ; pas d'espace autour de =
echo "$UUID"                                                # contrôle : pas vide
virsh -c qemu:///system snapshot-revert win11 avant-diag    # ⚠️ le disque revient à l'instantané
sudo cp -a ~/labo/sauvegardes/win11-avant-diag/win11_VARS.fd /var/lib/libvirt/qemu/nvram/
sudo cp -a ~/labo/sauvegardes/win11-avant-diag/"$UUID"/tpm2/tpm2-00.permall /var/lib/libvirt/swtpm/"$UUID"/tpm2/

# 3. Redémarrer et prouver
virsh -c qemu:///system start win11                         # rend la main tout de suite : rien à détacher
virt-viewer -c qemu:///system win11 &>/dev/null & disown    # console détachée : Windows démarre-t-il ?
virsh -c qemu:///system qemu-agent-command win11 '{"execute":"guest-ping"}'   # {"return":{}} = Windows et l'agent répondent
```

- `start` qui réussit prouve seulement que la VM tourne, pas que Windows fonctionne : la preuve, c'est `guest-ping` (agent lancé, donc Windows démarré).
- Piège : `virsh start win11 &>/dev/null && disown` → « current: no such job » (pas de `&`, donc aucun job à détacher).

---

## 1. « Mon PC s'est éteint tout seul »

- **Symptôme** : l'utilisateur retrouve son poste éteint ou redémarré, « sans avoir rien touché ».
- **Hypothèses** : coupure de courant ou bouton maintenu (arrêt brutal), plantage (écran bleu), ou arrêt demandé par un programme ou un utilisateur (mise à jour, autre session).
- **Simulation** : `virsh -c qemu:///system destroy win11` (prise arrachée), puis redémarrage ; ensuite un arrêt propre par Démarrer → Arrêter, pour comparer.
- **Vérification** : journal **Système** (`eventvwr.msc` → Journaux Windows → Système, ou PowerShell) :

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,6008,6005,6006,1074} -MaxEvents 10 |
  Format-Table TimeCreated, Id, ProviderName, LevelDisplayName -AutoSize
```

| Arrêt | Événements |
|---|---|
| Propre | `1074` (User32 : **qui** a demandé l'arrêt, et **pourquoi**) → `6006` (journal arrêté) ; au démarrage `6005` |
| Brutal | **ni** `1074` **ni** `6006` ; au redémarrage `6005`, `6008` (EventLog, Erreur : **heure de la coupure** dans le message) et `41` (Kernel-Power, Critique) |

- Le `41` est écrit **au démarrage suivant** : son heure est celle du redémarrage. Onglet Détails : `BugcheckCode` = `0` → pas d'écran bleu (courant, bouton, blocage) ; autre valeur → plantage, code à rechercher.
- `Get-WinEvent` trie dans l'ordre d'**écriture** dans le journal, pas par heure.
- Texte complet d'un événement (processus et compte pour un `1074`, heure de coupure pour un `6008`) :

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=1074} -MaxEvents 1 | Select-Object -ExpandProperty Message
```

- **À retenir** : un `6005` qui n'est pas précédé d'un `6006` = arrêt brutal. Le `1074` répond à « je n'ai rien touché ».

## Windows : arrêt propre ou brutal ? (journal System)

| Id | Sens | Moment où il est écrit |
|---|---|---|
| `1074` | quelqu'un ou un programme a **demandé** l'arrêt, avec son nom | juste avant l'arrêt |
| `6006` | le journal d'événements s'est **arrêté proprement** | à l'arrêt |
| `6005` | le journal d'événements a **démarré** | à chaque démarrage, dans tous les cas |
| `6008` | l'arrêt précédent était **inattendu**, avec l'heure de la coupure | au démarrage suivant |
| `41` | Kernel-Power : redémarrage sans arrêt propre | au démarrage suivant |

- **Arrêt propre** : `1074` puis `6006`, puis `6005` au démarrage suivant.
- **Arrêt brutal** : pas de `6006`. Au démarrage suivant : `6005`, `6008` et `41`. Si `BugcheckCode` vaut 0 dans le `41`, il n'y a pas eu d'écran bleu, donc plutôt une coupure de courant.
- **Piège dans `eventvwr.msc`** : filtrer sur « Critique et Erreur » masque `1074`, `6005` et `6006` (niveau Information). Filtrer par ID.

---

## 2. Fichiers système abîmés : `DISM` puis `sfc`

- **Symptôme** : plantages ou erreurs de composants Windows, fonctions qui ne s'ouvrent plus, mises à jour en échec.
- **Principe** : `sfc` répare les fichiers système à partir de la **réserve de composants** (`C:\Windows\WinSxS`). Si la réserve est abîmée, `sfc` échoue. **Ordre : `DISM` d'abord** (répare la réserve), **puis `sfc`**. Avant, on lançait `sfc` seul.
- **Commandes** (console élevée) :

```powershell
DISM /Online /Cleanup-Image /CheckHealth      # contrôle rapide
DISM /Online /Cleanup-Image /RestoreHealth    # répare la réserve via Windows Update (5 à 20 min)
sfc /scannow                                  # répare les fichiers système
```

- **Lire la fin de `sfc`** :

| Message | Que faire |
|---|---|
| Aucune violation d'intégrité | les fichiers système ne sont pas en cause : chercher ailleurs |
| Trouvés **et réparés** | redémarrer, vérifier que le symptôme a disparu |
| Trouvés, **certains non réparés** | `DISM /RestoreHealth`, puis `sfc` à nouveau |
| « n'a pas pu effectuer l'opération » | mode sans échec, ou hors ligne depuis WinRE |

Fichiers en cause : `findstr /c:"[SR]" C:\Windows\Logs\CBS\CBS.log > $env:USERPROFILE\Desktop\sfc.txt`

- **Sans Windows Update** (proxy, WSUS) : source saine indiquée avec `/Source`, et `/LimitAccess` pour ne pas tenter Internet :

```powershell
Get-WindowsImage -ImagePath D:\sources\install.wim     # éditions et index (ISO d'évaluation : index 1)
DISM /Online /Cleanup-Image /RestoreHealth /Source:WIM:D:\sources\install.wim:1 /LimitAccess
```

  La source doit avoir **la même build et la même révision** que le poste (`winver`). `26300.10251` = build `26300` + révision `10251` (niveau de mises à jour cumulatives). Le labo était en `.10251`, l'ISO en `.9457` → WIM inutilisable, erreur attendue `0x800f081f` (fichiers sources introuvables). Attention : si rien n'est abîmé, `DISM` réussit même avec une source périmée. Un instantané ou un point de restauration ne servent pas de source.
- **WIM** (*Windows Imaging Format*) : image **par fichiers** (comme un `tar`, pas comme un `dd`), plusieurs éditions numérotées par un index. `install.wim` = le système à installer, `install.esd` = même chose plus compressée, `boot.wim` = l'installateur (WinPE). Sert aussi à la masterisation (Sysprep puis `DISM /Capture-Image`).
- **`WinSxS` « trop gros »** : l'Explorateur gonfle sa taille (`System32` contient surtout des liens physiques vers `WinSxS`). Ne **jamais** y supprimer à la main :

```powershell
DISM /Online /Cleanup-Image /AnalyzeComponentStore   # taille réelle, nettoyage recommandé ?
DISM /Online /Cleanup-Image /StartComponentCleanup   # seul nettoyage propre
```

- **Résultat dans le labo** : réserve saine, `RestoreHealth` sans réparation, `sfc` sans violation (même après la coupure brutale).

---

## 3. « Plus de réseau depuis qu'on a nettoyé mon PC »

- **Simulation** : Gestionnaire de périphériques → Cartes réseau → *Red Hat VirtIO Ethernet Adapter* → Désinstaller l'appareil, avec « Tenter de supprimer le pilote ».
- **Symptômes** : `ping` → « Échec de la transmission. Défaillance générale » (le paquet ne part pas : aucune interface) ; `ipconfig /all` ne liste **aucune carte**.

| `ipconfig /all` | Cause probable |
|---|---|
| Aucune carte | pilote absent ou carte non détectée → Gestionnaire de périphériques |
| « Média déconnecté » | câble, Wi-Fi coupé, carte désactivée |
| `169.254.x.x` (APIPA) | carte qui marche, pas de réponse du DHCP |

- **Vérification** :
  - la carte n'apparaît qu'après un nouveau balayage : Action → **Rechercher les modifications sur le matériel** (`pnputil /scan-devices`) → « Contrôleur Ethernet » dans **Autres périphériques** ;
  - identifier un inconnu : Propriétés → Détails → **Numéros d'identification du matériel** → `PCI\VEN_1AF4&DEV_1041` (`VEN` = fabricant, `1AF4` = Red Hat ; `DEV` = modèle, `1041` = carte réseau VirtIO). Sur un vrai PC : rechercher ce `VEN_…&DEV_…` pour trouver le matériel et son pilote ;
  - en PowerShell :

```powershell
Get-PnpDevice -PresentOnly | Where-Object Status -ne 'OK' | Format-List FriendlyName, InstanceId, Problem
pnputil /enum-drivers /class Net     # pilotes réseau ajoutés (oemNN.inf), fournisseur, version
```

  - les inconnus à icône grisée (ici `vport0p1`, `vport0p2`, visibles avec Affichage → Afficher les périphériques cachés) sont des **fantômes** : matériel absent, sans rapport avec la panne (`-PresentOnly` les exclut).
- **Solution** : clic droit sur le Contrôleur Ethernet → Mettre à jour le pilote → Parcourir mon poste de travail → `E:\` (ISO virtio-win) avec « Inclure les sous-dossiers ».
- **Second piège : l'IP fixe a disparu** (APIPA). Les réglages IP sont attachés à une **interface** (GUID dans le registre), pas à la carte ; nouvel appareil = nouvelle interface, en DHCP. La MAC, elle, n'a pas changé (attribuée par libvirt). `Set-NetIPAddress` **modifie** une adresse existante → `ObjectNotFound` ; il faut la **recréer** :

```powershell
Set-NetIPInterface -InterfaceAlias Ethernet -Dhcp Disabled
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.100.50 -PrefixLength 24 -DefaultGateway 192.168.100.1
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.100.1
ipconfig /all; ping 192.168.100.1; ping 1.1.1.1; Resolve-DnsName microsoft.com
```

  Dans `ipconfig`, « Carte Ethernet **Ethernet** » = type, puis nom (`InterfaceAlias`).
- **DNS = passerelle dans le labo** : coïncidence de rôles. Ubuntu (`192.168.100.1`) route et fait le NAT, **et** fait tourner le `dnsmasq` de libvirt (`sudo ss -lunp 'sport = :53'`). Dans un domaine, le DNS du poste doit être le **contrôleur de domaine**.
- **Lecture du TTL** : départ à 64 (Linux) ou 128 (Windows), moins 1 par routeur. `TTL=58` pour `1.1.1.1` = 6 routeurs.
- **À retenir** : après la réinstallation d'un pilote réseau, **revérifier la configuration IP** ; un appareil désinstallé ne réapparaît qu'après un balayage du matériel.

---

## 4. Mode sans échec et environnement de récupération (WinRE)

- **Cas** : « depuis la mise à jour d'un pilote, mon PC plante au démarrage ». Le mode sans échec ne charge que les pilotes indispensables : on peut alors restaurer ou désinstaller le pilote fautif.
- **Accès** (`F8` ne marche plus par défaut) : Démarrer → Marche/Arrêt → **Maj** + Redémarrer (ou Paramètres → Système → Récupération → Démarrage avancé) → Dépannage → Options avancées → Paramètres de démarrage → Redémarrer → **5** (avec réseau). Windows bascule aussi seul dans WinRE après 2 ou 3 démarrages ratés. `reagentc /info` : WinRE activé ? Avec BitLocker, WinRE demande souvent la **clé de récupération**.
- **Panne du labo : écran noir dans WinRE** après Maj + Redémarrer.
  - Vérification : `virsh screenshot` noir aussi (ce n'est pas `virt-viewer`) ; VM « en cours d'exécution » ; `cpu.time` +147 s en un peu plus de 2 min = un cœur plein en continu.
  - Solution : `virsh destroy` puis `start` (démarrage à **froid**) → WinRE s'affiche.
  - Hypothèse **non prouvée** : la carte QXL n'est pas remise à zéro par un redémarrage à chaud.

```bash
virsh -c qemu:///system screenshot win11 /tmp/win11.png && xdg-open /tmp/win11.png
virsh -c qemu:///system domstats win11 --cpu-total | grep cpu.time    # 2 relevés à N s : écart ≈ N × 10⁹ = un cœur plein
```

- **Ce qui change en mode sans échec** :
  - **pas d'UAC** : un administrateur a d'emblée le jeton complet (« Niveau obligatoire élevé ») ; un compte standard reste standard ;
  - les **applications du Store** ne marchent pas (Windows Terminal → « Le support est protégé en écriture ») → `Win+R` puis `powershell`, `cmd`, `devmgmt.msc`, `eventvwr.msc`, `appwiz.cpl` ;
  - triangles jaunes **normaux** (pilotes non chargés exprès) ; état des périphériques non disponible ;
  - pilote graphique inactif (QXL : `Status Unknown`, résolution vide → affichage par le mode graphique du firmware) ;
  - dans une VM : **pas de presse-papiers partagé** ni d'adaptation de la résolution (agent SPICE arrêté).
- **Vérifier le mode** : `(Get-CimInstance Win32_ComputerSystem).BootupState` → `Normal boot` / `Fail-safe boot` / `Fail-safe with network boot`.
- **Sortir** : un simple redémarrage (le passage par WinRE ne vaut que pour un démarrage).
- ⚠️ **Méthode permanente** (utile à distance, sans WinRE) : `bcdedit /set '{current}' safeboot network` ; en sortir avec `bcdedit /deletevalue '{current}' safeboot`. Même piège avec la case « Démarrage sécurisé » de `msconfig` : « mon PC reste en mode sans échec ».

---

## 5. Pièges PowerShell rencontrés

- Un nom de propriété mal tapé dans `Format-List` ou `Select-Object` est **ignoré sans erreur** : la ligne manque, c'est tout (`CurrentHorizontalResolation`). Réflexes : `Tab` pour compléter, `Get-Member` pour lister les noms exacts, `Set-StrictMode -Version Latest` en tête de script.
- Un début de nom de **paramètre** non ambigu est accepté (`-MaxEvent` pour `-MaxEvents`) ; écrire le nom complet dans un script.
- `Set-` modifie un objet existant, `New-` le crée (comme `UPDATE` et `INSERT`).
- Copier une sortie depuis une VM : `… | Out-String | Set-Clipboard`.

## Boîte à outils

| Commande | Ce qu'elle fait |
|---|---|
| `virsh snapshot-create-as` / `snapshot-list` / `snapshot-revert` ⚠️ / `snapshot-delete` | Instantané du disque d'une VM (pas de la NVRAM raw ni du TPM). |
| `Get-WinEvent -FilterHashtable @{LogName='System'; Id=…}` | Événements filtrés dans le journal lui-même. |
| `DISM /Online /Cleanup-Image /CheckHealth \| /RestoreHealth` | État et réparation de la réserve de composants. |
| `sfc /scannow` | Vérification et réparation des fichiers système. |
| `Get-WindowsImage -ImagePath …\install.wim` | Éditions d'un WIM et leur index. |
| `Get-PnpDevice -PresentOnly \| Where-Object Status -ne 'OK'` | Périphériques en erreur. |
| `pnputil /scan-devices` / `/enum-drivers` | Nouveau balayage du matériel / pilotes ajoutés. |
| `Set-NetIPInterface -Dhcp Disabled` + `New-NetIPAddress` | Recréer une IP fixe. |
| `reagentc /info` | État de WinRE. |
| `(Get-CimInstance Win32_ComputerSystem).BootupState` | Mode de démarrage. |
| `bcdedit /set '{current}' safeboot network` ⚠️ | Mode sans échec permanent, jusqu'à `/deletevalue`. |
| `virsh screenshot` / `virsh domstats --cpu-total` | Écran noir : la VM affiche-t-elle quelque chose ? travaille-t-elle ? |
