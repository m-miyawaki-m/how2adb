# 09. プラグイン呼び出しのシーケンス図（Capacitor / Vue + Vuetify）

## 概要

- Vue + Vuetify の画面（WebView の中の JavaScript）からは、`android.util.Log` や Timber を**直接は呼べない**。JS が呼べるのはブラウザの API（`console.log` など）だけだから。
- そこで間に入るのが **Capacitor のプラグイン**。JS から `MyPlugin.foo()` を呼ぶと、Capacitor の **ブリッジ** が JSON メッセージをネイティブ側に渡し、Java / Kotlin の **`@PluginMethod`** が実行される。ネイティブ側の処理（`Log.d` / `Timber.d` を含む）が終わると、`call.resolve()` / `call.reject()` で **JS の Promise に結果が返る**。
- つまり「Java のコードでは Log が使える。フロント（Vue）からは使えない。**使いたければプラグイン経由でネイティブに頼む**」という関係になる。
- このノートでは次の 5 枚の図で流れを追う。
  1. 通常のメソッド呼び出し（Promise が resolve / reject で返る）
  2. ネイティブ → JS へのイベント通知（`notifyListeners` / `addListener`）
  3. ログの流れ（`console.log` と `Log.d` が、logcat・chrome://inspect・PC にどう届くか）
  4. 「Vue から logcat に書く」ための自作ロガープラグイン
  5. Cordova の場合（`cordova.exec` / `CordovaPlugin.execute`）
- 図は Mermaid で書いている。GitHub ではそのまま図として表示される。

---

## 0. 登場人物

| 名前 | どこで動くか | 役割 |
|---|---|---|
| Vue コンポーネント | WebView 内（JS） | 画面。`MyPlugin.foo()` を `await` する |
| `@capacitor/core`（JS 側ブリッジ） | WebView 内（JS） | `registerPlugin()` で作ったプロキシ。呼び出しに `callbackId` を付けて JSON にし、`androidBridge.postMessage()` でネイティブへ送る。返事が来たら Promise を解決する |
| `MessageHandler` | アプリプロセス（Java） | JS からのメッセージの受け口。`WebViewCompat.addWebMessageListener`（使えない環境では `addJavascriptInterface`）で `androidBridge` という名前で JS に公開されている |
| `Bridge` | アプリプロセス（Java） | プラグインの登録簿。`pluginId` からプラグインを探し、**`CapacitorPlugins` という専用スレッド**で実行を予約する |
| プラグイン（`@CapacitorPlugin` のクラス） | アプリプロセス（Java / Kotlin） | 自分で書く部分。`@PluginMethod` が付いたメソッドが `PluginCall` を受け取る |
| logd / logcat | 端末の OS | `Log.d` / `Timber.d` の出力先。`adb logcat` や Android Studio で読む |

---

## 1. 通常のメソッド呼び出し（resolve / reject）

```mermaid
sequenceDiagram
    autonumber
    participant Vue as Vue コンポーネント<br/>(WebView 内 JS)
    participant Core as @capacitor/core<br/>(JS ブリッジ)
    participant MH as MessageHandler<br/>(Java, androidBridge)
    participant Br as Bridge<br/>(Java)
    participant PT as CapacitorPlugins<br/>スレッド
    participant P as MyPlugin<br/>(@PluginMethod)
    participant LC as logcat

    Vue->>Core: await MyPlugin.echo({ value: "hi" })
    Core->>Core: callbackId を採番し<br/>Promise を保留リストに登録
    Core->>MH: androidBridge.postMessage(JSON)<br/>{callbackId, pluginId, methodName, options}
    MH->>Br: callPluginMethod(pluginId, methodName, PluginCall)
    Br-->>LC: (V) Capacitor: callback: ..., pluginId: ..., methodName: ...
    Br->>PT: taskHandler.post(...)
    Note over MH,Br: ここまでは呼び出し元スレッド。<br/>JS はすでに次の処理へ進んでいる（非同期）
    PT->>P: plugin.invoke("echo", call)<br/>→ echo(PluginCall call)
    P-->>LC: Log.d / Timber.d("MyPlugin", "echo: hi")
    alt 成功
        P->>MH: call.resolve(JSObject)
    else 失敗
        P->>MH: call.reject("message", "CODE")
        MH-->>LC: (D) Capacitor: Sending plugin error: ...
    end
    MH->>Core: replyProxy.postMessage(JSON)<br/>（古い方式: evaluateJavascript("window.Capacitor.fromNative(...)")）<br/>{callbackId, success, data | error}
    Core->>Core: callbackId で保留中の Promise を探す
    Core-->>Vue: resolve(data) / reject(error)
```

ポイント:

- **③** JS → ネイティブはいつも **文字列（JSON）1 本**。渡せるのは JSON にできる値だけ（関数や DOM 要素は渡せない）。
- **⑦** プラグインメソッドは **UI スレッドではなく `CapacitorPlugins` スレッド**で動く。画面（View）を触るときは `getActivity().runOnUiThread(...)` や `getBridge().executeOnMainThread(...)` を使う。
- **⑧** プラグイン内で書いた `Log.d` / `Timber.d` は **logcat に出る**。chrome://inspect の Console には出ない（そこは JS の世界だから）。
- **⑨・⑩** `resolve` か `reject` を **必ずどちらか 1 回** 呼ぶ。呼び忘れると JS の `await` は永遠に返らない。
- **⑤ と ⑪** は Capacitor 自身のログ。`capacitor.config` の `loggingBehavior` が `'debug'`（既定）ならデバッグビルドで出るので、「JS からちゃんと呼ばれたか」を logcat で確かめるのに使える。

対応するコード（最小）:

```ts
// src/plugins/my-plugin.ts（Vue 側）
import { registerPlugin } from '@capacitor/core';

export interface MyPlugin {
  echo(options: { value: string }): Promise<{ value: string }>;
}
export const MyPlugin = registerPlugin<MyPlugin>('MyPlugin');
```

```java
// android/app/src/main/java/.../MyPlugin.java
@CapacitorPlugin(name = "MyPlugin")           // ← JS の registerPlugin('MyPlugin') と一致させる
public class MyPlugin extends Plugin {
    @PluginMethod
    public void echo(PluginCall call) {
        String value = call.getString("value");
        Timber.d("echo: %s", value);             // または Log.d("MyPlugin", ...)
        if (value == null) {
            call.reject("value is required", "NO_VALUE");
            return;
        }
        JSObject ret = new JSObject();
        ret.put("value", value);
        call.resolve(ret);
    }
}
```

> アプリ本体に直接プラグインを書いた場合（npm パッケージにしない場合）は、`MainActivity` の `onCreate` で `super.onCreate()` の**前に** `registerPlugin(MyPlugin.class);` を呼んで登録する。npm パッケージのプラグインは `npx cap sync` で自動登録される。

---

## 2. ネイティブ → JS へのイベント通知

センサー値、ダウンロード進捗、プッシュ通知の受信など、**ネイティブ側から好きなタイミングで JS に知らせたい**ときの流れ。

```mermaid
sequenceDiagram
    autonumber
    participant Vue as Vue コンポーネント
    participant Core as @capacitor/core
    participant MH as MessageHandler / Bridge
    participant P as MyPlugin
    participant Src as OS のコールバック<br/>(センサー・受信など)

    Vue->>Core: handle = await MyPlugin.addListener("progress", cb)
    Core->>MH: postMessage(addListener, eventName="progress")
    MH->>P: addListener(call) ※ call は保持される
    Note over P: リスナー一覧に登録
    loop イベントが起きるたび
        Src->>P: コールバック（例: 進捗 40%）
        P->>P: notifyListeners("progress", data)
        P->>MH: 保持していた call に結果を送る
        MH->>Core: postMessage(JSON)
        Core-->>Vue: cb({ percent: 40 })
    end
    Vue->>Core: handle.remove()（onUnmounted などで）
    Core->>MH: removeListener
    MH->>P: リスナー一覧から削除
```

ポイント:

- 1 回で終わる呼び出し（図 1）と違い、**1 つの callbackId に何度も結果を送る**。
- Vue では `onUnmounted` で `handle.remove()` を呼ぶ。忘れると画面を離れても `cb` が呼ばれ続ける。
- `notifyListeners(event, data, true)`（第 3 引数 `retainUntilConsumed`）にすると、リスナー登録前に起きたイベントを溜めておき、登録時に渡してくれる。

---

## 3. ログの流れ（console.log と Log.d はどこに届くか）

「Vue で書いたログ」と「Java で書いたログ」は**別の道**を通る。どこで見えるかを 1 枚にまとめる。

```mermaid
sequenceDiagram
    autonumber
    participant Vue as Vue (JS)
    participant WV as WebView<br/>(BridgeWebChromeClient)
    participant P as MyPlugin (Java)
    participant Logd as logd<br/>(端末のログバッファ)
    participant Adb as adb サーバー (PC)
    participant AS as Android Studio Logcat<br/>/ adb logcat
    participant CI as chrome://inspect<br/>DevTools Console

    Note over Vue,CI: A. JS の console.log
    Vue->>WV: console.log("clicked")
    WV-->>CI: DevTools プロトコル経由<br/>（setWebContentsDebuggingEnabled が true のとき）
    WV->>Logd: onConsoleMessage → Log.i("Capacitor/Console", ...)<br/>（loggingBehavior が有効なとき）
    Logd->>Adb: USB / Wi-Fi
    Adb->>AS: tag:Capacitor/Console で表示

    Note over Vue,CI: B. プラグイン内の Log.d / Timber.d
    P->>Logd: Log.d("MyPlugin", "echo: hi")
    Logd->>Adb: USB / Wi-Fi
    Adb->>AS: tag:MyPlugin で表示
    Note right of CI: B は DevTools Console には出ない
```

まとめると:

| 書いた場所 | chrome://inspect の Console | logcat（Android Studio / `adb logcat`） |
|---|---|---|
| Vue の `console.log` | 出る（ソース行・オブジェクト展開つき） | 出る。タグ `Capacitor/Console`（`loggingBehavior` 次第） |
| プラグインの `Log.d` / `Timber.d` | **出ない** | 出る。自分で付けたタグ |
| Capacitor 自身（呼び出し・エラー） | 出ない | 出る。タグ `Capacitor` / `Capacitor/...` |

両方を**時系列で一緒に**見たいなら logcat 側で見るのが楽:

```bash
adb logcat -s Capacitor/Console:* Capacitor:* MyPlugin:*
```

---

## 4. Vue から logcat に「ネイティブのログとして」書きたいとき

`console.log` でも logcat には出るが、タグが `Capacitor/Console` に固定され、レベルも JS 側の種類に引きずられる。**自分のタグで、Timber のファイル出力や Crashlytics にも流したい**なら、小さなロガープラグインを挟む。

```mermaid
sequenceDiagram
    autonumber
    participant Vue as Vue (logger.ts)
    participant Core as @capacitor/core
    participant LP as NativeLogger プラグイン
    participant T as Timber (Tree 群)
    participant Out as logcat / ファイル / Crashlytics

    Vue->>Core: NativeLogger.log({ level: "w", tag: "Checkout", msg: "retry" })
    Core->>LP: postMessage → log(PluginCall)
    LP->>T: Timber.tag("Checkout").w("retry")
    T->>Out: 植えてある Tree ごとに出力<br/>(DebugTree → logcat, FileTree → ファイル ...)
    LP-->>Core: call.resolve()
    Core-->>Vue: Promise 完了（待たなくてもよい）
```

```java
@CapacitorPlugin(name = "NativeLogger")
public class NativeLoggerPlugin extends Plugin {
    @PluginMethod
    public void log(PluginCall call) {
        String level = call.getString("level", "d");
        String tag   = call.getString("tag", "Web");
        String msg   = call.getString("msg", "");
        switch (level) {
            case "e": Timber.tag(tag).e(msg); break;
            case "w": Timber.tag(tag).w(msg); break;
            case "i": Timber.tag(tag).i(msg); break;
            default:  Timber.tag(tag).d(msg);
        }
        call.resolve();
    }
}
```

- 呼ぶたびにブリッジを往復する（JSON 化 + スレッド切り替え）ので、**大量のログを毎フレーム送るのには向かない**。要所のログ・エラー報告に使う。
- 開発中の調査は chrome://inspect の Console のほうが速い。用途で使い分ける（[07. Log と Timber](07-log-vs-timber.md) も参照）。

---

## 5. Cordova の場合

Cordova でも「JS → ブリッジ → Java → コールバックで JS に返す」形は同じ。名前が違う。

```mermaid
sequenceDiagram
    autonumber
    participant Vue as Vue (JS)
    participant CJ as cordova.js<br/>(exec)
    participant PM as PluginManager<br/>(Java)
    participant CP as MyPlugin<br/>(CordovaPlugin)
    participant LC as logcat

    Vue->>CJ: cordova.exec(ok, ng, "MyPlugin", "echo", ["hi"])
    CJ->>PM: ブリッジ（JS インターフェース）で<br/>service / action / callbackId / args を送る
    PM->>CP: execute("echo", args, callbackContext)
    CP-->>LC: Log.d / LOG.d("MyPlugin", ...)
    alt 成功
        CP->>PM: callbackContext.success("hi")
    else 失敗
        CP->>PM: callbackContext.error("...")
    end
    PM->>CJ: 結果を JS に返す（callbackId 付き）
    CJ-->>Vue: ok("hi") / ng("...")
```

| | Capacitor | Cordova |
|---|---|---|
| JS から呼ぶ | `registerPlugin('X')` のプロキシ → Promise | `cordova.exec(success, error, service, action, args)` → コールバック |
| Java の入口 | `@PluginMethod` 付きメソッド（メソッド名で振り分け） | `execute(action, args, callbackContext)` 1 つ（`action` 文字列で自分で振り分け） |
| 結果を返す | `call.resolve()` / `call.reject()` | `callbackContext.success()` / `.error()` |
| 何度も返す | `notifyListeners` / `call.setKeepAlive(true)` | `PluginResult#setKeepCallback(true)` |
| 実行スレッド | `CapacitorPlugins` スレッド | **WebCore スレッド**（重い処理は `cordova.getThreadPool()` に投げる） |
| JS の console | logcat のタグ `Capacitor/Console` | logcat のタグ `chromium`（`[INFO:CONSOLE(...)]` 形式） |

---

## 参考

- [Capacitor: Creating Plugins / Android Plugin Guide](https://capacitorjs.com/docs/plugins/android)
- [Capacitor: Custom Native Android Code（アプリ内プラグインの登録）](https://capacitorjs.com/docs/android/custom-code)
- [Capacitor Configuration（loggingBehavior）](https://capacitorjs.com/docs/config)
- Capacitor ソース: [`MessageHandler.java`](https://github.com/ionic-team/capacitor/blob/main/android/capacitor/src/main/java/com/getcapacitor/MessageHandler.java)、[`Bridge.java`](https://github.com/ionic-team/capacitor/blob/main/android/capacitor/src/main/java/com/getcapacitor/Bridge.java)
- [Cordova: Android Plugin Development Guide](https://cordova.apache.org/docs/en/latest/guide/platforms/android/plugin.html)
- 関連ノート: [04. chrome://inspect 編](04-chrome-inspect.md)、[05. android.util.Log 編](05-android-util-log.md)、[06. ログ取得方法まとめ](06-log-collection.md)、[07. Log と Timber](07-log-vs-timber.md)
