# 데스크톱 펫 (Desktop Pet)

바탕화면 아래쪽을 걸어 다니는 작은 펫이에요. macOS와 Windows에서 실행되는 Electron 앱이고, 창 테두리 없이 투명한 창 위에 펫만 보여요. 펫을 끌어서 옮기거나 던질 수 있고, 그룹 코드를 친구와 나누면 친구의 펫도 내 바탕화면에 함께 나타나요.

<p align="center">
  <img src="docs/skins-gallery.png" alt="데스크톱 펫 12간지 스킨 갤러리" width="900">
</p>

## ⬇️ 다운로드

최신 버전: **[v1.13.10](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.10)**

| 운영체제 | 파일 |
|---|---|
| macOS (Apple Silicon) | [DesktopPet-1.13.10-mac-arm64.zip](https://github.com/dbtksrbsv/desktop-pet-releases/releases/download/v1.13.10/DesktopPet-1.13.10-mac-arm64.zip) |
| Windows (설치 없이 실행) | [DesktopPet-1.13.10-win.exe](https://github.com/dbtksrbsv/desktop-pet-releases/releases/download/v1.13.10/DesktopPet-1.13.10-win.exe) |

이전 버전은 [Releases](https://github.com/dbtksrbsv/desktop-pet-releases/releases)에 모두 있어요.

## ✨ 주요 기능

- **바탕화면 산책**: 펫이 화면 아래쪽을 따라 걸어 다니고, 가장자리에서 방향을 바꾸고, 가끔 점프해요.
- **끌기와 던지기**: 펫을 마우스로 집어 옮기고, 놓으면 바닥으로 떨어져요. 던지거나 높은 데서 놓으면 착지할 때 말풍선으로 반응해요.
- **14가지 스킨**: 옷장에서 **12간지 스티커 스킨**(쥐·소·호랑이·토끼·용·뱀·말·양·원숭이·닭·개·돼지)과 **도트 돼지**, **3D 토이 돼지** 중에서 골라요.
- **친구 그룹**: 그룹을 만들면 코드가 생기고, 친구는 그 코드로 참여해요(최대 5개 그룹). Supabase Realtime으로 서로의 펫 위치, 스킨, 닉네임이 실시간으로 맞춰져요. 친구 펫도 내 펫처럼 끌거나 던질 수 있어요.
- **말하기와 스몰토크**: 펫이 말풍선으로 이야기하고, 날씨·뉴스·시간대에 맞춘 스몰토크를 해요. 그룹에 있으면 친구 화면에도 말풍선이 보여요.
- **쪽지와 낙서 쪽지**: 친구 펫을 우클릭해 그 친구에게만 글 쪽지나 그림(낙서) 쪽지를 보내요. 받은 낙서는 그린 순서대로 다시 그려져요.
- **작은 도구들**: 타이머·뽀모도로·퇴근 알리미, 점심 메뉴 추천, 스티커 메모, 내 상태와 프로필 카드(오늘의 운세).
- **픽셀 게임 대화창 스타일**: 메뉴와 창, 말풍선, 이름표가 남색 바탕에 흰 각진 테두리의 레트로 게임 대화창 모양이고, 픽셀 글꼴 Galmuri를 써요.

## 📦 설치 방법

### macOS (Apple Silicon)
1. `DesktopPet-<버전>-mac-arm64.zip`을 받아 압축을 풀어요.
2. `DesktopPet.app`을 **응용 프로그램** 폴더로 옮겨요.
3. 서명되지 않은 앱이라 처음에는 "열 수 없음" 경고가 떠요. 앱을 **우클릭 → 열기**를 누르거나, 터미널에서 아래 명령을 한 번 실행해 주세요.
   ```bash
   xattr -cr /Applications/DesktopPet.app
   ```

### Windows
1. `DesktopPet-<버전>-win.exe`를 받아 실행해요. 설치 없이 바로 실행되는 portable 버전이에요.
2. SmartScreen의 "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 눌러 주세요.

## 🛠 만든 기술

- **Electron**: 투명하고 항상 위에 뜨는 창, 메뉴 막대/트레이 아이콘
- **TypeScript**: 펫 움직임, 물리(끌기·던지기·낙하), 그룹 동기화
- **Supabase Realtime**: 그룹 참여와 친구 펫의 실시간 위치·상태 공유

---

## English

**Desktop Pet** is a small pet that walks along the bottom of your desktop on **macOS and Windows**. It's built with Electron and lives in a frameless, transparent window. You can drag and throw it, and if you share a group code with friends, their pets show up on your desktop too.

**Download (latest v1.13.10):** [macOS (Apple Silicon) zip](https://github.com/dbtksrbsv/desktop-pet-releases/releases/download/v1.13.10/DesktopPet-1.13.10-mac-arm64.zip) · [Windows portable exe](https://github.com/dbtksrbsv/desktop-pet-releases/releases/download/v1.13.10/DesktopPet-1.13.10-win.exe)

**Highlights**
- Walks, turns at screen edges, and occasionally jumps.
- Drag and throw; pets react with a speech bubble when they land.
- 14 skins in the wardrobe: the 12 zodiac animals as stickers, plus a pixel-art pig and a 3D toy pig.
- Friend groups (up to 5) joined by code, synced in real time with Supabase Realtime: pet positions, skins and nicknames.
- Talking and small talk about weather, news and time of day; private text and doodle notes to friends.
- Timer / Pomodoro / end-of-work reminder, lunch-menu picker, sticky memos, status and profile cards.
- Retro pixel-game dialogue-box UI with the Galmuri pixel font.

**Install**
- **macOS:** unzip and move `DesktopPet.app` to Applications. The app is unsigned, so right-click it and choose **Open**, or run `xattr -cr /Applications/DesktopPet.app` once.
- **Windows:** run the portable exe. If SmartScreen appears, click **More info → Run anyway**.

**Built with:** Electron · TypeScript · Supabase Realtime

## 📝 변경 기록 요약 / Changelog highlights

| 버전 | 내용 |
|---|---|
| [1.13.10](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.10) | 낙서 쪽지가 첫 획부터 재생, 닉네임 카드가 펫 머리 위에 표시 |
| [1.13.9](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.9) | 펫을 집으면 스몰토크 멈춤, 공중에 멈춘 친구 펫이 바닥으로 내려옴 |
| [1.13.8](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.8) | 친구 펫도 착지할 때 반응, 착지 대사 27개 |
| [1.13.7](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.7) | 창·말풍선·이름표를 픽셀 게임 대화창 스타일로 변경 |
| [1.13.6](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.6) | 스티커 스킨 바깥의 흰 테두리 제거 |
| [1.13.4](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.4) | 화면 실제 해상도로 그려 더 또렷하게, 중복 실행 방지 |
| [1.13.3](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.3) | 쥐·토끼·원숭이 서 있는 모습, 시바견 스타일 개, 기본 돼지 재디자인 |
| [1.13.0](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.13.0) | 12간지 스킨 추가 |
| [1.12.0](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.12.0) | 낙서 쪽지 |
| [1.11.0](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.11.0) | 점심 메뉴 추천, 쪽지, 스티커 메모, 펫 크기 |
| [1.10.0](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.10.0) | 친구 펫 끌기·던지기, 타이머 |
| [1.9.0](https://github.com/dbtksrbsv/desktop-pet-releases/releases/tag/v1.9.0) | 여러 그룹 동시 참여, 친구 펫 위치 공유 |
