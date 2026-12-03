# 구글 플레이 게임즈(PC) 판 팁 · Google Play Games (PC) Tips

**[한국어](#한국어) · [English](#english) · [日本語](#日本語) · [繁體中文](#繁體中文)**

> BD2 Mod Framework 기능이 아니라, 구글 플레이 게임즈 PC 판으로 브라운더스트2를 하는 분을 위한 비공식 팁입니다. Windows 설정을 바꾸는 일이니 본인 판단으로 쓰세요.

---

## 한국어

구글 플레이 게임즈는 게임을 하지 않을 때도 뒤에서 켜져 컴퓨터 자원을 꽤 많이 씁니다. 아래처럼 하면 **구글 플레이 게임즈를 직접 실행할 때만** 켜집니다.

※ **구글 플레이 게임즈가 업데이트되면 원래대로 돌아가니 1번을 다시 해 주세요.**

### PowerShell 을 관리자 권한으로 여는 법
1. 키보드의 **Windows 키**를 누릅니다.
2. `powershell` 이라고 입력합니다(엔터는 누르지 않음).
3. 위에 뜬 **Windows PowerShell** 을 마우스 오른쪽 버튼으로 누르고 **관리자 권한으로 실행**을 고릅니다.

### 1. 자동으로 켜지지 않게 하기 (평소)
관리자 PowerShell 에 아래를 붙여 넣고 엔터 → **컴퓨터를 다시 시작**합니다.

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
```

안 되면 아래 두 줄을 차례로 실행합니다.

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
Get-Service 'GooglePlayGames*' | Stop-Service -Force
```

### 2. 게임 패치 날 (업데이트를 받아야 할 때)
1번을 해 두면 **게임 업데이트(패치)가 받아지지 않습니다.** 구글 플레이 게임즈를 실행하는 것만으로는 안 되고, 관리자 PowerShell 에서 아래를 먼저 실행한 뒤 구글 플레이 게임즈를 켜고 브라운더스트2를 업데이트합니다.

```powershell
Get-Service 'GooglePlayGames*' | Start-Service
```

### 3. 원래대로 되돌리기 (필요할 때만)
```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Automatic
```

### 추가 팁
- 게임 설정의 **FPS 는 60 또는 120** 을 추천합니다. **무제한**은 자원을 많이 씁니다.

---

## English

Google Play Games for PC keeps running in the background even when you are not playing, and uses a fair amount of resources. With the steps below it only starts **when you launch Google Play Games yourself**.

※ **Updating Google Play Games resets this, so redo step 1 after each update.**

### Opening PowerShell as administrator
1. Press the **Windows key**.
2. Type `powershell` (do not press Enter).
3. Right-click **Windows PowerShell** and choose **Run as administrator**.

### 1. Stop it from starting automatically (normal use)
Paste the line below into the administrator PowerShell, press Enter, then **restart your PC**.

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
```

If that does not work, run these two lines in order.

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
Get-Service 'GooglePlayGames*' | Stop-Service -Force
```

### 2. On patch day (when the game needs an update)
After step 1, **game updates (patches) will not download.** Launching Google Play Games alone is not enough: run the line below in an administrator PowerShell first, then start Google Play Games and update Brown Dust 2.

```powershell
Get-Service 'GooglePlayGames*' | Start-Service
```

### 3. Undo (only if you need to)
```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Automatic
```

### Extra tip
- In the game settings, **60 or 120 FPS** is recommended. **Unlimited** uses a lot of resources.

---

## 日本語

Google Play Games(PC版)は、ゲームをしていないときもバックグラウンドで動き、パソコンのリソースをかなり使います。下の手順で、**Google Play Games を自分で起動したときだけ**動くようになります。

※ **Google Play Games がアップデートされると元に戻るので、そのたびに 1 をやり直してください。**

### PowerShell を管理者として開く
1. キーボードの **Windows キー**を押します。
2. `powershell` と入力します(Enter は押さない)。
3. 表示された **Windows PowerShell** を右クリックし、**管理者として実行**を選びます。

### 1. 自動で起動しないようにする(普段)
管理者の PowerShell に下の行を貼り付けて Enter → **パソコンを再起動**します。

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
```

うまくいかないときは、下の 2 行を順に実行します。

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
Get-Service 'GooglePlayGames*' | Stop-Service -Force
```

### 2. パッチの日(ゲームのアップデートが必要なとき)
1 をしておくと、**ゲームのアップデート(パッチ)がダウンロードされません。** Google Play Games を起動するだけでは足りないので、先に管理者の PowerShell で下の行を実行してから Google Play Games を起動し、ブラウンダスト2をアップデートします。

```powershell
Get-Service 'GooglePlayGames*' | Start-Service
```

### 3. 元に戻す(必要なときだけ)
```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Automatic
```

### おまけ
- ゲーム設定の **FPS は 60 か 120** がおすすめです。**無制限**はリソースを多く使います。

---

## 繁體中文

Google Play 遊戲(PC 版)在沒玩遊戲時也會在背景執行,佔用不少電腦資源。照下面做,就只會在**你自己啟動 Google Play 遊戲時**才執行。

※ **Google Play 遊戲更新後會恢復原狀,每次更新後請重做第 1 步。**

### 以系統管理員身分開啟 PowerShell
1. 按下鍵盤的 **Windows 鍵**。
2. 輸入 `powershell`(不要按 Enter)。
3. 在出現的 **Windows PowerShell** 上按右鍵,選擇**以系統管理員身分執行**。

### 1. 不讓它自動啟動(平常)
在系統管理員 PowerShell 貼上下面這行並按 Enter → **重新開機**。

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
```

如果不行,請依序執行下面兩行。

```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Manual
Get-Service 'GooglePlayGames*' | Stop-Service -Force
```

### 2. 改版日(遊戲需要更新時)
做了第 1 步後,**遊戲更新(改版)不會下載。** 只啟動 Google Play 遊戲是不夠的,請先在系統管理員 PowerShell 執行下面這行,再啟動 Google Play 遊戲並更新棕色塵埃2。

```powershell
Get-Service 'GooglePlayGames*' | Start-Service
```

### 3. 恢復原狀(需要時才做)
```powershell
Get-Service 'GooglePlayGames*' | Set-Service -StartupType Automatic
```

### 額外提示
- 遊戲設定的 **FPS 建議 60 或 120**。**無限制**會佔用大量資源。
