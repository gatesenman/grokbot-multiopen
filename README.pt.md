# GrokBot MultiOpen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Русский](README.ru.md)

Uma aplicação de ambiente de trabalho PySide6 multiplataforma para gerir várias contas, cada uma com um perfil de navegador isolado.

O GrokBot MultiOpen usa um esquema de dois painéis: o esquerdo gere as contas e o direito mostra o estado e as ações. Cada conta tem o seu próprio diretório de dados de utilizador Edge / Chrome / Chromium em `profiles/<account>/` para que as sessões permaneçam isoladas.

## Capturas de ecrã

![Janela de dois painéis: lista de contas vazia e painel do programa](docs/screenshots/01-main.png)

*Janela de dois painéis: lista de contas vazia e painel do programa*

![Diálogo «Adicionar conta»: introduza o nome da conta](docs/screenshots/02-add-account.png)

*Diálogo «Adicionar conta»: introduza o nome da conta*

![Detalhe da conta «DemoShot»: estado, pasta de perfil, Iniciar e Parar](docs/screenshots/03-account-detail.png)

*Detalhe da conta «DemoShot»: estado, pasta de perfil, Iniciar e Parar*

## Funcionalidades

- Painel esquerdo: adicionar, mudar o nome e eliminar contas.
- Painel direito: estado, iniciar/parar instâncias, abrir a pasta do perfil e notas.
- Cada conta usa um diretório de dados de utilizador do navegador separado (`profiles/<account>/`).
- Fechar o iniciador não encerra os navegadores que já estejam a ser executados. As contas são guardadas em `accounts.json`.
- Eliminar uma conta não remove automaticamente a respetiva pasta em `profiles`.

## Requisitos

Python 3.10+ e PySide6. No Windows a aplicação prefere o Microsoft Edge, depois o Chrome. No Linux precisa do Chrome ou do Chromium.

## Instalação

Os ficheiros de código estão na raiz do repositório (`main.py`, `requirements.txt`, `run.bat`, `run.sh`).

Windows: faça duplo clique em `run.bat` (cria um ambiente virtual e instala dependências na primeira execução).

Linux:

```bash
chmod +x run.sh
./run.sh
```

Ou manualmente:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## Stack tecnológica

- Python 3.10+
- PySide6

## Contribuir

Issues e pull requests são bem-vindos. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Se existir [SECURITY.md](SECURITY.md), reporte problemas de segurança em privado conforme esse ficheiro, e siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) ao participar.

## Licença

Este repositório não inclui um ficheiro LICENSE, pelo que a licença não está especificada.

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

