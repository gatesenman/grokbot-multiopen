# Grok Bot 多开工具

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

跨平台 PySide6 桌面程序：用两栏布局管理多个账号，每个账号使用独立的浏览器配置，互不串号。

Grok Bot 多开工具采用两栏布局：左侧管理账号，右侧查看状态并执行操作。每个账号对应独立的 Edge / Chrome / Chromium 用户数据目录（`profiles/<账号>/`），会话互不串号。

## 界面截图

![双栏主窗口：空的账号列表与程序面板](docs/screenshots/01-main.png)

*双栏主窗口：空的账号列表与程序面板*

![「添加账号」对话框：请输入账号名称](docs/screenshots/02-add-account.png)

*「添加账号」对话框：请输入账号名称*

![账号「DemoShot」详情：状态、配置目录、启动与停止](docs/screenshots/03-account-detail.png)

*账号「DemoShot」详情：状态、配置目录、启动与停止*

## 功能特性

- 左侧管理账号：添加、重命名、删除。
- 右侧查看状态、启动 / 停止实例、打开配置目录、填写备注。
- 每个账号使用独立的浏览器用户数据目录（`profiles/<账号>/`）。
- 关闭启动器不会结束已启动的浏览器。账号列表保存在 `accounts.json`。
- 删除账号不会自动删除 `profiles` 下的配置文件夹。

## 运行环境

Python 3.10+ 与 PySide6。Windows 优先使用 Edge，其次 Chrome；Linux 需要 Chrome 或 Chromium。

## 安装

源码在仓库根目录（`main.py`、`requirements.txt`、`run.bat`、`run.sh`）。

Windows：双击 `run.bat`（首次会创建虚拟环境并安装依赖）。

Linux：

```bash
chmod +x run.sh
./run.sh
```

或手动：

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## 技术栈

- Python 3.10+
- PySide6

## 贡献

欢迎通过 Issue 和 Pull Request 参与，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全

请通过 [GitHub Security Advisories](https://github.com/gatesenman/grokbot-multiopen/security/advisories/new) 私下报告安全漏洞，不要在公开 Issue 中报告。详见 [SECURITY.md](SECURITY.md)。

## 许可证

本项目使用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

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

