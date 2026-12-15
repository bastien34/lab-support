# Fiche 01 — Installation de KVM/libvirt et pannes rencontrées

**Date** : 9 décembre 2026
**Environnement** : Intel NUC10i7FNK, Ubuntu 26.04 LTS, 16 Go RAM
**Objectif** : héberger un labo Windows Server / Windows 11 sous KVM

## 1. Installation (ce qui a marché)
- vérification de la virtualisation matérielle : `grep -Ec '(vmx|svm)' /proc/cpuinfo` retourne un résultat supérieur à zéro si la virtualisation matérielle est disponible. 
- `sudo apt update && sudo apt install -y qemu-system-x86 qemu-utils libvirt-daemon-system libvirt-clients virt-manager virt-viewer ovmf swtpm swtpm-tools`
- `sudo usermod -aG libvirt,kvm "$USER"` puis redémarrage.

`virt-viewer` a été ajouté le 14 décembre : il affiche l'écran d'une VM, et
`virt-install` en a besoin pour ouvrir la console pendant une installation.

## 2. Panne n° 1 — paquet `qemu-kvm` introuvable
- **Symptôme** : `sudo apt install qemu-kvm …` échoue :
  ```
  Le paquet qemu-kvm est un paquet virtuel fourni par :
    qemu-system-x86-hwe 1:10.2.1+ds-1ubuntu4.4
    qemu-system-x86 1:10.2.1+ds-1ubuntu3.4
  Vous devez explicitement sélectionner un paquet à installer.
  ```
- **Hypothèse** : `qemu-kvm` n'est plus qu'un nom virtuel sur Ubuntu 26.04.
- **Vérification** : le message liste lui-même les vrais paquets ; `apt-cache search --names-only '^qemu-system'` le confirme.
- **Solution** : installer `qemu-system-x86` (version standard, pas la variante `-hwe`) — voir section 1.
- **À retenir** : lire le message d'erreur **en entier** : la solution y figurait.

## 3. Panne n° 2 — « User record for user 'libvirt-qemu' was not found »
- **Symptôme** : le compte système `libvirt-qemu` n'est pas trouvé. Le message s'affiche dans `systemctl status libvirtd`. 
    ```
    User record for user 'libvirt-qemu' was not found: Aucun fichier ou dossier de ce nom.
    ```
- **Hypothèse** : le service `libvirtd` a démarré avant que le compte système n'existe.
- **Vérification** : `getent passwd libvirt-qemu`
    ```
    libvirt-qemu:x:64055:64055:libvirt QEMU user:/nonexistent:/usr/sbin/nologin
    ```
- **Solution** : `sudo systemctl restart libvirtd`
- **Contrôle** : `systemctl status libvirtd` → `active (running)`, sans l'erreur.
- **À retenir** : un service démarré pendant l'installation peut rater une ressource créée juste après ; le redémarrer avant de chercher plus loin.

## 4. Panne n° 3 — « Permission non accordée » sur le socket libvirt
- **Symptôme** : "permission non accordée" sur le socket libvirt
- **Hypothèse** : l’utilisateur n’appartient pas aux bons groupes : kvm et libvirt car la session n’a pas été redémarrée.
- **Vérification** : `id -nG` donne les groupes figés à l’ouverture de session. `id -nG "$USER"` donne les groupes de l’utilisateur (même ceux récemment ajoutés et non encore activés). `ls -l /var/run/libvirt/libvirt-sock` montre que le socket appartient à `root:libvirt`.
- **Solution** : Après l’ajout par `sudo usermod -aG libvirt,kvm "$USER"`, redémarrage complet. Une simple déconnexion ne suffisait pas, car le gestionnaire `systemd --user` y survit avec les anciens groupes.
- **Contrôle** : `virsh -c qemu:///system list --all` donne une liste vide, sans erreur. La connexion fonctionne.


## 5. Résultat
Le réseau labo est défini, démarré et en démarrage automatique : NAT, sans DHCP, pont virbr10, 192.168.100.0/24, passerelle 192.168.100.1.

Vérifié avec `virsh -c qemu:///system net-list --all`



## Ce que je referais autrement
- Après l’usage de `usermod -aG` je ferai un redémarrage.
- Vérifier avec `id -nG` que la session voit bien le groupe `libvirt`.

