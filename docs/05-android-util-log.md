# 05. android.util.Log 編: アプリからログを出す

## 概要

- **`android.util.Log`** は Android フレームワーク標準のログ出力 API。**依存ライブラリの追加は不要** で、Java / Kotlin のコードから `Log.d(TAG, "message")` のように呼ぶだけで使える。
- 出したログは端末の **logcat** に入り、`adb logcat` や Android Studio の Logcat 画面で読む（[06. ログ取得方法まとめ](06-log-collection.md)）。
- ログには **優先度（V / D / I / W / E / A）** と **タグ** を付け、読む側はこの 2 つで絞り込む。
- **使えるのは Java / Kotlin（ネイティブ）側のコードだけ**。Vue + Vuetify などの JavaScript からは直接呼べない。JS 側は `console.log` を使い、WebView がそれを logcat に流す（本ページ 5 章）。

---

## 1. 基本の使い方

### Kotlin

```kotlin
import android.util.Log

private const val TAG = "MainActivity"

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d(TAG, "onCreate called")
        try {
            loadData()
        } catch (e: IOException) {
            Log.e(TAG, "データの読み込みに失敗", e)   // 第 3 引数に例外を渡すとスタックトレースも出る
        }
    }
}
```

### Java

```java
import android.util.Log;

public class MainActivity extends AppCompatActivity {
    private static final String TAG = "MainActivity";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        Log.i(TAG, "onCreate called");
    }
}
```

出力例（`adb logcat` の既定形式 threadtime）:

```
12-15 22:40:01.234  12345  12345 D MainActivity: onCreate called
│日付  時刻         │PID   │TID   │優先度 │タグ        │メッセージ
```

---

## 2. ログレベル（優先度）

| メソッド | 優先度 | logcat 表記 | 使いどころ |
|---|---|---|---|
| `Log.v()` | VERBOSE | `V` | 細かすぎる追跡情報。普段は出さない |
| `Log.d()` | DEBUG | `D` | 開発中のデバッグ情報 |
| `Log.i()` | INFO | `I` | 通常の動作の節目（起動完了、ログイン成功など） |
| `Log.w()` | WARN | `W` | 想定外だが継続できる状況（リトライした等） |
| `Log.e()` | ERROR | `E` | エラー。例外を一緒に渡す |
| `Log.wtf()` | ASSERT | `A`（`F` と表示されることも） | 「絶対に起きないはず」のこと（What a Terrible Failure）。設定によってはプロセスが終了する |

- 各メソッドは `(tag, msg)` と `(tag, msg, throwable)` の 2 形式がある。
- `Log.println(priority, tag, msg)` で優先度を変数で指定できる。
- `Log.getStackTraceString(e)` で例外を文字列化できる。

---

## 3. タグの付け方

- タグは **「どこから出たログか」** を表す文字列。クラス名にするのが一般的。
- 読む側で `adb logcat MainActivity:D *:S` のように絞り込むので、**アプリ内で一貫した命名** にすると便利（例: `MyApp/Network`, `MyApp/Db`）。
- 以前はタグが **23 文字まで** という制限があった（API 25 以下で超えると例外）。API 26 以上では制限はないが、古い端末も対象なら短くしておくのが安全。

---

## 4. 実務での注意点

### 4.1 リリースビルドでログを消す

`Log.d` などはリリースビルドでもそのまま出力される。個人情報やトークンを出していると、`adb logcat` で誰でも読める。対策:

**方法 A: `BuildConfig.DEBUG` で囲む**

```kotlin
if (BuildConfig.DEBUG) Log.d(TAG, "token=$token")
```

**方法 B: R8 / ProGuard で呼び出しごと削除する**（`proguard-rules.pro`）

```proguard
-assumenosideeffects class android.util.Log {
    public static int v(...);
    public static int d(...);
}
```

> `-assumenosideeffects` は minify（`isMinifyEnabled = true`）が有効なリリースビルドでのみ効く。

### 4.2 `Log.isLoggable` で出力を切り替える

```kotlin
if (Log.isLoggable(TAG, Log.DEBUG)) {
    Log.d(TAG, heavyDebugString())     // 重い文字列生成を避ける
}
```

`isLoggable` の既定しきい値は INFO。端末側で次のように変えられる。

```bash
adb shell setprop log.tag.MainActivity DEBUG
```

### 4.3 文字数の上限

1 件のログは **約 4,000 バイト** で切り詰められる。長い JSON などは分割して出すか、ファイルに書く。

### 4.4 logcat はリングバッファ

端末内のログは容量が決まったバッファ（既定で数百 KB〜数 MB）に入り、古いものから消える。長時間の記録が必要なら `adb logcat -f` やファイル出力を使う。

---

## 5. JavaScript（Vue / Vuetify など）のログはどうなるか

`android.util.Log` は Java / Kotlin の API なので、WebView 内の Vue アプリからは直接使えない。JS 側は普通に `console.log` を使い、次のどれかの方法で見る。

| 方法 | 内容 |
|---|---|
| **chrome://inspect の Console** | いちばん見やすい。オブジェクトも展開できる（[04. chrome://inspect 編](04-chrome-inspect.md)） |
| **logcat に流れたものを見る** | WebView は `console.*` を logcat にも出す。自前の WebView ではタグ `chromium`（`[INFO:CONSOLE(行)] "メッセージ", source: ...` の形式）、**Capacitor ではタグ `Capacitor/Console`** で出る |
| **ネイティブ側で受け取る** | 自前の WebView なら `WebChromeClient.onConsoleMessage()` をオーバーライドして、`Log` で好きなタグに出し直せる |
| **ブリッジを作る** | `addJavascriptInterface` やプラグインで JS からネイティブの `Log` を呼ぶ（通常は不要） |

自前の WebView で JS のログを自分のタグに出す例:

```kotlin
webView.webChromeClient = object : WebChromeClient() {
    override fun onConsoleMessage(msg: ConsoleMessage): Boolean {
        val text = "${msg.message()} (${msg.sourceId()}:${msg.lineNumber()})"
        when (msg.messageLevel()) {
            ConsoleMessage.MessageLevel.ERROR   -> Log.e("WebConsole", text)
            ConsoleMessage.MessageLevel.WARNING -> Log.w("WebConsole", text)
            else                                -> Log.d("WebConsole", text)
        }
        return true   // true を返すと既定の出力（chromium タグ）はしない
    }
}
```

> Capacitor は `capacitor.config` の `loggingBehavior`（`'none'` / `'debug'` / `'production'`、既定 `'debug'`）で、console の内容を logcat に出すかを制御する。既定ではデバッグビルドのみ出力される。

---

## 6. Timber との関係

> 詳しい比較・導入方法・使い分けは [07. Log と Timber](07-log-vs-timber.md) を参照。

**Timber** は `android.util.Log` を薄く包んだ定番のサードパーティライブラリ（Jake Wharton 作）。

| | android.util.Log | Timber |
|---|---|---|
| 依存の追加 | 不要 | `implementation("com.jakewharton.timber:timber:<version>")` |
| タグ | 毎回指定 | 呼び出し元のクラス名から自動で付く（DebugTree の場合） |
| リリースで消す | 自分で囲む / R8 設定 | `if (BuildConfig.DEBUG) Timber.plant(Timber.DebugTree())` とし、リリースでは何も植えない（または Crashlytics に送る Tree を植える） |
| 書式 | 文字列連結 | `Timber.d("id=%d", id)` のような書式指定 |

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) Timber.plant(Timber.DebugTree())
    }
}

Timber.d("ユーザー %s がログイン", userId)
Timber.e(exception, "保存に失敗")
```

結局 Timber も内部では `android.util.Log` を呼んでいるので、**読む側（logcat）は同じ**。

---

## 7. ネイティブ（C/C++）からのログ

NDK のコードでは `<android/log.h>` の `__android_log_print(ANDROID_LOG_DEBUG, "Tag", "fmt %d", x)` を使う（`liblog` をリンク）。出力先は同じ logcat。

## 参考

- [android.util.Log（Android Developers リファレンス）](https://developer.android.com/reference/android/util/Log)
- [Capacitor Configuration（loggingBehavior）](https://capacitorjs.com/docs/config)
- [Timber（GitHub）](https://github.com/JakeWharton/timber)
