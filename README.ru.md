# GrokBot MultiOpen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · **Русский**

Кроссплатформенное настольное приложение PySide6 для управления несколькими учётными записями, у каждой изолированный профиль браузера.

GrokBot MultiOpen использует двухпанельную компоновку: левая панель управляет учётными записями, правая показывает состояние и действия. У каждой учётной записи свой каталог пользовательских данных Edge / Chrome / Chromium в `profiles/<account>/`, чтобы сессии оставались изолированными.

## Снимки экрана

![Двухпанельное окно: пустой список аккаунтов и панель программы](docs/screenshots/01-main.png)

*Двухпанельное окно: пустой список аккаунтов и панель программы*

![Диалог «Добавить аккаунт»: введите имя аккаунта](docs/screenshots/02-add-account.png)

*Диалог «Добавить аккаунт»: введите имя аккаунта*

![Карточка аккаунта «DemoShot»: состояние, каталог профиля, «Запустить» и «Остановить»](docs/screenshots/03-account-detail.png)

*Карточка аккаунта «DemoShot»: состояние, каталог профиля, «Запустить» и «Остановить»*

## Возможности

- Левая панель: добавление, переименование и удаление учёток.
- Правая панель: состояние, запуск/остановка экземпляров, папка профиля и заметки.
- Каждая учётная запись использует отдельный каталог пользовательских данных браузера (`profiles/<account>/`).
- Закрытие запускателя не завершает уже работающие браузеры. Учётные записи хранятся в `accounts.json`.
- Удаление учётки само по себе не удаляет её папку в `profiles`.

## Требования

Python 3.10+ и PySide6. В Windows приложение предпочитает Microsoft Edge, затем Chrome. В Linux нужен Chrome или Chromium.

## Установка

Исходные файлы в корне репозитория (`main.py`, `requirements.txt`, `run.bat`, `run.sh`).

Windows: дважды щёлкните `run.bat` (при первом запуске создаёт виртуальную среду и ставит зависимости).

Linux:

```bash
chmod +x run.sh
./run.sh
```

Или вручную:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Технологии

- Python 3.10+
- PySide6

## Участие

Приветствуются обращения и запросы на слияние. См. [CONTRIBUTING.md](CONTRIBUTING.md). Если есть [SECURITY.md](SECURITY.md), сообщайте о проблемах безопасности конфиденциально по описанной там процедуре и соблюдайте [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Лицензия

В этом репозитории нет файла LICENSE, поэтому лицензия не указана.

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

