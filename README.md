# BD2 Mod Framework (Beta)

<p align="center">
  <strong><a href="#한국어">한국어</a></strong> ·
  <strong><a href="#english">English</a></strong> ·
  <strong><a href="#日本語">日本語</a></strong> ·
  <strong><a href="#繁體中文">繁體中文</a></strong>
</p>

<p align="center">
  <a href="https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest"><strong>Download Latest Version</strong></a>
</p>

---

## 한국어

브라운더스트2 **PC 판**용 BepInEx 5 플러그인 모음입니다.\
게임에서 **F7** 을 누르면 설정 창이 열립니다(한국어 · English · 日本語 · 繁體中文).  
비공식 팬 메이드 도구이며 게임사와 관계가 없습니다.\
설치하면 아래 [안내 · 면책](#disclaimer-ko)에 동의한 것으로 봅니다.

**최근 변경** — [자세히](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)
- **v1.0.21:** 12월 31일 업데이트 대응 · 일부 기능 개선 · 버그 수정과 최적화 작업 진행

### 주요 기능

| F7 메뉴 | 기능 |
|---|---|
| **캐릭터 모드** | 캐릭터 모드 적용 · 새로고침 · 깨진 모드 점검 |
| **이미지 버전** | 코스튬별 `기본` · `V2` · `V3` · `수정본` 선택 (`V3` 가 있으면 처음 값은 `V3`) |
| **음성 버전** | 캐릭터 대사 · 인연 손님 스토리 · 글루링 · 시크릿 이벤트 일본어 새 성우 · 캐릭터별 음성 |
| **장비** | UR4 · 전용 장비 모아 보기 |
| **시크릿 이벤트** | 힌트 바로 표시 · 모든 힌트 보기 · 상호작용 단계 이동 |
| **조사물** | 조사물 · 보물상자 · 항아리 위치 표시 · 남은 수 안내 |
| **편의성** | 판매 시세표(보유한 아이템만 보기 · 최고가 상점으로 이동) · 추천 요리 표시 · 지도 넘기기 끝에서 처음으로 |
| **기타 설정** | 인트로 영상 · 타이틀 콜 · 캐릭터 그림 후처리 끄기 · 창 크기 조절 · 언어 |

### 설치
1. 게임을 완전히 끕니다.
2. [BepInEx 5.4.22 (Windows x64)](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 의 `BepInEx_x64_5.4.22.0.zip` 을 게임 폴더(`BrownDust II.exe` 가 있는 곳)에 풀고, 게임을 한 번 켰다 끕니다.\
   *(이미 BepInEx 5.4.x x64 가 있으면 건너뜀)*
3. [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) 에서 `BD2MF_v….zip` 을 받아 **같은 게임 폴더에 바로** 풉니다.\
   덮어쓸지 물으면 **예**.
4. `게임 폴더\BepInEx\plugins\BD2MF` 가 생겼는지 봅니다.\
   *(zip 이름 폴더가 한 겹 더 생겼다면 그 안의 `BepInEx` 를 게임 폴더로 옮겨 주세요)*
5. 게임을 켜고 **F7** 을 누릅니다.

**처음에는 모든 기능이 꺼져 있습니다.**\
F7 에서 필요한 것만 켜 주세요.

**캐릭터 모드 넣는 곳:** `BepInEx\plugins\BD2MF\BD2ModFramework\mods`\
폴더가 없으면 만들고, 그 안에 모드 폴더를 넣어 주세요.

**다른 모드 플러그인을 쓰던 분:** 같은 기능의 플러그인은 지워 주세요.\
지우기 **전에** 그 안의 `mods` 폴더(캐릭터 모드)를 위 경로로 옮겨 두세요. 폴더째 지우면 모드도 함께 지워집니다.

### 업데이트 · 제거
- **업데이트:** 새 zip 을 같은 방법으로 덮어 풀면 됩니다.\
  설정과 `mods` 폴더는 그대로입니다(zip 의 `BepInEx\config\BepInEx.cfg` 는 새 파일로 바뀝니다).\
  게임 업데이트 뒤 맞지 않는 곳이 발견된 기능은 스스로 꺼지고 **F7 → 알림**에 표시됩니다.
- **제거:** `BepInEx\plugins\BD2MF` 폴더를 지웁니다.\
  그 안의 `mods` 폴더(캐릭터 모드)도 함께 지워지니, 남기려면 먼저 다른 곳으로 옮겨 두세요.\
  설정까지 지우려면 `BepInEx\config` 의 `bd2tools.manager.cfg` 와 `bd2sim.*` 도 지웁니다.

### 문의
- 질문 · 제안은 [Discussions](https://github.com/Luvencia-dev/BD2-Mod-Framework/discussions), 버그는 [Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues) 에 남겨 주세요.\
  게임 버전 · 상황 · `BepInEx\LogOutput.log` 를 함께 주시면 도움이 됩니다(올리기 전에 로그에 `C:\Users\이름` 같은 경로가 있으면 지워 주세요).
- F7 이 열리지 않으면 `BepInEx\config\BepInEx.cfg` 에 `HideManagerGameObject = true` 가 있는지, F7 키를 먼저 쓰는 다른 프로그램(녹화 · 오버레이 등)이 없는지 확인해 주세요.

<a id="disclaimer-ko"></a>
### 안내 · 면책

설치하거나 사용하면 아래 내용에 동의한 것으로 봅니다.
- 개인이 만든 **비공식 팬 메이드 도구**(베타)입니다.\
  게임사(**NEOWIZ · GAMFSN**)와 관계가 없고 승인 · 지원을 받지 않습니다.
- 외부 도구라 게임 이용약관과 맞지 않을 수 있으니, 사용은 본인 판단으로 해 주세요.\
  게임사의 요청이 있으면 기능을 빼거나 배포를 멈출 수 있습니다.
- **이 도구로 생긴 문제는 제작자가 책임지거나 보상하지 않습니다.**\
  있는 그대로(AS IS) 제공되며 어떤 보증도 하지 않습니다.
- 업데이트 · 지원 · 배포는 개발자 사정에 따라 예고 없이 멈출 수 있습니다.
- 공식 배포처는 이 저장소의 Releases 하나뿐입니다.\
  다른 곳에 올라온 파일은 변조되었을 수 있습니다.
- 다른 사람이 만든 모드 파일의 내용과 권리는 그 제작자에게 있습니다.
- 이 안내는 예고 없이 바뀔 수 있으며, 이 저장소의 최신 README 를 기준으로 합니다(번역이 다르면 한국어 우선).

**저작권:** © 2026 Luvencia-dev — 개인 · 비상업적 사용만 허용, 재배포 · 수정판 배포 · 판매 금지([LICENSE](LICENSE)).\
Brown Dust 2 의 모든 권리는 **NEOWIZ / GAMFSN** 에 있으며, 배포 파일에 게임 파일과 BepInEx 본체는 들어 있지 않습니다(F7 이 열리게 하는 `BepInEx.cfg` 설정 파일만 들어 있고, 덮어쓰면 그 파일 설정이 바뀝니다).

---

## English

BepInEx 5 plugins for the **PC version** of Brown Dust 2.\
Press **F7** in game to open the settings window (한국어 · English · 日本語 · 繁體中文).  
An unofficial fan-made tool, not affiliated with the game company.\
By installing it, you agree to the [Notice & Disclaimer](#disclaimer-en) below.

**Recent changes** — [details](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)
- **v1.0.21:** Support for the December 31 update · Improvements to some features · Bug fixes and optimization

### Features

| F7 Menu | Features |
|---|---|
| **Character Mod** | Apply character mods · Reload · Broken-mod check |
| **Image Version** | Choose `Default` · `V2` · `V3` · `Modified` per costume (starts at `V3` where available) |
| **Voice Version** | Character lines · Fated Guest stories · GluRing · Secret Event Japanese New Voice · Voice per character |
| **Gear** | UR4 · Exclusive gear filter |
| **Secret Event** | Show hints immediately · Show all hints · Interaction stage jump |
| **Investigation Items** | Show investigation items · treasure chests · jars · Remaining counts |
| **Convenience** | Selling Price List (owned items only · go to the highest-price shop) · Recommended dishes · Map paging wraps around |
| **Other Settings** | Turn off intro video · title call · character art post-processing · Window size · Language |

### Installation
1. Close the game completely.
2. Extract `BepInEx_x64_5.4.22.0.zip` from [BepInEx 5.4.22 (Windows x64)](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) into the game folder (where `BrownDust II.exe` is), then launch the game once and close it.\
   *(Skip if BepInEx 5.4.x x64 is already installed.)*
3. Download `BD2MF_v….zip` from [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) and extract it **directly into the same game folder**.\
   Choose **Yes** if asked to overwrite.
4. Check that `game folder\BepInEx\plugins\BD2MF` exists.\
   *(If an extra folder named after the zip was created, move the `BepInEx` folder inside it into the game folder.)*
5. Start the game and press **F7**.

**All features start turned off.**\
Turn on only what you need in F7.

**Where to put character mods:** `BepInEx\plugins\BD2MF\BD2ModFramework\mods`\
Create the folder if it does not exist, and put your mod folders inside it.

**Coming from another mod plugin:** Please remove plugins with the same features.\
**Before** deleting, move their `mods` folder (your character mods) to the path above. Deleting the plugin folder deletes the mods inside it too.

### Update · Uninstall
- **Update:** Extract the new zip over the game folder the same way.\
  Your settings and `mods` folder stay (the zip's `BepInEx\config\BepInEx.cfg` is replaced).\
  After a game update, a feature that finds it no longer matches the game turns itself off and is listed in **F7 → Notices**.
- **Uninstall:** Delete `BepInEx\plugins\BD2MF`.\
  This also deletes the `mods` folder inside it (your character mods), so move it elsewhere first if you want to keep it.\
  To remove settings too, also delete `bd2tools.manager.cfg` and `bd2sim.*` in `BepInEx\config`.

### Contact
- Questions and ideas go to [Discussions](https://github.com/Luvencia-dev/BD2-Mod-Framework/discussions), bugs to [Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues).\
  Your game version, what happened and `BepInEx\LogOutput.log` help a lot (before posting, remove paths like `C:\Users\YourName` from the log).
- If F7 does not open, check that `BepInEx\config\BepInEx.cfg` has `HideManagerGameObject = true`, and that no other program (recording, overlay, etc.) is using the F7 key.

<a id="disclaimer-en"></a>
### Notice & Disclaimer

By installing or using this tool, you agree to the following.
- This is an **unofficial fan-made tool** (beta) made by an individual.\
  It is not affiliated with, endorsed by or supported by the game company (**NEOWIZ · GAMFSN**).
- As an external tool, it may not be in line with the game's Terms of Service, so please use it at your own discretion.\
  If the game company asks, features may be removed or distribution may stop.
- **The author is not responsible for, and does not compensate for, problems caused by this tool.**\
  It is provided "AS IS", without any warranty.
- Updates, support and distribution may stop without notice depending on the developer's circumstances.
- The only official download is this repository's Releases.\
  Files uploaded elsewhere may have been modified.
- Mod files made by other people belong to their makers, including their content and rights.
- This notice may change without notice; the latest README in this repository applies (if translations differ, the Korean text prevails).

**Copyright:** © 2026 Luvencia-dev — personal, non-commercial use only; no redistribution, modified versions or selling ([LICENSE](LICENSE)).\
All rights to Brown Dust 2 belong to **NEOWIZ / GAMFSN**; the release includes no game files and not BepInEx itself (only a `BepInEx.cfg` settings file that lets F7 open; extracting it replaces that file's settings).

---

## 日本語

ブラウンダスト2 **PC版** 用の BepInEx 5 プラグイン集です。\
ゲーム内で **F7** を押すと設定ウィンドウが開きます（한국어・English・日本語・繁體中文）。  
非公式のファンメイドツールで、ゲーム会社とは関係ありません。\
インストールした時点で、下の[ご案内・免責事項](#disclaimer-ja)に同意したものとみなします。

**最近の変更** — [詳細](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)
- **v1.0.21：** 12月31日アップデート対応・一部機能の改善・不具合の修正と最適化

### 主な機能

| F7 メニュー | 機能 |
|---|---|
| **キャラクターMod** | キャラクターModの適用・再読み込み・壊れたModのチェック |
| **画像バージョン** | コスチュームごとに `標準`・`V2`・`V3`・`修正版` を選択（`V3` がある場合の初期値は `V3`） |
| **音声バージョン** | キャラクターのセリフ・絆の客ストーリー・グルリング・シークレットイベントの日本語（新たな声優）・キャラクター別の音声 |
| **装備** | UR4・専用装備だけ表示 |
| **シークレットイベント** | ヒントをすぐ表示・すべてのヒントを表示・インタラクション段階移動 |
| **調査物** | 調査物・宝箱・壺の位置表示・残り数の案内 |
| **便利機能** | 売却相場（所持中のアイテムのみ表示・最高価格の商店へ移動）・おすすめ料理の表示・マップ切り替えを最後から最初へ |
| **その他の設定** | イントロ映像・タイトルコール・キャラクターイラストのポストエフェクトをオフ・ウィンドウサイズの調整・言語 |

### インストール
1. ゲームを完全に終了します。
2. [BepInEx 5.4.22（Windows x64）](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) の `BepInEx_x64_5.4.22.0.zip` をゲームフォルダー（`BrownDust II.exe` のある場所）に展開し、ゲームを一度起動して終了します。\
   （BepInEx 5.4.x x64 がすでにあれば不要）
3. [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) から `BD2MF_v….zip` をダウンロードし、**同じゲームフォルダーに直接**展開します。\
   上書き確認が出たら **はい** を選びます。
4. `ゲームフォルダー\BepInEx\plugins\BD2MF` があるか確認します。\
   （zip 名のフォルダーがもう一つできた場合は、その中の `BepInEx` をゲームフォルダーへ移してください）
5. ゲームを起動して **F7** を押します。

**最初はすべての機能がオフです。**\
F7 で必要な機能だけオンにしてください。

**キャラクターModを入れる場所：** `BepInEx\plugins\BD2MF\BD2ModFramework\mods`\
フォルダーがなければ作成し、その中にModのフォルダーを入れてください。

**他の Mod プラグインを使っていた方：** 同じ機能のプラグインは削除してください。\
削除する **前に**、その中の `mods` フォルダー（キャラクターMod）を上の場所へ移してください。フォルダーごと削除すると Mod も消えます。

### アップデート・アンインストール
- **アップデート：** 新しい zip を同じ手順で上書き展開します。\
  設定と `mods` フォルダーはそのまま残ります（zip の `BepInEx\config\BepInEx.cfg` は新しいファイルに置き換わります）。\
  ゲームのアップデート後、合わない箇所が見つかった機能は自動でオフになり、**F7 → 通知** に表示されます。
- **アンインストール：** `BepInEx\plugins\BD2MF` フォルダーを削除します。\
  中の `mods` フォルダー（キャラクターMod）も一緒に消えるため、残したい場合は先に別の場所へ移してください。\
  設定も消す場合は `BepInEx\config` の `bd2tools.manager.cfg` と `bd2sim.*` も削除します。

### お問い合わせ
- 質問・提案は [Discussions](https://github.com/Luvencia-dev/BD2-Mod-Framework/discussions)、不具合は [Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues) へお願いします。\
  ゲームのバージョン・状況・`BepInEx\LogOutput.log` を添えていただけると助かります（投稿前に、ログに `C:\Users\名前` のようなパスがあれば消してください）。
- F7 が開かない場合は、`BepInEx\config\BepInEx.cfg` に `HideManagerGameObject = true` があるか、F7 キーを先に使うほかのプログラム（録画・オーバーレイなど）がないか確認してください。

<a id="disclaimer-ja"></a>
### ご案内・免責事項

インストールまたは使用した時点で、以下の内容に同意したものとみなします。
- 個人が作った **非公式のファンメイドツール**（ベータ版）です。\
  ゲーム会社（**NEOWIZ · GAMFSN**）とは関係がなく、承認・サポートも受けていません。
- 外部ツールのため、ゲームの利用規約に合わない場合があります。\
  ご自身の判断でお使いください。\
  ゲーム会社から要請があった場合、機能を削除したり配布を中止したりすることがあります。
- **このツールによって生じた問題について、作者は責任を負わず、補償も行いません。**\
  現状のまま（AS IS）提供され、いかなる保証もありません。
- アップデート・サポート・配布は、開発者の事情により予告なく終了することがあります。
- 公式の配布先はこのリポジトリの Releases だけです。\
  他の場所に上げられたファイルは改変されている可能性があります。
- 他の人が作ったModファイルの内容と権利は、その作者にあります。
- このご案内は予告なく変更されることがあり、このリポジトリの最新の README が基準です（翻訳に違いがある場合は韓国語が優先）。

**著作権：** © 2026 Luvencia-dev — 個人・非商用利用のみ許可、再配布・改変版の配布・販売は禁止（[LICENSE](LICENSE)）。\
Brown Dust 2 の一切の権利は **NEOWIZ / GAMFSN** に帰属し、配布物にゲームファイルと BepInEx 本体は含まれていません（F7 を開くための `BepInEx.cfg` 設定ファイルだけが入っており、上書きするとその設定が変わります）。

---

## 繁體中文

棕色塵埃2 **PC 版** 專用的 BepInEx 5 插件合集。\
在遊戲內按 **F7** 即可開啟設定視窗（한국어・English・日本語・繁體中文）。  
這是非官方的粉絲自製工具，與遊戲公司無關。\
安裝即視為同意下方的[說明・免責聲明](#disclaimer-zh)。

**最近更新** — [詳情](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)
- **v1.0.21：** 12月31日更新對應・改善部分功能・錯誤修正與最佳化

### 主要功能

| F7 選單 | 功能 |
|---|---|
| **角色Mod** | 套用角色Mod・重新載入・損壞 Mod 檢查 |
| **圖片版本** | 依服裝選擇 `預設`・`V2`・`V3`・`修改版`（有 `V3` 時初始值為 `V3`） |
| **語音版本** | 角色台詞・有緣之客故事・格魯通話・私密時刻日語新聲優・依角色語音 |
| **裝備** | 只看 UR4・專用裝備 |
| **私密時刻** | 立即顯示提示・顯示所有提示・互動階段跳轉 |
| **調查物** | 標示調查物・寶箱・甕的位置・剩餘數量 |
| **便利功能** | 販售行情表（僅查看持有的道具・前往最高價商店）・標示推薦料理・地圖翻頁循環 |
| **其他設定** | 關閉開場影片・標題語音・角色圖片後製效果・調整視窗大小・語言 |

### 安裝
1. 完整關閉遊戲。
2. 將 [BepInEx 5.4.22（Windows x64）](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 的 `BepInEx_x64_5.4.22.0.zip` 解壓縮到遊戲資料夾（`BrownDust II.exe` 所在處），再啟動遊戲一次後關閉。\
   （若已安裝 BepInEx 5.4.x x64 可略過）
3. 從 [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) 下載 `BD2MF_v….zip`，**直接解壓縮到同一個遊戲資料夾**。\
   若詢問是否覆蓋請選 **是**。
4. 確認出現 `遊戲資料夾\BepInEx\plugins\BD2MF`。\
   （若多出一層以 zip 名稱命名的資料夾，請把裡面的 `BepInEx` 移到遊戲資料夾）
5. 啟動遊戲並按 **F7**。

**初次使用時所有功能皆為關閉。**\
請在 F7 中只開啟需要的功能。

**角色Mod放置位置：** `BepInEx\plugins\BD2MF\BD2ModFramework\mods`\
若沒有此資料夾請自行建立，再把 Mod 資料夾放進去。

**曾使用其他 Mod 插件的玩家：** 請移除功能相同的插件。\
刪除 **之前**，請先把裡面的 `mods` 資料夾（角色Mod）移到上述位置。整個刪除插件資料夾時，裡面的 Mod 也會一起刪除。

### 更新・移除
- **更新：** 將新版 zip 依同樣方式覆蓋解壓縮即可，設定與 `mods` 資料夾會保留（zip 內的 `BepInEx\config\BepInEx.cfg` 會換成新檔）。\
  遊戲更新後，若發現與遊戲不相符，該功能會自動關閉，並顯示在 **F7 → 通知**。
- **移除：** 刪除 `BepInEx\plugins\BD2MF` 資料夾。\
  其中的 `mods` 資料夾（角色Mod）也會一起刪除，若要保留請先移到其他位置。\
  若要連設定一起刪除，也請刪除 `BepInEx\config` 內的 `bd2tools.manager.cfg` 與 `bd2sim.*`。

### 聯絡
- 問題與建議請至 [Discussions](https://github.com/Luvencia-dev/BD2-Mod-Framework/discussions)，錯誤回報請至 [Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues)。\
  附上遊戲版本、發生經過與 `BepInEx\LogOutput.log` 會很有幫助（上傳前若記錄中有 `C:\Users\名稱` 這類路徑請先刪除）。
- 若 F7 無法開啟，請確認 `BepInEx\config\BepInEx.cfg` 中有 `HideManagerGameObject = true`，以及沒有其他程式（錄影、覆蓋層等）先佔用 F7 鍵。

<a id="disclaimer-zh"></a>
### 說明・免責聲明

安裝或使用本工具，即視為同意以下內容。
- 這是個人製作的 **非官方粉絲自製工具**（測試版），與遊戲公司（**NEOWIZ · GAMFSN**）無關，未經其認可或支援。
- 由於是外部工具，可能與遊戲使用條款不符，請自行判斷是否使用。\
  若遊戲公司提出要求，可能會移除功能或停止發布。
- **因本工具產生的問題，作者不負責任，也不提供補償。**\
  本工具以現況（AS IS）提供，不附任何保證。
- 視開發者的情況，更新・支援・發布可能不另行通知而中止。
- 唯一的官方發布處是本儲存庫的 Releases，其他地方上傳的檔案可能已被修改。
- 他人製作的 Mod 檔案，其內容與權利屬於各自的製作者。
- 本說明可能不另行通知而變更，以本儲存庫最新的 README 為準（各語言版本若有差異，以韓文為準）。

**著作權：** © 2026 Luvencia-dev — 僅限個人非商業用途，禁止再發布、發布修改版與販售（[LICENSE](LICENSE)）。\
Brown Dust 2 的一切權利屬 **NEOWIZ / GAMFSN** 所有，發布檔案不含遊戲檔案與 BepInEx 本體（只含讓 F7 能開啟的 `BepInEx.cfg` 設定檔，覆蓋後該檔設定會改變）。
