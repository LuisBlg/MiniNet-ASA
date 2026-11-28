# MiniNet - Projet ASA

Hugo PIARD et Louis BOULANGER - M2 ALMA

MiniNet est un réseau social en console basé sur une architecture à composants et connecteurs. Il permet de gérer ses amis, de publier des textes, des liens et des images, et d'envoyer des messages privés. Un bus d'événements permet de notifier les destinataires des messages.

## Lancement

Python 3.10 minimum. Aucune dépendance externe à installer.

Depuis la racine du projet :

```bash
python3 -m mininet
```

Les données sont enregistrées dans la base SQLite `mininet.db`, créée au premier lancement.

Pour tester avec des comptes déjà créés :

```bash
python3 -m mininet --demo
```

Comptes disponibles : `alice`, `bob` et `clara` (mot de passe : `Demo2026!`). Les données du mode démo ne sont pas sauvegardées.

L'image `examples/mininet.png` peut être utilisée pour tester la publication et l'export d'images.

## Architecture

- `mininet/components/` : composants de l'application.
- `mininet/architecture.py` : définition des composants, ports et liaisons.
- `mininet/assembly.py` : assemblage des composants.
- `mininet/connectors.py` : appels synchrones et bus publish/subscribe.
- `architecture/` : [spécification ACME](architecture/MiniNet.acme), [diagramme](architecture/composants.svg) et [matrice de traçabilité](architecture/TRACABILITE.md).
- `docs/` : [rapport d'architecture](docs/Rapport_architecture.pdf).

## Tests

```bash
python3 -m unittest discover -v
```

Pour vérifier que les fichiers ACME, DOT et la matrice de traçabilité correspondent au modèle architectural :

```bash
python3 tools/architecture.py --check
```
