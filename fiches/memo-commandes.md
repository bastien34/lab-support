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
