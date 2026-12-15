# 03. 主なコマンド編: adb / sdkmanager / avdmanager / emulator

## 概要

- **adb** は「`adb <コマンド>`（PC 側で完結・端末とのやり取り）」と「`adb shell <コマンド>`（端末の中で実行）」の 2 層に分かれる。
- `adb shell` の中では、Android 独自のコマンド **`pm`（パッケージ）・`am`（アクティビティ）・`dumpsys`（状態ダンプ）・`settings`・`input`・`screencap`** などを使う。
- SDK の管理は **`sdkmanager`**、仮想端末の作成は **`avdmanager`**、起動は **`emulator`**。
- まずは「よく使う 20 個」（下の早見表）を覚え、残りは必要になったら引けば十分。

仕組みは [01. 概念編](01-concepts.md)、手順は [02. 利用方法編](02-usage.md) を参照。

---

## 0. よく使う 20 個の早見表

| やりたいこと | コマンド |
|---|---|
| 接続中の端末一覧 | `adb devices -l` |
| 対象端末を指定 | `adb -s <シリアル> ...` |
| APK をインストール（上書き） | `adb install -r app.apk` |
| アンインストール | `adb uninstall <パッケージ名>` |
| 端末のシェルに入る | `adb shell` |
| ログを見る | `adb logcat` |
| ログをクリア | `adb logcat -c` |
| PC → 端末にファイル送信 | `adb push <PCのパス> <端末のパス>` |
| 端末 → PC にファイル取得 | `adb pull <端末のパス> [PCのパス]` |
| スクリーンショット | `adb exec-out screencap -p > s.png` |
| 画面録画 | `adb shell screenrecord /sdcard/a.mp4` |
| アプリ起動 | `adb shell am start -n <pkg>/<Activity>` |
| アプリ強制停止 | `adb shell am force-stop <pkg>` |
| アプリのデータ消去 | `adb shell pm clear <pkg>` |
| インストール済みアプリ一覧 | `adb shell pm list packages -3` |
| 端末のプロパティ | `adb shell getprop ro.build.version.release` |
| 端末 → PC のポート転送 | `adb reverse tcp:8080 tcp:8080` |
| PC → 端末のポート転送 | `adb forward tcp:9000 tcp:9000` |
| Wi‑Fi でペアリング | `adb pair IP:ポート` |
| サーバーの再起動 | `adb kill-server && adb start-server` |

---

## 1. adb の基本書式とグローバルオプション

```
adb [グローバルオプション] <コマンド> [引数]
```

| オプション | 意味 |
|---|---|
| `-s <シリアル>` | 対象の端末を指定（`adb devices` に出る名前。`IP:ポート` も可） |
| `-d` | USB 接続の端末を対象にする（1 台だけのとき） |
| `-e` | エミュレータを対象にする（1 台だけのとき） |
| `-t <transport_id>` | `adb devices -l` の `transport_id` で指定 |
| `-H <host>` / `-P <port>` | adb サーバーのホスト / ポート（既定 localhost / 5037） |

環境変数 `ANDROID_SERIAL` を設定すると `-s` を省略できる。

---

## 2. 接続・サーバー管理

| コマンド | 説明 |
|---|---|
| `adb devices` | 接続中の端末と状態（`device` / `unauthorized` / `offline`） |
| `adb devices -l` | モデル名・transport_id なども表示 |
| `adb start-server` / `adb kill-server` | adb サーバーの起動 / 停止 |
| `adb version` | adb のバージョンと実体のパス |
| `adb wait-for-device` | 端末が接続されるまで待つ（スクリプトで便利） |
| `adb get-state` | 状態だけを表示（`device` など） |
| `adb get-serialno` | シリアル番号を表示 |
| `adb reboot` | 再起動。`adb reboot bootloader` / `adb reboot recovery` で特殊モードへ |
| `adb root` / `adb unroot` | adbd を root 権限で再起動（**userdebug/eng ビルドや Google API なしのエミュレータ等のみ**。通常の製品端末では不可） |

### ワイヤレス関連

| コマンド | 説明 |
|---|---|
| `adb pair <IP>:<ペアリング用ポート> [コード]` | ワイヤレスデバッグのペアリング（Android 11+） |
| `adb pair --qr` | ターミナルに QR を出してペアリング（Platform-Tools 37.0.3+） |
| `adb connect <IP>:<ポート>` | TCP で接続 |
| `adb disconnect [<IP>:<ポート>]` | 切断（引数なしで全部） |
| `adb tcpip 5555` | USB 接続中の端末の adbd を TCP 待ち受けに切り替える（旧方式） |
| `adb usb` | adbd を USB モードに戻す |
| `adb mdns check` | mDNS が使えるか確認 |
| `adb mdns services` | mDNS で見つかった端末を一覧表示 |

---

## 3. アプリのインストール・削除

```bash
adb install app.apk                 # インストール
adb install -r app.apk              # 既存アプリを上書き（データは保持）
adb install -r -d app.apk           # バージョンを下げて上書き（デバッグ可能アプリ等）
adb install -g app.apk              # マニフェストの実行時権限をすべて付与
adb install -t app.apk              # テスト用（android:testOnly）APK を許可
adb install-multiple base.apk split_config.arm64_v8a.apk   # 分割 APK をまとめて
adb uninstall com.example.app       # アンインストール
adb uninstall -k com.example.app    # データとキャッシュを残してアンインストール
```

> AAB（Android App Bundle）は直接 `adb install` できない。`bundletool build-apks` で APK セットに変換してから `bundletool install-apks` を使う。
> `adb install --fastdeploy` は Platform-Tools 37.0.3 で非推奨になった（代替は Android CLI の `android install`）。

---

## 4. シェル（`adb shell`）

```bash
adb shell                    # 対話シェルに入る（exit で抜ける）
adb shell <コマンド>          # 1 コマンドだけ実行して戻る
adb shell "cd /sdcard && ls -la"   # 複数コマンドはクォートで囲む
adb exec-out <コマンド>       # バイナリ出力をそのまま受け取る（改行変換されない）
```

端末の中は Linux（toybox）なので `ls`, `cat`, `ps`, `top`, `grep`, `df`, `ip` などの基本コマンドが使える。`run-as <pkg>` を使うと、**デバッグ可能アプリ** のデータ領域（`/data/data/<pkg>`）にそのアプリの権限でアクセスできる。

```bash
adb shell run-as com.example.app ls files/
adb exec-out run-as com.example.app cat databases/app.db > app.db
```

---

## 5. ログ（`adb logcat`）

### 基本

```bash
adb logcat                         # ずっと流し続ける（Ctrl+C で終了）
adb logcat -d                      # 現時点までを出力して終了
adb logcat -c                      # ログをクリア
adb logcat -v time                 # 時刻付き（threadtime が既定）
adb logcat -b crash                # クラッシュだけ（バッファ: main, system, crash, events, radio, all）
adb logcat --pid=<PID>             # 特定プロセスのみ
adb logcat -f /sdcard/log.txt      # 端末内ファイルに保存
adb logcat -d > log.txt            # PC に保存
```

### 優先度とタグでの絞り込み（フィルタ式）

書式は `タグ:優先度`。優先度は低い順に `V`(Verbose) `D`(Debug) `I`(Info) `W`(Warn) `E`(Error) `F`(Fatal) `S`(Silent)。

```bash
adb logcat *:E                     # 全タグのうち Error 以上
adb logcat MyTag:D *:S             # MyTag の Debug 以上だけ（他は黙らせる）
adb logcat ActivityManager:I MyApp:V *:S
```

### よく使う組み合わせ

```bash
# 自分のアプリのログだけを追う
adb logcat --pid=$(adb shell pidof -s com.example.app)

# 文字列で絞り込む（端末側で正規表現）
adb logcat -e "FATAL|Exception"
```

---

## 6. ファイル転送

```bash
adb push local.txt /sdcard/Download/       # PC → 端末
adb pull /sdcard/Download/remote.txt .     # 端末 → PC
adb pull /sdcard/DCIM/Camera ./camera      # フォルダごと
adb sync                                   # （ROM 開発向け）ビルド成果物をパーティションに同期
```

> 一般ユーザー権限で書き込みやすい場所は `/sdcard/`（= `/storage/emulated/0/`）と `/data/local/tmp/`。

---

## 7. パッケージマネージャ（`adb shell pm`）

| コマンド | 説明 |
|---|---|
| `pm list packages` | 全パッケージ |
| `pm list packages -3` | ユーザーが入れたアプリのみ（`-s` はシステムアプリ） |
| `pm list packages -f example` | APK のパス付きで、名前に example を含むもの |
| `pm path <pkg>` | APK の場所（`adb pull` で取り出せる） |
| `pm clear <pkg>` | データとキャッシュを消去 |
| `pm grant <pkg> <権限>` / `pm revoke ...` | 実行時権限の付与 / 取り消し |
| `pm disable-user --user 0 <pkg>` / `pm enable <pkg>` | アプリの無効化 / 有効化 |
| `pm list permissions -g -d` | 危険な権限をグループ別に一覧 |
| `pm list users` | 端末のユーザー（仕事用プロファイルなど） |
| `pm dump <pkg>` | パッケージの詳細（`dumpsys package <pkg>` と同等） |

---

## 8. アクティビティマネージャ（`adb shell am`）

| コマンド | 説明 |
|---|---|
| `am start -n <pkg>/<.Activity>` | アクティビティを起動 |
| `am start -W -n <pkg>/<.Activity>` | 起動完了まで待ち、起動時間（TotalTime など）を表示 |
| `am start -a android.intent.action.VIEW -d "https://example.com"` | 暗黙インテントで起動（ディープリンクのテストに便利） |
| `am start -n ... --es key value --ei num 1 --ez flag true` | エクストラ付き（文字列 / int / boolean） |
| `am force-stop <pkg>` | 強制停止 |
| `am kill <pkg>` | バックグラウンドのプロセスを終了（低メモリでの kill の再現） |
| `am broadcast -a <ACTION> [-n <pkg>/<.Receiver>]` | ブロードキャスト送信 |
| `am startservice` / `am start-foreground-service` | サービス起動 |
| `am instrument -w <test-pkg>/<runner>` | インストルメンテーションテストを実行 |

起動中の Activity 名を調べるには:

```bash
adb shell dumpsys activity activities | grep -E "mResumedActivity|topResumedActivity"
```

---

## 9. システム状態のダンプ（`adb shell dumpsys`）

`dumpsys` は各システムサービスの内部状態を表示する。出力が非常に長いので、サービス名を指定し `grep` で絞るのが基本。

```bash
adb shell dumpsys -l                       # 利用可能なサービス一覧
adb shell dumpsys battery                  # 電池残量・充電状態
adb shell dumpsys package com.example.app  # バージョン、権限、Activity など
adb shell dumpsys activity activities      # Activity スタック
adb shell dumpsys meminfo com.example.app  # メモリ使用量
adb shell dumpsys gfxinfo com.example.app  # 描画フレームの統計（ジャンクの調査）
adb shell dumpsys window displays          # 画面サイズ・密度
adb shell dumpsys connectivity             # ネットワーク状態
adb shell dumpsys deviceidle               # Doze の状態
```

### Doze / バッテリー状態のシミュレーション

```bash
adb shell dumpsys battery unplug           # 充電していない状態にする
adb shell dumpsys deviceidle force-idle    # 強制的に Doze に入れる
adb shell dumpsys deviceidle unforce
adb shell dumpsys battery reset            # 元に戻す
```

---

## 10. 画面・入力の操作

| コマンド | 説明 |
|---|---|
| `adb exec-out screencap -p > s.png` | スクリーンショットを PC に直接保存 |
| `adb shell screenrecord /sdcard/a.mp4` | 画面録画（既定で最大 180 秒、`--time-limit` `--bit-rate` `--size` で調整） |
| `adb shell input tap 500 1200` | 座標をタップ |
| `adb shell input swipe 500 1500 500 500 300` | スワイプ（最後は ms） |
| `adb shell input text "hello"` | 文字入力（スペースは `%s`） |
| `adb shell input keyevent KEYCODE_HOME` | キー入力（`KEYCODE_BACK`, `KEYCODE_POWER`, `KEYCODE_ENTER` など） |
| `adb shell wm size` / `adb shell wm density` | 画面解像度 / 密度の確認（値を指定すると変更、`reset` で戻す） |
| `adb shell uiautomator dump /sdcard/ui.xml` | 画面の UI 階層を XML で取得 |

---

## 11. 設定・プロパティ

```bash
adb shell getprop                                  # 全システムプロパティ
adb shell getprop ro.build.version.release         # Android バージョン（例: 17）
adb shell getprop ro.build.version.sdk             # API レベル（例: 37）
adb shell getprop ro.product.model                 # 機種名

adb shell settings get global animator_duration_scale
adb shell settings put global window_animation_scale 0     # アニメーション無効化（UI テスト向け）
adb shell settings put global transition_animation_scale 0
adb shell settings put global animator_duration_scale 0

adb shell cmd uimode night yes                     # ダークモード ON（no で OFF）
adb shell cmd locale set-app-locales com.example.app --locales ja-JP   # アプリ別言語（Android 13+）
```

`cmd` は新しめのサービス操作用コマンドで、`adb shell cmd -l` で使えるサービスが一覧できる（例: `cmd package`, `cmd wifi`, `cmd notification`）。

---

## 12. ポート転送

| コマンド | 方向 | 典型的な用途 |
|---|---|---|
| `adb forward tcp:9000 tcp:9000` | **PC → 端末**（PC の 9000 に繋ぐと端末の 9000 に届く） | 端末上のデバッグサーバーに PC から接続 |
| `adb forward tcp:9222 localabstract:chrome_devtools_remote` | PC → 端末の UNIX ソケット | Chrome のリモートデバッグ |
| `adb reverse tcp:3000 tcp:3000` | **端末 → PC**（端末の localhost:3000 が PC の 3000 に届く） | 端末から PC の開発サーバー・Metro bundler に接続 |
| `adb forward --list` / `adb reverse --list` | ― | 設定一覧 |
| `adb forward --remove-all` / `adb reverse --remove-all` | ― | 全削除 |

---

## 13. 診断・その他

| コマンド | 説明 |
|---|---|
| `adb bugreport bugreport.zip` | ログ・dumpsys などを丸ごと収集した ZIP を作る（不具合報告用） |
| `adb shell top -n 1` | CPU 使用率の高いプロセス |
| `adb shell ps -A \| grep example` | プロセス一覧から検索 |
| `adb shell pidof com.example.app` | アプリのプロセス ID |
| `adb shell df -h` | ストレージ使用量 |
| `adb backup` / `adb restore` | **非推奨**。新しい Android ではほぼ機能しない |
| `adb emu <コマンド>` | エミュレータのコンソールにコマンド送信（例: `adb emu geo fix 139.76 35.68` で位置を東京駅付近に） |

---

## 14. sdkmanager（SDK パッケージの管理）

```bash
sdkmanager --list                          # 利用可能 / インストール済みパッケージ
sdkmanager --list_installed                # インストール済みのみ
sdkmanager "platform-tools" "platforms;android-37"   # インストール（複数可）
sdkmanager --uninstall "platforms;android-33"        # 削除
sdkmanager --update                        # インストール済みをすべて更新
sdkmanager --licenses                      # ライセンスに同意
sdkmanager --channel=3 "emulator"          # Canary チャンネルから入れる（0=Stable, 1=Beta, 2=Dev, 3=Canary）
sdkmanager --sdk_root=/path/to/sdk ...     # SDK ルートを明示
```

パッケージのパスは `;` 区切りなので、シェルでは **必ずクォートで囲む**。

---

## 15. avdmanager（仮想端末の定義を管理）

```bash
avdmanager list device                     # 選べるハードウェアプロファイル（pixel_9 など）
avdmanager list target                     # 利用可能なターゲット
avdmanager list avd                        # 作成済みの AVD

avdmanager create avd -n pixel_api37 \
  -k "system-images;android-37;google_apis;x86_64" -d pixel_9   # 作成
avdmanager delete avd -n pixel_api37       # 削除
avdmanager move avd -n old -r new          # 名前変更
```

AVD の実体は `~/.android/avd/<名前>.avd/`（設定は `config.ini`）にある。

---

## 16. emulator（仮想端末の起動）

```bash
emulator -list-avds                        # AVD 一覧
emulator -avd pixel_api37                  # 起動
emulator -avd pixel_api37 -wipe-data       # データを初期化して起動
emulator -avd pixel_api37 -no-snapshot-load    # クイックブートを使わずコールドブート
emulator -avd pixel_api37 -no-window -no-audio -no-boot-anim   # ヘッドレス（CI 向け）
emulator -avd pixel_api37 -writable-system # system パーティションを書き換え可能に
emulator -accel-check                      # ハードウェアアクセラレーションの確認
emulator -version
```

起動完了を待つスクリプト例:

```bash
adb wait-for-device
until [ "$(adb shell getprop sys.boot_completed | tr -d '\r')" = "1" ]; do sleep 2; done
echo "boot completed"
```

---

## 17. 補足: fastboot（Platform-Tools 同梱）

ブートローダーモードの端末を操作するツール。アプリ開発では使わないが、ROM の書き込みなどで使う。

```bash
adb reboot bootloader
fastboot devices
fastboot reboot
```

> `fastboot flash` や `fastboot flashing unlock` は端末のデータを消したり文鎮化させる可能性がある。意味を理解してから使うこと。

## 参考

- [SDK Platform Tools release notes](https://developer.android.com/tools/releases/platform-tools)
- [Android CLI の概要](https://developer.android.com/tools/agents/android-cli)
