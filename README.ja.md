# GrokBot MultiOpen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

複数アカウントを管理するクロスプラットフォームの PySide6 デスクトップアプリ。各アカウントは分離されたブラウザプロファイルを持ちます。

GrokBot MultiOpen は二ペイン構成です。左ペインはアカウントを管理し、右ペインは状態と操作を示します。各アカウントは `profiles/<account>/` 配下に独自の Edge / Chrome / Chromium ユーザーデータディレクトリを持ち、セッションは分離されたままです。

## スクリーンショット

![2ペインウィンドウ：空のアカウント一覧とプログラムパネル](docs/screenshots/01-main.png)

*2ペインウィンドウ：空のアカウント一覧とプログラムパネル*

![「アカウントを追加」ダイアログ：アカウント名を入力](docs/screenshots/02-add-account.png)

*「アカウントを追加」ダイアログ：アカウント名を入力*

![アカウント「DemoShot」の詳細：状態、設定ディレクトリ、起動と停止](docs/screenshots/03-account-detail.png)

*アカウント「DemoShot」の詳細：状態、設定ディレクトリ、起動と停止*

## 機能

- 左ペイン：アカウントの追加、名前変更、削除。
- 右ペイン：状態、インスタンスの開始/停止、プロファイルフォルダーを開く、メモ。
- 各アカウントは別のブラウザユーザーデータディレクトリ（`profiles/<account>/`）を使います。
- ランチャーを閉じても、すでに動いているブラウザは終了しません。アカウントは `accounts.json` に保存されます。
- アカウントを削除しても、`profiles` 下のフォルダーは自動では消えません。

## 動作環境

Python 3.10+ と PySide6。Windows ではアプリはまず Microsoft Edge、次に Chrome を優先します。Linux では Chrome または Chromium が必要です。

## インストール

ソースファイルはリポジトリのルートにあります（`main.py`、`requirements.txt`、`run.bat`、`run.sh`）。

Windows：`run.bat` をダブルクリックします（初回実行で仮想環境を作り、依存関係を入れます）。

Linux：

```bash
chmod +x run.sh
./run.sh
```

または手動で：

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## 技術スタック

- Python 3.10+
- PySide6

## 貢献

Issue とプルリクエストを歓迎します。詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。 [SECURITY.md](SECURITY.md) がある場合は、その手順に従ってセキュリティ問題を非公開で報告し、参加時は [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) を守ってください。

## ライセンス

このリポジトリには LICENSE ファイルがなく、ライセンスは未指定です。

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

