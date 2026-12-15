# 06. ログ取得方法まとめ

## 概要

ログを「どこで出したか」と「何を見たいか」で、使う道具が決まる。

| 見たいもの | 第一候補 | 補助 |
|---|---|---|
| Java / Kotlin の `Log.*` | **Android Studio の Logcat** | `adb logcat` |
| アプリのクラッシュ（例外） | `adb logcat -b crash` / Logcat の Crash フィルタ | Firebase Crashlytics など |
| WebView 内の JS（Vue / Vuetify）の `console.log` | **chrome://inspect の Console** | logcat（タグ `chromium` / `Capacitor/Console`） |
| 端末全体の状態・不具合報告 | `adb bugreport` | `adb shell dumpsys` |
| 長時間・現場での記録 | `adb logcat -f` やファイル出力 | アプリ内でファイルに書く / リモートログ |

すべての方法は、ログを端末内の **logcat（リングバッファ）** か WebView の DevTools から取り出すもので、前提として **adb 接続**（[02. 利用方法編](02-usage.md)）が必要になる。

---

## 1. Android Studio の Logcat

**View → Tool Windows → Logcat**。実行中のアプリを選ぶと、そのアプリのログが自動で表示される。

### フィルタの書き方（クエリ）

検索欄にキーと値を書く。スペース区切りで AND、同じキーを並べると OR。

| クエリ | 意味 |
|---|---|
| `package:mine` | 今のプロジェクトのアプリだけ（既定） |
| `package:com.example.app` | 特定パッケージ |
| `tag:MainActivity` | タグで絞る（`tag~:正規表現` も可） |
| `level:WARN` | WARN 以上 |
| `message:timeout` | 本文に含む文字列（`message~:` で正規表現） |
| `-tag:chatty` | 先頭の `-` で除外 |
| `is:crash` | クラッシュのみ |
| `is:stacktrace` | スタックトレースを含むもの |
| `age:5m` | 直近 5 分 |

例: `package:mine level:DEBUG -tag:OkHttp`

便利な機能:

- **複数の Logcat タブ** を開いて、フィルタを分けて並べられる。
- **Standard / Compact 表示** の切り替え、表示する列の設定。
- 左の **ゴミ箱** で表示をクリア（端末のバッファ自体を消すわけではない）、**Restart** で再接続。
- ログを右クリック → **Export to file** で保存。

---

## 2. adb logcat（ターミナル）

Android Studio がなくても使え、CI やスクリプトに組み込める。詳細なオプションは [03. 主なコマンド編](03-commands.md) の 5 章。

### よく使うパターン

```bash
# 自分のアプリのログだけ（アプリ起動後に実行）
adb logcat --pid=$(adb shell pidof -s com.example.app)

# タグと優先度で絞る
adb logcat MainActivity:D MyApp/Network:V *:S

# エラー以上だけ
adb logcat *:E

# クラッシュだけ（直近分を出して終了）
adb logcat -b crash -d

# 正規表現で絞る（端末側）
adb logcat -e "Exception|FATAL"

# 時刻・色付きで見やすく
adb logcat -v color -v time

# 一度クリアしてから再現 → 保存
adb logcat -c
#   …操作して不具合を再現…
adb logcat -d > repro.log
```

### バッファの種類

| バッファ | 中身 |
|---|---|
| `main` | アプリの `Log.*`（既定で表示） |
| `system` | システムプロセスのログ（既定で表示） |
| `crash` | クラッシュ（既定で表示） |
| `events` | システムイベント（バイナリ形式、`-b events`） |
| `radio` | 通信モジュール関連 |
| `all` | 全部 |

```bash
adb logcat -g              # 各バッファのサイズ
adb logcat -G 16M          # バッファサイズを拡大（取りこぼし対策）
```

### 長時間の記録

```bash
# PC に保存し続ける（端末を繋いだまま）
adb logcat -v threadtime > long.log

# 端末内にローテーションしながら保存（1 ファイル 4MB × 5 世代）
adb logcat -f /sdcard/Download/app.log -r 4096 -n 5 &
```

---

## 3. WebView（Vue / Vuetify など）の JavaScript ログ

### 3.1 chrome://inspect（おすすめ）

PC の Chrome で `chrome://inspect` → 対象 WebView の **inspect** → **Console**。オブジェクトの展開、スタックトレース、ネットワークも一緒に見られる。詳しくは [04. chrome://inspect 編](04-chrome-inspect.md)。

起動直後のログを見たいときは、DevTools を開いてから Console で `location.reload()` を実行する。

### 3.2 logcat で見る

WebView の `console.*` は logcat にも流れるので、chrome://inspect を開けない状況（自動テスト、DevTools が接続できない等）でも確認できる。

| 環境 | logcat での見え方 | コマンド例 |
|---|---|---|
| 自前の WebView | タグ `chromium`、本文 `[INFO:CONSOLE(行)] "msg", source: URL (行)` | `adb logcat chromium:I *:S` |
| **Capacitor** | タグ `Capacitor/Console`（`loggingBehavior` 設定に従う。既定はデバッグビルドのみ） | `adb logcat Capacitor/Console:V *:S` |
| Cordova | WebView 標準と同じく `chromium` タグ（プラグイン構成により異なる） | `adb logcat chromium:I *:S` |

> 自前の WebView なら `WebChromeClient.onConsoleMessage()` で受け取って好きなタグに出し直せる（[05. android.util.Log 編](05-android-util-log.md) の 5 章）。

### 3.3 ネイティブ側と JS 側を一緒に見る

Capacitor アプリの調査では、ネイティブのプラグインエラーと JS のエラーを時系列で並べたいことが多い。

```bash
adb logcat --pid=$(adb shell pidof -s com.example.app)
```

で、そのアプリのプロセスが出したログ（`Capacitor`, `Capacitor/Console`, 自作タグ…）をまとめて見られる。

---

## 4. クラッシュ・ANR の調査

| 種類 | 取り方 |
|---|---|
| Java/Kotlin の例外によるクラッシュ | `adb logcat -b crash -d`、Logcat の `is:crash`。`FATAL EXCEPTION` から始まるスタックトレースを見る |
| ネイティブクラッシュ（C/C++） | logcat の `DEBUG` タグに出る tombstone、または `adb bugreport` 内の `tombstones` |
| ANR（応答なし） | `adb bugreport` 内の `FS/data/anr/`、logcat の `ActivityManager: ANR in ...` |
| 本番ユーザーのクラッシュ | Firebase Crashlytics、Play Console の「Android Vitals」 |

```bash
adb shell dumpsys dropbox --print data_app_crash   # 過去のクラッシュ記録（端末に残っていれば）
```

---

## 5. bugreport（丸ごと収集）

```bash
adb bugreport bugreport.zip
```

- logcat 全バッファ、`dumpsys` の全出力、ANR トレース、tombstone、カーネルログ等を **1 つの ZIP** にまとめる。数分かかる。
- 不具合を他人（メーカー、チーム）に渡すときの定番。
- 端末側でも **開発者向けオプション → バグレポートを作成** から取れる。
- 中身の解析には Google の **Battery Historian**（電池消費）などのツールもある。
- 個人情報が含まれうるので、共有先には注意。

---

## 6. 状態のスナップショット（dumpsys）

ログではないが、「今どうなっているか」を取るのに使う。

```bash
adb shell dumpsys activity activities   # 画面スタック
adb shell dumpsys meminfo com.example.app
adb shell dumpsys package com.example.app
```

詳しくは [03. 主なコマンド編](03-commands.md) の 9 章。

---

## 7. 端末を PC に繋げない場面

| 方法 | 内容 |
|---|---|
| アプリ内でファイルに書き出す | `Log` と同時に `filesDir` 等にファイル出力し、共有機能で送ってもらう |
| リモートログ / クラッシュレポート | Firebase Crashlytics、Sentry（JS とネイティブ両方に対応）など |
| 端末単体でのバグレポート | 開発者向けオプション → バグレポートを作成 → 共有 |

---

## 8. 早見フローチャート

```
何のログ？
├─ Java/Kotlin の Log → Android Studio Logcat（package:mine）／ adb logcat --pid=...
├─ JS の console.log
│    ├─ 対話的に見たい → chrome://inspect の Console
│    └─ ターミナルで流したい → adb logcat Capacitor/Console:V chromium:I *:S
├─ クラッシュ → adb logcat -b crash -d ／ Logcat の is:crash
├─ 原因不明・人に渡す → adb bugreport
└─ 長時間・現場 → adb logcat -f ... -r -n ／ Crashlytics・Sentry
```

## 参考

- [Logcat ウィンドウでログを書き込んで表示する（Android Developers）](https://developer.android.com/studio/debug/logcat)
- [Remote debugging WebViews（Chrome for Developers）](https://developer.chrome.com/docs/devtools/remote-debugging/webviews)
- [Capacitor Configuration](https://capacitorjs.com/docs/config)
