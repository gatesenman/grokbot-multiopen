# GrokBot MultiOpen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

여러 계정을 관리하는 크로스 플랫폼 PySide6 데스크톱 앱. 각 계정은 격리된 브라우저 프로필을 갖습니다.

GrokBot MultiOpen은 두 칸 레이아웃을 씁니다. 왼쪽 칸은 계정을 관리하고, 오른쪽 칸은 상태와 동작을 보여 줍니다. 각 계정은 `profiles/<account>/` 아래에 자신만의 Edge / Chrome / Chromium 사용자 데이터 디렉터리를 가져 세션이 격리된 채로 유지됩니다.

## 스크린샷

이 저장소에는 아직 실제 제품 스크린샷이 없으며, 이 문서를 작성할 때 공식 UI 캡처도 확보할 수 없었습니다. 이 절은 자리가 표시일 뿐이며, 실제 화면이 생기면 추가하면 됩니다. 아이콘, 배지, 생성된 목업을 제품 스크린샷으로 보지 마세요.

## 기능

- 왼쪽 창: 계정 추가, 이름 변경, 삭제.
- 오른쪽 창: 상태, 인스턴스 시작/중지, 프로필 폴더 열기, 메모.
- 각 계정은 별도의 브라우저 사용자 데이터 디렉터리(`profiles/<account>/`)를 씁니다.
- 실행기를 닫아도 이미 실행 중인 브라우저는 종료되지 않습니다. 계정은 `accounts.json`에 저장됩니다.
- 계정을 삭제해도 `profiles` 아래 폴더는 자동으로 삭제되지 않습니다.

## 요구 사항

Python 3.10+와 PySide6. Windows에서는 앱이 Microsoft Edge를 먼저, 그다음 Chrome을 선호합니다. Linux에서는 Chrome 또는 Chromium이 필요합니다.

## 설치

소스 파일은 저장소 루트에 있습니다(`main.py`, `requirements.txt`, `run.bat`, `run.sh`).

Windows: `run.bat`을 두 번 클릭합니다(첫 실행 시 가상 환경을 만들고 종속성을 설치합니다).

Linux:

```bash
chmod +x run.sh
./run.sh
```

또는 수동으로:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

## 기술 스택

- Python 3.10+
- PySide6

## 기여

이슈와 풀 리퀘스트를 환영합니다. 자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요. [SECURITY.md](SECURITY.md)가 있으면 그 안내에 따라 보안 문제를 비공개로 보고하고, 참여 시 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)를 지켜 주세요.

## 라이선스

이 저장소에는 LICENSE 파일이 없어 라이선스가 지정되지 않았습니다.
