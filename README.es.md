# GrokBot MultiOpen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Una aplicación de escritorio PySide6 multiplataforma para gestionar varias cuentas, cada una con un perfil de navegador aislado.

GrokBot MultiOpen usa un diseño de dos paneles: el izquierdo gestiona las cuentas y el derecho muestra el estado y las acciones. Cada cuenta tiene su propio directorio de datos de usuario de Edge / Chrome / Chromium bajo `profiles/<account>/` para que las sesiones permanezcan aisladas.

## Capturas de pantalla

![Ventana de dos paneles: lista de cuentas vacía y panel de programa](docs/screenshots/01-main.png)

*Ventana de dos paneles: lista de cuentas vacía y panel de programa*

![Cuadro «Añadir cuenta»: introduzca el nombre de la cuenta](docs/screenshots/02-add-account.png)

*Cuadro «Añadir cuenta»: introduzca el nombre de la cuenta*

![Detalle de la cuenta «DemoShot»: estado, directorio de perfil, Iniciar y Detener](docs/screenshots/03-account-detail.png)

*Detalle de la cuenta «DemoShot»: estado, directorio de perfil, Iniciar y Detener*

## Funciones

- Panel izquierdo: añadir, renombrar y eliminar cuentas.
- Panel derecho: estado, iniciar o detener instancias, abrir la carpeta del perfil y notas.
- Cada cuenta usa un directorio de datos de usuario del navegador separado (`profiles/<account>/`).
- Cerrar el lanzador no cierra los navegadores que ya estén en ejecución. Las cuentas se guardan en `accounts.json`.
- Eliminar una cuenta no borra automáticamente su carpeta bajo `profiles`.

## Requisitos

Python 3.10+ y PySide6. En Windows la aplicación prefiere Microsoft Edge, luego Chrome. En Linux necesita Chrome o Chromium.

## Instalación

Los archivos de código están en la raíz del repositorio (`main.py`, `requirements.txt`, `run.bat`, `run.sh`).

Windows: haga doble clic en `run.bat` (crea un entorno virtual e instala dependencias en la primera ejecución).

Linux:

```bash
chmod +x run.sh
./run.sh
```

O manualmente:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Stack tecnológico

- Python 3.10+
- PySide6

## Contribuir

Se aceptan incidencias y solicitudes de incorporación. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Si existe [SECURITY.md](SECURITY.md), informe los problemas de seguridad en privado según ese documento, y siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) al participar.

## Licencia

Este repositorio no incluye un archivo LICENSE, por lo que la licencia no está especificada.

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

