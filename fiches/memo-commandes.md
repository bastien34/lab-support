# Mémo — commandes difficiles à retenir

Uniquement ce qui me pose des difficultés de mémorisation (issu des quiz).
Les procédures complètes restent dans les fiches numérotées.

## Bash : enchaîner des commandes (opérateurs de contrôle)

| Symbole | Sens | Exemple |
|---|---|---|
| `&&` | lance la suivante **seulement si** la précédente a réussi (code `0`) | `virsh … start win11 && virt-viewer … win11` |
| `\|\|` | lance la suivante **seulement si** la précédente a échoué | `virsh … net-start labo \|\| echo "réseau KO"` |
| `;` | lance la suivante **dans tous les cas**, après la fin de la précédente | `cmd1 ; cmd2` |
| `&` | envoie la commande de gauche **en arrière-plan** et passe **aussitôt** à la suite, sans attendre | `virt-viewer … &` |

- **Piège** : `&` n'est pas un enchaînement. `cmd1 & cmd2` lance les deux **en même temps**.
- **Piège** : `bg & disown` ≠ `bg && disown`. Avec un seul `&`, `bg` part dans un sous-shell (« no job control ») et le programme reste gelé.
- **Accolades** pour limiter la portée d'un `&` (espace après `{`, `;` avant `}`) :

```
virsh -c qemu:///system start win11 && { virt-viewer -c qemu:///system win11 &>/dev/null & disown; }
```

## Linux : qui écoute sur ce port ? (`ss`)

```
sudo ss -tlnp                 # tous les ports TCP en écoute
sudo ss -tlnp 'sport :80'     # seulement le port 80
```

| Option | Sens | Pourquoi je la mets |
|---|---|---|
| `-t` | *tcp* | web, SSH… ; ajouter `-u` (*udp*) pour le DHCP (67) et le DNS (53) → `-tulnp` |
| `-l` | *listening* | seulement les programmes qui **attendent** des connexions |
| `-n` | *numeric* | affiche `:80` et non `:http` |
| `-p` | *process* | affiche le **programme** ; `sudo` nécessaire pour voir ceux des autres comptes |

- **Filtre** : `sport` = port **local** ; `dport` = port de la machine d'en face.
- **Piège** : espaces obligatoires. `'sport = :80'` ou `'sport :80'`, mais pas `'sport=:80'`.
- **Lire l'adresse locale** : `127.0.0.1` = cette machine seulement ; `0.0.0.0` = toutes les interfaces ; `%virbr0` = cette interface.

## Linux : un programme s'est fermé tout seul (`journalctl`)

`free -h` montre la mémoire **maintenant** ; le journal montre ce qui s'est passé **au moment** de la fermeture.

```
sudo journalctl -k -b --no-pager | grep -iE 'oom|killed process'   # tué par le noyau ?
journalctl -u systemd-oomd -b --no-pager                           # sinon, tué par systemd-oomd ?
```

| Option | Sens | Pourquoi je la mets |
|---|---|---|
| `-k` | *kernel* | seulement les messages du **noyau**, car c'est lui qui tue le programme |
| `-u <service>` | *unit* | seulement les messages de **ce service** |
| `-b` | *boot* | depuis le dernier démarrage ; `-b -1` = le démarrage précédent |
| `--no-pager` | sans pagination | affiche tout d'un coup, sans `less` ; **deux** tirets |
| `grep -i` | *ignore case* | trouve `oom` comme `OOM` |
| `grep -E` | *extended* | permet `\|` pour dire « ou » |

- `oom` = *out of memory*. `invoked oom-killer` = qui demandait de la mémoire ; `Killed process` = qui a été tué.
- **Piège** : la victime n'est pas forcément la coupable.
- Service en panne : `status` dit l'**état**, `journalctl -u <service> -b` dit **pourquoi**.

## Linux : écrire dans un fichier protégé (`tee`)

`tee` lit ce qui arrive par le tube et l'envoie **à deux endroits** : dans un fichier **et** à l'écran (comme un raccord en T).

```
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-ip-forward.conf   # crée ou ÉCRASE
echo '192.168.100.10 dc01.labo.internal' | sudo tee -a /etc/hosts            # ajoute à la fin
echo 'texte' | sudo tee fichier > /dev/null                                  # écrit sans rien afficher
docker compose logs 2>&1 | tee glpi.log                                      # garde une trace, tout en suivant à l'écran
```

| Forme | Équivalent | Effet |
|---|---|---|
| `tee fichier` | `>` | ⚠️ **écrase** le fichier |
| `tee -a fichier` | `>>` | *append* : **ajoute** à la fin |

- **Pourquoi pas `sudo echo … > fichier` ?** La redirection `>` est faite par **mon shell**, avec mes droits, avant `sudo` → « Permission non accordée ». Avec `| sudo tee`, c'est `tee` qui ouvre le fichier, en root.
- **Piège** : oublier `-a` sur un fichier existant (`/etc/hosts`, `/etc/fstab`) remplace tout son contenu.
- `2>&1` : envoie aussi les messages d'erreur dans le tube.

## Linux : ce nom est-il connu de la machine ? (`getent`)

`getent` (*get entries*) pose la question **au système**, comme le font les programmes : il suit l'ordre fixé dans `/etc/nsswitch.conf`, en général `/etc/hosts` d'abord, le DNS ensuite.

```
getent hosts intranet.labo.internal    # quelle adresse la machine utilise-t-elle pour ce nom ?
getent passwd bastien                  # ce compte existe-t-il ? (identifiant, dossier personnel, shell)
getent group docker                    # ce groupe existe-t-il, et qui en est membre ?
echo $?                                # juste après : 0 = trouvé, 2 = inconnu
```

| Je veux savoir… | Commande |
|---|---|
| ce que la **machine** utilise vraiment, `/etc/hosts` compris | `getent hosts <nom>` |
| ce que répond un **serveur DNS** | `nslookup <nom>` ou `nslookup <nom> <serveur>` |

- **Usage type** : prouver qu'une ligne ajoutée dans `/etc/hosts` est prise en compte.
- **Piège** : aucun affichage = **inconnu**. Il n'y a pas de message d'erreur.
- **Deux réponses différentes ?** Une ligne oubliée dans `/etc/hosts` masque sans doute le DNS : `grep <nom> /etc/hosts`.
- `passwd` et `group` trouvent aussi les comptes d'un annuaire, si la machine y est reliée ; `cat /etc/passwd` ne montre que les comptes locaux.

## Windows : lire le message de `ping`

| Message | Piste |
|---|---|
| « La requête Ping n'a pas pu trouver l'hôte … » | **DNS** : le nom n'est pas traduit → `nslookup <nom>`, puis `nslookup <nom> <DNS du voisin>` |
| « Réponse de *IP du poste* : Impossible de joindre l'hôte de destination » | le poste croit la cible **locale** → **masque** trop large, ou cible éteinte |
| « Réponse de *IP de la passerelle* : Impossible de joindre … » | problème **plus loin** (route) |
| « Échec de la transmission » / « Défaillance générale » | pas de route ou pas d'interface (passerelle absente, pilote) |

- Le second argument de `nslookup` est un **serveur DNS**, pas un poste.
- Après une correction : refaire le `ping` qui échouait (test de preuve).

## Windows : arrêt propre ou brutal ? (journal System)

| Id | Sens | Moment où il est écrit |
|---|---|---|
| `1074` | quelqu'un ou un programme a **demandé** l'arrêt, avec son nom | juste avant l'arrêt |
| `6006` | le journal d'événements s'est **arrêté proprement** | à l'arrêt |
| `6005` | le journal d'événements a **démarré** | à chaque démarrage, dans tous les cas |
| `6008` | l'arrêt précédent était **inattendu**, avec l'heure de la coupure | au démarrage suivant |
| `41` | Kernel-Power : redémarrage sans arrêt propre | au démarrage suivant |

- **Arrêt propre** : `1074` puis `6006`, puis `6005` au démarrage suivant.
- **Arrêt brutal** : pas de `6006`. Au démarrage suivant : `6005`, `6008` et `41`. `BugcheckCode` = 0 dans le `41` : pas d'écran bleu, plutôt une coupure de courant.
- **Piège dans `eventvwr.msc`** : filtrer sur « Critique et Erreur » masque `1074`, `6005` et `6006` (niveau Information). Filtrer par ID.

```
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,6005,6006,6008,1074} -MaxEvents 10 |
  Format-Table TimeCreated, Id, ProviderName, LevelDisplayName -AutoSize
```
