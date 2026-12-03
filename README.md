# BD2 Mod Framework (Beta)

**[한국어](#한국어) · [English](#english) · [日本語](#日本語) · [繁體中文](#繁體中文)**

**[⬇ Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)**

---

## 한국어

> ⚠️ **베타판입니다.** 기능과 화면이 바뀔 수 있고, 문제가 생길 수 있습니다.

### 무엇인가요
브라운더스트2 **PC 판**에서 쓰는 BepInEx 5 플러그인 모음입니다. 게임 안에서 **F7** 을 누르면 설정 창이 열립니다. 설정 창은 한국어 · English · 日本語 · 繁體中文 으로 나오고 게임 언어를 따라갑니다(기타 설정 → 언어에서 바꿀 수 있음).

### ⚠️ 면책 — 사용 전에 꼭 읽어 주세요
**이 도구를 설치하거나 사용하면 아래 내용 전부에 동의한 것으로 봅니다. 동의하지 않으면 설치하지 마세요.**

**책임**
- 개인이 만든 **비공식** 도구입니다. 게임사(**NEOWIZ** · **Gamfs**)와 관계가 없고, 게임사가 승인하거나 지원하지 않습니다.
- 게임 이용약관은 외부 프로그램 사용을 금지할 수 있습니다. **사용하면 계정 제재(경고 · 정지 · 영구 정지 등)를 받을 수 있습니다.**
- **게임을 하는 동안 이 도구 때문에 생기는 모든 피해는 전적으로 사용자 책임입니다. 만든 사람은 어떤 책임도 지지 않으며, 어떤 보상도 하지 않습니다.** 예를 들면:
  - 계정 제재 · 계정 손실
  - 아이템 · 재화 · 장비 · 코스튬 · 진행 상황 등 게임 자료의 손실이나 원하지 않은 변경(자동 잠금 · 스페셜 무한 뽑기 등이 뜻과 다르게 동작한 경우 포함)
  - 원하던 뽑기 결과를 놓치거나 지나친 것
  - 게임 꺼짐 · 멈춤 · 오류 · 화면 이상, 게임 업데이트 뒤의 오작동
  - 컴퓨터 · 저장 장치 · 다른 프로그램의 문제
  - 그 밖의 직접 · 간접 · 부수적인 모든 손해
- **공식 배포처는 이 저장소의 Releases 하나뿐입니다.** 다른 곳에서 받은 파일(다시 올린 zip · 고친 판)에는 악성 코드가 들어 있을 수 있으며, 그로 인한 피해도 책임지지 않습니다.
- 캐릭터 Mod 등 **다른 사람이 만든 모드 파일은 이 도구와 별개**입니다. 그 내용 · 권리 · 문제에 대한 책임은 모드를 만든 사람과 쓰는 사람에게 있습니다.
- **있는 그대로** 제공되며, 명시적이든 묵시적이든 어떤 보증(정상 동작 · 안전성 · 특정 목적에 맞음 등)도 하지 않습니다.

**업데이트 · 지원**
- **개발자의 사정에 따라 업데이트 · 지원 · 배포는 언제든 예고 없이 중단될 수 있습니다.** 버그 수정 · 문의 답변 · 다음 게임 업데이트 대응도 약속하지 않습니다.
- 게임 업데이트로 이 도구의 일부 또는 전체가 언제든 동작하지 않을 수 있습니다.

**게임사와의 관계 · 개인 정보**
- 이 도구는 전투 결과 · 보상 · 재화 · 확률이나 다른 사용자와의 경쟁에 영향을 주는 기능을 넣지 않는 것을 원칙으로 합니다(무한 뽑기도 무료 '다시 뽑기'만 누르며 확률은 바꾸지 않습니다). 그래도 제재 여부는 게임사가 정하므로 위 면책이 그대로 적용됩니다.
- 게임사의 약관 · 공지가 이 도구와 같은 프로그램의 사용을 금지하면, 그에 따라 사용을 멈춰 주세요.
- **게임사의 요청이 있으면 해당 기능을 빼거나 배포를 중단할 수 있습니다.**
- 이 도구는 만든 사람이나 외부 서버로 어떤 정보도 보내지 않고, 개인 정보를 모으지 않습니다. 게임 서버로 가는 요청은 게임 자체 기능(새 장비 잠금 · 무한 뽑기의 다시 뽑기)을 그대로 부르는 것뿐입니다.

**그 밖에**
- 이 면책은 관련 법이 허용하는 가장 넓은 범위까지 적용됩니다.
- 이 내용은 예고 없이 바뀔 수 있으며, 이 저장소의 최신 README 가 기준입니다. 번역 사이에 차이가 있으면 한국어가 기준입니다.

### 기능
| F7 메뉴 | 기능 |
|---|---|
| 캐릭터 Mod | 캐릭터 Mod 활성화(+ 깨진 모드 점검) · 캐릭터 Mod 새로고침 |
| 이미지 버전 | 원본 이미지 적용 — 코스튬마다 기본 · V2 · V3 · 수정본 중 고름 |
| 음성 버전 | 캐릭터 대사 · 인연 손님 스토리 · 캐릭터별 음성 |
| 장비 | 새 장비 자동 잠금(일반 ★4 UR · 전용 UR · 마물 추적자 UR 중 고름) · UR4 · 전용 장비 모아 보기 |
| 시크릿 이벤트 | 힌트 바로 표시 · 이미 진행한 상호작용 힌트 표시 · 모든 힌트 보기 · 상호작용 단계 이동 |
| 조사물 | 조사물 · 보물상자 · 항아리 표시 · 남은 수 안내 팝업 |
| 스페셜 무한 뽑기 | 무한 뽑기 자동 다시 뽑기 + 멈출 조건 |
| 기타 설정 | 인트로 영상 끄기 · 타이틀 콜 끄기 · 캐릭터 그림 후처리 끄기 · 창 크기 · 비율 자유롭게 · 창모드 크기 변경 · 지도 넘기기 끝에서 처음으로 · 언어 |

**스페셜 무한 뽑기 — 자동 다시 뽑기** (기본 꺼짐)
- 스페셜 무한 뽑기 결과 화면에서, 정한 조건(5성 코스튬 N개 이상 · 지정 코스튬 최대 5개)이 나올 때까지 **무료 '다시 뽑기'만** 자동으로 반복하고, 조건이 맞으면 멈춥니다.
- **확정(유료 구매) 버튼은 절대 자동으로 누르지 않습니다.** 확정은 직접 하세요.
- 요청은 한 번에 하나만, 결과가 나온 뒤 간격(2 · 3초)을 두고 보냅니다. 한 번 시작에 최대 횟수(100 · 500 · 999회)가 있고, 서버 오류 · 응답 없음 · 화면 바뀜 · 직접 누름이 있으면 바로 멈춥니다.

**새 장비 자동 잠금**: 새로 얻은 장비 중 고른 종류를 게임의 잠금 기능으로 잠급니다(게임의 잠금 버튼과 같은 요청). 그 밖에 전투 · 보상 · 재화에 관한 요청은 보내지 않습니다.

### 필요한 것
- 브라운더스트2 PC 판
- **BepInEx 5.4.22 (Windows x64)** — [BepInEx 공식 릴리스 v5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 의 `BepInEx_x64_5.4.22.0.zip`
  - **BepInEx 6 이나 x86 판은 안 됩니다.** BepInEx 는 이 배포 zip 에 들어 있지 않습니다.

### 설치 — 처음 하는 분은 순서대로
1. **게임을 끕니다.**
2. **게임 폴더를 찾습니다.** `BrownDust II.exe` 파일이 있는 폴더입니다(게임 바로가기를 오른쪽 클릭 → '파일 위치 열기'로 찾을 수 있는 경우가 많습니다).
3. **BepInEx 를 설치합니다.** [BepInEx 5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 에서 `BepInEx_x64_5.4.22.0.zip` 을 받아 안의 내용 전부를 게임 폴더에 풉니다. 게임 폴더에 `BepInEx` 폴더와 `winhttp.dll` · `doorstop_config.ini` 가 생기면 맞습니다. 그다음 게임을 **한 번 켰다가 끕니다**(`BepInEx` 안에 `config` 등이 생깁니다).
   - 이미 BepInEx 5.4 를 쓰고 있다면 이 단계는 건너뜁니다.
4. **BD2MF 를 설치합니다.** [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) 의 `BD2MF_v….zip` 을 **같은 게임 폴더에** 풉니다. zip 맨 위가 `BepInEx` 폴더라서 게임의 `BepInEx` 폴더와 합쳐집니다. "덮어쓸까요?"라고 물으면 **예**를 누릅니다. `BepInEx\plugins\BD2MF\…` 가 생기면 맞습니다.
5. **게임을 켜고 F7** 을 누릅니다. **처음에는 모든 기능이 꺼져 있습니다 — F7 에서 필요한 것만 켜세요.**

> ⚠️ **압축 풀 때 주의:** 윈도우의 '압축 풀기'는 보통 zip 이름으로 폴더를 하나 더 만듭니다(예: `게임 폴더\BD2MF_v1.0.13\BepInEx`). 이렇게 되면 동작하지 않습니다. **풀 곳을 게임 폴더로 정확히 고르거나**, zip 을 열어 안의 내용을 게임 폴더로 끌어다 놓으세요. 게임 폴더 바로 아래에 `BepInEx` 폴더가 있어야 합니다.

> **BepInEx 설정:** zip 에는 F7 창이 열리도록 `HideManagerGameObject = true` 가 들어간 `BepInEx\config\BepInEx.cfg` 가 있어서 **기존 BepInEx 설정을 덮어씁니다.** 기존 설정을 지키려면 이 파일만 빼고 푼 뒤, 자기 `BepInEx.cfg` 의 `[Chainloader]` 칸에 `HideManagerGameObject = true` 를 넣으세요.

#### 다른 모드 플러그인을 쓰던 분
- **같은 기능을 하는 다른 플러그인은 지우세요.** 같이 쓰면 기능이 겹치거나 부딪칩니다. BepInEx 는 그대로 써도 됩니다.
- ⚠️ **그 플러그인을 지우기 전에, 안에 있는 `mods` 폴더(캐릭터 모드)를 먼저 `BepInEx\plugins\BD2MF\BD2ModFramework\mods` 로 옮기거나 복사해 두세요.** 플러그인 폴더를 통째로 지우면 모드까지 함께 지워져 **되살리기 어렵습니다.** (이 폴더가 아직 없으면 그 이름으로 만들면 됩니다.)
- 옮긴 뒤 F7 → 캐릭터 Mod → **캐릭터 Mod 활성화** 를 켭니다.


### 쓰는 법
- **F7** 로 설정 창을 열고 닫습니다. 왼쪽 메뉴에서 칸을 고르고, 카드마다 켜기 / 끄기를 고릅니다. '[재시작 필요]' 표시가 있는 것은 게임을 다시 켜야 적용됩니다.
- 문제가 생긴 기능, 게임 업데이트 뒤 점검 결과는 F7 → **알림** 에 나옵니다.
- 캐릭터 Mod 는 게임을 한 번 켜면 생기는 `BepInEx\plugins\BD2MF\BD2ModFramework\mods` 폴더에 넣습니다(모드는 이 배포에 들어 있지 않습니다).
- ⚠️ **음성 버전 주의:** 대사가 나오는 중(로비 대사 · 전투 · 인연 손님 에피소드 진행 중)에 음성 설정을 바꾸면 그 대사가 끊기거나 다음 장면부터 적용될 수 있어요. 되도록 로비나 메뉴 화면에서 바꾸세요.
- 💡 구글 플레이 게임즈 PC 판 팁(자원 아끼기 · 패치 날 켜기) → [TIPS_GooglePlayGames.md](TIPS_GooglePlayGames.md#한국어)

### 업데이트
- 새 zip 을 같은 방법으로 게임 폴더에 덮어 풀면 됩니다. 설정과 mods 폴더는 그대로 남습니다(`BepInEx.cfg` 와 조사물 기억 파일 `bd2sim.researchmarker.maps.txt` · `absent.txt` 는 다시 덮어씁니다).
- 게임 업데이트 직후에는 붙을 곳을 못 찾은 기능만 꺼지고 게임은 원래대로 돌아갑니다(F7 알림에 표시). 새 판을 기다려 주세요.

### 지우기
- `BepInEx\plugins\BD2MF` 폴더를 지웁니다.
- **완전히 지우려면** `BepInEx\config` 의 설정 파일 `bd2tools.manager.cfg` 와 `bd2sim.*`(조사물 기억 파일 포함)도 지웁니다. 남겨 두면 다시 설치했을 때 예전 설정이 그대로 쓰입니다.
- BepInEx 까지 지우려면 `BepInEx` 폴더와 게임 폴더의 `winhttp.dll` · `doorstop_config.ini` 를 지웁니다.

### 베타 · 알려진 문제
- **같은 기능을 하는 다른 플러그인과 같이 쓰지 마세요.** 같이 깔려 있으면 F7 알림에 경고가 뜹니다.
- 스페셜 무한 뽑기 자동은 새 기능입니다. 처음에는 화면을 지켜보면서 쓰세요. '연출 건너뛰기'를 끄면 게임 AUTO 가 꺼져 있을 때 60초 뒤 멈춥니다.
- F7 이 열리지 않으면 `BepInEx\config\BepInEx.cfg` 에 `HideManagerGameObject = true` 가 있는지 보세요.
- 게임 업데이트(보통 2주마다) 직후에는 일부 기능이 꺼질 수 있습니다.

### 문의
[GitHub Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues) 에 남겨 주세요. 게임 판, 어떤 상황이었는지, `BepInEx\LogOutput.log` 를 같이 올려 주시면 도움이 됩니다(올리기 전에 개인 정보가 없는지 확인해 주세요).

### 저작권
- **모드:** © 2026 Luvencia-dev — All rights reserved. **개인 사용만 · 재배포 · 수정 배포 · 판매 금지** · 링크 공유는 허용. 자세한 것은 [LICENSE](LICENSE).
- **게임:** Brown Dust 2(브라운더스트2)의 이름 · 그림 · 캐릭터 · 상표는 NEOWIZ / Gamfs 에 있습니다. 이 모드는 비공식이며 게임사와 관계가 없고, 배포 파일에 게임 그림 · 게임 파일이 들어 있지 않습니다.
- BepInEx · HarmonyX 는 들어 있지 않습니다(각자의 라이선스).

---

## English

> ⚠️ **This is a beta.** Features and screens may change, and things may break.

### What is it
A set of BepInEx 5 plugins for the **PC version** of Brown Dust 2. Press **F7** in game to open the settings window. The window is available in 한국어 · English · 日本語 · 繁體中文 and follows the game language (change it in Other Settings → Language).

### ⚠️ Disclaimer — read before use
**By installing or using this tool, you agree to everything below. If you do not agree, do not install it.**

**Responsibility**
- This is an **unofficial** tool made by an individual. It is not affiliated with, endorsed by or supported by the game's publisher or developer (**NEOWIZ** · **Gamfs**).
- The game's Terms of Service may prohibit third-party programs. **Using this may get your account sanctioned (warning, suspension, permanent ban, etc.).**
- **Any damage that occurs while you play because of this tool is entirely your own responsibility. The author accepts no liability of any kind and provides no compensation.** For example:
  - account sanctions or loss of your account
  - loss of, or unwanted changes to, game data such as items, currency, gear, costumes or progress (including when Auto-lock or Special Infinite Draw behaves differently than you intended)
  - missing or passing over a draw result you wanted
  - game crashes, freezes, errors or display problems, and malfunctions after game updates
  - problems with your computer, storage or other programs
  - any other direct, indirect or incidental damage
- **The only official download is this repository's Releases.** Files from anywhere else (re-uploaded or modified zips) may contain malware, and the author is not responsible for any damage they cause.
- **Mod files made by other people**, such as character mods, **are separate from this tool.** Responsibility for their content, rights and problems lies with their makers and users.
- Provided **"as is"**, without any warranty, express or implied (including working correctly, safety or fitness for a particular purpose).

**Updates · support**
- **Updates, support and distribution may stop at any time without notice, depending on the developer's circumstances.** Bug fixes, answers to questions and support for future game updates are not promised.
- A game update may stop part or all of this tool from working at any time.

**Relationship with the game company · privacy**
- As a rule, this tool does not include features that affect battle results, rewards, currency, rates or competition with other players (Infinite Draw only presses the free "Redraw" and does not change any rates). Whether to sanction is still up to the game company, so the disclaimer above still applies.
- If the game's Terms or notices prohibit programs like this one, please stop using it accordingly.
- **If the game company asks, features may be removed or distribution may be stopped.**
- This tool sends no information to the author or to any outside server and collects no personal data. The only requests to the game server are the game's own features called as they are (locking new gear, Infinite Draw redraw).

**Other**
- This disclaimer applies to the fullest extent permitted by applicable law.
- This text may change without notice; the latest README in this repository applies. If translations differ, the Korean text prevails.

### Features
| F7 menu | Features |
|---|---|
| Character Mod | Enable character mods (+ broken mod check) · Reload character mods |
| Image Version | Original images — per costume: Default · V2 · V3 · Modified |
| Voice Version | Character lines · Fated Guest stories · Voice per character |
| Gear | Auto-lock new gear (choose from Regular ★4 UR · Exclusive UR · Fiend Hunter UR) · UR4 · Exclusive gear filter |
| Secret Event | Show hints immediately · Show hints for interactions already done · Show all hints · Interaction stage jump |
| Investigation Items | Show investigation items · treasure chests · jars · Remaining count popup |
| Special Infinite Draw | Infinite Draw auto redraw + stop conditions |
| Other Settings | Turn off intro video · Turn off title call · Turn off character art post-processing · Free window size · aspect ratio · Windowed-mode size · Map paging wraps around · Language |

**Special Infinite Draw — auto redraw** (off by default)
- On the Special Infinite Draw result screen, it repeats **only the free "Redraw"** until your conditions are met (at least N ★5 costumes · up to 5 chosen costumes), then stops.
- **It never presses the Confirm (paid purchase) button.** Confirm it yourself.
- One request at a time, with an interval (2 · 3 s) after each result. Each start has a maximum count (100 · 500 · 999). It stops at once on a server error, no response, a screen change or if you tap the screen yourself.

**Auto-lock new gear**: locks the gear types you choose with the game's own lock feature (the same request as the game's lock button). No requests about battles, rewards or currency are sent.

### Requirements
- Brown Dust 2, PC version
- **BepInEx 5.4.22 (Windows x64)** — `BepInEx_x64_5.4.22.0.zip` from the [official BepInEx release v5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22)
  - **BepInEx 6 or the x86 build will not work.** BepInEx is not included in our zip.

### Install — first time? follow these steps in order
1. **Close the game.**
2. **Find the game folder** — the folder that contains `BrownDust II.exe` (you can often find it by right-clicking the game shortcut → "Open file location").
3. **Install BepInEx.** Download `BepInEx_x64_5.4.22.0.zip` from [BepInEx 5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) and extract everything in it into the game folder. You should now see a `BepInEx` folder plus `winhttp.dll` and `doorstop_config.ini` in the game folder. Then **start the game once and close it** (this creates `config` and other folders inside `BepInEx`).
   - If you already use BepInEx 5.4, skip this step.
4. **Install BD2MF.** Extract `BD2MF_v….zip` from [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) into **the same game folder**. Its top folder is `BepInEx`, so it merges into the game's `BepInEx` folder. If asked whether to overwrite, choose **Yes**. You should get `BepInEx\plugins\BD2MF\…`.
5. **Start the game and press F7.** **All features are off at first — turn on only the ones you need in F7.**

> ⚠️ **When extracting:** Windows "Extract All" usually creates an extra folder named after the zip (e.g. `game folder\BD2MF_v1.0.13\BepInEx`). That will not work. **Choose the game folder itself as the destination**, or open the zip and drag its contents into the game folder. The `BepInEx` folder must be directly inside the game folder.

> **BepInEx settings:** The zip contains `BepInEx\config\BepInEx.cfg` with `HideManagerGameObject = true` (needed for the F7 window), so it **overwrites your BepInEx settings.** To keep yours, skip that one file and add `HideManagerGameObject = true` under `[Chainloader]` in your own `BepInEx.cfg`.

#### If you used another mod plugin before
- **Remove other plugins that do the same things.** Using them together can make features overlap or conflict. You can keep using BepInEx itself.
- ⚠️ **Before removing that plugin, move or copy its `mods` folder (your character mods) to `BepInEx\plugins\BD2MF\BD2ModFramework\mods` first.** If you delete the plugin folder as a whole, your mods are deleted with it and are **hard to recover.** (If this folder does not exist yet, just create it with that name.)
- After moving them, turn on F7 → Character Mod → **Enable character mods**.


### How to use
- **F7** opens and closes the settings window. Pick a tab on the left and turn each card on or off. Items marked "[Restart needed]" apply after restarting the game.
- Features that ran into problems and the check after a game update are shown in F7 → **Notices**.
- Put character mods in `BepInEx\plugins\BD2MF\BD2ModFramework\mods`, which is created when you start the game once (no mods are included).
- ⚠️ **Voice Version note:** If you change voice settings while a line is playing (lobby lines, battle, or during a Fated Guest episode), that line may cut off or the change may only apply from the next scene. Change them in the lobby or a menu screen when you can.
- 💡 Google Play Games (PC) tips (saving resources · patch day) → [TIPS_GooglePlayGames.md](TIPS_GooglePlayGames.md#english)

### Update
- Extract the new zip over the game folder the same way. Your settings and mods folder are kept (`BepInEx.cfg` and the investigation-item memory files `bd2sim.researchmarker.maps.txt` · `absent.txt` are overwritten again).
- Right after a game update, only the features that can no longer find their place are turned off and the game runs normally (shown in F7 Notices). Please wait for a new version.

### Uninstall
- Delete the `BepInEx\plugins\BD2MF` folder.
- **To remove it completely**, also delete the settings files `bd2tools.manager.cfg` and `bd2sim.*` (including the investigation-item memory files) in `BepInEx\config`. If you keep them, your old settings are used again when you reinstall.
- To remove BepInEx as well, delete the `BepInEx` folder and `winhttp.dll` · `doorstop_config.ini` in the game folder.

### Beta · known issues
- **Do not use this together with other plugins that do the same things.** If one is installed, a warning appears in F7 Notices.
- Infinite Draw auto redraw is new. Watch the screen the first few times. If "Skip animations" is off and the game's AUTO is off, it stops after 60 s.
- If F7 does not open, check that `BepInEx\config\BepInEx.cfg` has `HideManagerGameObject = true`.
- Right after a game update (usually every two weeks) some features may be turned off.

### Contact
Please use [GitHub Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues). The game version, what happened and `BepInEx\LogOutput.log` help a lot (check it for personal information before posting).

### Copyright
- **Mod:** © 2026 Luvencia-dev — All rights reserved. **Personal use only · no redistribution · no distribution of modified versions · no selling** · sharing the link is allowed. See [LICENSE](LICENSE).
- **Game:** The name, artwork, characters and trademarks of Brown Dust 2 belong to NEOWIZ / Gamfs. This mod is unofficial and not affiliated with them, and the download contains no game artwork or game files.
- BepInEx and HarmonyX are not included (each under its own license).

---

## 日本語

> ⚠️ **ベータ版です。** 機能や画面が変わることがあり、問題が起きることがあります。

### これは何か
ブラウンダスト2 **PC版** 用の BepInEx 5 プラグイン集です。ゲーム内で **F7** を押すと設定ウィンドウが開きます。設定ウィンドウは 한국어 · English · 日本語 · 繁體中文 に対応し、ゲームの言語に合わせます(その他の設定 → 言語 で変更可)。

### ⚠️ 免責 — 使用前に必ずお読みください
**このツールをインストールまたは使用した時点で、以下のすべてに同意したものとみなします。同意しない場合はインストールしないでください。**

**責任**
- 個人が作った **非公式** ツールです。ゲーム会社(**NEOWIZ** · **Gamfs**)とは関係がなく、承認・サポートも受けていません。
- ゲームの利用規約は外部プログラムの使用を禁止している場合があります。**使用するとアカウントが制裁(警告 · 停止 · 永久停止など)を受ける可能性があります。**
- **プレイ中にこのツールが原因で生じたすべての損害は、完全に利用者の責任です。作者は一切の責任を負わず、いかなる補償も行いません。** 例:
  - アカウントの制裁 · アカウントの喪失
  - アイテム · 通貨 · 装備 · コスチューム · 進行状況などゲームデータの損失や意図しない変更(自動ロック · スペシャル無限ガチャなどが意図と違う動作をした場合を含む)
  - 欲しかったガチャ結果を逃した · 通り過ぎたこと
  - ゲームの強制終了 · フリーズ · エラー · 表示の異常、ゲームアップデート後の誤作動
  - PC · ストレージ · 他のプログラムの問題
  - その他の直接的 · 間接的 · 付随的なすべての損害
- **公式の配布先はこのリポジトリの Releases だけです。** 他の場所で入手したファイル(再アップロードされた zip · 改変版)にはマルウェアが含まれている可能性があり、それによる損害も責任を負いません。
- キャラクターModなど **他の人が作ったModファイルはこのツールとは別物** です。その内容 · 権利 · 問題の責任は、Modの作者と利用者にあります。
- **現状のまま** 提供され、明示 · 黙示を問わずいかなる保証(正常な動作 · 安全性 · 特定目的への適合性など)もありません。

**アップデート · サポート**
- **開発者の事情により、アップデート · サポート · 配布はいつでも予告なく終了することがあります。** バグ修正 · 問い合わせへの回答 · 今後のゲームアップデートへの対応も約束しません。
- ゲームのアップデートにより、このツールの一部または全部がいつでも動かなくなることがあります。

**ゲーム会社との関係 · 個人情報**
- このツールは、バトル結果 · 報酬 · 通貨 · 確率や、他のユーザーとの競争に影響する機能を入れないことを原則としています(無限ガチャも無料の「引き直し」だけを押し、確率は変えません)。それでも制裁するかどうかはゲーム会社が決めるため、上記の免責はそのまま適用されます。
- ゲームの規約 · お知らせがこのようなプログラムの使用を禁止した場合は、それに従って使用を中止してください。
- **ゲーム会社から要請があった場合、該当する機能を削除したり、配布を中止したりすることがあります。**
- このツールは作者や外部サーバーにいかなる情報も送らず、個人情報も収集しません。ゲームサーバーへのリクエストは、ゲーム自体の機能(新しい装備のロック · 無限ガチャの引き直し)をそのまま呼び出すものだけです。

**その他**
- この免責は、適用される法律が認める最大の範囲で適用されます。
- この内容は予告なく変更されることがあり、このリポジトリの最新の README が基準です。翻訳の間に違いがある場合は韓国語版が優先されます。

### 機能
| F7 メニュー | 機能 |
|---|---|
| キャラクターMod | キャラクターModを有効化(+ 壊れたModのチェック)· キャラクターModを再読み込み |
| 画像バージョン | オリジナル画像を適用 — コスチュームごとに 標準 · V2 · V3 · 修正版 から選択 |
| 音声バージョン | キャラクターのセリフ · 縁のお客様ストーリー · キャラクター別の音声 |
| 装備 | 新しい装備を自動ロック(一般 ★4 UR · 専用 UR · モンスターチェイサー UR から選択)· UR4 · 専用装備だけ表示 |
| シークレットイベント | ヒントをすぐ表示 · 進行済みのインタラクションもヒント表示 · すべてのヒントを表示 · インタラクション段階移動 |
| 調査物 | 調査物 · 宝箱 · 壺を表示 · 残り数ポップアップ |
| スペシャル無限ガチャ | 無限ガチャ自動引き直し + 停止条件 |
| その他の設定 | イントロ映像をオフ · タイトルコールをオフ · キャラクターイラストのポストエフェクトをオフ · ウィンドウサイズ・比率を自由に · ウィンドウサイズ切替 · マップ切り替えを最後から最初へ · 言語 |

**スペシャル無限ガチャ — 自動引き直し**(初期設定はオフ)
- スペシャル無限ガチャの結果画面で、設定した条件(★5コスチューム N個以上 · 指定コスチューム最大5つ)が出るまで **無料の「引き直し」だけ** を自動で繰り返し、条件を満たすと止まります。
- **確定(有料購入)ボタンは絶対に自動で押しません。** 確定はご自身で行ってください。
- リクエストは一度に一つだけで、結果が出たあと間隔(2 · 3秒)を空けて送ります。1回の開始ごとに最大回数(100 · 500 · 999回)があり、サーバーエラー · 応答なし · 画面の切り替わり · 自分で画面を押した場合はすぐ止まります。

**新しい装備を自動ロック**: 新しく手に入れた装備のうち選んだ種類を、ゲームのロック機能でロックします(ゲームのロックボタンと同じリクエスト)。バトル · 報酬 · 通貨に関するリクエストは送りません。

### 必要なもの
- ブラウンダスト2 PC版
- **BepInEx 5.4.22 (Windows x64)** — [BepInEx 公式リリース v5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) の `BepInEx_x64_5.4.22.0.zip`
  - **BepInEx 6 や x86 版では動きません。** BepInEx はこの zip に含まれていません。

### インストール — 初めての方は順番どおりに
1. **ゲームを終了します。**
2. **ゲームフォルダーを探します。** `BrownDust II.exe` があるフォルダーです(ゲームのショートカットを右クリック →「ファイルの場所を開く」で見つかることが多いです)。
3. **BepInEx をインストールします。** [BepInEx 5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) から `BepInEx_x64_5.4.22.0.zip` をダウンロードし、中身をすべてゲームフォルダーに展開します。ゲームフォルダーに `BepInEx` フォルダーと `winhttp.dll` · `doorstop_config.ini` ができれば正しいです。そのあとゲームを **一度起動して終了** します(`BepInEx` の中に `config` などができます)。
   - すでに BepInEx 5.4 を使っている場合、この手順は飛ばします。
4. **BD2MF をインストールします。** [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) の `BD2MF_v….zip` を **同じゲームフォルダー** に展開します。zip の一番上が `BepInEx` フォルダーなので、ゲームの `BepInEx` フォルダーに合わさります。上書きするか聞かれたら **はい** を選びます。`BepInEx\plugins\BD2MF\…` ができれば正しいです。
5. **ゲームを起動して F7** を押します。**最初はすべての機能がオフです — F7 で必要なものだけオンにしてください。**

> ⚠️ **展開するときの注意:** Windows の「すべて展開」は、ふつう zip の名前のフォルダーをもう一つ作ります(例: `ゲームフォルダー\BD2MF_v1.0.13\BepInEx`)。これでは動きません。**展開先をゲームフォルダーそのものに指定する** か、zip を開いて中身をゲームフォルダーにドラッグしてください。ゲームフォルダーのすぐ下に `BepInEx` フォルダーがある必要があります。

> **BepInEx の設定:** zip には F7 ウィンドウを開くための `HideManagerGameObject = true` が入った `BepInEx\config\BepInEx.cfg` があり、**既存の BepInEx 設定を上書きします。** 既存の設定を残したい場合はこのファイルだけ除いて展開し、ご自分の `BepInEx.cfg` の `[Chainloader]` に `HideManagerGameObject = true` を追加してください。

#### 他のModプラグインを使っていた方
- **同じ機能を持つ他のプラグインは削除してください。** 一緒に使うと機能が重なったりぶつかったりします。BepInEx はそのまま使えます。
- ⚠️ **そのプラグインを削除する前に、中にある `mods` フォルダー(キャラクターMod)を先に `BepInEx\plugins\BD2MF\BD2ModFramework\mods` へ移動またはコピーしてください。** プラグインのフォルダーを丸ごと削除すると Mod も一緒に消え、**元に戻すのは困難です。**(このフォルダーがまだない場合は、その名前で作れば大丈夫です。)
- 移動したあと、F7 → キャラクターMod → **キャラクターModを有効化** をオンにします。


### 使い方
- **F7** で設定ウィンドウを開閉します。左のメニューで項目を選び、カードごとにオン / オフを選びます。「[再起動が必要]」と表示されたものはゲームの再起動後に反映されます。
- 問題が起きた機能やゲームアップデート後の点検結果は F7 → **通知** に表示されます。
- キャラクターModは、ゲームを一度起動すると作られる `BepInEx\plugins\BD2MF\BD2ModFramework\mods` に入れます(Modはこの配布物に含まれていません)。
- ⚠️ **音声バージョンの注意:** セリフの再生中(ロビーのセリフ · バトル · 縁のお客様のエピソード進行中)に音声の設定を変えると、そのセリフが途切れたり、次の場面から反映されたりすることがあります。できるだけロビーやメニュー画面で変えてください。
- 💡 Google Play Games(PC)版のヒント(リソースの節約 · パッチの日)→ [TIPS_GooglePlayGames.md](TIPS_GooglePlayGames.md#日本語)

### アップデート
- 新しい zip を同じ方法でゲームフォルダーに上書き展開します。設定と mods フォルダーは残ります(`BepInEx.cfg` と調査物の記憶ファイル `bd2sim.researchmarker.maps.txt` · `absent.txt` は再び上書きされます)。
- ゲームのアップデート直後は、対応箇所が見つからない機能だけがオフになり、ゲームは通常どおり動きます(F7 の通知に表示)。新しい版をお待ちください。

### アンインストール
- `BepInEx\plugins\BD2MF` フォルダーを削除します。
- **完全に消すには**、`BepInEx\config` の設定ファイル `bd2tools.manager.cfg` と `bd2sim.*`(調査物の記憶ファイルを含む)も削除します。残しておくと、再インストールしたときに以前の設定がそのまま使われます。
- BepInEx ごと消す場合は、`BepInEx` フォルダーとゲームフォルダーの `winhttp.dll` · `doorstop_config.ini` を削除します。

### ベータ · 既知の問題
- **同じ機能を持つ他のプラグインと一緒に使わないでください。** 一緒に入っていると F7 の通知に警告が出ます。
- スペシャル無限ガチャの自動引き直しは新しい機能です。最初は画面を見ながら使ってください。「演出をスキップ」をオフにすると、ゲームの AUTO がオフのとき60秒後に止まります。
- F7 が開かない場合は、`BepInEx\config\BepInEx.cfg` に `HideManagerGameObject = true` があるか確認してください。
- ゲームのアップデート(通常2週間ごと)直後は、一部の機能がオフになることがあります。

### お問い合わせ
[GitHub Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues) にお願いします。ゲームのバージョン、どんな状況だったか、`BepInEx\LogOutput.log` を添えていただけると助かります(投稿前に個人情報が含まれていないか確認してください)。

### 著作権
- **Mod:** © 2026 Luvencia-dev — All rights reserved. **個人使用のみ · 再配布 · 改変版の配布 · 販売は禁止** · リンクの共有は可。詳しくは [LICENSE](LICENSE)。
- **ゲーム:** Brown Dust 2(ブラウンダスト2)の名称 · イラスト · キャラクター · 商標は NEOWIZ / Gamfs に帰属します。このModは非公式でゲーム会社とは関係がなく、配布ファイルにゲームのイラスト · ゲームファイルは含まれていません。
- BepInEx · HarmonyX は含まれていません(それぞれのライセンス)。

---

## 繁體中文

> ⚠️ **這是測試版(Beta)。** 功能與畫面可能變更,也可能發生問題。

### 這是什麼
棕色塵埃2 **PC 版** 用的 BepInEx 5 插件組。在遊戲中按 **F7** 會開啟設定視窗。設定視窗支援 한국어 · English · 日本語 · 繁體中文,並依照遊戲語言顯示(可在 其他設定 → 語言 更改)。

### ⚠️ 免責聲明 — 使用前請務必閱讀
**安裝或使用本工具,即視為同意以下全部內容。若不同意,請勿安裝。**

**責任**
- 這是個人製作的 **非官方** 工具,與遊戲公司(**NEOWIZ** · **Gamfs**)無關,未經其認可或支援。
- 遊戲使用條款可能禁止使用外部程式。**使用本工具可能導致帳號受到處分(警告 · 停權 · 永久停權等)。**
- **遊玩期間因本工具而產生的一切損害,完全由使用者自行負責。作者不負任何責任,也不提供任何補償。** 例如:
  - 帳號處分 · 帳號遺失
  - 道具 · 貨幣 · 裝備 · 服裝 · 進度等遊戲資料的遺失或非預期的變更(包括自動鎖定 · 特別無限抽抽樂等未依意圖運作的情況)
  - 錯過或略過想要的抽卡結果
  - 遊戲閃退 · 卡住 · 錯誤 · 畫面異常,以及遊戲更新後的誤動作
  - 電腦 · 儲存裝置 · 其他程式的問題
  - 其他一切直接 · 間接 · 附帶的損害
- **唯一的官方發布處是本儲存庫的 Releases。** 從其他地方取得的檔案(重新上傳的 zip · 修改版)可能含有惡意程式,因此造成的損害作者也不負責。
- 角色Mod 等 **他人製作的 Mod 檔案與本工具無關**。其內容 · 權利 · 問題的責任屬於 Mod 製作者與使用者。
- 以 **現況** 提供,不附任何明示或默示的保證(包括正常運作 · 安全性 · 特定用途的適用性等)。

**更新 · 支援**
- **視開發者的情況,更新 · 支援 · 發布可能隨時在不另行通知的情況下中止。** 也不保證修正錯誤 · 回覆詢問 · 因應今後的遊戲更新。
- 遊戲更新可能隨時導致本工具部分或全部無法運作。

**與遊戲公司的關係 · 個人資料**
- 本工具以不加入影響戰鬥結果 · 獎勵 · 貨幣 · 機率或與其他玩家競爭的功能為原則(無限抽抽樂也只會按免費的「重抽」,不會改變機率)。但是否處分仍由遊戲公司決定,因此上述免責聲明照樣適用。
- 若遊戲的條款 · 公告禁止使用此類程式,請依其規定停止使用。
- **若遊戲公司提出要求,可能會移除相關功能或停止發布。**
- 本工具不會向作者或任何外部伺服器傳送任何資訊,也不收集個人資料。送往遊戲伺服器的請求,僅限於直接呼叫遊戲本身的功能(鎖定新裝備 · 無限抽抽樂的重抽)。

**其他**
- 本免責聲明在適用法律允許的最大範圍內適用。
- 本內容可能不另行通知而變更,以本儲存庫最新的 README 為準。各語言版本若有差異,以韓文版為準。

### 功能
| F7 選單 | 功能 |
|---|---|
| 角色Mod | 啟用角色Mod(+ 損壞Mod檢查)· 重新載入角色Mod |
| 圖片版本 | 套用原始圖片 — 每件服裝可選 預設 · V2 · V3 · 修改版 |
| 語音版本 | 角色台詞 · 緣分客人故事 · 依角色語音 |
| 裝備 | 自動鎖定新裝備(可選一般 ★4 UR · 專用 UR · 魔獸追蹤者 UR)· 只看UR4 · 專用裝備 |
| 私密時刻 | 立即顯示提示 · 已進行過的互動也顯示提示 · 顯示所有提示 · 互動階段跳轉 |
| 調查物 | 顯示調查物 · 寶箱 · 甕 · 剩餘數量彈窗 |
| 特別無限抽抽樂 | 無限抽抽樂自動重抽 + 停止條件 |
| 其他設定 | 關閉開場影片 · 關閉標題語音 · 關閉角色圖片後製效果 · 自由調整視窗大小・比例 · 視窗模式大小 · 地圖翻頁循環 · 語言 |

**特別無限抽抽樂 — 自動重抽**(預設關閉)
- 在特別無限抽抽樂的結果畫面,**只會自動重複免費的「重抽」**,直到出現設定的條件(5★服裝 N 件以上 · 最多 5 件指定服裝)為止,符合條件就停止。
- **絕對不會自動按下確定(付費購買)按鈕。** 請自行確定。
- 一次只送一個請求,每次結果出現後間隔(2 · 3 秒)再送。每次開始都有最多次數(100 · 500 · 999 次),遇到伺服器錯誤 · 無回應 · 畫面切換 · 自己點擊畫面時會立刻停止。

**自動鎖定新裝備**:用遊戲本身的鎖定功能鎖住新取得裝備中所選的種類(與遊戲鎖定按鈕相同的請求)。不會送出任何關於戰鬥 · 獎勵 · 貨幣的請求。

### 需要的東西
- 棕色塵埃2 PC 版
- **BepInEx 5.4.22 (Windows x64)** — [BepInEx 官方發行版 v5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 的 `BepInEx_x64_5.4.22.0.zip`
  - **BepInEx 6 或 x86 版無法使用。** 本 zip 不含 BepInEx。

### 安裝 — 第一次安裝請依序進行
1. **關閉遊戲。**
2. **找到遊戲資料夾。** 也就是 `BrownDust II.exe` 所在的資料夾(通常可在遊戲捷徑上按右鍵 →「開啟檔案位置」找到)。
3. **安裝 BepInEx。** 從 [BepInEx 5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 下載 `BepInEx_x64_5.4.22.0.zip`,把裡面的內容全部解壓縮到遊戲資料夾。遊戲資料夾中出現 `BepInEx` 資料夾以及 `winhttp.dll` · `doorstop_config.ini` 就正確。接著 **啟動遊戲一次再關閉**(`BepInEx` 裡會產生 `config` 等資料夾)。
   - 若已經在使用 BepInEx 5.4,可跳過此步驟。
4. **安裝 BD2MF。** 將 [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) 的 `BD2MF_v….zip` 解壓縮到 **同一個遊戲資料夾**。zip 最上層是 `BepInEx` 資料夾,會與遊戲的 `BepInEx` 資料夾合併。若詢問是否覆蓋,請選 **是**。出現 `BepInEx\plugins\BD2MF\…` 就正確。
5. **啟動遊戲並按 F7。** **一開始所有功能都是關閉的 — 請在 F7 中只開啟需要的功能。**

> ⚠️ **解壓縮時請注意:** Windows 的「全部解壓縮」通常會以 zip 名稱多建一層資料夾(例如 `遊戲資料夾\BD2MF_v1.0.13\BepInEx`)。這樣將無法運作。**請把解壓縮位置準確指定為遊戲資料夾**,或打開 zip 把裡面的內容拖曳到遊戲資料夾。遊戲資料夾底下必須直接有 `BepInEx` 資料夾。

> **BepInEx 設定:** zip 內含開啟 F7 視窗所需、寫有 `HideManagerGameObject = true` 的 `BepInEx\config\BepInEx.cfg`,**會覆蓋現有的 BepInEx 設定。** 若要保留原設定,請只略過這個檔案解壓縮,並在自己的 `BepInEx.cfg` 的 `[Chainloader]` 加入 `HideManagerGameObject = true`。

#### 之前使用其他 Mod 插件的人
- **請刪除具有相同功能的其他插件。** 一起使用可能會造成功能重複或衝突。BepInEx 本身可以繼續使用。
- ⚠️ **刪除該插件之前,請先把裡面的 `mods` 資料夾(角色Mod)移動或複製到 `BepInEx\plugins\BD2MF\BD2ModFramework\mods`。** 若把插件資料夾整個刪除,Mod 也會一起被刪除,**很難復原。**(若此資料夾還不存在,用這個名稱建立即可。)
- 移動之後,在 F7 → 角色Mod → 開啟 **啟用角色Mod**。


### 使用方法
- 用 **F7** 開關設定視窗。在左側選單選擇分類,每張卡片可選擇開啟 / 關閉。標示「[需重新啟動]」的項目要重新啟動遊戲後才會生效。
- 發生問題的功能與遊戲更新後的檢查結果會顯示在 F7 → **通知**。
- 角色Mod 放進啟動一次遊戲後產生的 `BepInEx\plugins\BD2MF\BD2ModFramework\mods` 資料夾(本發布不含任何 Mod)。
- ⚠️ **語音版本注意:** 在台詞播放中(大廳台詞 · 戰鬥 · 緣分客人劇情進行中)變更語音設定,該句台詞可能會中斷,或從下一個場景才開始套用。請盡量在大廳或選單畫面變更。
- 💡 Google Play 遊戲(PC)版小技巧(節省資源 · 更新日)→ [TIPS_GooglePlayGames.md](TIPS_GooglePlayGames.md#繁體中文)

### 更新
- 用同樣方法把新的 zip 覆蓋解壓縮到遊戲資料夾即可。設定與 mods 資料夾會保留(`BepInEx.cfg` 與調查物記憶檔 `bd2sim.researchmarker.maps.txt` · `absent.txt` 會再次被覆蓋)。
- 遊戲更新後,只有找不到對應位置的功能會關閉,遊戲照常運作(顯示在 F7 通知)。請等待新版本。

### 移除
- 刪除 `BepInEx\plugins\BD2MF` 資料夾。
- **若要完全移除**,也請刪除 `BepInEx\config` 中的設定檔 `bd2tools.manager.cfg` 與 `bd2sim.*`(包含調查物記憶檔)。若保留,重新安裝時會沿用以前的設定。
- 若要連 BepInEx 一起移除,請刪除 `BepInEx` 資料夾與遊戲資料夾中的 `winhttp.dll` · `doorstop_config.ini`。

### 測試版 · 已知問題
- **請勿與具有相同功能的其他插件一起使用。** 若同時安裝,F7 通知會顯示警告。
- 特別無限抽抽樂自動重抽是新功能。剛開始請一邊看著畫面一邊使用。若關閉「跳過演出」且遊戲的 AUTO 為關閉,60 秒後會停止。
- 若 F7 打不開,請確認 `BepInEx\config\BepInEx.cfg` 中有 `HideManagerGameObject = true`。
- 遊戲更新(通常每兩週一次)後,部分功能可能會關閉。

### 聯絡
請使用 [GitHub Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues)。附上遊戲版本、發生了什麼情況以及 `BepInEx\LogOutput.log` 會很有幫助(上傳前請確認不含個人資訊)。

### 著作權
- **Mod:** © 2026 Luvencia-dev — All rights reserved. **僅限個人使用 · 禁止再發布 · 禁止發布修改版 · 禁止販售** · 可分享連結。詳見 [LICENSE](LICENSE)。
- **遊戲:** Brown Dust 2(棕色塵埃2)的名稱 · 圖片 · 角色 · 商標屬於 NEOWIZ / Gamfs。本Mod為非官方製作,與遊戲公司無關,發布檔案中不含遊戲圖片 · 遊戲檔案。
- 不含 BepInEx · HarmonyX(各自適用其授權)。
