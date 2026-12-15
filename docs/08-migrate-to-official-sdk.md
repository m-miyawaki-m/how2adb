# 08. 正式版への入れ替え手順書: Android SDK と adb を公式配布物に統一する

## 概要

- **目的**: 社内配布の zip、パッケージマネージャ版（Homebrew / apt / Chocolatey / Scoop など）、他ツール同梱の adb、古いバージョンなど「出どころがバラバラな SDK と adb」を、**Google の公式配布物 1 系統** にそろえる。
- **入れ替え先（正式版）**:
  - Android SDK → **Android Studio の SDK Manager**、または **Command-line Tools の `sdkmanager`** で入れたもの
  - adb → その SDK の **`platform-tools`**（Android Studio を使わない場合のみ、公式の Platform-Tools 単体 zip でもよい）
- **基本方針**: 「**SDK ルートは 1 か所、adb は 1 つ、PATH の先頭はその adb**」。古いものは消す前に **止める・退避する** だけにして、動作確認が済んでから削除する。
- **流れ**: ① 現状調査 → ② バックアップ → ③ 旧版の停止 → ④ 正式版の導入 → ⑤ 環境変数・PATH 更新 → ⑥ Android Studio の SDK パス設定 → ⑦ 動作確認 → ⑧ 旧版の削除（問題があれば切り戻し）。
- **一番多い失敗**: 古い adb が PATH の前のほうに残っていて、**別バージョンの adb サーバー同士が奪い合う**（`adb server version (xx) doesn't match this client (yy); killing...` が繰り返し出る）。

仕組みは [01. 概念編](01-concepts.md)、通常のインストール手順は [02. 利用方法編](02-usage.md) を参照。

> 前提: 2026 年 12 月時点。Platform-Tools の最新安定版は 37.0.3（Canary で 37.0.4）。数字は [公式リリースノート](https://developer.android.com/tools/releases/platform-tools) で必ず確認すること。

---

## 1. 入れ替えの考え方

### 1.1 なぜ正式版にそろえるのか

| 理由 | 中身 |
|---|---|
| **adb サーバーの衝突をなくす** | adb は PC 上で 1 つのサーバー（既定ポート 5037）を共有する。クライアントとサーバーのバージョンが違うと、サーバーを強制終了して起動し直す。2 種類の adb が交互に使われると、接続が切れたり端末が `offline` になったりを繰り返す。 |
| **自動更新に乗る** | Android Studio の SDK Manager 管理下にあれば、更新通知から最新版に上げられる。公式リリースノートも「Android Studio を使うなら SDK Manager / `sdkmanager` で入れたものを使う」ことを勧めている。 |
| **新しい端末・機能への対応** | Android 17（API 37）など新しい OS や、ワイヤレスデバッグ（`adb pair --qr` など）の改善は新しい Platform-Tools にしか入らない。 |
| **出どころの保証** | 公式 URL（`dl.google.com`）から取得し、ライセンスに同意したものだけを使える。社内 zip や同梱品は中身・改変の有無・ライセンス同意の状態が分からない。 |
| **トラブル時に公式情報がそのまま使える** | ディレクトリ構成が公式どおりなら、公式ドキュメントやエラーメッセージの指示がそのまま当てはまる。 |

### 1.2 互換性の考え方

- **adb は後方互換**: 新しい adb は古い端末（古い adbd）にもつながる。端末側に合わせて古い adb を残す必要は基本的にない。
- **SDK のパッケージは「SDK ルート」単位で見る**: Gradle（Android Gradle Plugin）は `local.properties` の `sdk.dir` または `ANDROID_HOME` で SDK ルートを探し、その中の `platforms;android-XX`・`build-tools;XX` を使う。**SDK ルートを替えたら、プロジェクトが要求するパッケージを新しいルートにも入れ直す** 必要がある。
- **Build-Tools / NDK / CMake のバージョン固定に注意**: `build.gradle` で `buildToolsVersion` や `ndkVersion` を固定しているプロジェクトは、同じバージョンを新しい SDK に入れる。
- **AVD（エミュレータ）は SDK とは別の場所**: AVD は `~/.android/avd/`（`ANDROID_AVD_HOME` / `ANDROID_USER_HOME` で変更可）にある。SDK を入れ替えても AVD 自体は残るが、AVD が参照する **システムイメージ**（`system-images;...`）は新しい SDK にも入れる必要がある。
- **adb の認証鍵は SDK の外**: `~/.android/adbkey` と `adbkey.pub` は SDK の外にあるので、adb を替えても端末の「USB デバッグを許可」は基本的にやり直し不要（鍵を消さない限り）。
- **CI やスクリプト**: `ANDROID_SDK_ROOT` やフルパス（例: `/opt/android-sdk/platform-tools/adb`）を直書きしているスクリプトは、入れ替え後に直す対象。

### 1.3 「正式版」と「非公式・古い入手元」の見分け方

| 種類 | 典型的な場所 | 扱い |
|---|---|---|
| ✅ Android Studio の SDK Manager | Windows: `%LOCALAPPDATA%\Android\Sdk` / macOS: `~/Library/Android/sdk` / Linux: `~/Android/Sdk` | **入れ替え先** |
| ✅ `sdkmanager` で入れた SDK | `$ANDROID_HOME/`（`cmdline-tools/latest/` を含む） | **入れ替え先** |
| ✅ 公式 Platform-Tools 単体 zip | 任意（例: `C:\Android\platform-tools`） | Android Studio を使わない人のみ可 |
| ⚠ Homebrew（`android-platform-tools` / `android-commandlinetools`） | `/opt/homebrew/bin/adb` など | 中身は公式だが更新経路が別。SDK Manager と二重管理になりやすい |
| ⚠ apt の `adb` / `android-sdk` パッケージ | `/usr/bin/adb`、`/usr/lib/android-sdk` | ディストリ版で古いことが多い |
| ⚠ Chocolatey / Scoop の adb | `C:\ProgramData\chocolatey\bin\adb.exe`、`~\scoop\shims\adb.exe` | 二重管理になりやすい |
| ❌ 他ツール同梱の adb | スマホ管理ソフト、ミラーリングツール（scrcpy の Windows 版など）、Genymotion、各社ドライバツール、ゲーム用エミュレータ | 古い adb サーバーを勝手に起動することがある |
| ❌ 社内配布 zip / 古い `tools/` 構成 | 任意。`tools/bin/sdkmanager` がある | 古い構成。`cmdline-tools/latest/` へ移行する |

---

## 2. 事前の確認（現状調査）

作業前に「今どの adb と SDK が使われているか」を記録する。結果はメモ帳などに貼って残しておく（切り戻しで使う）。

### 2.1 どの adb が使われているか

```bash
# macOS / Linux
which -a adb          # PATH 上の adb をすべて表示（上が優先）
adb version           # バージョンとインストール場所（"Installed as ..."）
```

```powershell
# Windows（PowerShell）
where.exe adb                         # PATH 上の adb をすべて表示（上が優先）
Get-Command adb -All | Format-List Source
adb version
```

`adb version` の出力例:

```
Android Debug Bridge version 1.0.41
Version 37.0.3-xxxxxxx
Installed as /Users/me/Library/Android/sdk/platform-tools/adb
Running on Darwin ...
```

- **2 行目の `Version`** が Platform-Tools のバージョン。
- **`Installed as`** が実体の場所。シンボリックリンクやシム（Homebrew / Scoop）の先がここで分かる。
- `which -a` / `where` で **2 つ以上出たら、入れ替えの対象がある** ということ。

### 2.2 SDK ルートと環境変数

```bash
# macOS / Linux
echo "ANDROID_HOME=$ANDROID_HOME"
echo "ANDROID_SDK_ROOT=$ANDROID_SDK_ROOT"
echo "$PATH" | tr ':' '\n' | grep -nEi 'android|platform-tools|sdk'
grep -nE 'ANDROID_|platform-tools' ~/.zshrc ~/.bashrc ~/.bash_profile ~/.profile 2>/dev/null
```

```powershell
# Windows
[Environment]::GetEnvironmentVariable("ANDROID_HOME","User")
[Environment]::GetEnvironmentVariable("ANDROID_HOME","Machine")
[Environment]::GetEnvironmentVariable("ANDROID_SDK_ROOT","User")
[Environment]::GetEnvironmentVariable("ANDROID_SDK_ROOT","Machine")
$env:Path -split ';' | Select-String -Pattern 'android|platform-tools|sdk'
```

- `ANDROID_SDK_ROOT` は **非推奨**。公式は `ANDROID_HOME` を使うよう案内しており、両方あると Android Studio と AGP は **値が一致しているか** をチェックする（食い違うとエラーや警告の原因）。
- Windows は **ユーザー変数とシステム変数の両方** を見る。PATH はシステム → ユーザーの順に連結されるので、システム側に古い adb があるとそちらが勝つ。

### 2.3 Android Studio とプロジェクトの SDK パス

- Android Studio: **Settings → Languages & Frameworks → Android SDK** の **Android SDK Location** を記録。
- 各プロジェクト: `local.properties` の `sdk.dir=` を記録。

### 2.4 インストール済みパッケージ

```bash
sdkmanager --list_installed       # 今の SDK に入っているパッケージ
```

`sdkmanager` が古い（`tools/bin/sdkmanager`）か存在しない場合は、SDK ルート直下のフォルダ一覧（`platforms/`、`build-tools/`、`system-images/`、`ndk/`、`cmake/`）を記録すれば十分。

### 2.5 複数の adb サーバーが動いていないか

```bash
# macOS / Linux
ps aux | grep -i '[a]db'
lsof -nP -iTCP:5037 -sTCP:LISTEN     # 5037 を握っているプロセス
```

```powershell
# Windows
Get-Process adb -ErrorAction SilentlyContinue | Select-Object Id, Path
netstat -ano | findstr :5037
```

`Path` が SDK 以外（スマホ管理ソフトのフォルダなど）を指していたら、それが **同梱 adb の常駐** 。そのツールの自動起動を止めるのも入れ替え作業に含める。

---

## 3. バックアップ

| 対象 | 方法 | 理由 |
|---|---|---|
| 旧 SDK フォルダ | **削除せずリネーム** して残す（例: `sdk` → `sdk.old-20261215`） | 切り戻し用。容量が厳しければ動作確認後に消す |
| シェル設定 | `cp ~/.zshrc ~/.zshrc.bak-20261215` など | PATH を戻せるように |
| Windows の環境変数 | 2.2 の出力を保存。PATH は `[Environment]::GetEnvironmentVariable("Path","User")` と `"Machine"` を両方保存 | GUI で消すと戻せない |
| `~/.android/` | フォルダごとコピー（特に `adbkey`、`adbkey.pub`、`avd/`） | 認証鍵と AVD を守る |
| `local.properties` | Git 管理外のことが多いので手元にコピー | `sdk.dir` を戻せるように |

> `~/.android/adbkey` を失うと、全端末で「USB デバッグを許可しますか？」をやり直すことになる。

---

## 4. 旧版の停止と削除

### 4.1 adb サーバーを止める

```bash
adb kill-server        # いま PATH で見えている adb で止める
```

複数の adb がある場合は、**それぞれのフルパスで** 止めるのが確実:

```bash
/usr/bin/adb kill-server
/opt/homebrew/bin/adb kill-server
```

それでも残るなら（2.5 で確認したプロセス）:

```bash
pkill -f adb                      # macOS / Linux
```

```powershell
Stop-Process -Name adb -Force     # Windows
```

あわせて、**Android Studio・エミュレータ・同梱 adb を持つツール（スマホ管理ソフト、ミラーリングツールなど）を終了** し、そのツールの「起動時に自動実行」を切っておく。

### 4.2 入手元ごとの削除・無効化

**動作確認（8 章）が済むまでは「PATH から外す・リネームする」だけ** にとどめ、本当に削除するのは確認が済んでからにするのがおすすめ。

| 入手元 | 削除コマンド / 操作 |
|---|---|
| Homebrew | `brew uninstall --cask android-platform-tools`（`android-commandlinetools`、`android-sdk` も同様。`brew list --cask \| grep android` で確認） |
| apt（Debian / Ubuntu） | `sudo apt remove adb fastboot android-sdk-platform-tools`（入っているものだけ。`dpkg -l \| grep -E 'adb\|android'` で確認） |
| Chocolatey | `choco uninstall adb`（パッケージ名は `choco list` で確認） |
| Scoop | `scoop uninstall adb` |
| 社内配布 zip / 手動展開 | フォルダをリネーム（例: `C:\tools\adb` → `C:\tools\adb.old`）し、PATH から外す |
| 他ツール同梱 | そのツールのフォルダの adb は **消さない**（ツールが壊れる）。代わりに PATH から外し、ツール側の設定で「カスタム adb のパス」を正式版に向けられるなら向ける |
| 古い SDK（`tools/` 構成） | SDK フォルダごとリネームして退避 |

---

## 5. 正式版の導入

### 5.1 Android Studio を使う場合（推奨）

1. [Android Studio](https://developer.android.com/studio) を公式サイトから入れる（入っていれば最新に更新）。
2. **More Actions → SDK Manager**（またはプロジェクトを開いて **Tools → SDK Manager**）。
3. **Android SDK Location** を新しい SDK ルートにする。既定の場所をそのまま使うのが無難:
   - Windows: `%LOCALAPPDATA%\Android\Sdk`
   - macOS: `~/Library/Android/sdk`
   - Linux: `~/Android/Sdk`
   > 旧 SDK と同じ場所を使う場合は、3 章でリネームしてから空の状態で指定する。古いフォルダの上に重ねると、古い構成（`tools/` など）が混ざったままになる。
4. **SDK Tools** タブで次を入れる:
   - Android SDK Platform-Tools
   - Android SDK Build-Tools（プロジェクトが固定していればそのバージョンも。「Show Package Details」で選ぶ）
   - Android Emulator
   - **Android SDK Command-line Tools (latest)**（ターミナルで `sdkmanager` を使うため）
5. **SDK Platforms** タブで、2.4 で記録した API レベル（と使っていたシステムイメージ）を入れる。
6. **Apply**。ライセンスに同意してダウンロード。

### 5.2 Android Studio を使わない場合（CI・サーバー・adb だけ使う人）

**SDK 一式が必要な場合**: Command-line Tools を公式から取得して `sdkmanager` で入れる。

```bash
# 例: Linux。zip は https://developer.android.com/studio の「Command line tools only」から取得
export ANDROID_HOME="$HOME/Android/Sdk"
mkdir -p "$ANDROID_HOME/cmdline-tools"
unzip commandlinetools-linux-*_latest.zip -d "$ANDROID_HOME/cmdline-tools"
mv "$ANDROID_HOME/cmdline-tools/cmdline-tools" "$ANDROID_HOME/cmdline-tools/latest"   # ← latest 階層が重要

"$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --licenses
"$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" \
  "platform-tools" "platforms;android-37" "build-tools;37.0.0"
```

- JDK 17 以上が必要。
- 2.4 で記録したパッケージ（`system-images;...`、`ndk;...`、`cmake;...` など）も同じように入れる。

**adb だけでよい場合**: 公式の Platform-Tools 単体 zip を展開するだけ。

| OS | URL（常に最新版を指す。ライセンスに同意して取得） |
|---|---|
| Windows | `https://dl.google.com/android/repository/platform-tools-latest-windows.zip` |
| macOS | `https://dl.google.com/android/repository/platform-tools-latest-darwin.zip` |
| Linux | `https://dl.google.com/android/repository/platform-tools-latest-linux.zip` |

展開先は 1 か所に決める（例: Windows `C:\Android\platform-tools`、macOS / Linux `~/Android/platform-tools`）。Android Studio を後から入れる予定があるなら、最初から 5.1 にしておくほうが二重管理にならない。

---

## 6. 環境変数と PATH の更新

### 6.1 設定する内容

| 変数 | 値 |
|---|---|
| `ANDROID_HOME` | 新しい SDK ルート |
| `ANDROID_SDK_ROOT` | **削除する**（残すなら `ANDROID_HOME` と同じ値にする） |
| `PATH` | `$ANDROID_HOME/platform-tools`、`$ANDROID_HOME/emulator`、`$ANDROID_HOME/cmdline-tools/latest/bin` を **既存 PATH より前** に置く。旧 adb のフォルダは PATH から外す |

### 6.2 macOS（zsh）

`~/.zshrc` の古い `ANDROID_*` 行・旧 adb の PATH 行を消して（またはコメントアウトして）、次を書く:

```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"
unset ANDROID_SDK_ROOT
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
```

- `~/.zprofile`、`~/.bash_profile`、`/etc/paths.d/` にも古い設定がないか確認する。
- Homebrew の `/opt/homebrew/bin` が PATH の前にあっても、上のように **SDK のパスを先頭に** 置けば SDK の adb が勝つ。ただし Homebrew 版は 4.2 でアンインストールしておくのが確実。
- 反映: 新しいターミナルを開く（または `source ~/.zshrc` のあと `hash -r`）。

### 6.3 Linux（bash）

`~/.bashrc`（ログインシェルなら `~/.profile` も）に:

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
unset ANDROID_SDK_ROOT
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
```

- `/etc/environment` や `/etc/profile.d/*.sh` にシステム全体の古い設定がないかも確認する。
- apt 版を消さずに残すなら、`/usr/bin/adb` より前に SDK が来ていることを `which -a adb` で確認する。
- USB 接続には udev ルールが必要（apt の `android-sdk-platform-tools-common` などが入れていたことがある）。apt 版を消して USB 端末が見えなくなったら、11 章を参照。
- 反映: `source ~/.bashrc && hash -r`

### 6.4 Windows

GUI: **スタート → 「環境変数」→ 環境変数を編集**。

1. **ユーザー環境変数** に `ANDROID_HOME` = `%LOCALAPPDATA%\Android\Sdk` の実パス（例: `C:\Users\me\AppData\Local\Android\Sdk`）を作る。
2. `ANDROID_SDK_ROOT` を **ユーザー・システムの両方から** 削除する。
3. ユーザーの `Path` に次を追加し、**上へ移動** で先頭寄りにする:
   - `%ANDROID_HOME%\platform-tools`
   - `%ANDROID_HOME%\emulator`
   - `%ANDROID_HOME%\cmdline-tools\latest\bin`
4. **システムの `Path`** に旧 adb のフォルダ（`C:\tools\adb`、`C:\ProgramData\chocolatey\bin` 内の adb など）があれば外す。システム Path はユーザー Path より先に検索されるため、ここに残っていると負ける（変更には管理者権限が必要）。

PowerShell で行う場合（ユーザー変数のみ）:

```powershell
$sdk = "$env:LOCALAPPDATA\Android\Sdk"
[Environment]::SetEnvironmentVariable("ANDROID_HOME", $sdk, "User")
[Environment]::SetEnvironmentVariable("ANDROID_SDK_ROOT", $null, "User")

$old = [Environment]::GetEnvironmentVariable("Path", "User")
$add = "$sdk\platform-tools;$sdk\emulator;$sdk\cmdline-tools\latest\bin"
[Environment]::SetEnvironmentVariable("Path", "$add;$old", "User")
```

- 反映: **開いているターミナル・Android Studio・VS Code をすべて閉じて開き直す**（環境変数は起動時に読み込まれる）。確実なのはサインアウト／再起動。
- Platform-Tools は Universal C Runtime が必要。DLL が見つからないエラーが出たら Windows Update で入れる。
- USB 接続には端末メーカーの USB ドライバ（Pixel は SDK Manager の **Google USB Driver**）が必要な場合がある。

---

## 7. Android Studio とプロジェクトの SDK パス設定

1. **Settings → Languages & Frameworks → Android SDK** の **Android SDK Location** が新しい SDK ルートになっているか確認する。
2. 各プロジェクトの `local.properties`:

   ```properties
   sdk.dir=/Users/me/Library/Android/sdk
   ```

   Windows はバックスラッシュをエスケープする（`sdk.dir=C\:\\Users\\me\\AppData\\Local\\Android\\Sdk`）。ファイルを消してプロジェクトを開き直すと、Android Studio が今の SDK パスで作り直してくれる。
3. **File → Sync Project with Gradle Files**。足りないパッケージがあれば、エラー中のリンクから入れられる。
4. Android Studio 内蔵のターミナルや **Device Manager / Running Devices** は Android Studio の SDK の adb を使う。ターミナルの adb とバージョンがそろっていれば衝突しない。
5. AVD: **Device Manager** で既存 AVD が起動するか確認。システムイメージがないと言われたら、SDK Manager の **SDK Platforms → Show Package Details** から入れる。

---

## 8. 動作確認

新しいターミナルで、上から順に確認する。

```bash
which -a adb            # Windows: where.exe adb
adb version             # Version が新しい番号、Installed as が新 SDK の platform-tools
adb kill-server
adb start-server
adb devices -l          # 端末が "device" で表示される（unauthorized なら端末側で許可）
sdkmanager --version
sdkmanager --list_installed
emulator -list-avds
```

確認ポイント:

- [ ] `which -a adb` / `where adb` の **1 行目が新 SDK の `platform-tools`**。できれば 1 行だけ。
- [ ] `adb version` の `Installed as` が新 SDK を指す。
- [ ] 端末を挿したまま何度か `adb devices` を実行しても、`adb server version ... doesn't match` が出ない。
- [ ] Android Studio からアプリを実行でき、Logcat が流れる。
- [ ] Gradle のビルド（`./gradlew assembleDebug`）が通る。
- [ ] ワイヤレスデバッグを使う人は `adb pair` / `adb connect` もやり直して確認。
- [ ] CI・自作スクリプトがフルパスや `ANDROID_SDK_ROOT` を使っていないか（`grep -rn 'ANDROID_SDK_ROOT\|platform-tools' .` で検索）。

すべて OK なら、退避していた旧 SDK フォルダ・旧 adb フォルダ・パッケージマネージャ版を削除してよい。容量に余裕があるなら、1〜2 週間は退避したまま様子を見ると安心。

---

## 9. 切り戻し（ロールバック）

新しい環境で問題が出て、すぐに作業を続けたい場合:

1. `adb kill-server`、Android Studio を終了。
2. シェル設定を戻す: `cp ~/.zshrc.bak-20261215 ~/.zshrc`（Windows は保存した PATH / `ANDROID_HOME` を `SetEnvironmentVariable` で戻す）。
3. 退避した旧 SDK フォルダ名を元に戻す（例: `sdk.old-20261215` → `sdk`）。
4. Android Studio の **Android SDK Location** と `local.properties` の `sdk.dir` を旧パスに戻す。
5. パッケージマネージャ版を消していたら入れ直す（`brew install --cask android-platform-tools` など）。
6. ターミナルを開き直し、8 章と同じコマンドで「旧環境に戻っていること」を確認。

> 切り戻しは一時的な措置。原因（多くは特定の Build-Tools / NDK バージョン不足、スクリプトのパス直書き、ドライバ）を調べて、正式版に合わせて直すのがゴール。

---

## 10. Windows / macOS / Linux の違いまとめ

| 項目 | Windows | macOS | Linux |
|---|---|---|---|
| 既定の SDK ルート | `%LOCALAPPDATA%\Android\Sdk` | `~/Library/Android/sdk` | `~/Android/Sdk` |
| adb の場所の確認 | `where.exe adb` | `which -a adb` | `which -a adb` |
| 環境変数の設定先 | ユーザー / システム環境変数 | `~/.zshrc`（`~/.zprofile`） | `~/.bashrc` / `~/.profile` |
| PATH の優先 | **システム Path → ユーザー Path** の順 | 先に書いたものが優先 | 先に書いたものが優先 |
| よくある非公式版 | Chocolatey / Scoop、スマホ管理ソフト同梱、社内 zip | Homebrew cask | apt の `adb` / `android-sdk` |
| USB 接続の前提 | メーカーの USB ドライバ（Pixel は Google USB Driver） | 追加不要（37.0.4 以降はローカルネットワーク許可を求められることがある） | udev ルールと `plugdev` グループ |
| 反映のしかた | アプリを全部閉じて開き直す（確実なのは再起動） | 新しいターミナル | 新しいターミナル / 再ログイン |

---

## 11. よくあるトラブル

| 症状 | 原因 | 対処 |
|---|---|---|
| `adb server version (41) doesn't match this client (40); killing...` が繰り返し出る | 2 種類の adb が交互にサーバーを起動している | 2.1 / 2.5 で犯人を特定。PATH から外す・同梱ツールを終了して自動起動を切る・Android Studio とターミナルの adb を同じものにする |
| 端末が `offline` / すぐ切れる | 上と同じ、または古い adb | 正式版の最新 adb に統一して `adb kill-server` |
| `adb: command not found` / `'adb' は認識されていません` | PATH 未反映 | ターミナル（Windows はアプリ全部）を開き直す。`echo $PATH` で `platform-tools` があるか確認 |
| `which adb` が旧パスのまま | シェルのコマンドキャッシュ | `hash -r`（zsh / bash）か新しいターミナル |
| Gradle: `SDK location not found` | `local.properties` / `ANDROID_HOME` が未設定・旧パス | 7 章のとおり `sdk.dir` を直す |
| Gradle: `ANDROID_SDK_ROOT ... and ANDROID_HOME ... point to different locations` 系のエラー | 両方の変数が違う値 | `ANDROID_SDK_ROOT` を消す（残すなら同じ値に） |
| `Failed to find Build Tools revision XX` / `NDK not configured` | 新 SDK にそのバージョンがない | SDK Manager の Show Package Details、または `sdkmanager "build-tools;XX"` / `"ndk;XX"` で入れる |
| `sdkmanager` が `Could not determine SDK root` | `cmdline-tools/latest/` 階層になっていない | 5.2 のとおり `latest` フォルダに置き直す |
| `sdkmanager` が Java のエラー | JDK が古い | JDK 17 以上を `JAVA_HOME` に（Android Studio 同梱の JBR でも可） |
| エミュレータが起動しない / イメージがない | システムイメージを新 SDK に入れていない | SDK Manager でシステムイメージを入れる |
| Linux で `no permissions (missing udev rules?)` | apt 版を消したら udev ルールも消えた | 端末メーカー（Google 製なら `51-android.rules`）の udev ルールを入れ、ユーザーを `plugdev` に追加して再ログイン |
| Windows で USB 端末が見えない | ドライバ | デバイスマネージャで確認。Pixel は SDK Manager の Google USB Driver、他社はメーカー配布のドライバ |
| ミラーリングツールなどが動かなくなった | ツールが同梱 adb の場所を前提にしている | ツールの設定で adb のパスを新 SDK の `platform-tools` に向ける（設定がなければ環境変数 `ADB` などツールの説明を確認） |
| 全端末で「USB デバッグを許可しますか？」が再表示 | `~/.android/adbkey` が変わった | 3 章のバックアップから戻すか、端末側で許可し直す |

---

## 12. 作業チェックリスト（印刷用）

1. [ ] `which -a adb` / `where adb`、`adb version`、`ANDROID_HOME` / `ANDROID_SDK_ROOT`、PATH を記録した
2. [ ] Android Studio の SDK Location、`local.properties`、`sdkmanager --list_installed` を記録した
3. [ ] 旧 SDK フォルダをリネームで退避、シェル設定・環境変数・`~/.android/` をバックアップした
4. [ ] `adb kill-server`、同梱 adb を持つツールを終了・自動起動オフにした
5. [ ] パッケージマネージャ版を削除、または PATH から外した
6. [ ] SDK Manager（または `sdkmanager`）で Platform-Tools・Build-Tools・Platform・Emulator・Command-line Tools・必要なシステムイメージを入れた
7. [ ] `ANDROID_HOME` を設定、`ANDROID_SDK_ROOT` を削除、PATH の先頭に新 SDK を置いた
8. [ ] Android Studio と `local.properties` の SDK パスを新 SDK にした
9. [ ] 8 章の動作確認をすべて通した
10. [ ] 一定期間後に旧 SDK・旧 adb を削除した

---

## 参考（公式）

- [SDK Platform-Tools リリースノート](https://developer.android.com/tools/releases/platform-tools)（最新版・ダウンロード URL・OS ごとの注意）
- [環境変数](https://developer.android.com/tools/variables)（`ANDROID_HOME`、`ANDROID_SDK_ROOT` の非推奨、`ANDROID_USER_HOME`、`ANDROID_AVD_HOME`）
- [sdkmanager](https://developer.android.com/tools/sdkmanager)
- [Android Studio のダウンロード](https://developer.android.com/studio)（Command line tools only もここ）
- [Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
