# GrokBot MultiOpen

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

A cross-platform PySide6 desktop app for managing multiple accounts, each with an isolated browser profile.

GrokBot MultiOpen uses a two-pane layout: the left pane manages accounts, and the right pane shows status and actions. Each account gets its own Edge / Chrome / Chromium user-data directory under `profiles/<account>/` so sessions stay isolated.

## Screenshots

![Two-pane window: empty account list and program panel](docs/screenshots/01-main.png)

*Two-pane window: empty account list and program panel*

![Add account dialog: enter an account name](docs/screenshots/02-add-account.png)

*Add account dialog: enter an account name*

![Account detail for DemoShot: status, profile path, Start and Stop](docs/screenshots/03-account-detail.png)

*Account detail for DemoShot: status, profile path, Start and Stop*

## Features

- Left pane: add, rename, and delete accounts.
- Right pane: status, start / stop instances, open the profile folder, and notes.
- Each account uses a separate browser user-data directory (`profiles/<account>/`).
- Closing the launcher does not quit browsers that are already running. Accounts are stored in `accounts.json`.
- Deleting an account does not automatically remove its folder under `profiles`.

## Requirements

Python 3.10+ and PySide6. On Windows the app prefers Microsoft Edge, then Chrome. On Linux you need Chrome or Chromium.

## Installation

Source files are at the repository root (`main.py`, `requirements.txt`, `run.bat`, `run.sh`).

Windows: double-click `run.bat` (it creates a virtual environment and installs dependencies on first run).

Linux:

```bash
chmod +x run.sh
./run.sh
```

Or manually:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Tech stack

- Python 3.10+
- PySide6

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security issues privately as described in [SECURITY.md](SECURITY.md), and follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) when participating.

## Security

Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/gatesenman/grokbot-multiopen/security/advisories/new). Do not open public issues for security reports. See [SECURITY.md](SECURITY.md).

## License

This project is licensed under the MIT license. See the [LICENSE](LICENSE) file for details.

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

