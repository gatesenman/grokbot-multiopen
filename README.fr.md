# GrokBot MultiOpen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Une application de bureau PySide6 multiplateforme pour gérer plusieurs comptes, chacun avec un profil de navigateur isolé.

GrokBot MultiOpen utilise une disposition à deux volets : le volet gauche gère les comptes et le volet droit affiche l'état et les actions. Chaque compte a son propre répertoire de données utilisateur Edge / Chrome / Chromium sous `profiles/<account>/` afin que les sessions restent isolées.

## Captures d'écran

Ce dépôt ne contient pas encore de captures d'écran réelles du produit, et aucune capture officielle de l'interface n'était disponible lors de la rédaction. Cette section est un espace réservé, à compléter lorsque des captures existeront. N'utilisez pas des icônes, badges ou maquettes générées comme captures du produit.

## Fonctionnalités

- Volet gauche : ajouter, renommer et supprimer des comptes.
- Volet droit : état, démarrer / arrêter les instances, ouvrir le dossier de profil et notes.
- Chaque compte utilise un répertoire de données utilisateur du navigateur distinct (`profiles/<account>/`).
- Fermer le lanceur n'arrête pas les navigateurs déjà en cours d'exécution. Les comptes sont stockés dans `accounts.json`.
- Supprimer un compte ne retire pas automatiquement son dossier sous `profiles`.

## Prérequis

Python 3.10+ et PySide6. Sous Windows l'application préfère Microsoft Edge, puis Chrome. Sous Linux il faut Chrome ou Chromium.

## Installation

Les fichiers source sont à la racine du dépôt (`main.py`, `requirements.txt`, `run.bat`, `run.sh`).

Windows : double-cliquez sur `run.bat` (il crée un environnement virtuel et installe les dépendances au premier lancement).

Linux :

```bash
chmod +x run.sh
./run.sh
```

Ou manuellement :

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Pile technique

- Python 3.10+
- PySide6

## Contribution

Les issues et les pull requests sont les bienvenues. Voir [CONTRIBUTING.md](CONTRIBUTING.md). Si [SECURITY.md](SECURITY.md) existe, signalez les problèmes de sécurité en privé selon ce document, et respectez [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) lorsque vous participez.

## Licence

Ce dépôt n'inclut pas de fichier LICENSE ; la licence n'est donc pas spécifiée.
