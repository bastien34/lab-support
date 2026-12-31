# Fiche 10 — GPO : un lecteur réseau automatique, et « pourquoi pas moi ? »

**Date** : 31 décembre 2026
**Environnement** : domaine `labo.internal`, `DC01` (Windows Server 2025), poste `PC01` (Windows 11 Entreprise)
**Comptes** : Claire Martin (`cmartin`, OU `Comptabilite`), Paul Durand (`pdurand`, OU `Technique`)
**Objectif** : faire apparaître un lecteur `S:` à l'ouverture de session, et trouver pourquoi un utilisateur ne l'a pas.

✅ = exécuté dans le labo · 📖 = pas encore testé dans le labo.

---

## 1. Comprendre

**GPO** (*Group Policy Object*, objet de stratégie de groupe) : un ensemble de réglages Windows défini une seule fois sur le domaine. Les postes viennent le lire et l'appliquent eux-mêmes.

**Le piège du nom** : une GPO se **lie** à un endroit de l'annuaire (site, domaine ou OU), jamais à un groupe.

| Objet | Type | Lier une GPO ? |
|---|---|---|
| `Comptabilite` (`Entreprise` > `Utilisateurs`) | OU : où le compte est **rangé** | oui |
| `GG_Comptabilite` | groupe (`GG` = groupe global) : à quoi le compte a **accès** | non |

### Deux parties dans une GPO

| Partie | S'applique à | Quand | Cherchée selon l'emplacement… |
|---|---|---|---|
| **Configuration utilisateur** | la personne, sur tous les postes du domaine | à l'ouverture de session | du **compte** |
| **Configuration ordinateur** | le poste, quelle que soit la personne | au démarrage | du **poste** |

- Les deux sont aussi relues en arrière-plan, toutes les 90 à 120 minutes environ.
- Un réglage utilisateur lié à l'OU `Postes` ne donne rien à Claire, même sur `PC01`.
- Si deux GPO se contredisent, la plus proche du compte l'emporte : domaine, puis OU, puis sous-OU.

## 2. Créer le lecteur `S:` (✅)

Sur `DC01` :

1. `gpmc.msc` > **Forêt > Domaines > labo.internal > Entreprise > Utilisateurs > Comptabilite**
2. Clic droit > **Créer un objet GPO dans ce domaine, et le lier ici…**, nom : `U_Lecteur_S_Comptabilite` (`U_` = réglage utilisateur, une convention)
3. Clic droit sur la GPO > **Modifier > Configuration utilisateur > Préférences > Paramètres Windows > Mappages de lecteurs**
4. **Nouveau > Lecteur mappé** : action **Mettre à jour**, emplacement `\\DC01\Comptabilite`, lettre `S`

Le mappage de lecteurs n'existe que dans la partie utilisateur : un lecteur appartient à la session.

**Contrôle** : fermer et rouvrir la session de Claire, voir `S:` dans **Ce PC**, puis **y créer un fichier**.

⚠️ Une GPO **rend service, elle ne protège pas**. Ce sont les droits du partage et NTFS qui décident de l'accès (fiche 08).

## 3. « Mon collègue a le lecteur, et pas moi »

| Ordre | Question | Commande | Où | Statut |
|---|---|---|---|---|
| 1 | La session a-t-elle été **fermée** puis rouverte ? Déverrouiller ne suffit pas. | à demander | | |
| 2 | La GPO est-elle appliquée à cet utilisateur ? | `gpresult /r /scope user` | poste, dans **sa** session | 📖 |
| 3 | Dans quelle OU est son compte ? | `Get-ADUser cmartin \| Select-Object DistinguishedName` | `DC01` | 📖 |
| 4 | Peut-il ouvrir le dossier sans le lecteur ? | `\\DC01\Comptabilite` dans l'Explorateur | poste | ✅ |

### Lire `gpresult`

`gpresult` (*Group Policy Result*) montre ce que le poste a **réellement** appliqué, pas ce qui était prévu.

| Ce qu'on voit | Piste |
|---|---|
| la GPO est dans les objets **appliqués**, mais pas de `S:` | le réglage lui-même : chemin, lettre déjà prise, droits sur le partage |
| la GPO est dans les objets **refusés** (filtrés) | la raison est écrite à côté : filtre de sécurité, GPO vide… |
| la GPO n'apparaît **nulle part** | elle n'est pas liée au bon endroit, ou le compte est dans une autre OU |

| Option | Effet |
|---|---|
| `/r` | résumé à l'écran |
| `/scope user` | seulement la partie utilisateur ; sans elle, il faut une console élevée pour voir la partie ordinateur |
| `/h rapport.html` | rapport complet, à ouvrir dans un navigateur et à joindre au ticket |

### Réparer

| Cause | Réparation |
|---|---|
| GPO trop récente | `gpupdate /force`, puis fermer et rouvrir la session (parfois deux fois) |
| compte dans la mauvaise OU | le déplacer (`Move-ADObject`), après accord : il recevra aussi les autres GPO de cette OU |
| lecteur présent, mais accès refusé | ce n'est plus la GPO : groupe et droits, fiche 08 |

**OU et groupe sont indépendants.** Paul, ajouté à `GG_Comptabilite` pour un remplacement, peut ouvrir `\\DC01\Comptabilite`, mais n'aura pas `S:` : son compte reste dans l'OU `Technique`.

Autre méthode, fréquente en entreprise : lier la GPO plus haut (`Utilisateurs`) et la limiter au groupe, dans l'onglet **Commun > Ciblage au niveau de l'élément** du lecteur. Le lecteur suit alors le **groupe**, comme les droits.

## À retenir
- GPO = liée à un **endroit**, jamais à un groupe.
- Réglage utilisateur : c'est l'OU du **compte** qui compte, pas celle du poste.
- « Pourquoi pas moi ? » → `gpresult /r /scope user`, dans la session de l'utilisateur.
- Appliquée, refusée ou absente : trois réponses, trois pistes.
- Voir le lecteur ne prouve pas qu'on peut y travailler : créer un fichier.
