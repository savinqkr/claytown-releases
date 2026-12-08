<p align="center">
  <img src="docs/images/pebble.png" width="96" alt="Claytown 마스코트 조약돌">
</p>

<h1 align="center">Claytown</h1>

<p align="center">
  <b>AI 에이전트가 일하는 클레이 마을</b><br>
  터미널 여기저기 흩어진 Claude&nbsp;Code 세션을 클레이 마을 한 화면에 모아요.<br>
  누가 일하고 누가 내 확인을 기다리는지 캐릭터가 알려 줘요.
</p>

<p align="center">
  <a href="https://github.com/savinqkr/claytown-releases/releases/latest"><img src="https://img.shields.io/github/v/release/savinqkr/claytown-releases?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=6660A9" alt="최신 버전"></a>
  <img src="https://img.shields.io/badge/macOS%2012%2B-Apple%20%EC%8B%A4%EB%A6%AC%EC%BD%98-454083" alt="macOS 12 이상, Apple 실리콘">
  <img src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011%20(x64)-454083" alt="Windows 10 · 11, x64">
  <img src="https://img.shields.io/badge/%EB%AC%B4%EB%A3%8C-%EB%82%B4%20%EC%BB%B4%ED%93%A8%ED%84%B0%20%EC%95%88%EC%97%90%EC%84%9C%EB%A7%8C-3F7D69" alt="무료, 내 컴퓨터 안에서만 동작">
</p>

<p align="center">
  <a href="https://savinqkr.github.io/claytown-releases/">소개 페이지</a> ·
  <a href="#설치">설치</a> ·
  <a href="#자주-묻는-질문">자주 묻는 질문</a> ·
  <a href="https://github.com/savinqkr/claytown-releases/releases/latest">내려받기</a>
</p>

<p align="center">
  <img src="docs/images/home.webp" height="72" alt="">
  <img src="docs/images/lighthouse.webp" height="72" alt="">
  <img src="docs/images/store.webp" height="72" alt="">
  <img src="docs/images/tower.webp" height="96" alt="">
  <img src="docs/images/cafe.webp" height="72" alt="">
  <img src="docs/images/office.webp" height="72" alt="">
</p>

## 설치

**Mac** (터미널):

```bash
brew install --cask savinqkr/tap/claytown
```

**Windows** (PowerShell):

```powershell
irm https://raw.githubusercontent.com/savinqkr/claytown-releases/main/install.ps1 | iex
```

최신 버전을 받아 관리자 권한 없이 설치하고 Claytown을 열어 줘요. 업데이트할 때도 같은 명령을 다시 실행하면 돼요.

- Homebrew 없이 설치하려면 [내려받기 페이지](https://github.com/savinqkr/claytown-releases/releases/latest)에서 zip을 받아 `Claytown.app`을 `응용 프로그램` 폴더에 넣어 주세요.
- 서명이 없는 앱이라 처음 열 때 macOS가 막을 수 있어요. 그때는 시스템 설정 → 개인정보 보호 및 보안 → **그래도 열기**.
- Windows에서 설치 파일로 설치하려면 [내려받기 페이지](https://github.com/savinqkr/claytown-releases/releases/latest)에서 `Claytown-Setup-<버전>-x64.exe`를 받아 실행하세요. 처음 실행할 때 ‘Windows의 PC 보호’ 창이 뜨면 **추가 정보 → 실행**.
- 필요한 것: Apple 실리콘 Mac(macOS 12 이상) 또는 Windows 10 · 11(x64). 실제 에이전트를 보려면 [Claude Code](https://claude.com/claude-code)를 따로 설치하고 로그인해 두세요.

## 누가 뭘 하는지 한눈에

건물마다 프로젝트를 묶고, 오른쪽 목록에서 누가 무엇을 하는지 바로 확인해요.

![섬 마을에 건물 세 채가 있고, 오른쪽 목록에 에이전트 여섯 명의 상태가 보이는 Claytown 화면](docs/images/village.png)

## 상태가 자리로 보여요

프로젝트 폴더마다 층이 하나 생기고, 그 폴더의 세션이 캐릭터가 되어 엘리베이터에서 내려요.

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/state-work.webp" width="150" alt=""><br><b>🔵 작업 중</b></td>
    <td align="center" width="25%"><img src="docs/images/state-ask.webp" width="150" alt=""><br><b>🟡 확인 필요</b></td>
    <td align="center" width="25%"><img src="docs/images/state-review.webp" width="150" alt=""><br><b>🟢 검토 대기</b></td>
    <td align="center" width="25%"><img src="docs/images/state-rest.webp" width="150" alt=""><br><b>⚪ 휴식</b></td>
  </tr>
  <tr>
    <td valign="top">업무존 책상에서 일해요. 지금 읽고 고치는 파일이 말풍선으로 떠요.</td>
    <td valign="top">권한 요청이나 질문이 있으면 결재 데스크 앞에서 손을 들고 기다려요.</td>
    <td valign="top">일을 끝내면 보고서를 들고 검토 줄에 서요.</td>
    <td valign="top">할 일이 없으면 라운지 소파나 테라스에서 쉬어요.</td>
  </tr>
</table>

## 층마다 프로젝트 하나

<table>
  <tr>
    <td width="55%" valign="middle">
      <b>🏢 같은 구조의 층</b><br>
      업무존, 회의존, 탕비, 라운지, 결재 데스크, 테라스, 엘리베이터가 모든 층에 있어요.<br><br>
      <b>🔔 놓치지 않게 알려 줘요</b><br>
      확인이 필요하거나 일이 끝나면 알림이 뜨고, Dock 아이콘에 안 읽은 수가 표시돼요.<br><br>
      <b>🪟 창을 닫아도 지켜봐요</b><br>
      앱은 메뉴바에 남아 계속 지켜봐요. 끝내려면 메뉴바 아이콘 → <code>Claytown 종료</code>.
    </td>
    <td width="45%" align="center"><img src="docs/images/floors.webp" width="340" alt="4층짜리 건물의 단면. 층마다 업무존, 회의존, 라운지, 결재 데스크, 테라스가 있고 캐릭터들이 일하고 있다"></td>
  </tr>
</table>

## 마을에서 바로 일 맡기기

- 🧑‍💼 **에이전트 고용** — 마을 안에서 바로 새 세션을 시작해 일을 맡겨요. 일할 곳으로 클라우드를 고르면 claude.ai의 클라우드 세션에서 일해요(Mac을 꺼도 계속).
- ✉️ **일하는 중에 보내기** — 하던 일에 바로 전하거나, 끝나면 보내도록 줄 세워 둘 수 있어요.
- 🗂️ **세션 보관·삭제** — 다 쓴 세션은 대화창이나 세션 목록에서 보관하거나 지워요.
- 💬 **대화** — 보고받고, 질문에 답하고, 권한 요청을 허락하거나 거절해요. `/commit`, `/pr`, `/review` 같은 명령과 다른 에이전트에게 넘기기도 돼요.
- 🛡️ **권한 모드** — 고용할 때 Claude Code 설정(`defaultMode`)을 그대로 따라서, 자동(Auto) 모드를 쓰던 사람은 여기서도 권한 요청이 적어요. 일하는 도중에도 대화창에서 자동·물어보기·편집 자동 허용·계획 먼저로 바꿔요.
- ✅ **검토와 커밋** — 끝낸 일의 보고와 바뀐 내용을 보고 그 자리에서 커밋해요.
- 📝 **변경 사항** <kbd>⇧⌘D</kbd> — 그 세션 폴더의 커밋하지 않은 변경(diff)을 언제든 봐요.
- 📁 **파일** <kbd>⇧⌘F</kbd> — 그 세션의 폴더를 둘러보고 파일을 읽어요.

![왼쪽에 세션 목록, 가운데에 에이전트와의 대화와 작업 보고, 오른쪽에 변경 사항 diff가 보이는 책상 화면](docs/images/desk.png)

### 마을 꾸미기

- 건물과 층의 이름·테마, 가구 배치를 바꿔요.
- 마을은 실제 시간과 날씨를 따라요(아침·낮·노을·밤, 비·눈). 눈이 오면 지붕에 눈이 쌓이고, 걷기 모드로 걸으면 눈 위에 발자국이 찍혀요.
- 섬에 크리스마스 트리를 놓고, 밤하늘에 루돌프가 끄는 산타 썰매를 날려요.
- 라이트·다크 모드를 지원해요.

## 시작하기

<img src="docs/images/dog.webp" width="84" align="right" alt="">

1. **설치**: 위의 `brew install` 명령을 터미널에 붙여넣어 주세요.
2. **Claude Code와 연결**: 앱을 처음 열면 한 번 물어봐요. **연결하기**를 누르면 끝이에요. 그 뒤 새로 시작하는 세션부터 마을에 나타나요.
3. **평소처럼 일하기**: 터미널에서 `claude`를 시작하면 그 세션이 캐릭터가 되어 마을에 나타나요.

연결하지 않아도 **에이전트 고용**으로 시작한 세션은 바로 보여요. 연결은 메뉴에서 언제든 해제할 수 있어요.

## 업데이트와 삭제

새 버전이 나오면 앱이 알려 줘요.

```bash
brew update && brew upgrade --cask claytown
```

`brew update`가 tap의 새 버전 정보를 먼저 받아 와요. 이걸 빼면 새 버전이 나온 직후에는 "이미 최신"이라고 나올 수 있어요.

zip으로 설치했다면 새 zip을 받아 앱을 바꿔 넣어 주세요.

```bash
brew uninstall --cask claytown
```

Claude Code와 연결했다면 지우기 전에 앱 메뉴에서 **연결 해제**를 눌러 주세요. 마을 설정까지 지우려면 `~/.claytown` 폴더를 지워요.

## 자주 묻는 질문

<details>
<summary><b>내 코드나 대화가 밖으로 나가나요?</b></summary>
<br>
Claytown은 내 컴퓨터(<code>127.0.0.1</code>) 안에서만 돌아요. 코드나 대화는 어디로도 보내지 않아요. 밖으로 나가는 건 세 가지뿐이에요: 새 버전 확인(이 저장소의 버전 번호만 읽어요), 글꼴 받기(Google Fonts), 날씨를 켰을 때 날씨 받기(Open-Meteo). 에이전트 작업은 Claude Code가 처리하므로 그 부분은 Claude Code의 방식을 따라요.
</details>

<details>
<summary><b>Claude Code 연결은 무엇을 바꾸나요?</b></summary>
<br>
Claude Code 설정 파일(<code>~/.claude/settings.json</code>)에 hooks를 추가해요. 기존 설정은 먼저 백업하고, Claude Code를 막지 않도록 짧은 제한 시간과 실패 무시로 걸어 둬요. Claytown이 꺼져 있어도 Claude Code는 평소대로 동작해요.
</details>

<details>
<summary><b>Claude Code가 꼭 있어야 하나요?</b></summary>
<br>
실제 에이전트를 보려면 필요해요. Claude Code는 따로 설치하고 로그인해 두세요.
</details>

<details>
<summary><b>Windows, Intel Mac, Linux에서도 되나요?</b></summary>
<br>
Windows 10 · 11(x64)은 v0.6.0부터 지원해요. 기능은 Mac과 같아요. Intel Mac과 Linux는 아직 지원하지 않아요.
</details>

<details>
<summary><b>왜 처음 열 때 macOS가 경고하나요?</b></summary>
<br>
유료 Apple 개발자 서명 없이 배포하는 앱이라서 그래요. Homebrew로 설치하면 바로 열리고, zip으로 받았다면 시스템 설정 → 개인정보 보호 및 보안에서 <b>그래도 열기</b>를 한 번 눌러 주세요. Windows도 서명이 없어서, 설치 파일을 직접 받아 실행하면 ‘Windows의 PC 보호’ 창이 뜰 수 있어요. <b>추가 정보 → 실행</b>을 눌러 주세요(PowerShell 명령으로 설치하면 뜨지 않아요).
</details>

<details>
<summary><b>앱 크기가 왜 큰가요?</b></summary>
<br>
에이전트를 고용할 때 쓰는 Claude Code 프로그램이 앱 안에 들어 있어서, 내려받는 파일이 약 290MB예요.
</details>

더 궁금한 건 [GitHub 이슈](https://github.com/savinqkr/claytown-releases/issues)나 [메일](mailto:savinqkr@gmail.com)로 물어봐 주세요.

---

<p align="center">
  <img src="docs/images/char-headset.webp" height="64" alt="">
  <img src="docs/images/char-wave.webp" height="64" alt="">
  <img src="docs/images/char-blue.webp" height="64" alt="">
  <img src="docs/images/char-report.webp" height="64" alt="">
  <img src="docs/images/char-yellow.webp" height="64" alt="">
</p>

<p align="center"><sub>이 저장소에는 앱 파일과 소개 페이지만 올라와요. 화면의 에이전트·프로젝트 이름은 데모용 가짜 데이터예요.</sub></p>

## 저작권

Copyright © 2026 savinqkr. All rights reserved.

Claytown은 오픈소스가 아니에요. 앱은 무료로 내려받아 쓸 수 있지만, 앱·그림·캐릭터·이름과 로고를 허락 없이 재배포·수정·판매할 수 없어요. 자세한 내용은 [`LICENSE`](LICENSE)에 있어요. 앱에 들어 있는 three.js, Electron 같은 외부 구성 요소는 각자의 라이선스를 따라요.
