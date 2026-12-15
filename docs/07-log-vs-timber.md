# 07. android.util.Log と Timber: 比較・導入方法・使い分け

## 概要

- **Timber** は `android.util.Log` を包んだライブラリで、**最終的には同じ `Log` を呼び、同じ logcat に書く**。違うのは「書き方の便利さ」と「出力先を差し替えられること」。
- `Log` は追加不要ですぐ使えるが、**書き込み先は logcat だけ**。タグを毎回書き、本番でログを止める処理も自分で書く。
- Timber は **依存の追加が必要** だが、タグの自動付与、デバッグビルドだけで出す制御、**ファイルや Crashlytics への同時出力**（`Tree` を追加するだけ）が簡単になる。
- **使い分けの目安**: Vue + Vuetify の WebView アプリで、ログの大半が JS の `console.log` なら **Timber は不要**（Timber はネイティブ側にしか効かない）。プラグインなどネイティブの Java / Kotlin コードが多い、ログをファイルや外部サービスにも送りたい、という場合は **入れる価値がある**。

`Log` そのものの基本（ログレベル、タグ、リリースでの扱い）は [05. android.util.Log 編](05-android-util-log.md)、ログの読み方は [06. ログ取得方法まとめ](06-log-collection.md) を参照。

---

## 1. 関係図

```
あなたのコード
   │
   ├─ Log.d(TAG, msg) ─────────────────────────────▶ logcat
   │
   └─ Timber.d(msg) ─▶ Timber（植えた Tree に配る）
                         ├─ DebugTree ─▶ Log.d(自動タグ, msg) ─▶ logcat
                         ├─ FileTree（自作）─▶ ファイル
                         └─ CrashlyticsTree（自作）─▶ Firebase Crashlytics など
```

- Timber は「**Tree（木）を植える**（`Timber.plant()`）」仕組み。ログは植えられたすべての Tree に配られる。
- **何も植えなければ、Timber のログはどこにも出ない**。これを利用して、本番では DebugTree を植えないことでログを止める。

---

## 2. 比較表

| 観点 | android.util.Log | Timber |
|---|---|---|
| 依存 | **不要**（フレームワーク標準） | ライブラリの追加が必要 |
| 書き込み先 | **logcat のみ**。ファイルやサーバーへは自分で実装 | Tree を追加するだけで、logcat・ファイル・Crashlytics 等へ **同時に** 出せる |
| タグ | 毎回 `Log.d("TAG", msg)` と書く | `DebugTree` なら **呼び出し元のクラス名から自動**。`Timber.d(msg)` だけ |
| 本番での制御 | `if (BuildConfig.DEBUG)` で囲む、または R8 の `-assumenosideeffects` で削除 | デバッグビルドのときだけ `DebugTree` を植えれば、本番では出ない |
| 書式 | 文字列連結・テンプレート | `Timber.d("id=%d", id)` のような書式指定。例外は第 1 引数 `Timber.e(e, "msg")` |
| 長いメッセージ | 約 4,000 バイトで切れる | `DebugTree` が自動で分割して出力する |
| Lint | なし | 誤用（`Log` の直接使用、書式の不一致など）を検出する Lint ルールが付属 |
| 性能 | 最小限 | 自動タグ付けでスタックトレースを取るため、`DebugTree` はわずかに重い（デバッグ用途なので通常は問題にならない） |
| JS（WebView）のログ | 対象外 | 対象外（どちらもネイティブ側の API） |

### logcat は消えていく

logcat は容量の決まったリングバッファで、古いログから消える（[05 の 4.4](05-android-util-log.md)）。**ログを残しておきたいなら、ファイルへの出力が必要** になり、そこで Timber の「Tree を足すだけ」が効いてくる。

---

## 3. Timber の導入方法

### 3.1 依存を追加する

`app/build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.jakewharton.timber:timber:5.0.1")
}
```

Version Catalog（`gradle/libs.versions.toml`）を使っている場合:

```toml
[versions]
timber = "5.0.1"

[libraries]
timber = { module = "com.jakewharton.timber:timber", version.ref = "timber" }
```

```kotlin
dependencies {
    implementation(libs.timber)
}
```

> 執筆時点（2026 年 12 月）の Maven Central 上の最新版は 5.0.1。導入時に [Maven Central](https://central.sonatype.com/artifact/com.jakewharton.timber/timber) で最新版を確認する。

### 3.2 Application で Tree を植える

`Application` クラスがなければ作り、`AndroidManifest.xml` の `<application android:name=".MyApp">` に登録する。

```kotlin
import android.app.Application
import timber.log.Timber

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) {
            Timber.plant(Timber.DebugTree())     // デバッグビルドだけ logcat に出す
        }
        // 本番では何も植えない → ログは出ない
    }
}
```

> `BuildConfig` が見つからない場合は、AGP 8 以降の既定で生成が無効になっている。`android { buildFeatures { buildConfig = true } }` を設定する。

### 3.3 使う

```kotlin
Timber.d("画面を表示")                       // タグは自動（例: MainActivity）
Timber.i("ユーザー %s がログイン", userId)     // 書式指定
Timber.w("リトライします（%d 回目）", count)
Timber.e(exception, "保存に失敗")             // 例外は第 1 引数
Timber.tag("Network").d("レスポンス受信")     // 一時的にタグを指定
```

Java からも同じように使える。

```java
Timber.d("画面を表示");
Timber.e(e, "保存に失敗");
```

### 3.4 Tree を自作する（ファイル・Crashlytics）

**ファイルにも残す例**（簡易版。実運用ではバックグラウンドスレッドでの書き込みやローテーションを検討）

```kotlin
class FileTree(private val file: File) : Timber.Tree() {
    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        val line = "${System.currentTimeMillis()} ${priorityChar(priority)}/${tag ?: "-"}: $message\n"
        file.appendText(line)
        t?.let { file.appendText(Log.getStackTraceString(it) + "\n") }
    }
    private fun priorityChar(p: Int) = when (p) {
        Log.VERBOSE -> "V"; Log.DEBUG -> "D"; Log.INFO -> "I"
        Log.WARN -> "W"; Log.ERROR -> "E"; else -> "A"
    }
}
```

**本番では警告以上だけ Crashlytics に送る例**

```kotlin
class CrashReportingTree : Timber.Tree() {
    override fun isLoggable(tag: String?, priority: Int) = priority >= Log.WARN

    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        val crashlytics = FirebaseCrashlytics.getInstance()
        crashlytics.log("$tag: $message")
        if (t != null && priority >= Log.ERROR) crashlytics.recordException(t)
    }
}
```

**植え方の組み合わせ**

```kotlin
if (BuildConfig.DEBUG) {
    Timber.plant(Timber.DebugTree())
    Timber.plant(FileTree(File(filesDir, "debug.log")))
} else {
    Timber.plant(CrashReportingTree())
}
```

> ログに個人情報やトークンを含めないこと。ファイルや外部サービスに出すと、logcat 以上に残り続ける。

### 3.5 既存の `Log` から移行する

| 置き換え前 | 置き換え後 |
|---|---|
| `Log.d(TAG, "msg")` | `Timber.d("msg")` |
| `Log.e(TAG, "msg", e)` | `Timber.e(e, "msg")`（**引数の順番が逆** なので注意） |
| `Log.d(TAG, "id=" + id)` | `Timber.d("id=%d", id)` |
| `private static final String TAG = ...` | 不要（`DebugTree` が自動で付ける） |

付属の Lint が `Log` の直接使用を警告するので、Android Studio の **Code → Inspect Code** で残りを探せる。

> R8 で難読化したリリースビルドでは、自動タグ（クラス名）も難読化された名前になる。本番でタグが必要な Tree では `Timber.tag()` で明示するか、タグに頼らない作りにする。

---

## 4. 使い分け

### 4.1 判断フロー

```
ネイティブ（Java/Kotlin）のコードをどれくらい書く？
├─ ほとんど書かない（Vue + Vuetify の WebView アプリで、ログの大半が JS の console.log）
│    → Timber は不要。Log をたまに使う程度なら BuildConfig.DEBUG で囲めば十分
│      JS のログは chrome://inspect / logcat の Capacitor/Console で見る（04, 06 参照）
│
└─ ある程度書く（独自プラグイン、ネイティブ画面、バックグラウンド処理など）
     ├─ ログは開発中に logcat で見られれば十分 → どちらでもよい（Timber の方が楽）
     └─ ファイルに残したい / 本番のエラーを Crashlytics 等に送りたい → Timber がおすすめ
```

### 4.2 ケース別のおすすめ

| ケース | おすすめ | 理由 |
|---|---|---|
| Vue + Vuetify を Capacitor / Cordova で包んだだけのアプリ | **`Log`（または何もしない）** | ネイティブのコードがほとんどなく、Timber の効果がほぼない |
| 上記 ＋ 独自の Capacitor プラグインを数個書く | `Log` で十分。増えてきたら Timber | プラグインが小さければタグを書く手間も小さい |
| ネイティブ画面や処理が多いアプリ | **Timber** | タグ省略・本番制御・書式の便利さが積み上がる |
| 現場の端末でログを集めたい（PC に繋げない） | **Timber ＋ FileTree** | Tree を足すだけでファイル出力できる |
| 本番のエラーを把握したい | **Timber ＋ Crashlytics 用 Tree**（または Crashlytics / Sentry を直接） | 開発用ログと本番の報告を同じ呼び出しで分岐できる |
| 依存を極力増やしたくない（ライブラリ開発など） | **`Log`** | 利用者のアプリに依存を持ち込まない |

### 4.3 `Log` のまま使うときのコツ

Timber を入れない場合も、本番でログが出ないようにはしておく（詳細は [05 の 4.1](05-android-util-log.md)）。

```kotlin
if (BuildConfig.DEBUG) Log.d(TAG, "debug info")
```

または R8 の設定で `Log.v` / `Log.d` の呼び出しを削除する。

```proguard
-assumenosideeffects class android.util.Log {
    public static int v(...);
    public static int d(...);
}
```

### 4.4 WebView アプリでのログ全体像

```
Vue + Vuetify（JS）      console.log ──▶ chrome://inspect の Console
                                     └─▶ logcat（Capacitor/Console, chromium）
ネイティブ（Java/Kotlin）  Log / Timber ─▶ logcat（自分のタグ）
                                     └─▶ （Timber なら）ファイル・Crashlytics
```

両方を時系列で見たいときは `adb logcat --pid=$(adb shell pidof -s com.example.app)`（[06 の 3.3](06-log-collection.md)）。JS 側でも本番のエラーを集めたいなら、Timber ではなく Sentry などの JS 対応 SDK を検討する。

## 参考

- [android.util.Log（Android Developers リファレンス）](https://developer.android.com/reference/android/util/Log)
- [Timber（GitHub）](https://github.com/JakeWharton/timber)
- [Timber（Maven Central）](https://central.sonatype.com/artifact/com.jakewharton.timber/timber)
