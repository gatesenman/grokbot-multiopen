# GrokBot MultiOpen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Une application de bureau PySide6 multiplateforme pour gérer plusieurs comptes, chacun avec un profil de navigateur isolé.

GrokBot MultiOpen utilise une disposition à deux volets : le volet gauche gère les comptes et le volet droit affiche l'état et les actions. Chaque compte a son propre répertoire de données utilisateur Edge / Chrome / Chromium sous `profiles/<account>/` afin que les sessions restent isolées.

## Captures d'écran

![Fenêtre à deux volets : liste de comptes vide et panneau programme](docs/screenshots/01-main.png)

*Fenêtre à deux volets : liste de comptes vide et panneau programme*

![Boîte « Ajouter un compte » : saisissez le nom du compte](docs/screenshots/02-add-account.png)

*Boîte « Ajouter un compte » : saisissez le nom du compte*

![Détail du compte « DemoShot » : état, dossier de profil, Démarrer et Arrêter](docs/screenshots/03-account-detail.png)

*Détail du compte « DemoShot » : état, dossier de profil, Démarrer et Arrêter*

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

## 版本检查与更新

- **当前版本**：见本仓库 `package.json` / `VERSION` / 应用关于对话框中的版本号。
- **检查最新版**：打开 [GitHub Releases](https://github.com/gatesenman/grokbot-multiopen/releases/latest)，或在桌面应用中使用 **帮助 → 检查更新…**（若提供）。
- **在线更新**：桌面安装版可从关于/帮助入口下载最新 Release 安装包并打开安装；库与 CLI 请使用对应包管理器或 `git pull` 后按文档重新安装。
- **命令行检查（可选）**：

```bash
curl -s https://api.github.com/repos/gatesenman/grokbot-multiopen/releases/latest | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tag_name'), d.get('html_url'))"
```

## 版权说明

Copyright © 2026 gaosichun540（ken · https://x.com/gaosichun540）

