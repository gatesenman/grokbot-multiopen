# Grok Bot 多開工具

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

跨平臺 PySide6 桌面程序：用兩欄布局管理多個賬號，每個賬號使用獨立的瀏覽器配置，互不串號。

Grok Bot 多開工具採用兩欄布局：左側管理賬號，右側查看狀態並執行操作。每個賬號對應獨立的 Edge / Chrome / Chromium 使用者資料目錄（`profiles/<賬號>/`），會話互不串號。

## 介面截圖

![雙欄主視窗：空的帳號列表與程式面板](docs/screenshots/01-main.png)

*雙欄主視窗：空的帳號列表與程式面板*

![「新增帳號」對話框：請輸入帳號名稱](docs/screenshots/02-add-account.png)

*「新增帳號」對話框：請輸入帳號名稱*

![帳號「DemoShot」詳情：狀態、設定目錄、啟動與停止](docs/screenshots/03-account-detail.png)

*帳號「DemoShot」詳情：狀態、設定目錄、啟動與停止*

## 功能特色

- 左側管理賬號：添加、重命名、刪除。
- 右側查看狀態、啓動 / 停止實例、打開配置目錄、填寫備註。
- 每個賬號使用獨立的瀏覽器使用者資料目錄（`profiles/<賬號>/`）。
- 關閉啓動器不會結束已啓動的瀏覽器。賬號列表保存在 `accounts.json`。
- 刪除賬號不會自動刪除 `profiles` 下的配置資料夾。

## 執行環境

Python 3.10+ 與 PySide6。Windows 優先使用 Edge，其次 Chrome；Linux 需要 Chrome 或 Chromium。

## 安裝

源碼在倉庫根目錄（`main.py`、`requirements.txt`、`run.bat`、`run.sh`）。

Windows：雙擊 `run.bat`（首次會創建虛擬環境並安裝依賴）。

Linux：

```bash
chmod +x run.sh
./run.sh
```

或手動：

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## 技術棧

- Python 3.10+
- PySide6

## 貢獻

歡迎透過 Issue 和 Pull Request 參與，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。安全問題請按 [SECURITY.md](SECURITY.md) 私下回報。參與時請遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全性

請透過 [GitHub Security Advisories](https://github.com/gatesenman/grokbot-multiopen/security/advisories/new) 私下回報安全漏洞，不要在公開 Issue 中回報。詳見 [SECURITY.md](SECURITY.md)。

## 授權條款

本專案使用 MIT 授權條款。詳見 [LICENSE](LICENSE) 檔案。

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

