# GrokBot MultiOpen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Русский](README.ru.md)

Eine plattformübergreifende PySide6-Desktop-App zur Verwaltung mehrerer Konten, jeweils mit einem isolierten Browserprofil.

GrokBot MultiOpen verwendet eine Zweifeldanordnung: das linke Feld verwaltet Konten, das rechte zeigt Status und Aktionen. Jedes Konto erhält unter `profiles/<account>/` ein eigenes Edge- / Chrome- / Chromium-Benutzerdatenverzeichnis, damit Sitzungen isoliert bleiben.

## Screenshots

![Zwei-Bereiche-Fenster: leere Kontoliste und Programmbereich](docs/screenshots/01-main.png)

*Zwei-Bereiche-Fenster: leere Kontoliste und Programmbereich*

![Dialog „Konto hinzufügen“: Kontonamen eingeben](docs/screenshots/02-add-account.png)

*Dialog „Konto hinzufügen“: Kontonamen eingeben*

![Kontodetails zu „DemoShot“: Status, Profildpfad, Starten und Beenden](docs/screenshots/03-account-detail.png)

*Kontodetails zu „DemoShot“: Status, Profildpfad, Starten und Beenden*

## Funktionen

- Linke Seite: Konten hinzufügen, umbenennen und löschen.
- Rechte Seite: Status, Instanzen starten/stoppen, Profilordner öffnen und Notizen.
- Jedes Konto verwendet ein separates Browser-Benutzerdatenverzeichnis (`profiles/<account>/`).
- Das Schließen des Starters beendet keine bereits laufenden Browser. Konten werden in `accounts.json` gespeichert.
- Das Löschen eines Kontos entfernt den Ordner unter `profiles` nicht automatisch.

## Voraussetzungen

Python 3.10+ und PySide6. Unter Windows bevorzugt die App Microsoft Edge, dann Chrome. Unter Linux benötigen Sie Chrome oder Chromium.

## Installation

Quelldateien liegen im Wurzelverzeichnis des Repositories (`main.py`, `requirements.txt`, `run.bat`, `run.sh`).

Windows: doppelklicken Sie `run.bat` (es legt beim ersten Lauf eine virtuelle Umgebung an und installiert Abhängigkeiten).

Linux:

```bash
chmod +x run.sh
./run.sh
```

Oder manuell:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Technik

- Python 3.10+
- PySide6

## Mitwirken

Issues und Pull Requests sind willkommen. Siehe [CONTRIBUTING.md](CONTRIBUTING.md). Falls [SECURITY.md](SECURITY.md) vorhanden ist, melden Sie Sicherheitsprobleme vertraulich gemäß dieser Datei, und halten Sie sich beim Mitwirken an [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Lizenz

Dieses Repository enthält keine LICENSE-Datei; die Lizenz ist daher nicht angegeben.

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

