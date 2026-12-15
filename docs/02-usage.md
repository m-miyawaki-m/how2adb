# 02. 利用方法編: 環境構築から日常のワークフローまで

## 概要

1. **SDK を入れる**: Android Studio の SDK Manager で入れるのが最も簡単。Android Studio なしなら Command-line Tools を配置して `sdkmanager` で入れる。
2. **PATH を通す**: `ANDROID_HOME` を SDK ルートに設定し、`platform-tools`・`emulator`・`cmdline-tools/latest/bin` を PATH に追加する。
3. **端末をつなぐ**: 端末で「開発者向けオプション」と「USB デバッグ」をオンにして USB 接続し、許可ダイアログで許可する。Wi‑Fi なら Android 11 以上の「ワイヤレスデバッグ」でペアリングする。
4. **使う**: `adb devices` で確認 → `adb install` → `adb logcat` で調べる、が基本の流れ。

前提となる仕組みは [01. 概念編](01-concepts.md)、各コマンドの詳細は [03. 主なコマンド編](03-commands.md) を参照。

---

## 1. SDK のインストール

### 方法 A: Android Studio で入れる（おすすめ）

1. Android Studio を起動し、**Settings（macOS は Preferences）→ Languages & Frameworks → Android SDK** を開く（ようこそ画面なら **More Actions → SDK Manager**）。
2. 画面上部の **Android SDK Location** が SDK ルート。メモしておく（PATH 設定で使う）。
3. **SDK Platforms** タブ: 使いたい API レベルにチェック（例: Android 17 / API 37）。
4. **SDK Tools** タブ: 次にチェックが入っていることを確認する。
   - Android SDK Build-Tools
   - Android SDK Platform-Tools
   - Android Emulator
   - **Android SDK Command-line Tools (latest)** ← 既定ではオフのことが多い。ターミナルで `sdkmanager` を使うなら入れる
5. **Apply** でダウンロード。

### 方法 B: Android Studio なしで入れる（CI・サーバー向け）

1. [Android Studio のダウンロードページ](https://developer.android.com/studio) 下部の「Command line tools only」から、OS 用の zip を取得する。
2. 次の **フォルダ構成になるように** 展開する（`latest` の階層が重要。これがないと `sdkmanager` が SDK ルートを正しく判定できない）。

   ```
   $ANDROID_HOME/
   └── cmdline-tools/
       └── latest/
           ├── bin/      # sdkmanager, avdmanager
           └── lib/
   ```

3. JDK が必要（最近の cmdline-tools は **JDK 17 以上**）。Android Studio 同梱の JBR を `JAVA_HOME` に指定してもよい。
4. 必要なパッケージを入れる。

   ```bash
   sdkmanager --licenses                       # ライセンスに一括同意
   sdkmanager "platform-tools" "emulator" \
              "platforms;android-37" "build-tools;37.0.0"
   ```

### Platform-Tools だけ欲しい場合

adb を使いたいだけなら、[SDK Platform-Tools のページ](https://developer.android.com/tools/releases/platform-tools) から単体の zip を落として展開するだけでもよい。ただし、Android Studio も使うなら **adb は 1 つに統一** すること（概念編 2.1 参照）。

---

## 2. 環境変数と PATH の設定

### 設定する変数

| 変数 | 値 | 用途 |
|---|---|---|
| `ANDROID_HOME` | SDK ルート | 各種ツールが SDK の場所を知るため（`ANDROID_SDK_ROOT` は古い名前で非推奨） |
| `PATH` に追加 | `$ANDROID_HOME/platform-tools` | `adb`, `fastboot` |
|  | `$ANDROID_HOME/emulator` | `emulator` |
|  | `$ANDROID_HOME/cmdline-tools/latest/bin` | `sdkmanager`, `avdmanager` |

> `emulator` は `tools/emulator`（古い場所）ではなく **`emulator/emulator`** を使う。PATH では `emulator` を `tools` より前に置く。

### macOS（zsh）

`~/.zshrc` に追記:

```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
```

反映: `source ~/.zshrc`

### Linux（bash）

`~/.bashrc` に追記:

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
```

### Windows（PowerShell）

ユーザー環境変数として永続的に設定する例:

```powershell
$sdk = "$env:LOCALAPPDATA\Android\Sdk"
[Environment]::SetEnvironmentVariable("ANDROID_HOME", $sdk, "User")
$old = [Environment]::GetEnvironmentVariable("Path", "User")
$add = "$sdk\platform-tools;$sdk\emulator;$sdk\cmdline-tools\latest\bin"
[Environment]::SetEnvironmentVariable("Path", "$add;$old", "User")
```

設定後、**ターミナルを開き直す**。GUI でやる場合は「システム環境変数の編集 → 環境変数」から同じ値を設定する。

### 確認

```bash
adb version          # Android Debug Bridge version ... / Version 37.x.x
which adb            # Windows は where adb。期待した SDK の adb か確認
sdkmanager --version
emulator -version
```

`which -a adb`（Windows は `where adb`）で **複数の adb が出てきたら要注意**。Homebrew や apt で入れた adb と SDK の adb が混在していると、サーバーのバージョン不一致で接続が不安定になる。

---

## 3. 実機を USB でつなぐ

### 3.1 端末側の準備

1. **設定 → デバイス情報（端末情報）→ ビルド番号** を 7 回タップ → 「開発者向けオプション」が有効になる。
   （メーカーによって場所が異なる。例: Pixel は「設定 → デバイス情報」、Galaxy は「設定 → 端末情報 → ソフトウェア情報」）
2. **設定 → システム → 開発者向けオプション → USB デバッグ** をオン。

### 3.2 PC 側の準備

| OS | 必要な作業 |
|---|---|
| macOS | 不要 |
| Windows | Pixel などは Google USB Driver（SDK Manager の SDK Tools にある）、他メーカーは各社の USB ドライバが必要な場合がある |
| Linux | udev ルールが必要なことがある。ユーザーを `plugdev` グループに入れ、`android-sdk-platform-tools-common` 等のパッケージ（ディストリビューションによる）を入れる |

### 3.3 接続と確認

```bash
adb devices
# List of devices attached
# 1A2B3C4D5E6F    unauthorized   ← 端末に許可ダイアログが出ている
```

端末の「USB デバッグを許可しますか？」で **許可**（自宅 PC なら「このパソコンからは常に許可」にチェック）。

```bash
adb devices -l
# 1A2B3C4D5E6F    device usb:1-1 product:... model:Pixel_9 device:... transport_id:1
```

`device` になれば完了。USB ケーブルは **データ通信対応** のものを使う（充電専用ケーブルでは認識されない）。

---

## 4. Wi‑Fi でつなぐ（ワイヤレスデバッグ）

前提: **Android 11 以上**、PC と端末が **同じネットワーク**（同じ Wi‑Fi）にいること。

### 方法 A: Android Studio から（最も簡単）

**Device Manager（または Running Devices）→ Pair Devices Using Wi‑Fi** を開き、端末の「ワイヤレスデバッグ → QR コードによるデバイスのペア設定」で QR を読み取る。

### 方法 B: ペアリングコードでつなぐ（コマンド）

1. 端末: **開発者向けオプション → ワイヤレスデバッグ** をオン → 項目名をタップして詳細画面を開く。
2. 端末: **ペア設定コードによるデバイスのペア設定** をタップ → 6 桁のコードと `IP:ペアリング用ポート` が表示される。
3. PC:

   ```bash
   adb pair 192.168.1.23:37155
   # Enter pairing code: 123456
   # Successfully paired to 192.168.1.23:37155 [guid=adb-...]
   ```

4. PC: ワイヤレスデバッグ画面上部の「IP アドレスとポート」（**ペアリング用とは別のポート**）に接続する。

   ```bash
   adb connect 192.168.1.23:41235
   adb devices
   ```

   ペア済みなら mDNS で自動的に見つかることも多い（`adb mdns services` で確認できる）。

### 方法 C: QR コードでつなぐ（コマンド、Platform-Tools 37.0.3 以降）

```bash
adb pair --qr
```

ターミナルに QR コードが表示されるので、端末の「QR コードによるデバイスのペア設定」で読み取る。

### 方法 D: 旧方式 `adb tcpip`（Android 10 以下でも可）

```bash
# いったん USB でつないだ状態で
adb tcpip 5555
adb shell ip -f inet addr show wlan0     # 端末の IP を確認
adb connect 192.168.1.23:5555
# USB を抜いても使える。戻すときは:
adb usb
```

> 旧方式は通信が暗号化されず、同じネットワークの他人も接続を試みられる。公共 Wi‑Fi では使わない。

### うまくいかないとき

- PC と端末が同じサブネットか（ゲスト Wi‑Fi や「AP アイソレーション」が有効だと通信できない）。
- 社内ネットワークなどで mDNS がブロックされていないか。
- `adb kill-server` してから再度 `adb pair` / `adb connect`。
- 端末のワイヤレスデバッグをオフ→オンすると接続用ポートが変わる。

---

## 5. エミュレータを使う

### Android Studio から

**Device Manager → ＋（Create Virtual Device）** でハードウェア（例: Pixel 9）とシステムイメージを選び、▶ で起動。

### コマンドから

```bash
# 1. システムイメージを入れる（Apple Silicon は arm64-v8a、Intel/AMD は x86_64）
sdkmanager "system-images;android-37;google_apis;x86_64"

# 2. AVD を作る
avdmanager create avd -n pixel_api37 \
  -k "system-images;android-37;google_apis;x86_64" -d pixel_9

# 3. 起動する
emulator -list-avds
emulator -avd pixel_api37

# 4. adb から見える
adb devices      # emulator-5554   device
```

> 高速に動かすには PC のハードウェア仮想化（Intel VT-x / AMD-V、Windows では WHPX または AEHD、Linux では KVM）が必要。`emulator -accel-check` で確認できる。

---

## 6. 典型的なワークフロー

### 6.1 アプリを入れて動かす

```bash
adb devices                                   # 1. 接続確認
./gradlew assembleDebug                       # 2. ビルド（APK は app/build/outputs/apk/debug/）
adb install -r app/build/outputs/apk/debug/app-debug.apk   # 3. インストール（-r で上書き）
adb shell am start -n com.example.app/.MainActivity        # 4. 起動
```

`./gradlew installDebug` を使えば 2 と 3 をまとめて実行できる。

### 6.2 クラッシュを調べる

```bash
adb logcat -c                                 # 1. ログをクリア
# 2. アプリでクラッシュを再現
adb logcat -b crash -d                        # 3. クラッシュバッファだけを表示
adb logcat --pid=$(adb shell pidof -s com.example.app)   # 動作中アプリのログだけを追う
```

### 6.3 データを初期状態に戻して再テスト

```bash
adb shell pm clear com.example.app            # アプリのデータとキャッシュを消す
adb shell am force-stop com.example.app       # 強制停止
```

### 6.4 権限の挙動を確認する

```bash
adb shell pm grant  com.example.app android.permission.CAMERA
adb shell pm revoke com.example.app android.permission.CAMERA
```

### 6.5 スクリーンショット・画面録画を PC に保存

```bash
adb exec-out screencap -p > screen.png
adb shell screenrecord /sdcard/demo.mp4       # Ctrl+C で停止（最大 3 分）
adb pull /sdcard/demo.mp4
```

### 6.6 ローカル開発サーバーに端末からアクセスする

PC の `localhost:3000` で動く API を、端末からも `localhost:3000` で叩けるようにする。

```bash
adb reverse tcp:3000 tcp:3000
```

### 6.7 複数台つないでいるとき

```bash
adb devices                    # シリアル番号を確認
adb -s emulator-5554 install app.apk
adb -d logcat                  # USB 接続の実機（1 台だけのとき）
adb -e shell                   # エミュレータ（1 台だけのとき）
export ANDROID_SERIAL=1A2B3C4D5E6F   # 以降の adb の既定対象にする
```

---

## 7. トラブルシューティング早見表

| 症状 | 確認すること / 対処 |
|---|---|
| `adb: command not found` | PATH に `platform-tools` が入っているか。ターミナルを開き直したか |
| `adb devices` に何も出ない | ケーブル（データ通信対応か）、USB デバッグがオンか、Windows はドライバ、Linux は udev |
| `unauthorized` | 端末の許可ダイアログ。出ないときは「USB デバッグ承認を取り消す」→ 再接続 |
| `offline` | ケーブル抜き差し → `adb kill-server` → 端末再起動 |
| `more than one device/emulator` | `-s <シリアル>` で対象を指定 |
| `adb server version (xx) doesn't match this client` | adb が複数ある。`which -a adb` で確認し 1 つに統一 |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | 署名が違う同名アプリが入っている → `adb uninstall <pkg>` してから入れ直す |
| `INSTALL_FAILED_VERSION_DOWNGRADE` | 古い versionCode を入れようとしている → `adb install -r -d` |
| ワイヤレスで繋がらない | 同じネットワークか、AP アイソレーション、mDNS ブロック、ポート番号の取り違え |

## 参考

- [SDK Platform Tools release notes](https://developer.android.com/tools/releases/platform-tools)
- [Android SDK Command-Line Tools](https://developer.android.com/tools/releases/cmdline-tools)
