# Fiche 09 — GLPI ne répond pas : diagnostiquer des conteneurs Docker

**Date** : 31 décembre 2026
**Environnement** : Ubuntu 26.04, Docker Engine (`docker-ce`), GLPI 12.0.3 et sa base MySQL dans `~/labo/glpi` (`compose.yaml`, `.env`)
**Adresses** : `http://localhost:8080` depuis Ubuntu, `http://192.168.100.1:8080` depuis les VM du réseau `labo`
**Objectif** : trouver quel conteneur est en panne et pourquoi, réparer, puis prouver que GLPI fonctionne.

✅ = commande exécutée dans le labo · 📖 = pas encore testée dans le labo.

---

## 1. Comprendre

GLPI, ce sont **deux** conteneurs : l'application web (`glpi`) et sa base de données (`db` dans cette fiche). Si la base est en panne, l'application peut tourner et afficher une page… d'erreur.

| Terme | Sens |
|---|---|
| **service** | le nom donné dans `compose.yaml` (`glpi`, `db`) : c'est lui qu'on passe aux commandes `docker compose` |
| **conteneur** | le programme lancé à partir du service (`glpi-db-1`) |
| **volume** | l'endroit où restent les données quand le conteneur est supprimé |

Les commandes `docker compose` se lancent **depuis le dossier du projet**. Commencer par relever le nom des services, à utiliser dans toutes les commandes suivantes :

```bash
cd ~/labo/glpi
# Affiche les noms des services déclarés dans compose.yaml
docker compose config --services
```

## 2. L'ordre à suivre : état, journal, réparation, preuve

| Étape | Conteneurs | Équivalent pour un service Linux | Statut (conteneurs) |
|---|---|---|---|
| 1. État | `docker compose ps -a` | `systemctl status nginx` | ✅ |
| 2. Journal | `docker compose logs --tail 50 db` | `journalctl -u nginx -b` | 📖 |
| 3. Réparation | selon la cause, puis `docker compose up -d` | `systemctl restart nginx` | ✅ |
| 4. Preuve | `ps -a`, `curl -I http://localhost:8080`, puis connexion à GLPI | `curl -I http://localhost` | 📖 |

- `-a` montre aussi les conteneurs **arrêtés**. Sans lui, celui qui est en panne peut manquer dans la liste.
- `-u` appartient à `journalctl`. Avec `docker compose logs`, on donne seulement le nom du service.
- Sans nom de service, `docker compose logs --tail 50` montre GLPI et sa base ensemble.

## 3. Lire l'état

```text
NAME          SERVICE   STATUS                          PORTS
glpi-glpi-1   glpi      Up 2 minutes                    0.0.0.0:8080->80/tcp
glpi-db-1     db        Restarting (1) 12 seconds ago
```

| `STATUS` | Sens |
|---|---|
| `Up` | le programme tourne ; cela ne dit pas qu'il fait son travail |
| `Up … (healthy)` | il tourne **et** le test de santé réussit |
| `Up … (unhealthy)` | il tourne, mais le test de santé échoue |
| `Restarting (n)` | il plante en boucle ; `n` = code de sortie du dernier plantage |
| `Exited (n)` | il est arrêté, avec le code `n` |

### Le code entre parenthèses

| Code | Sens | Où chercher |
|---|---|---|
| `0` | arrêt normal | qui l'a arrêté ? |
| `1` | erreur du programme lui-même | son journal : configuration, droits sur les données, disque plein (`df -h`) |
| `137` | tué de force | mémoire : `sudo journalctl -k \| grep -iE 'oom\|killed process'` ; ou arrêt forcé par quelqu'un |

Lire ce code **avant** de faire une hypothèse : `1` rend le manque de mémoire peu probable.

### Les ports

`0.0.0.0:8080->80/tcp` : le port **8080 du serveur** mène au port **80 du conteneur**. Les utilisateurs tapent donc `:8080`.

| Début de la ligne | Qui peut joindre GLPI |
|---|---|
| `127.0.0.1:8080` | le serveur lui-même |
| `192.168.100.1:8080` | le réseau `labo` |
| `0.0.0.0:8080` | tous les réseaux du serveur |

Le labo utilise les deux premières lignes, pour ne pas ouvrir GLPI au réseau domestique.

## 4. Réparer

| Cause | Réparation | Statut |
|---|---|---|
| conteneurs arrêtés | `docker compose up -d` | ✅ |
| `compose.yaml` ou `.env` corrigé | `docker compose config -q` (muet = correct), puis `docker compose up -d` | 📖 |
| disque plein | libérer de la place, puis relire l'état | 📖 |
| manque de mémoire | `free -h`, puis libérer ou ajouter de la mémoire | ✅ |

- **Relancer `glpi` ne répare pas la base** : on agit sur le conteneur en panne.
- `docker compose restart` ne relit pas `compose.yaml` : après une modification, c'est `up -d`.
- `up -d` rend la main dès que les conteneurs sont lancés. Ils peuvent planter juste après : relire l'état.
- `depends_on` avec `condition: service_healthy` : `up -d` attend que la base soit **prête** avant de lancer GLPI. Au redémarrage du serveur, c'est Docker qui relance les conteneurs, sans cette attente.
- ⚠️ **Jamais `docker compose down -v` pour dépanner** : `down` supprime les conteneurs, et `-v` supprime **aussi les volumes** déclarés dans `compose.yaml`, donc les tickets et la base.

## 5. La preuve

1. `docker compose ps -a` : la base est `Up`, et l'est encore une minute plus tard.
2. `curl -I http://localhost:8080` : GLPI répond.
3. **Se connecter à GLPI et ouvrir un ticket** : seule cette étape prouve que GLPI lit sa base.

L'étape 2 ne suffit pas : une page d'erreur est aussi une réponse.

## 6. Exemple : la base plante en boucle (cas d'exercice du 31 décembre)

- **Symptôme** : après un redémarrage du serveur, la page de GLPI affiche une erreur au lieu du formulaire de connexion. Relancer `glpi` n'a rien changé.
- **État** : `glpi` en `Up`, `db` en `Restarting (1)` : la panne est dans la base, et l'erreur vient du programme lui-même.
- **Suite** : `docker compose logs --tail 50 db` pour lire la cause, réparer cette cause, puis les trois étapes de la preuve.

## 7. GLPI va bien, mais on ne le joint pas depuis une VM

| Vérification | Commande | Statut |
|---|---|---|
| sur quelles adresses GLPI écoute-t-il ? | `sudo ss -tlnp 'sport = :8080'` | ✅ |
| le port répond-il depuis la VM ? | `Test-NetConnection 192.168.100.1 -Port 8080` (PowerShell) | ✅ |
| Docker démarre-t-il après libvirt ? | `systemctl show docker -p After \| grep -o 'libvirt\S*'` | ✅ |

`192.168.100.1` n'existe qu'une fois le réseau `labo` lancé par libvirt : Docker doit donc démarrer après lui (`After=libvirtd.service`, ajouté avec `sudo systemctl edit docker`).

## À retenir
- État, journal, réparation, preuve : toujours dans cet ordre.
- Une page qui s'affiche ne prouve pas que la base va bien.
- Lire le code entre parenthèses avant de faire une hypothèse : `1` = erreur du programme, `137` = tué de force.
- On agit sur le conteneur en panne, pas sur celui qui affiche l'erreur.
- ⚠️ `down -v` supprime les données.
