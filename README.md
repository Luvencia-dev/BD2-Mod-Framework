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

브라운더스트2 **PC 판**용 BepInEx 5 플러그인 모음입니다. 게임에서 **F7** 을 누르면 설정 창이 열립니다(한국어 · English · 日本語 · 繁體中文).  
비공식 팬 메이드 도구이며 게임사와 관계가 없습니다. 설치하면 아래 [안내 · 면책](#disclaimer-ko)에 동의한 것으로 봅니다.

**최근 변경** — [자세히](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)
- **v1.0.17:** 캐릭터 모드 관련 마이너 이슈 수정
- **v1.0.16:**
  - 편의성 - 상점 즐겨찾기 추천 추가(F7 [적용] → 켤 것 · 끌 것 확인 → 적용 · 목록에 있는 상점에서 목록에 없는 즐겨찾기는 꺼짐 · 구매는 하지 않음 · 상점을 한 번 연 뒤 사용)
  - 편의성 - 요리 제작 추천 추가(요리하기 화면에서 추천 요리에 테두리 · 추천 요리만 보기)
  - 버그 수정 및 기능 개선(N작 MAX 재료 부족 때 멈춤 · 조사물 표시를 Mod Framework 안으로 등)
- **v1.0.15:** 판매 시세표를 연 직후 품목 · 최고가 칸을 눌러도 상점으로 이동하지 않던 문제 수정
- **v1.0.14:**
  - 편의성 메뉴 추가(지도 넘기기도 이쪽으로)
  - 판매 시세표: '보유한 아이템만 보기' 기억 · 품목이나 최고가 칸을 누르면 그 상점으로 이동
  - N작 자동화: N등급 장비 제작 → 강화 → 자동 분해 반복(+7 일 때만 · 처음엔 꺼짐 · 재화를 쓰니 반복 횟수 확인)
  - 일부 모드가 적용되지 않던 문제 수정(`.modfile` — 배경 그림 · 위치 · 크기)
  - Spine 4.1 모드를 건너뛸 때 안내 문구 정리 · 그 모드의 `.modfile` 은 적용하지 않음
  - F7 창을 여는 키를 바꿀 수 있게 됨(설정 파일 `bd2sim.hub.cfg` 의 `Open Key`)
  - 문구 정리 · 알림 칸 정리

### 주요 기능

| F7 메뉴 | 기능 |
|---|---|
| **캐릭터 모드** | 캐릭터 모드 적용 · 새로고침 · 깨진 모드 점검 |
| **이미지 버전** | 코스튬별 `기본` · `V2` · `V3` · `수정본` |
| **음성 버전** | 캐릭터 대사 · 인연 손님 · 시크릿 이벤트 일본어(새 성우) · 캐릭터별 음성 |
| **장비** | 새 장비 자동 잠금 · UR4 · 전용 장비 모아 보기 |
| **시크릿 이벤트** | 힌트 바로 보기 · 모든 힌트 · 상호작용 단계 이동 |
| **조사물** | 조사물 · 보물상자 · 항아리 표시 |
| **스페셜 무한 뽑기** | 조건이 나올 때까지 무료 '다시 뽑기' 자동 반복(유료 확정 버튼은 누르지 않음) |
| **편의성** | 상점 판매 시세표 · 상점 즐겨찾기 추천 · 요리 제작 추천 · N작 자동화 · 지도 넘기기 끝에서 처음으로 |
| **기타 설정** | 인트로 · 타이틀 콜 · 그림 후처리 끄기 · 창 크기 자유 · 언어 |

> [!CAUTION]
> **1.0.15 이하를 쓰던 분은 `게임 폴더\BepInEx\plugins\BD2MF\BD2ResearchMarker` 폴더를 지워 주세요.** 조사물 표시는 이제 BD2ModFramework 안에 있어요. 남아 있어도 켜지지는 않지만 F7 알림이 계속 떠요. 지워지지 않으면 게임을 끄고 지워 주세요.

### 설치
1. 게임을 완전히 끕니다.
2. [BepInEx 5.4.22 (Windows x64)](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 의 `BepInEx_x64_5.4.22.0.zip` 을 게임 폴더(`BrownDust II.exe` 가 있는 곳)에 풀고, 게임을 한 번 켰다 끕니다. *(이미 BepInEx 5.4.x x64 가 있으면 건너뜀)*
3. [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) 에서 `BD2MF_v….zip` 을 받아 **같은 게임 폴더에 바로** 풉니다. 덮어쓸지 물으면 **예**.
4. `게임 폴더\BepInEx\plugins\BD2MF` 가 생겼는지 봅니다. *(zip 이름 폴더가 한 겹 더 생겼다면 그 안의 `BepInEx` 를 게임 폴더로 옮겨 주세요)*
5. 게임을 켜고 **F7** 을 누릅니다.

**처음에는 모든 기능이 꺼져 있습니다.** F7 에서 필요한 것만 켜 주세요.

**다른 모드 플러그인을 쓰던 분:** 같은 기능의 플러그인은 지워 주세요. 단, 지우기 **전에** 그 안의 `mods` 폴더(캐릭터 모드)를 `BepInEx\plugins\BD2MF\BD2ModFramework\mods` 로 옮겨 두세요. 폴더째 지우면 모드도 함께 지워집니다.

### 업데이트 · 제거
- **업데이트:** 새 zip 을 같은 방법으로 덮어 풀면 됩니다. 설정과 `mods` 폴더는 그대로입니다(zip 의 `BepInEx\config\BepInEx.cfg` 는 새 파일로 바뀝니다). 게임 업데이트 뒤 맞지 않는 것을 찾은 기능은 스스로 꺼지고 **F7 → 알림**에 나옵니다.
- **제거:** `BepInEx\plugins\BD2MF` 폴더를 지웁니다. 설정까지 지우려면 `BepInEx\config` 의 `bd2tools.manager.cfg` 와 `bd2sim.*` 도 지웁니다.

### 문의
- 질문 · 제안은 [Discussions](https://github.com/Luvencia-dev/BD2-Mod-Framework/discussions), 버그는 [Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues) 에 남겨 주세요. 게임 버전 · 상황 · `BepInEx\LogOutput.log` 를 함께 주시면 도움이 됩니다(올리기 전에 로그에 `C:\Users\이름` 같은 경로가 있으면 지워 주세요).
- F7 이 열리지 않으면 `BepInEx\config\BepInEx.cfg` 에 `HideManagerGameObject = true` 가 있는지, F7 키를 먼저 쓰는 다른 프로그램(녹화 · 오버레이 등)이 없는지 확인해 주세요.

<a id="disclaimer-ko"></a>
### 안내 · 면책

설치하거나 사용하면 아래 내용에 동의한 것으로 봅니다.
- 개인이 만든 **비공식 팬 메이드 도구**(베타)입니다. 게임사(**NEOWIZ · GAMFSN**)와 관계가 없고 승인 · 지원을 받지 않습니다.
- 외부 도구라 게임 이용약관과 맞지 않을 수 있으니, 사용은 본인 판단으로 해 주세요. 게임사의 요청이 있으면 기능을 빼거나 배포를 멈출 수 있습니다.
- **이 도구로 생긴 문제는 제작자가 책임지거나 보상하지 않습니다.** 있는 그대로(AS IS) 제공되며 어떤 보증도 하지 않습니다.
- 스페셜 무한 뽑기 · N작 자동화 · 상점 즐겨찾기 [적용]처럼 게임 조작을 대신하는 기능은 처음엔 꺼져 있거나 누를 때만 동작합니다. 쓰는 것은 본인 판단과 책임으로 해 주세요.
- 업데이트 · 지원 · 배포는 개발자 사정에 따라 예고 없이 멈출 수 있습니다.
- 공식 배포처는 이 저장소의 Releases 하나뿐입니다. 다른 곳에 올라온 파일은 변조되었을 수 있습니다.
- 다른 사람이 만든 모드 파일의 내용과 권리는 그 제작자에게 있습니다.
- 이 안내는 예고 없이 바뀔 수 있으며, 이 저장소의 최신 README 를 기준으로 합니다(번역이 다르면 한국어 우선).

**저작권:** © 2026 Luvencia-dev — 개인 · 비상업적 사용만 허용, 재배포 · 수정판 배포 · 판매 금지([LICENSE](LICENSE)). Brown Dust 2 의 모든 권리는 **NEOWIZ / GAMFSN** 에 있으며, 배포 파일에 게임 파일과 BepInEx 본체는 들어 있지 않습니다(F7 이 열리게 하는 `BepInEx.cfg` 설정 파일만 들어 있고, 덮어쓰면 그 파일 설정이 바뀝니다).

---

## English

BepInEx 5 plugins for the **PC version** of Brown Dust 2. Press **F7** in game to open the settings window (한국어 · English · 日本語 · 繁體中文).  
An unofficial fan-made tool, not affiliated with the game company. By installing it, you agree to the [Notice & Disclaimer](#disclaimer-en) below.

**Recent changes** — [details](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)
- **v1.0.17:** Fixed minor issues with Character Mod
- **v1.0.16:**
  - Convenience - Added Shop favorites recommendations (F7 [Apply] → check what will be turned on/off → apply · in the listed shops, favorites not on the list are turned off · nothing is bought · open a shop once first)
  - Convenience - Added Cooking recommendations (frames on recommended dishes on the Cooking screen · show recommended only)
  - Bug fixes and improvements (N-grade crafting stops when MAX materials are short · Investigation Items moved into Mod Framework, etc.)
- **v1.0.15:** Fixed clicking an item or the Highest Price entry right after opening the Selling Price List not going to that shop
- **v1.0.14:**
  - Added the Convenience menu (map paging moved here too)
  - Selling Price List: remembers 'Show only owned items' · click an item or the Highest Price entry to go to that shop
  - Auto N-Grade Gear Crafting: repeats craft → enhance → auto dismantle (only at +7 · off by default · it spends resources, so check the repeat count)
  - Fixed some mods not being applied (`.modfile` — background image, position, size)
  - Clearer message when Spine 4.1 mods are skipped · their `.modfile` is not applied
  - The key that opens the F7 window can now be changed (`Open Key` in the settings file `bd2sim.hub.cfg`)
  - Text cleanup · tidier Notices

### Features

| F7 Menu | Features |
|---|---|
| **Character Mod** | Apply character mods · Reload · Broken-mod check |
| **Image Version** | `Default` · `V2` · `V3` · `Modified` per costume |
| **Voice Version** | Character lines · Fated Guest · Secret Event Japanese (New Voice) · Voice per character |
| **Gear** | Auto-lock new gear · UR4 · Exclusive gear filter |
| **Secret Event** | Show hints right away · Show all hints · Interaction stage jump |
| **Investigation Items** | Investigation items · Treasure chests · Jars |
| **Special Infinite Draw** | Repeats the free "Redraw" until your conditions are met (does not press the paid Confirm button) |
| **Convenience** | Shop Selling Price List · Shop favorites recommendations · Cooking recommendations · Auto N-Grade Gear Crafting · Map paging wraps around |
| **Other Settings** | Turn off intro · title call · art post-processing · Free window size · Language |

> [!CAUTION]
> **If you used 1.0.15 or earlier, please delete the `game folder\BepInEx\plugins\BD2MF\BD2ResearchMarker` folder.** Investigation Items is now inside BD2ModFramework. If the folder stays, it will not run, but an F7 notice keeps showing. If it can't be deleted, close the game and delete it.

### Installation
1. Close the game completely.
2. Extract `BepInEx_x64_5.4.22.0.zip` from [BepInEx 5.4.22 (Windows x64)](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) into the game folder (where `BrownDust II.exe` is), then launch the game once and close it. *(Skip if BepInEx 5.4.x x64 is already installed.)*
3. Download `BD2MF_v….zip` from [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) and extract it **directly into the same game folder**. Choose **Yes** if asked to overwrite.
4. Check that `game folder\BepInEx\plugins\BD2MF` exists. *(If an extra folder named after the zip was created, move the `BepInEx` folder inside it into the game folder.)*
5. Start the game and press **F7**.

**All features start turned off.** Turn on only what you need in F7.

**Coming from another mod plugin:** Please remove plugins with the same features. But **before** deleting, move their `mods` folder (your character mods) to `BepInEx\plugins\BD2MF\BD2ModFramework\mods`. Deleting the plugin folder deletes the mods inside it too.

### Update · Uninstall
- **Update:** Extract the new zip over the game folder the same way. Your settings and `mods` folder stay (the zip's `BepInEx\config\BepInEx.cfg` is replaced). After a game update, a feature that finds something no longer matches turns itself off and shows it in **F7 → Notices**.
- **Uninstall:** Delete `BepInEx\plugins\BD2MF`. To remove settings too, also delete `bd2tools.manager.cfg` and `bd2sim.*` in `BepInEx\config`.

### Contact
- Questions and ideas go to [Discussions](https://github.com/Luvencia-dev/BD2-Mod-Framework/discussions), bugs to [Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues). Your game version, what happened and `BepInEx\LogOutput.log` help a lot (before posting, remove paths like `C:\Users\YourName` from the log).
- If F7 does not open, check that `BepInEx\config\BepInEx.cfg` has `HideManagerGameObject = true`, and that no other program (recording, overlay, etc.) is using the F7 key.

<a id="disclaimer-en"></a>
### Notice & Disclaimer

By installing or using this tool, you agree to the following.
- This is an **unofficial fan-made tool** (beta) made by an individual. It is not affiliated with, endorsed by or supported by the game company (**NEOWIZ · GAMFSN**).
- As an external tool, it may not be in line with the game's Terms of Service, so please use it at your own discretion. If the game company asks, features may be removed or distribution may stop.
- **The author is not responsible for, and does not compensate for, problems caused by this tool.** It is provided "AS IS", without any warranty.
- Features that operate the game for you, such as Special Infinite Draw, Auto N-Grade Gear Crafting and Shop favorites [Apply], are off by default or run only when you press them. Please use them at your own discretion and responsibility.
- Updates, support and distribution may stop without notice depending on the developer's circumstances.
- The only official download is this repository's Releases. Files uploaded elsewhere may have been modified.
- Mod files made by other people belong to their makers, including their content and rights.
- This notice may change without notice; the latest README in this repository applies (if translations differ, the Korean text prevails).

**Copyright:** © 2026 Luvencia-dev — personal, non-commercial use only; no redistribution, modified versions or selling ([LICENSE](LICENSE)). All rights to Brown Dust 2 belong to **NEOWIZ / GAMFSN**; the release includes no game files and not BepInEx itself (only a `BepInEx.cfg` settings file that lets F7 open; extracting it replaces that file's settings).

---

## 日本語

ブラウンダスト2 **PC版** 用の BepInEx 5 プラグイン集です。ゲーム内で **F7** を押すと設定ウィンドウが開きます（한국어・English・日本語・繁體中文）。  
非公式のファンメイドツールで、ゲーム会社とは関係ありません。インストールした時点で、下の[ご案内・免責事項](#disclaimer-ja)に同意したものとみなします。

**最近の変更** — [詳細](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)
- **v1.0.17：** キャラクターMod関連の軽微な不具合を修正
- **v1.0.16：**
  - 便利機能 - ショップお気に入りのおすすめを追加（F7 の [適用] → オン・オフにするものを確認 → 適用・リストにあるショップでリストにないお気に入りはオフ・購入はしない・先にショップを一度開く）
  - 便利機能 - おすすめ料理の表示を追加（料理画面でおすすめ料理に枠・おすすめ料理のみ表示）
  - 不具合の修正および機能の改善（N等級装備 自動製作の MAX で素材不足なら停止・調査物の表示を Mod Framework の中へ など）
- **v1.0.15：** 売却相場を開いた直後に品目や最高価格の欄を押しても、その商店へ移動しなかった問題を修正
- **v1.0.14：**
  - 便利機能メニューを追加（マップ切り替えもこちらへ）
  - 売却相場：「所持中のアイテムのみ表示」を記憶・品目や最高価格の欄を押すとその商店へ移動
  - N等級装備 自動製作：製作 → 強化 → 自動分解を繰り返し（+7 のときのみ・初期設定オフ・資源を消費するので繰り返し回数を確認）
  - 一部のModが適用されない問題を修正（`.modfile` — 背景画像・位置・サイズ）
  - Spine 4.1 のModをスキップするときの案内文を整理・そのModの `.modfile` は適用しません
  - F7 ウィンドウを開くキーを変更できるように（設定ファイル `bd2sim.hub.cfg` の `Open Key`）
  - テキストの整理・通知欄の整理

### 主な機能

| F7 メニュー | 機能 |
|---|---|
| **キャラクターMod** | キャラクターModの適用・再読み込み・壊れたModのチェック |
| **画像バージョン** | コスチュームごとに `標準`・`V2`・`V3`・`修正版` |
| **音声バージョン** | キャラクターのセリフ・絆の客・シークレットイベントの日本語（新たな声優）・キャラクター別の音声 |
| **装備** | 新しい装備を自動ロック・UR4・専用装備だけ表示 |
| **シークレットイベント** | ヒントをすぐ表示・すべてのヒントを表示・インタラクション段階移動 |
| **調査物** | 調査物・宝箱・壺の表示 |
| **スペシャル無限ガチャ** | 条件が出るまで無料の「引き直し」を自動で繰り返し（有料の確定ボタンは押しません） |
| **便利機能** | 商店の売却相場・ショップお気に入りのおすすめ・おすすめ料理の表示・N等級装備 自動製作・マップ切り替えを最後から最初へ |
| **その他の設定** | イントロ・タイトルコール・イラストのポストエフェクトをオフ・ウィンドウサイズ自由・言語 |

> [!CAUTION]
> **1.0.15 以前を使っていた方は、`ゲームフォルダー\BepInEx\plugins\BD2MF\BD2ResearchMarker` フォルダーを削除してください。** 調査物の表示は BD2ModFramework の中に入りました。残っていても動きませんが、F7 の通知が出続けます。削除できない場合は、ゲームを終了してから削除してください。

### インストール
1. ゲームを完全に終了します。
2. [BepInEx 5.4.22（Windows x64）](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) の `BepInEx_x64_5.4.22.0.zip` をゲームフォルダー（`BrownDust II.exe` のある場所）に展開し、ゲームを一度起動して終了します。（BepInEx 5.4.x x64 がすでにあれば不要）
3. [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) から `BD2MF_v….zip` をダウンロードし、**同じゲームフォルダーに直接**展開します。上書き確認が出たら **はい** を選びます。
4. `ゲームフォルダー\BepInEx\plugins\BD2MF` があるか確認します。（zip 名のフォルダーがもう一つできた場合は、その中の `BepInEx` をゲームフォルダーへ移してください）
5. ゲームを起動して **F7** を押します。

**最初はすべての機能がオフです。** F7 で必要な機能だけオンにしてください。

**他の Mod プラグインを使っていた方：** 同じ機能のプラグインは削除してください。ただし削除する **前に**、その中の `mods` フォルダー（キャラクターMod）を `BepInEx\plugins\BD2MF\BD2ModFramework\mods` へ移してください。フォルダーごと削除すると Mod も消えます。

### アップデート・アンインストール
- **アップデート：** 新しい zip を同じ手順で上書き展開します。設定と `mods` フォルダーはそのまま残ります（zip の `BepInEx\config\BepInEx.cfg` は新しいファイルに置き換わります）。ゲームのアップデート後、合わない箇所を見つけた機能は自動でオフになり、**F7 → 通知** に表示されます。
- **アンインストール：** `BepInEx\plugins\BD2MF` フォルダーを削除します。設定も消す場合は `BepInEx\config` の `bd2tools.manager.cfg` と `bd2sim.*` も削除します。

### お問い合わせ
- 質問・提案は [Discussions](https://github.com/Luvencia-dev/BD2-Mod-Framework/discussions)、不具合は [Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues) へお願いします。ゲームのバージョン・状況・`BepInEx\LogOutput.log` を添えていただけると助かります（投稿前に、ログに `C:\Users\名前` のようなパスがあれば消してください）。
- F7 が開かない場合は、`BepInEx\config\BepInEx.cfg` に `HideManagerGameObject = true` があるか、F7 キーを先に使うほかのプログラム（録画・オーバーレイなど）がないか確認してください。

<a id="disclaimer-ja"></a>
### ご案内・免責事項

インストールまたは使用した時点で、以下の内容に同意したものとみなします。
- 個人が作った **非公式のファンメイドツール**（ベータ版）です。ゲーム会社（**NEOWIZ · GAMFSN**）とは関係がなく、承認・サポートも受けていません。
- 外部ツールのため、ゲームの利用規約に合わない場合があります。ご自身の判断でお使いください。ゲーム会社から要請があった場合、機能を削除したり配布を中止したりすることがあります。
- **このツールによって生じた問題について、作者は責任を負わず、補償も行いません。** 現状のまま（AS IS）提供され、いかなる保証もありません。
- スペシャル無限ガチャ・N等級装備 自動製作・ショップお気に入りの [適用] など、ゲーム操作を代わりに行う機能は、初期設定でオフか押したときだけ動きます。ご自身の判断と責任でお使いください。
- アップデート・サポート・配布は、開発者の事情により予告なく終了することがあります。
- 公式の配布先はこのリポジトリの Releases だけです。他の場所に上げられたファイルは改変されている可能性があります。
- 他の人が作ったModファイルの内容と権利は、その作者にあります。
- このご案内は予告なく変更されることがあり、このリポジトリの最新の README が基準です（翻訳に違いがある場合は韓国語が優先）。

**著作権：** © 2026 Luvencia-dev — 個人・非商用利用のみ許可、再配布・改変版の配布・販売は禁止（[LICENSE](LICENSE)）。Brown Dust 2 の一切の権利は **NEOWIZ / GAMFSN** に帰属し、配布物にゲームファイルと BepInEx 本体は含まれていません（F7 を開くための `BepInEx.cfg` 設定ファイルだけが入っており、上書きするとその設定が変わります）。

---

## 繁體中文

棕色塵埃2 **PC 版** 專用的 BepInEx 5 插件組合。在遊戲內按 **F7** 即可開啟設定視窗（한국어・English・日本語・繁體中文）。  
這是非官方的粉絲自製工具，與遊戲公司無關。安裝即視為同意下方的[說明・免責聲明](#disclaimer-zh)。

**最近更新** — [詳情](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest)
- **v1.0.17：** 修正角色Mod相關的小問題
- **v1.0.16：**
  - 便利功能 - 新增商店我的最愛推薦（F7 [套用] → 確認要開啟・關閉的項目 → 套用・清單中的商店裡不在清單上的我的最愛會關閉・不會購買・請先開啟一次商店）
  - 便利功能 - 新增料理推薦（料理畫面中推薦料理加上外框・僅顯示推薦料理）
  - 錯誤修正及功能改善（N等級裝備 自動製作 MAX 材料不足時停止・調查物標記移入 Mod Framework 等）
- **v1.0.15：** 修正剛開啟販售行情表時，點擊品項或最高價欄位也不會前往該商店的問題
- **v1.0.14：**
  - 新增便利功能選單（地圖翻頁循環也移至此處）
  - 販售行情表：記住「僅查看持有的道具」・點擊品項或最高價欄位即前往該商店
  - N等級裝備 自動製作：重複製作 → 強化 → 自動分解（僅限 +7・預設關閉・會消耗遊戲資源，請先確認重複次數）
  - 修正部分 Mod 無法套用的問題（`.modfile` — 背景圖片・位置・大小）
  - 整理略過 Spine 4.1 Mod 時的提示文字・不套用該 Mod 的 `.modfile`
  - 可變更開啟 F7 視窗的按鍵（設定檔 `bd2sim.hub.cfg` 的 `Open Key`）
  - 文字整理・通知欄整理

### 主要功能

| F7 選單 | 功能 |
|---|---|
| **角色Mod** | 套用角色Mod・重新載入・損壞 Mod 檢查 |
| **圖片版本** | 依服裝選擇 `預設`・`V2`・`V3`・`修改版` |
| **語音版本** | 角色台詞・有緣之客・私密時刻日語（新聲優）・依角色語音 |
| **裝備** | 自動鎖定新裝備・只看 UR4・專用裝備 |
| **私密時刻** | 立即顯示提示・顯示所有提示・互動階段跳轉 |
| **調查物** | 調查物・寶箱・甕標記 |
| **特別無限抽抽樂** | 自動重複免費的「重抽」直到符合條件（不會按下付費的確定按鈕） |
| **便利功能** | 商店販售行情表・商店我的最愛推薦・料理推薦・N等級裝備 自動製作・地圖翻頁循環 |
| **其他設定** | 關閉開場影片・標題語音・角色圖片後製效果・自由調整視窗大小・語言 |

> [!CAUTION]
> **曾使用 1.0.15 以前版本的玩家，請刪除 `遊戲資料夾\BepInEx\plugins\BD2MF\BD2ResearchMarker` 資料夾。** 調查物標記現在已包含在 BD2ModFramework 中。資料夾留著也不會運作，但 F7 會一直顯示通知。若無法刪除，請先關閉遊戲再刪除。

### 安裝
1. 完整關閉遊戲。
2. 將 [BepInEx 5.4.22（Windows x64）](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) 的 `BepInEx_x64_5.4.22.0.zip` 解壓縮到遊戲資料夾（`BrownDust II.exe` 所在處），再啟動遊戲一次後關閉。（若已安裝 BepInEx 5.4.x x64 可略過）
3. 從 [Releases](https://github.com/Luvencia-dev/BD2-Mod-Framework/releases/latest) 下載 `BD2MF_v….zip`，**直接解壓縮到同一個遊戲資料夾**。若詢問是否覆蓋請選 **是**。
4. 確認出現 `遊戲資料夾\BepInEx\plugins\BD2MF`。（若多出一層以 zip 名稱命名的資料夾，請把裡面的 `BepInEx` 移到遊戲資料夾）
5. 啟動遊戲並按 **F7**。

**初次使用時所有功能皆為關閉。** 請在 F7 中只開啟需要的功能。

**曾使用其他 Mod 插件的玩家：** 請移除功能相同的插件。但在刪除 **之前**，請先把裡面的 `mods` 資料夾（角色Mod）移到 `BepInEx\plugins\BD2MF\BD2ModFramework\mods`。整個刪除插件資料夾時，裡面的 Mod 也會一起刪除。

### 更新・移除
- **更新：** 將新版 zip 依同樣方式覆蓋解壓縮即可，設定與 `mods` 資料夾會保留（zip 內的 `BepInEx\config\BepInEx.cfg` 會換成新檔）。遊戲改版後，發現不相符之處的功能會自動關閉，並顯示在 **F7 → 通知**。
- **移除：** 刪除 `BepInEx\plugins\BD2MF` 資料夾。若要連設定一起刪除，也請刪除 `BepInEx\config` 內的 `bd2tools.manager.cfg` 與 `bd2sim.*`。

### 聯絡
- 問題與建議請至 [Discussions](https://github.com/Luvencia-dev/BD2-Mod-Framework/discussions)，錯誤回報請至 [Issues](https://github.com/Luvencia-dev/BD2-Mod-Framework/issues)。附上遊戲版本、發生經過與 `BepInEx\LogOutput.log` 會很有幫助（上傳前若記錄中有 `C:\Users\名稱` 這類路徑請先刪除）。
- 若 F7 無法開啟，請確認 `BepInEx\config\BepInEx.cfg` 中有 `HideManagerGameObject = true`，以及沒有其他程式（錄影、覆蓋層等）先佔用 F7 鍵。

<a id="disclaimer-zh"></a>
### 說明・免責聲明

安裝或使用本工具，即視為同意以下內容。
- 這是個人製作的 **非官方粉絲自製工具**（測試版），與遊戲公司（**NEOWIZ · GAMFSN**）無關，未經其認可或支援。
- 由於是外部工具，可能與遊戲使用條款不符，請自行判斷是否使用。若遊戲公司提出要求，可能會移除功能或停止發布。
- **因本工具產生的問題，作者不負責任，也不提供補償。** 本工具以現況（AS IS）提供，不附任何保證。
- 特別無限抽抽樂・N等級裝備 自動製作・商店我的最愛 [套用] 等代替你操作遊戲的功能，預設為關閉或只在按下時運作，請自行判斷並自負責任使用。
- 視開發者的情況，更新・支援・發布可能不另行通知而中止。
- 唯一的官方發布處是本儲存庫的 Releases，其他地方上傳的檔案可能已被修改。
- 他人製作的 Mod 檔案，其內容與權利屬於各自的製作者。
- 本說明可能不另行通知而變更，以本儲存庫最新的 README 為準（各語言版本若有差異，以韓文為準）。

**著作權：** © 2026 Luvencia-dev — 僅限個人非商業用途，禁止再發布、發布修改版與販售（[LICENSE](LICENSE)）。Brown Dust 2 的一切權利屬 **NEOWIZ / GAMFSN** 所有，發布檔案不含遊戲檔案與 BepInEx 本體（只含讓 F7 能開啟的 `BepInEx.cfg` 設定檔，覆蓋後該檔設定會改變）。
