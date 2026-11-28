# MiniNet – Projet ASA

Hugo PIARD et Louis BOULANGER – M2 ALMA, 2026-2027

MiniNet est un mini réseau social en console. Le projet repose sur une architecture à composants et connecteurs. Il permet de créer un compte, de gérer ses amis, de publier des textes, des liens et des images, et d'échanger des messages privés. Nous avons également intégré un bus d'événements publish/subscribe pour les notifications de messages.

## 1. Prérequis et lancement

Python 3.10 ou supérieur, avec le module `sqlite3` de la bibliothèque standard. Aucun paquet Python supplémentaire n'est nécessaire.

Toutes les commandes suivantes sont à exécuter dans un terminal, à la racine du projet (le dossier contenant `mininet/`, `tests/` et ce README).

```bash
python3 --version
python3 -m mininet
```

Au premier lancement, le fichier `mininet.db` est créé automatiquement. Il conserve les comptes, les amitiés, les publications et les messages privés entre deux exécutions. La base est initialement vide : il faut créer un compte avant de se connecter.

### Options de lancement

| Commande | Utilisation |
|---|---|
| `python3 -m mininet` | Lancement normal avec la base `mininet.db`. |
| `python3 -m mininet --db test.db` | Lancement avec un autre fichier SQLite, créé s'il n'existe pas. |
| `python3 -m mininet --demo` | Lancement avec des comptes et des données de démonstration. |
| `python3 -m mininet --help` | Affichage de l'aide (`-h` fonctionne aussi). |

Le mode `--demo` utilise une base en mémoire. Les modifications sont perdues en quittant l'application et la base normale n'est pas modifiée. Les options `--db` et `--demo` ne peuvent pas être combinées.

## 2. Utilisation de la console

Pour sélectionner une action, saisir son numéro puis appuyer sur Entrée.

Menu d'accueil :

```text
1. Créer un compte
2. Se connecter
0. Quitter
```

L'inscription demande un pseudo de 3 à 24 caractères (lettres ASCII, chiffres ou underscores) et un mot de passe de 8 à 128 caractères imprimables. Après l'inscription, il faut se connecter avec le compte créé. La saisie du mot de passe est masquée dans un terminal interactif.

Menu accessible après connexion :

| Choix | Action | Saisie demandée |
|---|---|---|
| 1 | Publier un texte | Texte (280 caractères maximum) |
| 2 | Publier un lien | URL HTTP ou HTTPS (500 caractères maximum) |
| 3 | Publier une image | Chemin vers un fichier PNG, JPEG, GIF ou WebP (2 Mio maximum) |
| 4 | Consulter le fil | Aucune |
| 5 | Exporter une image du fil | Identifiant de la publication, puis chemin de sortie |
| 6 | Ajouter un ami | Pseudo |
| 7 | Supprimer un ami | Pseudo |
| 8 | Mes amis | Aucune |
| 9 | Annuaire | Aucune |
| 10 | Envoyer un message privé | Pseudo du destinataire, puis message (500 caractères maximum) |
| 11 | Mes messages privés | Aucune |
| 0 | Se déconnecter | Aucune |

Le fil contient les publications de l'utilisateur connecté et de ses amis, de la plus récente à la plus ancienne. Les amitiés sont réciproques. Les messages privés peuvent être envoyés à un autre compte, même s'il ne fait pas partie des amis.

Les images ne sont pas affichées directement dans la console : le fil indique leur nom et leur identifiant. L'option 5 permet de récupérer le fichier original d'une publication accessible. Le fichier de destination ne doit pas déjà exister.

## 3. Démonstration

Pour tester rapidement les fonctionnalités sans créer de comptes :

```bash
python3 -m mininet --demo
```

| Pseudo | Mot de passe | Situation initiale |
|---|---|---|
| `alice` | `Demo2026!` | Amie de Bob |
| `bob` | `Demo2026!` | Ami d'Alice |
| `clara` | `Demo2026!` | Aucun ami |

Bob a déjà publié un texte et un lien, et envoyé un message privé à Alice. Clara a également publié un texte.

### Publications et fil d'actualité

1. Se connecter avec Alice (choix 2 à l'accueil).
2. Consulter le fil (4) : les publications de Bob apparaissent, mais pas celle de Clara.
3. Publier un texte (1), puis un lien (2), par exemple `https://www.univ-nantes.fr/`.
4. Publier une image (3) en saisissant `examples/mininet.png`. Noter l'identifiant affiché.

### Messagerie et notifications

1. Toujours avec Alice, choisir 10, saisir `bob`, puis un message.
2. Se déconnecter (0) et se connecter avec Bob.
3. Une notification provenant du bus d'événements apparaît dans le menu.
4. Choisir 11 pour retrouver le message envoyé par Alice.

Les notifications sont conservées en mémoire jusqu'à leur affichage. Les messages privés, eux, sont enregistrés en base dans le mode normal.

### Export d'image, amitiés et confidentialité

1. Avec Bob, consulter le fil (4) pour retrouver les publications d'Alice.
2. Choisir 5, saisir l'identifiant de l'image publiée par Alice, puis un nouveau nom de fichier, par exemple `image_exportee.png`.
3. Supprimer Alice des amis (7), puis consulter le fil (4). Ses publications ne sont plus visibles.
4. Ajouter Alice de nouveau (6) : ses publications réapparaissent dans le fil.
5. Se connecter avec Clara et consulter ses messages (11) et son fil (4). Elle ne doit voir aucun message privé d'Alice ou de Bob, ni leurs publications.

Pour quitter, se déconnecter avec 0 puis choisir 0 à l'accueil.

### Vérifier la persistance

```bash
python3 -m mininet --db test.db
```

Créer un compte, se connecter, publier un texte et quitter l'application. Relancer la même commande, se reconnecter et consulter le fil : la publication doit toujours être présente. Utiliser un nouveau nom de base si `test.db` existe déjà et que l'on souhaite repartir de zéro.

## 4. Architecture du projet

L'application s'exécute dans un seul processus Python. Les sept composants communiquent par neuf connecteurs d'appel de procédure synchrones et un bus d'événements publish/subscribe synchrone. Les composants métier accèdent aux données par le composant `Storage`.

| Fichier ou dossier | Rôle |
|---|---|
| `mininet/__main__.py` | Point d'entrée, options de lancement et données de démonstration |
| `mininet/components/` | Console, utilisateurs, amis, publications, messages, notifications et stockage |
| `mininet/architecture.py` | Déclaration des composants, ports et liaisons |
| `mininet/assembly.py` | Création des composants et injection des connecteurs |
| `mininet/connectors.py` | Appels de procédure et bus d'événements |
| `mininet/domain.py` | Types de données et validations communes |
| `tools/architecture.py` | Génération et contrôle des fichiers d'architecture |
| `tests/` | Tests automatisés |
| `examples/` | Image utilisée pour les tests et la démonstration |

Documents d'architecture :

- [Rapport d'architecture](docs/Rapport_architecture.pdf)
- [Spécification ACME](architecture/MiniNet.acme)
- [Diagramme des composants et connecteurs](architecture/composants.svg)
- [Matrice de traçabilité architecture/code](architecture/TRACABILITE.md)

## 5. Tests et vérification de l'architecture

Lancer tous les tests :

```bash
python3 -m unittest discover -v
```

Les 25 tests couvrent les fonctionnalités, les erreurs de saisie, la persistance, la messagerie, les connecteurs et l'assemblage. Le résultat attendu est `OK`.

Vérifier que la spécification ACME, le diagramme source DOT et la matrice de traçabilité correspondent au modèle Python :

```bash
python3 tools/architecture.py --check
```

Résultat attendu : `Vues architecturales cohérentes.` Cette commande ne modifie aucun fichier. Elle vérifie la cohérence des fichiers générés, et non la syntaxe ACME à l'aide d'un parseur externe.

En cas de modification du modèle architectural, régénérer les trois fichiers :

```bash
python3 tools/architecture.py
```

Le SVG n'est pas régénéré par ce script. Pour le mettre à jour à partir du DOT, si Graphviz est installé :

```bash
dot -Tsvg architecture/composants.dot -o architecture/composants.svg
```

Graphviz n'est nécessaire que pour cette opération, pas pour lancer ou tester MiniNet.
