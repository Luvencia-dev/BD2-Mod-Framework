# BD2 Mod Framework (Beta)

<p align="center">
  <strong><a href="#한국어">한국어</a></strong> ·
  <strong><a href="#english">English</a></strong> ·
  <strong><a href="#日本語">日本語</a></strong> ·
  <strong><a href="#繁體中文">繁體中文</a></strong>
</p>

<p align="center">
  <a href="https://github.com/Luvencia-dev/BD2-Mod-Framework/releases"><strong>⬇ Download Latest Release (Releases)</strong></a>
</p>

---

## 한국어

> [!CAUTION]
> **비공식 베타 도구입니다.** 게임사(NEOWIZ · GAMFSN)와 무관하며, 사용 시 게임 약관 위반으로 계정 제재를 받을 수 있습니다.  
> **이 도구를 설치하거나 사용하면 맨 아래 [면책 사항](#disclaimer-ko) 전부에 동의한 것으로 봅니다.** 동의하지 않으면 설치하지 마세요.

### 소개
브라운더스트2 **PC 판**용 BepInEx 5 플러그인 모음입니다.  
게임 안에서 **F7** 을 누르면 설정 창이 열리며, 한국어 · English · 日本語 · 繁體中文 을 지원합니다(게임 언어를 자동 추적, **기타 설정 → 언어**에서 변경 가능).

### 주요 기능

| F7 메뉴 | 포함 기능 |
|---|---|
| **캐릭터 Mod** | 캐릭터 Mod 활성화(+ 깨진 모드 자동 점검) · 캐릭터 Mod 새로고침 |
| **이미지 버전** | 원본 이미지 적용 — 코스튬별로 `기본` · `V2` · `V3` · `수정본` 선택 |
| **음성 버전** | 캐릭터 대사 · 인연 손님 스토리 · 시크릿 이벤트 일본어 · 캐릭터별 음성 |
| **장비** | 새 장비 자동 잠금(공용 UR4 / UR3·4 · 전용 UR · 마물 추적자 UR) · UR4 · 전용 장비 모아 보기 |
| **시크릿 이벤트** | 힌트 바로 표시 · 이미 진행한 상호작용 힌트 표시 · 모든 힌트 보기 · 상호작용 단계 이동 |
| **조사물** | 조사물 · 보물상자 · 항아리 표시 · 남은 수 안내 팝업 |
| **스페셜 무한 뽑기** | 무한 뽑기 자동 다시 뽑기 + 멈출 조건 설정 |
| **기타 설정** | 인트로 영상 끄기 · 타이틀 콜 끄기 · 캐릭터 그림 후처리 끄기 · 창 크기 · 비율 자유롭게 · 창모드 크기 변경 · 지도 넘기기 끝에서 처음으로 · 언어 |

<details>
<summary><strong>자동 요청 기능 상세 안내 (스페셜 무한 뽑기 · 새 장비 자동 잠금)</strong></summary>

- **스페셜 무한 뽑기 — 자동 다시 뽑기 (기본 꺼짐)**
  - 결과 화면에서 설정한 조건(5성 코스튬 N개 이상 · 지정 코스튬 최대 5개)이 나올 때까지 **무료 '다시 뽑기'만** 반복하고, 조건을 만족하면 자동으로 멈춥니다.
  - **확정(유료 구매) 버튼은 자동으로 누르지 않도록 만들어졌습니다.** 확정은 반드시 직접 해 주세요.
  - 요청은 한 번에 하나씩, 결과가 나온 뒤 설정한 간격(2 · 3초)을 두고 보냅니다. 회당 최대 횟수(100 · 500 · 999회) 제한이 있으며, 서버 오류 · 응답 지연 · 화면 이동 · 직접 클릭 · 보유 다이아 변동이 감지되면 즉시 멈춥니다.
- **새 장비 자동 잠금**
  - 새로 얻은 장비 중 선택한 등급·종류를 게임 자체의 잠금 기능(잠금 버튼과 동일한 요청)으로 자동 잠금합니다.
  - 그 외 전투 · 보상 · 재화 · 확률에 관한 요청은 보내지 않습니다.

</details>

### 설치 방법

#### 준비물
- 브라운더스트2 **PC 판**
- **BepInEx 5.4.22 (Windows x64)** — [BepInEx v5.4.22 공식 릴리스](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 의 `BepInEx_x64_5.4.22.0.zip`  
  *(BepInEx 6 · x86 판은 동작하지 않습니다. BepInEx 는 이 배포 zip 에 들어 있지 않습니다.)*

#### 순서대로 설치하기
1. **게임을 완전히 종료합니다.**
2. **게임 폴더를 찾습니다.** `BrownDust II.exe` 가 들어 있는 폴더입니다. *(게임 바로가기 우클릭 → '파일 위치 열기')*
3. **BepInEx 를 설치합니다.** *(이미 BepInEx 5.4 를 사용 중이라면 건너뛰세요.)*  
   `BepInEx_x64_5.4.22.0.zip` 의 내용 전부를 게임 폴더에 풉니다. 게임 폴더 안에 `BepInEx` 폴더와 `winhttp.dll`, `doorstop_config.ini` 가 생기면 게임을 **한 번 켰다가 종료**합니다.
4. **BD2MF 를 설치합니다.**  
   [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases) 에서 받은 `BD2MF_v….zip` 을 **같은 게임 폴더에** 풉니다. zip 맨 위가 `BepInEx` 폴더이므로 기존 `BepInEx` 폴더와 합쳐집니다. 덮어쓸지 물으면 **예**를 누르세요. `BepInEx\plugins\BD2MF\…` 가 생기면 완료입니다.
5. **게임을 켜고 `F7` 을 누릅니다.**  
   **처음에는 모든 기능이 꺼진 상태로 시작합니다.** F7 창에서 필요한 기능만 켜서 사용하세요.

> [!WARNING]
> **압축 풀 때 주의:** Windows '압축 풀기'는 기본적으로 zip 이름 폴더를 한 겹 더 만듭니다(예: `게임 폴더\BD2MF_v1.0.13\BepInEx`). 이 상태에서는 동작하지 않으니, **게임 폴더 자체에 직접 풀거나** zip 안의 `BepInEx` 폴더를 게임 폴더로 끌어다 놓으세요.

> [!NOTE]
> **기존 BepInEx 설정 유지하기:** zip 에는 F7 창이 열리도록 `HideManagerGameObject = true` 가 설정된 `BepInEx\config\BepInEx.cfg` 가 포함되어 기존 파일을 덮어씁니다. 기존 `BepInEx.cfg` 를 유지하려면 이 파일만 제외하고 푼 뒤, `[Chainloader]` 항목에 `HideManagerGameObject = true` 를 직접 넣어 주세요.

#### 기존에 다른 모드 플러그인을 쓰던 분
- **같은 기능을 하는 다른 플러그인은 반드시 지우세요.** 함께 설치하면 기능이 겹치거나 충돌할 수 있습니다. *(BepInEx 본체는 그대로 두셔도 됩니다.)*
- ⚠️ **삭제하기 전에** 기존 플러그인 안의 `mods` 폴더(캐릭터 Mod)를 먼저 `BepInEx\plugins\BD2MF\BD2ModFramework\mods` 로 옮기거나 백업하세요. 플러그인 폴더를 통째로 지우면 모드까지 함께 삭제되어 복구하기 어렵습니다. *(폴더가 아직 없으면 같은 이름으로 새로 만들면 됩니다.)*
- 옮긴 뒤 게임에서 **F7 → 캐릭터 Mod → 캐릭터 Mod 활성화**를 켜세요.

### 사용 · 업데이트 · 제거

#### 사용 팁
- **F7** 로 설정 창을 열고 닫습니다. `[재시작 필요]` 표시가 있는 항목은 게임을 다시 켜야 적용됩니다.
- 기능 오류나 게임 업데이트 직후 자동 점검 결과는 **F7 → 알림** 에서 확인할 수 있습니다.
- 캐릭터 Mod 는 `BepInEx\plugins\BD2MF\BD2ModFramework\mods` 폴더에 넣습니다. *(모드 파일은 배포본에 포함되지 않습니다.)*

> [!WARNING]
> **음성 버전 사용 시 주의:** 대사가 재생되는 중(로비 대사 · 전투 · 인연 손님 에피소드 진행 중)에 음성 설정을 바꾸면 대사가 끊기거나 다음 장면부터 적용될 수 있습니다. 가급적 로비나 메뉴 화면에서 변경해 주세요.

> [!TIP]
> **구글 플레이 게임즈(PC) 판 최적화 팁** (백그라운드 자원 절약 · 패치 날 업데이트 방법) → [TIPS_GooglePlayGames.md](TIPS_GooglePlayGames.md#한국어)

#### 업데이트
- 새 버전 zip 을 설치 때와 같은 방법으로 게임 폴더에 덮어 풀면 됩니다.
- 기존 설정과 `mods` 폴더는 유지됩니다. *(단, `BepInEx.cfg` 와 조사물 기억 파일 `bd2sim.researchmarker.maps.txt` · `absent.txt` 는 새 파일로 덮어씌워집니다.)*
- 게임 업데이트(보통 2주 주기) 직후에는 연결이 끊긴 기능만 자동으로 꺼지고 게임은 정상 실행됩니다(**F7 → 알림** 확인).

#### 제거
- **플러그인만 제거:** `BepInEx\plugins\BD2MF` 폴더를 삭제합니다.
- **설정까지 완전히 제거:** `BepInEx\config` 안의 `bd2tools.manager.cfg` 와 `bd2sim.*` 파일도 함께 삭제합니다.
- **BepInEx 까지 제거:** 게임 폴더의 `BepInEx` 폴더, `winhttp.dll`, `doorstop_config.ini` 를 삭제합니다.

#### 알려진 문제 · 문의
- 스페셜 무한 뽑기 자동은 새 기능입니다. 처음에는 화면을 지켜보며 사용해 주세요. `'연출 건너뛰기'` 를 끄면 게임 AUTO 가 꺼져 있을 때 60초 뒤 자동 정지합니다.
- F7 창이 열리지 않으면 `BepInEx\config\BepInEx.cfg` 에 `HideManagerGameObject = true` 가 설정되어 있는지 확인해 주세요.
- 버그 제보 및 문의는 [GitHub Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues) 에 남겨 주세요. 게임 버전, 발생 상황, `BepInEx\LogOutput.log` 를 함께 올려 주시면 도움이 됩니다. *(업로드 전 개인 정보가 없는지 확인해 주세요.)*

---

<a id="disclaimer-ko"></a>
### ⚠️ 면책 사항 (Disclaimer)

**이 도구를 설치하거나 사용하면 아래 내용 전부에 동의한 것으로 봅니다. 동의하지 않으면 설치하거나 사용하지 마세요.**

#### 책임 및 보증
- 개인이 만든 **비공식 베타 도구**입니다. 게임사(**NEOWIZ · GAMFSN**)와 아무런 관계가 없으며, 승인 · 보증 · 지원을 받지 않습니다.
- 게임 이용약관은 외부 프로그램 사용을 금지할 수 있으며, **사용 시 계정 제재(경고 · 정지 · 영구 정지 등)를 받을 수 있습니다.**
- **게임을 하는 동안 이 도구 때문에 발생하는 모든 피해는 전적으로 사용자 본인의 책임입니다. 제작자는 어떠한 책임도 지지 않으며, 어떠한 보상도 하지 않습니다.** 예를 들면 다음과 같습니다.
  - 계정 제재 또는 계정 손실
  - 아이템 · 재화 · 장비 · 코스튬 · 진행도 등 게임 데이터의 손실 또는 의도치 않은 변경(자동 잠금 · 스페셜 무한 뽑기 등이 의도와 다르게 동작한 경우 포함)
  - 원하던 뽑기 결과를 놓치거나 지나친 경우
  - 게임 강제 종료 · 멈춤 · 오류 · 화면 이상 및 게임 업데이트 이후의 오작동
  - 컴퓨터 · 저장 장치 · 다른 프로그램의 문제
  - 그 밖의 모든 직접적 · 간접적 · 부수적 손해
- **공식 배포처는 이 저장소의 Releases 하나뿐입니다.** 다른 곳에서 받은 파일(재업로드 · 변조된 zip 등)에는 악성 코드가 들어 있을 수 있으며, 그로 인한 피해에 대해서도 책임지지 않습니다.
- 캐릭터 Mod 등 **다른 사람이 만든 모드 파일은 이 도구와 별개**입니다. 그 내용 · 권리 · 문제에 대한 책임은 해당 모드 제작자와 사용자에게 있습니다.
- 이 도구는 **있는 그대로(AS IS)** 제공되며, 정상 동작 · 안전성 · 특정 목적 적합성 등 명시적 · 묵시적 어떤 보증도 하지 않습니다.

#### 업데이트 · 지원 · 게임사와의 관계 · 개인 정보
- **개발자 사정에 따라 업데이트 · 지원 · 배포는 언제든 예고 없이 중단될 수 있습니다.** 버그 수정 · 문의 답변 · 향후 게임 업데이트 대응은 보장하지 않으며, 게임 업데이트로 일부 또는 전체 기능이 언제든 멈출 수 있습니다.
- 이 도구는 전투 결과 · 보상 · 재화 · 확률 또는 다른 이용자와의 경쟁에 영향을 주는 기능을 넣지 않는 것을 원칙으로 합니다(무한 뽑기도 무료 '다시 뽑기'만 반복하며 확률은 건드리지 않습니다). 다만 제재 여부는 전적으로 게임사가 판단하므로 위 면책이 그대로 적용됩니다.
- 게임사의 약관이나 공지가 이러한 도구 사용을 금지하는 경우, 그에 따라 사용을 중단해 주세요. **게임사의 요청이 있으면 해당 기능을 제거하거나 배포를 중단할 수 있습니다.**
- 이 도구는 제작자나 외부 서버로 어떤 정보도 전송하지 않으며 개인 정보를 수집하지 않습니다. 게임 서버로 가는 요청은 게임 자체 기능(예: 새 장비 잠금 · 무한 뽑기의 다시 뽑기 · 음성 파일 불러오기 등)을 그대로 호출하는 것뿐입니다.
- 이 면책 사항은 관련 법령이 허용하는 가장 넓은 범위까지 적용됩니다. 예고 없이 변경될 수 있으며 이 저장소의 최신 README 가 기준입니다. 번역 간 차이가 있을 경우 **한국어 원문**이 우선합니다.

### 저작권 및 라이선스
- **모드:** © 2026 Luvencia-dev — All rights reserved. **개인 · 비상업적 사용만 허용**하며, 재배포 · 수정판 배포 · 판매를 금지합니다(공식 저장소 링크 공유는 허용). 자세한 내용은 [LICENSE](LICENSE) 를 참고하세요.
- **게임:** Brown Dust 2(브라운더스트2)의 명칭 · 이미지 · 캐릭터 · 상표 등 모든 권리는 **NEOWIZ / GAMFSN** 에 있습니다. 본 배포 파일에는 게임 이미지나 게임 파일이 포함되어 있지 않습니다.
- **제3자 도구:** BepInEx 및 HarmonyX 는 포함되어 있지 않으며, 각 프로젝트의 라이선스를 따릅니다.

---

## English

> [!CAUTION]
> **Unofficial beta tool.** Not affiliated with NEOWIZ or GAMFSN. Using third-party plugins may violate the game's Terms of Service and result in account sanctions.  
> **By installing or using this tool, you agree to the full [Disclaimer](#disclaimer-en) at the bottom of this section.** If you do not agree, do not install it.

### Overview
A collection of BepInEx 5 plugins for the **PC version** of Brown Dust 2.  
Press **F7** in game to open the settings window. Supports 한국어 · English · 日本語 · 繁體中文 and automatically follows your game language (you can override it under **Other Settings → Language**).

### Features

| F7 Menu | Included Features |
|---|---|
| **Character Mod** | Enable character mods (+ automatic broken-mod check) · Reload character mods |
| **Image Version** | Original images — choose `Default` · `V2` · `V3` · `Modified` per costume |
| **Voice Version** | Character lines · Fated Guest stories · Secret Event Japanese · Voice per character |
| **Gear** | Auto-lock new gear (Regular UR4 / UR3·4 · Exclusive UR · Fiend Hunter UR) · UR4 · Exclusive gear filter |
| **Secret Event** | Show hints immediately · Show hints for interactions already done · Show all hints · Interaction stage jump |
| **Investigation Items** | Show investigation items · Treasure chests · Jars · Remaining count popup |
| **Special Infinite Draw** | Infinite Draw auto redraw + stop conditions |
| **Other Settings** | Turn off intro video · Turn off title call · Turn off character art post-processing · Free window size · aspect ratio · Windowed-mode size · Map paging wraps around · Language |

<details>
<summary><strong>Details on automated game-request features (Special Infinite Draw · Auto-lock)</strong></summary>

- **Special Infinite Draw — Auto Redraw (off by default)**
  - On the Special Infinite Draw result screen, repeats **only the free "Redraw"** until your stop conditions are met (at least N 5★ costumes · up to 5 picked costumes), then stops automatically.
  - **Built never to press the Confirm (paid purchase) button.** Always confirm manually yourself.
  - Sends one request at a time with a configurable delay (2 or 3 s) after each result settles, with a per-run cap (100 / 500 / 999). Stops immediately on a server error, timeout, screen change, manual click, or any decrease in your Dia balance.
- **Auto-lock New Gear**
  - Locks newly acquired gear matching your chosen grades/types using the game's built-in lock function (the exact same request as pressing the lock button).
  - No requests related to battles, rewards, currency, or drop rates are ever sent.

</details>

### Installation

#### Requirements
- Brown Dust 2 (**PC version**)
- **BepInEx 5.4.22 (Windows x64)** — `BepInEx_x64_5.4.22.0.zip` from [BepInEx v5.4.22 Releases](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22)  
  *(BepInEx 6 and x86 builds are not supported. BepInEx is not bundled in our zip.)*

#### Step-by-Step Setup
1. **Close the game completely.**
2. **Locate your game folder** — the directory containing `BrownDust II.exe`. *(Right-click the game shortcut → "Open file location".)*
3. **Install BepInEx** *(skip if you already have BepInEx 5.4 installed).*  
   Extract the entire contents of `BepInEx_x64_5.4.22.0.zip` into the game folder. Once `BepInEx`, `winhttp.dll`, and `doorstop_config.ini` are present, **launch the game once and close it** so BepInEx generates its folders.
4. **Install BD2MF.**  
   Download `BD2MF_v….zip` from [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases) and extract it into **the same game folder**. Its top-level folder is `BepInEx`, so it merges cleanly with the existing `BepInEx` folder. Choose **Yes** if asked to overwrite. Verify that `BepInEx\plugins\BD2MF\…` exists.
5. **Start the game and press `F7`.**  
   **All features start turned off by default.** Enable only the features you want in the F7 window.

> [!WARNING]
> **Watch out for extra folders when extracting:** Windows "Extract All" defaults to creating a subfolder named after the zip (e.g., `game folder\BD2MF_v1.0.13\BepInEx`), which will not load. **Extract directly into the game folder**, or open the zip and drag its `BepInEx` folder into the game folder so `BepInEx` sits right next to `BrownDust II.exe`.

> [!NOTE]
> **Keeping your existing BepInEx.cfg:** The zip includes `BepInEx\config\BepInEx.cfg` with `HideManagerGameObject = true` (required for F7 to open) and will overwrite an existing file. To preserve your current settings, skip that file when extracting and manually add `HideManagerGameObject = true` under `[Chainloader]` in your `BepInEx.cfg`.

#### Migrating from another mod plugin
- **Remove other plugins that provide overlapping features.** Running both at once can cause conflicts. *(You can keep BepInEx itself.)*
- ⚠️ **Before deleting the old plugin**, move or back up its `mods` folder (your character mods) into `BepInEx\plugins\BD2MF\BD2ModFramework\mods` first. Deleting the old plugin folder removes everything inside it and is hard to undo. *(Create the folder if it doesn't exist yet.)*
- Launch the game and enable **F7 → Character Mod → Enable character mods**.

### Usage · Update · Uninstall

#### Tips
- Press **F7** to toggle the settings window. Settings tagged `[Restart needed]` take effect after restarting the game.
- Feature errors and post-update check results appear under **F7 → Notices**.
- Place character mods in `BepInEx\plugins\BD2MF\BD2ModFramework\mods`. *(No mod files are included in the release.)*

> [!WARNING]
> **Voice Version note:** Changing voice settings while a voice line is playing (in the lobby, in battle, or during a Fated Guest episode) may cut off the line or delay the change until the next scene. Whenever possible, change voice settings from the lobby or a menu screen.

> [!TIP]
> **Google Play Games (PC) optimization tips** (stop background resource usage & how to update on patch day) → [TIPS_GooglePlayGames.md](TIPS_GooglePlayGames.md#english)

#### Updating
- Extract the new release zip directly over the game folder the same way.
- Your settings and `mods` folder stay intact. *(`BepInEx.cfg` and the investigation-item data files `bd2sim.researchmarker.maps.txt` and `absent.txt` are overwritten with the latest versions.)*
- Right after a game update (typically every two weeks), any feature whose hook point changed turns itself off automatically while the game continues running normally (check **F7 → Notices**).

#### Uninstalling
- **Plugins only:** Delete `BepInEx\plugins\BD2MF`.
- **Full removal (including saved settings):** Also delete `bd2tools.manager.cfg` and `bd2sim.*` inside `BepInEx\config`.
- **Remove BepInEx too:** Delete the `BepInEx` folder, `winhttp.dll`, and `doorstop_config.ini` from the game folder.

#### Known Notes & Bug Reports
- Infinite Draw auto redraw is a beta feature — keep an eye on the screen the first few times you use it. If "Skip animations" is off and the game's AUTO is off, it stops after 60 seconds.
- If F7 does not open, verify that `HideManagerGameObject = true` is set in `BepInEx\config\BepInEx.cfg`.
- Report bugs or questions via [GitHub Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues). Including your game version, steps to reproduce, and `BepInEx\LogOutput.log` helps greatly *(please check the log for personal information before posting)*.

---

<a id="disclaimer-en"></a>
### ⚠️ Disclaimer

**By installing or using this tool, you agree to all terms below. If you do not agree, do not install or use it.**

#### Responsibility & No Warranty
- This is an **unofficial beta tool** created by an individual. It is not affiliated with, endorsed by, or supported by **NEOWIZ** or **GAMFSN**.
- The game's Terms of Service may prohibit third-party tools. **Using this tool may lead to account sanctions (warning, temporary suspension, permanent ban, etc.).**
- **Any damage that occurs while playing due to this tool is solely your own responsibility. The author accepts no liability of any kind and provides no compensation**, including for:
  - account sanctions or loss of access to your account;
  - loss of or unintended changes to game data such as items, currency, gear, costumes, or progression (including when Auto-lock or Special Infinite Draw behaves differently than intended);
  - missing or passing over a desired draw result;
  - game crashes, freezes, errors, visual issues, or malfunctions after game updates;
  - issues affecting your PC, storage, or other software;
  - any other direct, indirect, incidental, or consequential damages.
- **The only official download source is this repository's Releases page.** Files obtained elsewhere (re-uploads or modified archives) may contain malware, and the author bears no responsibility for them.
- **Third-party mod files** (such as character mods) **are completely separate from this tool.** Responsibility for their content, rights, and issues belongs solely to their creators and users.
- Provided **"AS IS"**, without warranty of any kind, express or implied, including as to proper operation, safety, or fitness for a particular purpose.

#### Updates · Support · Game Company & Privacy
- **Updates, support, and distribution may stop at any time without notice**, depending on the developer's circumstances. Bug fixes, issue replies, and compatibility with future game updates are not guaranteed; a game update may break part or all of this tool at any time.
- As a principle, this tool avoids features affecting battle outcomes, rewards, currency, drop rates, or competitive play (Infinite Draw only presses the free "Redraw" and does not alter rates). However, enforcement is solely up to the game company, and the full disclaimer above still applies.
- If the game's Terms or official notices prohibit tools like this, stop using it accordingly. **Upon request from the game company, features may be removed or distribution may be discontinued.**
- This tool sends no telemetry or data to the author or any external server and collects no personal information. Any requests to game servers are standard calls to the game's own features (e.g., locking new gear, Infinite Draw redraw, or loading voice assets).
- This disclaimer applies to the fullest extent permitted by applicable law. It may change without notice, and the latest README in this repository prevails. If translations differ, the **Korean text** governs.

### Copyright & License
- **Mod:** © 2026 Luvencia-dev — All rights reserved. **Personal, non-commercial use only.** Redistribution, distribution of modified versions, and commercial use/sale are prohibited (sharing a link to this repository is welcome). See [LICENSE](LICENSE) for full terms.
- **Game:** All rights to Brown Dust 2, its name, artwork, characters, and trademarks belong to **NEOWIZ / GAMFSN**. No game artwork or game files are included in this release.
- **Third-party software:** BepInEx and HarmonyX are not included and remain under their respective licenses.

---

## 日本語

> [!CAUTION]
> **非公式のベータ版ツールです。** ゲーム会社（NEOWIZ・GAMFSN）とは無関係であり、利用規約違反によりアカウント制裁を受ける可能性があります。  
> **インストールまたは使用した時点で、下部の [免責事項](#disclaimer-ja) のすべてに同意したものとみなします。** 同意できない場合はインストールしないでください。

### 概要
ブラウンダスト2 **PC版** 用の BepInEx 5 プラグイン集です。  
ゲーム内で **F7** を押すと設定ウィンドウが開きます。한국어・English・日本語・繁體中文 に対応しており、ゲームの言語に自動で合わせます（**その他の設定 → 言語** から手動変更も可能）。

### 主な機能

| F7 メニュー | 含まれる機能 |
|---|---|
| **キャラクターMod** | キャラクターModを有効化（＋壊れたModの自動チェック）・キャラクターModを再読み込み |
| **画像バージョン** | オリジナル画像を適用 — コスチュームごとに `標準`・`V2`・`V3`・`修正版` を選択 |
| **音声バージョン** | キャラクターのセリフ・絆の客ストーリー・シークレットイベントの日本語・キャラクター別の音声 |
| **装備** | 新しい装備を自動ロック（共用 UR4／UR3・4・専用 UR・モンスターチェイサー UR）・UR4・専用装備だけ表示 |
| **シークレットイベント** | ヒントをすぐ表示・進行済みのインタラクションもヒント表示・すべてのヒントを表示・インタラクション段階移動 |
| **調査物** | 調査物・宝箱・壺の表示・残り数ポップアップ |
| **スペシャル無限ガチャ** | 無限ガチャ自動引き直し ＋ 停止条件の設定 |
| **その他の設定** | イントロ映像をオフ・タイトルコールをオフ・キャラクターイラストのポストエフェクトをオフ・ウィンドウサイズ・比率を自由に・ウィンドウサイズ切替・マップ切り替えを最後から最初へ・言語 |

<details>
<summary><strong>自動リクエスト機能の詳細（スペシャル無限ガチャ・自動ロック）</strong></summary>

- **スペシャル無限ガチャ — 自動引き直し（初期設定オフ）**
  - 結果画面で設定した条件（★5コスチューム N個以上・指定コスチューム最大5つ）が出るまで、**無料の「引き直し」のみ**を自動で繰り返し、条件を満たすと自動停止します。
  - **確定（有料購入）ボタンは自動で押さない設計になっています。** 確定は必ずご自身で行ってください。
  - リクエストは1回ずつ、結果表示後に設定間隔（2秒／3秒）を空けて送信します。最大回数制限（100／500／999回）があり、サーバーエラー・応答遅延・画面切替・手動操作・所持ダイヤの減少を検知すると即座に停止します。
- **新しい装備を自動ロック**
  - 新規獲得した装備のうち選択した等級・種類を、ゲーム本来のロック機能（ロックボタンと同じリクエスト）で自動ロックします。
  - バトル・報酬・通貨・確率に関わるリクエストは一切送信しません。

</details>

### インストール手順

#### 必要なもの
- ブラウンダスト2 **PC版**
- **BepInEx 5.4.22（Windows x64）** — [BepInEx v5.4.22 公式リリース](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) の `BepInEx_x64_5.4.22.0.zip`  
  （BepInEx 6 や x86 版では動作しません。BepInEx は本 zip に含まれていません。）

#### 手順どおりに導入する
1. **ゲームを完全に終了します。**
2. **ゲームフォルダーを開きます。** `BrownDust II.exe` がある場所です（ショートカットを右クリック →「ファイルの場所を開く」）。
3. **BepInEx を導入します。**（すでに BepInEx 5.4 を導入済みの場合はスキップ）  
   `BepInEx_x64_5.4.22.0.zip` の中身をすべてゲームフォルダーへ展開します。`BepInEx` フォルダーと `winhttp.dll`、`doorstop_config.ini` が配置されたら、**ゲームを一度起動して終了**します。
4. **BD2MF を導入します。**  
   [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases) から `BD2MF_v….zip` をダウンロードし、**同じゲームフォルダーへ**展開します。zip の最上位が `BepInEx` フォルダーになっているため、既存の `BepInEx` フォルダーに統合されます。上書き確認が出たら **はい** を選択してください。`BepInEx\plugins\BD2MF\…` が作成されれば完了です。
5. **ゲームを起動し、`F7` を押します。**  
   **最初はすべての機能がオフになっています。** F7 ウィンドウから必要な機能だけオンにしてご使用ください。

> [!WARNING]
> **展開時のご注意：** Windows の「すべて展開」を使うと、標準では zip 名のフォルダーが二重に作られます（例：`ゲームフォルダー\BD2MF_v1.0.13\BepInEx`）。このままでは動作しないため、**展開先をゲームフォルダー直下に指定する**か、zip 内の `BepInEx` フォルダーをゲームフォルダーへ直接ドラッグ＆ドロップしてください。

> [!NOTE]
> **既存の BepInEx 設定を残したい場合：** 本 zip には F7 ウィンドウ表示に必要な `HideManagerGameObject = true` を設定した `BepInEx\config\BepInEx.cfg` が含まれており、既存ファイルを上書きします。既存設定を維持したい場合はその1ファイルだけ除外して展開し、ご自身の `BepInEx.cfg` の `[Chainloader]` に `HideManagerGameObject = true` を追記してください。

#### これまで他の Mod プラグインを使っていた方
- **同じ機能を持つ他のプラグインは必ず削除してください。** 併用すると機能が重複・競合する恐れがあります（BepInEx 本体はそのまま利用できます）。
- ⚠️ **削除する前に**、旧プラグイン内の `mods` フォルダー（キャラクターMod）を先に `BepInEx\plugins\BD2MF\BD2ModFramework\mods` へ移動またはバックアップしてください。プラグインフォルダーごと削除すると Mod まで消えてしまい復元が困難です（フォルダーがまだない場合は同名で作成してください）。
- 移動後、ゲーム内で **F7 → キャラクターMod → キャラクターModを有効化** をオンにします。

### 使い方・アップデート・アンインストール

#### 使い方のポイント
- **F7** で設定ウィンドウを開閉します。「`[再起動が必要]`」が付いている設定は、ゲームの再起動後に反映されます。
- エラー発生時の詳細やゲームアップデート後の自動点検結果は **F7 → 通知** に表示されます。
- キャラクターModは `BepInEx\plugins\BD2MF\BD2ModFramework\mods` に配置します（Modファイル自体は同梱されていません）。

> [!WARNING]
> **音声バージョンのご注意：** セリフ再生中（ロビーのセリフ・バトル・絆の客エピソード進行中）に音声設定を変更すると、再生中のセリフが途切れたり、次の場面からの反映になったりする場合があります。なるべくロビーやメニュー画面で変更してください。

> [!TIP]
> **Google Play Games（PC版）の最適化ヒント**（バックグラウンド負荷の軽減・パッチ当日の更新手順）→ [TIPS_GooglePlayGames.md](TIPS_GooglePlayGames.md#日本語)

#### アップデート
- 新しい zip を初回と同じ手順でゲームフォルダーへ上書き展開してください。
- 設定ファイルと `mods` フォルダーはそのまま残ります（`BepInEx.cfg` および調査物の記憶ファイル `bd2sim.researchmarker.maps.txt`・`absent.txt` は最新版で上書きされます）。
- ゲームのアップデート（通常2週間ごと）直後は、対応箇所が見つからない機能だけが自動でオフになり、ゲーム本体は通常どおり起動します（**F7 → 通知** をご確認ください）。

#### アンインストール
- **プラグインのみ削除：** `BepInEx\plugins\BD2MF` フォルダーを削除します。
- **設定も含めて完全に削除：** `BepInEx\config` 内の `bd2tools.manager.cfg` と `bd2sim.*` もあわせて削除します。
- **BepInEx ごと削除：** ゲームフォルダーの `BepInEx` フォルダー、`winhttp.dll`、`doorstop_config.ini` を削除します。

#### 既知の注意点・お問い合わせ
- スペシャル無限ガチャ自動引き直しはベータ機能です。慣れるまでは画面を確認しながらご利用ください。「演出をスキップ」をオフにした状態でゲームの AUTO もオフの場合、60秒経過で自動停止します。
- F7 が開かない場合は、`BepInEx\config\BepInEx.cfg` に `HideManagerGameObject = true` が入っているか確認してください。
- 不具合報告やお問い合わせは [GitHub Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues) までお願いします。ゲームのバージョン、発生状況、`BepInEx\LogOutput.log` を添えていただけると確認しやすくなります（投稿前に個人情報が含まれていないかご確認ください）。

---

<a id="disclaimer-ja"></a>
### ⚠️ 免責事項（Disclaimer）

**本ツールをインストールまたは使用した時点で、以下のすべてに同意したものとみなします。同意できない場合はインストール・使用しないでください。**

#### 責任および無保証
- 本ツールは個人が制作した**非公式のベータ版ツール**です。ゲーム会社（**NEOWIZ・GAMFSN**）とは一切関係がなく、承認・保証・サポートを受けていません。
- ゲームの利用規約により外部ツールの使用が禁止されている場合があります。**本ツールの使用により、アカウント制裁（警告・一時停止・永久停止など）を受ける可能性があります。**
- **プレイ中に本ツールが原因で発生したすべての損害は、完全に利用者ご自身の責任となります。作者はいかなる責任も負わず、一切の補償を行いません。** 例：
  - アカウント制裁またはアカウントの喪失
  - アイテム・通貨・装備・コスチューム・進行状況などゲームデータの損失や意図しない変更（自動ロックやスペシャル無限ガチャ等が意図どおりに動作しなかった場合を含む）
  - 希望していたガチャ結果を逃した・スキップしてしまった場合
  - ゲームの強制終了・フリーズ・エラー・表示異常、およびゲームアップデート後の誤動作
  - PC・ストレージ・他のソフトウェアに関するトラブル
  - その他すべての直接的・間接的・付随的な損害
- **公式の配布元は本リポジトリの Releases のみです。** 外部サイトで再配布・改変されたファイルにはマルウェアが含まれる恐れがあり、それらによる損害についても一切責任を負いません。
- キャラクターModなど**第三者が制作した Mod ファイルは本ツールとは別個のもの**です。その内容・権利・不具合に関する責任は、各 Mod の制作者および利用者に帰属します。
- 本ツールは**現状のまま**（AS IS）で提供され、正常動作・安全性・特定目的への適合性を含め、明示・黙示を問わず一切の保証を行いません。

#### アップデート・サポート・ゲーム会社との関係・個人情報
- **開発者の都合により、アップデート・サポート・配布は予告なくいつでも終了する場合があります。** 不具合修正・問い合わせ対応・今後のゲームアップデートへの対応は保証しておらず、ゲームアップデートにより機能の一部または全部がいつでも動作しなくなる可能性があります。
- 本ツールは、バトル結果・報酬・通貨・確率、あるいは他プレイヤーとの競争に影響する機能を実装しないことを原則としています（無限ガチャも無料の「引き直し」のみを繰り返し、確率には干渉しません）。ただし制裁の有無はゲーム会社の判断に委ねられるため、上記の免責事項がそのまま適用されます。
- ゲームの規約やお知らせでこうしたツールの使用が禁止された場合は、直ちに使用を中止してください。**ゲーム会社から要請があった場合は、該当機能の削除または配布中止を行うことがあります。**
- 本ツールは作者や外部サーバーへ情報を送信せず、個人情報を一切収集しません。ゲームサーバーへの通信はゲーム本来の機能（例：新規装備ロック・無限ガチャの引き直し・音声ファイルの読み込み等）をそのまま呼び出すものに限られます。
- 本免責事項は、適用法令が認める最大限の範囲で適用されます。内容は予告なく変更されることがあり、本リポジトリの最新 README が基準となります。翻訳間に相違がある場合は**韓国語版**を優先します。

### 著作権・ライセンス
- **Mod：** © 2026 Luvencia-dev — All rights reserved. **個人・非商用利用のみ許可**します。再配布・改変版の配布・販売および商用利用は禁止です（公式リポジトリのリンク共有は歓迎します）。詳細は [LICENSE](LICENSE) をご覧ください。
- **ゲーム：** Brown Dust 2（ブラウンダスト2）の名称・イラスト・キャラクター・商標など一切の権利は **NEOWIZ / GAMFSN** に帰属します。本配布物にはゲームのイラストやゲームファイルは一切含まれていません。
- **第三者ソフトウェア：** BepInEx および HarmonyX は含まれておらず、各プロジェクトのライセンスに従います。

---

## 繁體中文

> [!CAUTION]
> **本工具為非官方測試版（Beta）。** 與遊戲公司（NEOWIZ・GAMFSN）無任何關聯，使用外部插件可能違反遊戲使用條款並導致帳號處分。  
> **安裝或使用本工具，即視為同意頁面下方 [免責聲明](#disclaimer-zh) 的全部內容。** 若不同意，請勿安裝。

### 簡介
專為棕色塵埃2 **PC 版** 製作的 BepInEx 5 插件組合。  
在遊戲內按下 **F7** 即可開啟設定視窗。介面支援 한국어・English・日本語・繁體中文，會自動跟隨遊戲語言（亦可於 **其他設定 → 語言** 手動切換）。

### 主要功能

| F7 選單 | 包含功能 |
|---|---|
| **角色Mod** | 啟用角色Mod（含損壞 Mod 自動檢查）・重新載入角色Mod |
| **圖片版本** | 套用原始圖片 — 可依每件服裝分別選擇 `預設`・`V2`・`V3`・`修改版` |
| **語音版本** | 角色台詞・有緣之客故事・私密時刻日語・依角色語音 |
| **裝備** | 自動鎖定新裝備（一般 UR4／UR3・4・專用 UR・魔獸追蹤者 UR）・只看 UR4・專用裝備 |
| **私密時刻** | 立即顯示提示・已進行過的互動也顯示提示・顯示所有提示・互動階段跳轉 |
| **調查物** | 調查物・寶箱・甕標記・剩餘數量彈窗 |
| **特別無限抽抽樂** | 無限抽抽樂自動重抽 ＋ 停止條件設定 |
| **其他設定** | 關閉開場影片・關閉標題語音・關閉角色圖片後製效果・自由調整視窗大小・比例・視窗模式大小・地圖翻頁循環・語言 |

<details>
<summary><strong>自動請求功能說明（特別無限抽抽樂・自動鎖定新裝備）</strong></summary>

- **特別無限抽抽樂 — 自動重抽（預設關閉）**
  - 在結果畫面中，僅自動重複**免費的「重抽」**，直到出現符合設定條件（5★ 服裝 N 件以上・最多 5 件指定服裝）的結果即自動停止。
  - **設計上不會自動按下確定（付費購買）按鈕。** 請務必自行確認購買。
  - 每次只送出單一請求，待結果顯示後間隔設定秒數（2 秒／3 秒）才進行下一次。每次執行皆有上限次數（100／500／999 次），若偵測到伺服器錯誤、無回應、畫面切換、手動點擊或鑽石數量減少，會立即停止。
- **自動鎖定新裝備**
  - 將新取得且符合條件的裝備，透過遊戲內建的鎖定功能（與手動按鎖定按鈕相同的請求）自動上鎖。
  - 不會送出任何與戰鬥、獎勵、貨幣或機率相關的請求。

</details>

### 安裝步驟

#### 事前準備
- 棕色塵埃2 **PC 版**
- **BepInEx 5.4.22（Windows x64）** — 請至 [BepInEx v5.4.22 官方發行頁](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 下載 `BepInEx_x64_5.4.22.0.zip`  
  （不支援 BepInEx 6 或 x86 版本；本發布 zip 不含 BepInEx。）

#### 依序安裝
1. **完整關閉遊戲。**
2. **找到遊戲資料夾** — 即包含 `BrownDust II.exe` 的資料夾（通常可在遊戲捷徑上按右鍵 →「開啟檔案位置」）。
3. **安裝 BepInEx**（若已安裝 BepInEx 5.4 可略過此步）。  
   將 `BepInEx_x64_5.4.22.0.zip` 內的所有檔案解壓縮至遊戲資料夾，確認出現 `BepInEx` 資料夾、`winhttp.dll` 與 `doorstop_config.ini` 後，**啟動遊戲一次再關閉**以產生設定資料夾。
4. **安裝 BD2MF。**  
   從 [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases) 下載 `BD2MF_v….zip` 並解壓縮到**同一個遊戲資料夾**。zip 最上層即為 `BepInEx` 資料夾，會直接與原本的 `BepInEx` 合併；若跳出覆蓋提示請選 **是**。確認出現 `BepInEx\plugins\BD2MF\…` 即完成安裝。
5. **啟動遊戲並按 `F7`。**  
   **初次安裝時所有功能皆為關閉狀態**，請在 F7 視窗中僅開啟需要的功能。

> [!WARNING]
> **解壓縮注意事項：** Windows 內建的「全部解壓縮」預設會以壓縮檔名稱多建一層資料夾（例如 `遊戲資料夾\BD2MF_v1.0.13\BepInEx`），如此將無法載入。請**將目標路徑直接設為遊戲資料夾**，或打開 zip 後將裡面的 `BepInEx` 資料夾直接拖曳進遊戲資料夾。

> [!NOTE]
> **保留原有 BepInEx 設定：** 本 zip 內附已設定 `HideManagerGameObject = true`（開啟 F7 視窗所需）的 `BepInEx\config\BepInEx.cfg`，解壓縮時會覆蓋舊檔。若想保留原本設定，請略過此檔案解壓縮，並自行在 `BepInEx.cfg` 的 `[Chainloader]` 區段加入 `HideManagerGameObject = true`。

#### 曾使用其他 Mod 插件的玩家
- **請務必移除功能重疊的其他插件。** 同時安裝可能導致重複套用或衝突（BepInEx 本體可繼續保留）。
- ⚠️ **刪除舊插件前**，請先將裡面的 `mods` 資料夾（角色 Mod）移動或備份至 `BepInEx\plugins\BD2MF\BD2ModFramework\mods`。若直接刪除整個舊插件資料夾，角色 Mod 也會一併刪除且難以復原（若該資料夾尚未建立，手動以相同名稱建立即可）。
- 移動完成後，進入遊戲開啟 **F7 → 角色Mod → 啟用角色Mod**。

### 使用・更新・移除

#### 使用說明
- 按 **F7** 開關設定視窗。標有「`[需重新啟動]`」的項目需重啟遊戲才會生效。
- 功能異常通知與遊戲更新後的自動檢查結果會顯示於 **F7 → 通知**。
- 角色 Mod 請放置於 `BepInEx\plugins\BD2MF\BD2ModFramework\mods` 資料夾（本發布檔案不含任何 Mod）。

> [!WARNING]
> **語音版本注意事項：** 在台詞播放期間（大廳台詞、戰鬥、有緣之客劇情進行中）切換語音設定，可能會造成該句台詞中斷，或於下一個場景才生效。建議儘量在大廳或選單畫面切換。

> [!TIP]
> **Google Play 遊戲（PC 版）最佳化小技巧**（減少背景資源佔用・更新日處理方式）→ [TIPS_GooglePlayGames.md](TIPS_GooglePlayGames.md#繁體中文)

#### 更新
- 將新版 zip 依同樣方式覆蓋解壓縮至遊戲資料夾即可。
- 個人設定與 `mods` 資料夾會完整保留（`BepInEx.cfg` 與調查物記憶檔 `bd2sim.researchmarker.maps.txt`、`absent.txt` 會更新為最新版）。
- 遊戲改版（通常每兩週一次）後，找不到對應位置的功能會自動停用，遊戲本體照常運行（詳見 **F7 → 通知**）。

#### 移除
- **僅移除插件：** 刪除 `BepInEx\plugins\BD2MF` 資料夾。
- **連同設定完整移除：** 一併刪除 `BepInEx\config` 內的 `bd2tools.manager.cfg` 與 `bd2sim.*`。
- **連同 BepInEx 移除：** 刪除遊戲資料夾內的 `BepInEx` 資料夾、`winhttp.dll` 與 `doorstop_config.ini`。

#### 已知問題與回報
- 特別無限抽抽樂自動重抽為測試功能，初期使用時請留意畫面狀況。若關閉「跳過演出」且遊戲 AUTO 未開啟，將於 60 秒後自動停止。
- 若按 F7 無反應，請確認 `BepInEx\config\BepInEx.cfg` 中已設定 `HideManagerGameObject = true`。
- 問題回報與建議請至 [GitHub Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues)。若能附上遊戲版本、發生經過及 `BepInEx\LogOutput.log` 將大幅有助於排查（上傳前請先確認不含個人資訊）。

---

<a id="disclaimer-zh"></a>
### ⚠️ 免責聲明（Disclaimer）

**安裝或使用本工具，即視為同意以下全部條款。若不同意，請勿安裝或使用。**

#### 責任與無保證
- 本工具為個人製作的**非官方測試版工具**，與遊戲公司（**NEOWIZ・GAMFSN**）無任何關聯，亦未獲得其認可、保證或支援。
- 遊戲使用條款可能禁止使用外部程式。**使用本工具可能導致帳號受到處分（警告、暫時停權、永久停權等）。**
- **遊玩期間因本工具產生的一切損害，均完全由使用者自行承擔。作者不負任何責任，也不提供任何形式之補償**，包括但不限於：
  - 帳號處分或帳號遺失；
  - 道具、貨幣、裝備、服裝、遊戲進度等資料的遺失或非預期變更（包含自動鎖定、特別無限抽抽樂等未如預期運作的情況）；
  - 錯過或略過想要的抽卡結果；
  - 遊戲閃退、當機、錯誤、畫面異常，以及遊戲更新後的異常運作；
  - 電腦、儲存裝置或其他程式之問題；
  - 其他一切直接、間接、附帶或衍生性損害。
- **唯一的官方下載來源為本儲存庫的 Releases 頁面。** 透過其他管道取得的檔案（重新上傳或修改版壓縮檔）可能夾帶惡意程式，作者對其造成之損害概不負責。
- 角色 Mod 等**他人製作的 Mod 檔案與本工具無關**，其內容、權利與衍生問題均由該 Mod 製作者與使用者負責。
- 本工具依「**現況**（AS IS）」提供，不附帶任何明示或默示保證（包括正常運作、安全性或特定用途之適用性）。

#### 更新・支援・與遊戲公司關係・個人資料
- **視開發者情況，更新、支援與發布可能隨時在不另行通知下中止。** 本專案不承諾修正錯誤、回覆提問或對應未來遊戲改版；遊戲更新隨時可能導致部分或全部功能失效。
- 本工具以不加入影響戰鬥結果、獎勵、貨幣、機率或玩家間競爭之功能為原則（無限抽抽樂僅重複免費「重抽」，不會改變機率）。然而是否處分仍由遊戲公司決定，上述免責聲明依然完全適用。
- 若遊戲條款或官方公告禁止此類工具，請立即停止使用。**若接獲遊戲公司要求，將視情況移除相關功能或停止發布。**
- 本工具不會向作者或任何外部伺服器傳送資料，也不會收集個人資訊。送往遊戲伺服器的請求皆僅為直接呼叫遊戲既有功能（例如：鎖定新裝備、無限抽抽樂重抽、載入語音資源等）。
- 本免責聲明於適用法律允許之最大範圍內生效，並得不經通知隨時修訂，以本儲存庫最新 README 為準。若各語言版本存有歧異，概以**韓文版**為準。

### 著作權與授權
- **Mod：** © 2026 Luvencia-dev — All rights reserved. **僅限個人非商業用途使用**，禁止再發布、禁止散布修改版、禁止販售或商業利用（歡迎分享本儲存庫連結）。詳情請見 [LICENSE](LICENSE)。
- **遊戲：** Brown Dust 2（棕色塵埃2）之名稱、圖像、角色與商標等一切權利皆屬 **NEOWIZ / GAMFSN** 所有。本發布檔案不含任何遊戲圖像或遊戲檔案。
- **第三方軟體：** 本發布不含 BepInEx 與 HarmonyX，兩者均各自適用其授權條款。
