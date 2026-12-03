# Google Play Games (PC) Tips · 구글 플레이 게임즈(PC) 판 팁

<p align="center">
  <strong><a href="#한국어">한국어</a></strong> ·
  <strong><a href="#english">English</a></strong> ·
  <strong><a href="#日本語">日本語</a></strong> ·
  <strong><a href="#繁體中文">繁體中文</a></strong>
</p>

<p align="center">
  <a href="README.md">← Back to README</a>
</p>

---

## 한국어

> [!WARNING]
> **BD2 Mod Framework 기능이 아닌 비공식 Windows 팁입니다.**  
> 관리자 권한으로 Windows 서비스 설정을 바꾸는 방법이며, 실행 여부와 결과는 전적으로 본인 판단과 책임입니다.

구글 플레이 게임즈(PC 판)는 게임을 하지 않을 때도 백그라운드에서 실행되어 컴퓨터 자원을 꽤 많이 씁니다.  
아래처럼 설정하면 **구글 플레이 게임즈를 직접 실행할 때만** 켜집니다.

> [!IMPORTANT]
> **구글 플레이 게임즈가 업데이트되면 설정이 원래대로 돌아갑니다.** 업데이트 뒤에는 1단계를 다시 실행해 주세요.

### 준비: PowerShell을 관리자 권한으로 열기
1. 키보드의 **Windows 키**를 누릅니다.
2. `powershell` 을 입력합니다(**Enter 는 누르지 않음**).
3. 검색 결과에 뜬 **Windows PowerShell**을 마우스 오른쪽 버튼으로 클릭하고 **관리자 권한으로 실행**을 선택합니다.

### 1. 자동으로 켜지지 않게 하기 (평소)
관리자 PowerShell에 아래 명령어를 붙여 넣고 **Enter**를 누른 뒤 **컴퓨터를 다시 시작**합니다.

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
```

적용되지 않으면 아래 두 줄을 차례로 실행합니다.

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
Get-Service 'GooglePlayGames*' | Stop-Service -Force
```

### 2. 게임 패치 날 (업데이트를 받아야 할 때)

> [!IMPORTANT]
> 1단계를 해 두면 **게임 업데이트(패치)가 자동으로 받아지지 않습니다.**

구글 플레이 게임즈만 실행해서는 업데이트되지 않으므로, 관리자 PowerShell에서 아래 명령어를 **먼저** 실행한 뒤 구글 플레이 게임즈를 켜고 브라운더스트2를 업데이트하세요.

```powershell
Get-Service 'GooglePlayGames*' | Start-Service
```

### 3. 원래대로 되돌리기 (필요할 때만)

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Automatic
```

> [!TIP]
> **추가 팁:** 게임 내 설정의 **FPS는 60 또는 120**을 권장합니다. **무제한**은 컴퓨터 자원을 많이 사용합니다.

<p align="right"><a href="README.md#한국어">← README (한국어)로 돌아가기</a></p>

---

## English

> [!WARNING]
> **This is an unofficial Windows tip, not a BD2 Mod Framework feature.**  
> These commands change Windows service settings with administrator privileges. Use them at your own discretion and risk.

Google Play Games on PC stays running in the background even when you are not playing and uses a noticeable amount of system resources.  
With the steps below, it only starts **when you launch Google Play Games yourself**.

> [!IMPORTANT]
> **Updating Google Play Games resets this setting.** Repeat Step 1 after each Google Play Games update.

### Preparation: Open PowerShell as Administrator
1. Press the **Windows key**.
2. Type `powershell` (**do not press Enter**).
3. Right-click **Windows PowerShell** in the search results and choose **Run as administrator**.

### 1. Stop Automatic Background Startup (Normal Use)
Paste the command below into the administrator PowerShell window, press **Enter**, and **restart your PC**.

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
```

If it still stays active, run these two lines in order:

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
Get-Service 'GooglePlayGames*' | Stop-Service -Force
```

### 2. On Patch Day (When the Game Needs an Update)

> [!IMPORTANT]
> While Step 1 is active, **game updates (patches) will not download automatically.**

Launching Google Play Games alone is not enough. Run the command below in an administrator PowerShell window **first**, then open Google Play Games and update Brown Dust 2.

```powershell
Get-Service 'GooglePlayGames*' | Start-Service
```

### 3. Restore Default Behavior (Optional)

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Automatic
```

> [!TIP]
> **Extra Tip:** In the in-game settings, **60 or 120 FPS** is recommended. **Unlimited** uses significantly more PC resources.

<p align="right"><a href="README.md#english">← Back to README (English)</a></p>

---

## 日本語

> [!WARNING]
> **BD2 Mod Framework の機能ではなく、非公式の Windows 向けヒントです。**  
> 管理者権限で Windows サービス設定を変更するため、実行の判断と結果はご自身の責任でお願いします。

Google Play Games（PC 版）は、ゲームをしていないときもバックグラウンドで常駐し、パソコンのリソースをかなり消費します。  
以下の手順で、**Google Play Games を自分で起動したときだけ**動くようにできます。

> [!IMPORTANT]
> **Google Play Games がアップデートされると設定が元に戻ります。** アップデートのたびに手順 1 をやり直してください。

### 準備：PowerShell を管理者として開く
1. キーボードの **Windows キー**を押します。
2. `powershell` と入力します（**Enter は押さない**）。
3. 表示された **Windows PowerShell** を右クリックし、**管理者として実行**を選びます。

### 1. 自動起動を止める（普段）
管理者 PowerShell に下のコマンドを貼り付けて **Enter** を押し、**パソコンを再起動**します。

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
```

うまく止まらない場合は、下の 2 行を順に実行します。

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
Get-Service 'GooglePlayGames*' | Stop-Service -Force
```

### 2. パッチの日（ゲームのアップデートが必要なとき）

> [!IMPORTANT]
> 手順 1 を行った状態では、**ゲームのアップデート（パッチ）がダウンロードされません。**

Google Play Games を起動するだけでは更新できないため、**先に**管理者 PowerShell で下のコマンドを実行してから Google Play Games を起動し、ブラウンダスト2をアップデートしてください。

```powershell
Get-Service 'GooglePlayGames*' | Start-Service
```

### 3. 元に戻す（必要なときだけ）

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Automatic
```

> [!TIP]
> **おまけ：** ゲーム設定の **FPS は 60 または 120** がおすすめです。**無制限**はパソコンのリソースを多く消費します。

<p align="right"><a href="README.md#日本語">← README（日本語）に戻る</a></p>

---

## 繁體中文

> [!WARNING]
> **這不是 BD2 Mod Framework 的功能，而是非官方的 Windows 使用技巧。**  
> 本步驟會以系統管理員權限修改 Windows 服務設定，是否執行及相應結果請自行評估並承擔責任。

Google Play 遊戲（PC 版）在未遊玩時也會於背景常駐執行，佔用不少電腦資源。  
依下方步驟設定後，只會在**你親自啟動 Google Play 遊戲時**才執行。

> [!IMPORTANT]
> **Google Play 遊戲更新後設定會恢復原狀。** 每次更新後請重新執行第 1 步。

### 準備：以系統管理員身分開啟 PowerShell
1. 按下鍵盤上的 **Windows 鍵**。
2. 輸入 `powershell`（**不要按 Enter**）。
3. 在搜尋結果中的 **Windows PowerShell** 上按右鍵，選擇**以系統管理員身分執行**。

### 1. 停止自動在背景啟動（平時）
在系統管理員 PowerShell 貼上以下指令並按 **Enter**，接著**重新開機**。

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
```

若仍未生效，請依序執行下面兩行指令：

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
Get-Service 'GooglePlayGames*' | Stop-Service -Force
```

### 2. 改版日（遊戲需要更新時）

> [!IMPORTANT]
> 套用第 1 步後，**遊戲更新（改版檔案）將無法自動下載。**

僅開啟 Google Play 遊戲無法更新，請**先**在系統管理員 PowerShell 執行以下指令，再開啟 Google Play 遊戲更新棕色塵埃2。

```powershell
Get-Service 'GooglePlayGames*' | Start-Service
```

### 3. 恢復原狀（僅在需要時執行）

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Automatic
```

> [!TIP]
> **額外提示：** 遊戲設定中的 **FPS 建議選擇 60 或 120**。**無限制**會佔用大量電腦資源。

<p align="right"><a href="README.md#繁體中文">← 返回 README（繁體中文）</a></p>
