# Fiche 02 — Méthode : un programme ne se comporte pas comme la doc l'annonce

**Date** : 13 décembre 2026
**Environnement** : Intel NUC10i7FNK, Ubuntu 26.04 LTS
**Cas d'origine** : `virsh`, lancé par un compte normal sans `-c`, se connecte à `qemu:///system` alors que la doc de libvirt annonce `qemu:///session` (12/12/2026).

## Principe

Un programme tire son comportement d'une **chaîne de sources**, de la plus prioritaire à la moins prioritaire. Quand il contredit la doc, l'une de ces sources a parlé. On les vérifie **une à une**, en commençant par les moins coûteuses, avec des commandes **en lecture seule**, jusqu'à trouver celle qui décide.

| Rang | Source | Où regarder |
|---|---|---|
| 1 | Option en ligne de commande | la commande tapée, un alias (`type -a <cmd>`) |
| 2 | Variable d'environnement | `env \| grep -i <nom>` ; ⚠️ propre à **un** terminal, sauf si elle est dans `~/.bashrc` ou `~/.profile` |
| 3 | Configuration utilisateur | `~/.config/<programme>/`, `~/.<programme>rc` |
| 4 | Configuration système | `/etc/<programme>/` (attention aux lignes commentées `#`) |
| 5 | Valeur par défaut intégrée | le code du programme, **éventuellement modifié par la distribution** |

(Même logique que dans Django : variable d'environnement → `settings.py` → valeurs par défaut de Django.)

## Les 7 étapes

1. **Décrire le symptôme précisément** : la commande exacte, la sortie exacte, ce qu'on attendait, et la source de cette attente (doc, tutoriel, souvenir…).
2. **Établir les faits avant d'interpréter** : prouver ce qu'on croit voir. Exemple : deux réseaux nommés `labo` sont-ils le même ? → comparer leurs UUID.
3. **Remonter la chaîne des sources** (tableau ci-dessus), une à une, en notant chaque résultat, même négatif.
4. **Faire parler le programme** : mode bavard ou débogage (`-v`, `--debug`, variable `XXX_DEBUG`). Il dit souvent lui-même d'où il tient sa valeur.
5. **Observer ce qu'il fait réellement** : `strace` montre les fichiers qu'il ouvre ou cherche. Plus fiable qu'une doc ou qu'un journal mal libellé.
6. **Chercher les modifications de la distribution** : changelog du paquet, rapports de bug (Launchpad pour Ubuntu). Debian et Ubuntu modifient parfois le comportement d'origine.
7. **Conclure et documenter** : la cause, la preuve, ce qui reste inexpliqué, et ce qu'on change (ou pas) dans sa pratique.

**Règles de conduite**
- Une seule variable à la fois ; lecture seule d'abord.
- Se méfier de sa mémoire et des docs génériques : elles décrivent le logiciel d'origine, pas forcément celui de sa distribution.
- Un journal peut mentir sur sa propre cause (« config file uri » alors qu'aucun fichier n'était lu) : croiser avec `strace`.
- Ce qu'on n'explique pas, on l'écrit comme tel plutôt que d'inventer une cause.

## Boîte à outils

| Commande | Ce qu'elle fait |
|---|---|
| `type -a <cmd>` | Où le shell trouve la commande (alias, fonction, chemins). |
| `env \| grep -i <motif>` | Variables d'environnement du terminal courant. |
| `<cmd> --help`, `man <cmd>` | Options et ordre de priorité documentés. |
| `XXX_DEBUG=1 <cmd> 2>&1 \| grep …` | Journal de débogage (pour libvirt : `LIBVIRT_DEBUG=1`). |
| `strace -f -e trace=%file <cmd> 2>&1 \| grep …` | Tous les appels système qui touchent un **nom de fichier** (ouvertures, mais aussi tests d'existence) ; `ENOENT` = fichier absent. |
| `dpkg -S <fichier>` | Quel paquet a installé ce fichier. |
| `dpkg -L <paquet>` | Fichiers installés par un paquet. |
| `zcat /usr/share/doc/<paquet>/changelog.Debian.gz \| grep -n -i <motif>` | Historique local des modifications du paquet par Debian/Ubuntu. |
| `apt changelog <paquet>` | Même historique, téléchargé (version la plus récente). |

## Application au cas d'origine

- **Symptôme** : sans `-c` ni sudo, `virsh net-list --all` affiche `default` et `labo`, et `virsh uri` répond `qemu:///system`. Attendu d'après la doc de libvirt : `qemu:///session` pour un compte normal.
- **Faits établis** : `virsh net-uuid labo` donne le même UUID avec et sans `-c qemu:///system` → un seul et même réseau.
- **Chaîne des sources** : pas d'option `-c` ; pas de `LIBVIRT_DEFAULT_URI` (`env`) ; pas de `~/.config/libvirt/libvirt.conf` ; dans `/etc/libvirt/libvirt.conf`, `uri_default` est commenté (et ce fichier ne sert qu'à root).
- **Débogage** : `LIBVIRT_DEBUG=1 virsh uri` → « Using config file uri 'qemu:///system' ».
- **Observation** : `strace` → aucun `libvirt.conf` ouvert. Le journal est donc trompeur.
- **Distribution** : le changelog de `libvirt-clients` contient « Default to qemu:///system libvirt URI (LP: #2027838) ».
- **Cause** : un patch Ubuntu fixe `qemu:///system` comme URI par défaut pour tous les utilisateurs.
- **Reste inexpliqué** : un premier `virsh uri` avait répondu `qemu:///session`.
- **À retenir** : sur Ubuntu, `virsh` sans `-c` vise l'instance système. Dans les fiches, garder `-c qemu:///system` pour rester valable sur toute distribution.
