# Fiche 03 — Installer une VM Windows 11 sous KVM

**Date** : 14 et 15 décembre 2026
**Environnement** : Intel NUC10i7FNK, Ubuntu 26.04 LTS, 16 Go RAM
**Système installé** : Windows 11 Entreprise Évaluation, version 26H2 (build 26300.9457)

**Objectif** : Documenter le processus d'installation d'une machine virtuelle Windows 11 Entreprise Évaluation sous KVM dans l'environnement Linux, identifier et comprendre les lignes de commande nécessaires.

## 1. Préparation
**Vérification de l'iso** : `cd ~/labo/iso && sha256sum -c SHA256SUMS` Chaque ligne doit retourner `OK`.

**Vérification de la source des pilotes** : 
```
    ls -lh ~/labo/iso
```

vérifie que `virtio-win.iso` est bien présent.

**S'assurer que `virt-install` connaît `win11`** :

```
        virt-install --osinfo list | grep -i win11
```    
**Piège probable : QEMU n'a pas le droit de lire les ISO**

La VM tourne sous le compte `libvirt-qemu` or sous Ubuntu le dossier personnel est fermé aux autres comptes. Il faut regarder les droits sur tout le chemin.
```
    namei -l ~/labo/iso/virtio-win.iso
```
Les droits de `~` sont `drwx-x----`, `libvirt-qemu` ne peut pas le traverser. La solution : donner les droits de traverser sans pouvoir lister le dossier personnel.
```
    setfacl -m u:libvirt-qemu:x ~ ~/labo ~/labo/iso
```
**Contrôle des ACL** : 
`getfacl ~ | grep libvirt` doit retourner `user:libvirt-qemu:--x`

```
    sudo -u libvirt-qemu test -r ~/labo/iso/virtio-win.iso && echo "lisible par QEMU"
```

## 2. Création de la VM
Recommandation de Red Hat pour Windows11, activer le firmware UEFI et un TPM virtuel. Pour le Secure Boot, la syntaxe documentée est `--boot uefi,firmware.feature0.name=enrolled-keys,firmware.feature0.enabled=yes` et `--tpm model=tpm-tis,backend.version=2.0`.

Remplacer le nom de l'ISO par le nom correct.

```
    virt-install --connect qemu:///system  \
    --name win11   \
    --osinfo win11   \
    --memory 4096 --vcpus 4 --cpu host-passthrough   \
    --boot uefi,firmware.feature0.name=enrolled-keys,firmware.feature0.enabled=yes \
    --tpm model=tpm-tis,backend.version=2.0 \
    --disk size=64,bus=virtio,format=qcow2   \
    --cdrom ~/labo/iso/26300.9457.260913...FRE_fr-fr.iso   \
    --disk ~/labo/iso/virtio-win.iso,device=cdrom   \
    --network network=labo,model=virtio
```
`-- boot` et `--tpm` : UEFI avec les clés Secure Boot de Microsoft, et une puce TPM 2.0 émulée par swtpm. Ce sont les deux conditions de Windows 11.

- **Premier** --disk : crée un disque de 64 Go en VirtIO, dans /var/lib/libvirt/images/win11.qcow2. Le fichier grossit à l'usage.
- --cdrom : le lecteur qui démarre l'installation de Windows. 
- **Second** --disk : un deuxième lecteur qui contient les pilotes VirtIO.
- --network : la carte réseau VirtIO branchée sur le switch labo.

Voir la note dans la fiche 01 : si `virt-viewer` est installé, la console s'ouvre automatiquement.

## 3. Installation de Windows
Dans la console, appuyer sur une touche et choisir la première source d'installation `UEFI QEMU DVD-ROM QM00001` à l'invite `Please select boot device`.

Windows a besoin de pilotes (réseau, disque) pour fonctionner. Ces pilotes sont dans le deuxième disque attaché à la VM `virtio-win.iso`.
- **Pilote pour disque VirtIO** : le pilote se trouve dans `viostor\w11\amd64`. Pour mémo : `viostor = vio(VirtIO) stor(age), le pilote de disque. w11 = Windows 11`
- **Pilote réseau** : Le réseau `labo` n'a pas de DHCP donc Windows n'obtiendra pas d'adresse automatiquement. Il faut lancer l'installation sans accès internet.
- Choisir langue et clavier et créer un compte : par exemple user: technicien1

Le pilote réseau (NetKVM) et le reste des pilotes vient après l'installation, en une seule fois. Le lecteur virtio-win contient deux installateurs. virtio-win-guest-tools.exe suffit à lui seul : il installe tous les pilotes (le contenu de virtio-win-gt-x64.msi), l'agent QEMU et l'agent SPICE (presse-papiers et redimensionnement de l'écran).

**Vérification côté Windows : Win+X → Gestionnaire de périphériques**. Il ne doit plus rester de catégorie *Autres périphériques* ni de point d'exclamation jaune. Puis, dans un PowerShell (Win+X → Terminal) :
```
    Get-Service *qemu* | Format-Table -AutoSize
```
Affiche le service de l'agent QEMU : il doit être ``Running``.

## 4. Relier l'agent QEMU à Ubuntu
L'agent est installé dans Windows, mais `virt-install` n'a pas créé le canal
qui le relie à Ubuntu. Sans ce canal, `domifaddr --source agent` répond
« L'agent invité QEMU n'est pas configuré ».

**Ajouter le canal** :
```
cat > ~/labo/qemu-ga.xml <<'EOF'
<channel type='unix'>
<target type='virtio' name='org.qemu.guest_agent.0'/>
</channel>
EOF

    virsh -c qemu:///system attach-device win11 ~/labo/qemu-ga.xml --live --config
```

L'option `--config` inscrit le canal dans la définition de la VM.
Dans Windows, un nouveau périphérique `VirtIO Serial` apparaît. Le service doit être redémarré pour le prendre en compte.
```
    Restart-Service QEMU-GA
```
- **Contrôle** : `virsh -c qemu:///system dumpxml win11 | grep -A3 guest_agent` vérifie que le canal est bien là. On ping aussi la VM. 
```
    virsh -c qemu:///system qemu-agent-command win11 '{"execute":"guest-ping"}'
    virsh -c qemu:///system domifaddr win11 --source agent
```
La première répond `{"return": {}}`. La seconde doit afficher la carte Ethernet de Windows avec son adresse `169.254.x.x`, ainsi que la boucle locale `127.0.0.1`, puisque l'agent voit toutes les interfaces.

## 5. Réseau et activation
**Définition de l'IP fixe**. 

Plan d'adressage : .10 pour le futur contrôleur de domaine, .100 à .200 pour l'étendue DHCP. 192.168.100.50 est en dehors des deux, pas de conflit à venir.

Dans un **PowerShell administrateur** de Windows :
```
    New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.100.50 -PrefixLength 24 -DefaultGateway 192.168.100.1
```
Donne l'adresse fixe à la carte `Ethernet`. `-PrefixLength 24` est le masque `255.255.255.0` en notation CIDR. La passerelle est Ubuntu, sur `virbr10`.
```
    Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.100.1
```
Utilise Ubuntu comme serveur DNS : libvirt fait tourner un petit relais DNS (dnsmasq) sur chaque réseau NAT, même sans DHCP.
**Test du réseau** :
```
ping 192.168.100.1
ping 1.1.1.1
Resolve-DnsName microsoft.com
```
Dans l'ordre : la passerelle (le switch et Ubuntu), Internet par adresse IP (le NAT), puis la résolution de noms (le DNS). La première étape qui échoue montre où se trouve la panne.

**Activation** :
Dans un PowerShell en administrateur. 
```
    # Le nouveau module de gestion des licences est-il présent ?
    Get-Command -Module OSLicense
    
    # Si oui : état de la licence
    Get-OSLicenseInfo
    
    # Dans tous les cas : date d'expiration, dans une petite fenêtre
    slmgr.vbs /xpr
```
Si la première commande ne renvoie rien, le module n'est pas encore installé : il faut passer à `slmgr.vbs /xpr`.
```
    # Internet répond-il, et les noms sont-ils résolus ?
    Test-NetConnection microsoft.com -Port 443
    
    # Demande l'activation en ligne
    slmgr.vbs /ato
```
`Test-NetConnection` teste la résolution du nom et le port 443 en une seule commande : le résultat attendu est `TcpTestSucceeded : True`.

## Ce que je referais autrement
- L'installation de `virt-viewer` d'emblée. C'est corrigé dans la fiche 01.
- Inutile de chercher à installer le driver réseau au démarrage. Sans DHCP cela n'apporte rien. `virtio-win-guest-tools.exe` l'installe ensuite.