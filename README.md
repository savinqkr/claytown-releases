# Claytown

바다 위 클레이 섬 마을에서 AI 에이전트(Claude Code 세션)가 일하는 모습을 보고, 말을 걸고, 일을 맡기는 데스크톱 앱.

이 저장소에는 앱 파일만 올라온다. 내려받기: [Releases](https://github.com/savinqkr/claytown-releases/releases/latest)

## 설치 (macOS, Apple 실리콘)

```bash
brew install --cask savinqkr/tap/claytown
```

Homebrew 없이 설치하려면 [Releases](https://github.com/savinqkr/claytown-releases/releases/latest)에서 zip을 받아 `Claytown.app`을 `응용 프로그램` 폴더에 넣는다.
서명이 없는 앱이라 처음 열 때 macOS가 막을 수 있다. 그때는 시스템 설정 → 개인정보 보호 및 보안 → `그래도 열기`.

- 필요한 것: macOS 12 이상, Apple 실리콘 Mac. 실제 에이전트를 보려면 [Claude Code](https://claude.com/claude-code).
- Intel Mac, Windows, Linux용은 아직 없다.

## 업데이트

새 버전이 나오면 앱이 알려 준다.

```bash
brew upgrade --cask claytown
```

zip으로 설치했다면 새 zip을 받아 앱을 바꿔 넣는다.

## 지우기

```bash
brew uninstall --cask claytown
```

Claude Code와 연결했다면 지우기 전에 앱 메뉴에서 `연결 해제`를 누른다. 마을 설정까지 지우려면 `~/.claytown` 폴더를 지운다.
