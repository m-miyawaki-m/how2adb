# 04. chrome://inspect 編: WebView・Chrome のリモートデバッグ

## 概要

- **chrome://inspect** は、PC の Chrome から **Android 端末内の Web コンテンツ（Chrome のタブや、アプリ内の WebView）** を DevTools で調べる機能。Elements、Console、Network、Sources（ブレークポイント）などが PC のブラウザと同じように使える。
- 通信には **adb** を使う。つまり、[02. 利用方法編](02-usage.md) の手順で `adb devices` に `device` と出ていることが前提。
- アプリ内の WebView を調べるには、アプリ側で **`WebView.setWebContentsDebuggingEnabled(true)`** を呼ぶ必要がある（`android:debuggable` だけでは有効にならない）。
- **Vue + Vuetify などのフロントエンドを WebView（Capacitor / Cordova / 自前の WebView）で動かしている場合、JavaScript 側のデバッグの主役はこれ**。`console.log` の確認、DOM・CSS の調整、通信の確認ができる。

---

## 1. 何ができるのか

| DevTools のパネル | WebView/Chrome 上でできること |
|---|---|
| Elements | DOM と CSS をその場で確認・編集（Vuetify のスタイル崩れの調査など） |
| Console | `console.log` の出力を見る。JS をその場で実行する |
| Sources | ブレークポイント、ステップ実行（ソースマップがあれば `.vue` ファイル単位で） |
| Network | API リクエスト・レスポンス、ヘッダー、タイミング |
| Application | localStorage、IndexedDB、Cookie、Service Worker |
| Performance / Memory | 描画性能、メモリリークの調査 |
| スクリーンキャスト | 端末の画面を PC に映し、PC からクリック・入力する |

---

## 2. 仕組み

```
PC の Chrome（chrome://inspect）
      │  adb 経由で端末の UNIX ソケットに接続
      ▼
adb サーバー ── USB / Wi‑Fi ──▶ 端末
                                 ├─ Chrome アプリ    … @chrome_devtools_remote
                                 └─ アプリの WebView … @webview_devtools_remote_<PID>
```

- Chrome や WebView は、デバッグが有効なとき端末内に **DevTools 用の UNIX ドメインソケット** を開く。
- PC の Chrome は adb を使ってそのソケットに転送し（[03. 主なコマンド編](03-commands.md) の `adb forward` と同じ仕組み）、一覧に表示する。
- そのため、**adb で端末が見えていないと chrome://inspect にも何も出ない**。

確認用コマンド:

```bash
adb shell cat /proc/net/unix | grep devtools_remote
# ... @webview_devtools_remote_12345   ← この PID のアプリの WebView がデバッグ可能
# ... @chrome_devtools_remote          ← 端末の Chrome
```

---

## 3. 使い方

### 3.1 端末の Chrome のタブを調べる

1. 端末を USB（またはワイヤレスデバッグ）で接続し、`adb devices` で `device` を確認。
2. 端末で Chrome を開き、対象のページを表示。
3. PC の Chrome で `chrome://inspect/#devices` を開く。
4. **Discover USB devices** にチェック。
5. **Remote Target** に端末名とタブ一覧が出るので、**inspect** をクリック。

### 3.2 アプリ内の WebView を調べる

#### ① アプリ側でデバッグを有効にする

**Kotlin**

```kotlin
import android.content.pm.ApplicationInfo
import android.webkit.WebView

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        // デバッグビルドのときだけ有効にする
        if (applicationInfo.flags and ApplicationInfo.FLAG_DEBUGGABLE != 0) {
            WebView.setWebContentsDebuggingEnabled(true)
        }
    }
}
```

**Java**

```java
if (0 != (getApplicationInfo().flags & ApplicationInfo.FLAG_DEBUGGABLE)) {
    WebView.setWebContentsDebuggingEnabled(true);
}
```

- この設定は **アプリ内のすべての WebView** に効く（static メソッド）。
- リリースビルドで常に `true` にすると、端末を持つ誰でも中身を覗けてしまう。**デバッグビルドに限定** するのが基本。

#### フレームワーク別の状況

| 使い方 | デバッグの有効化 |
|---|---|
| 自前の WebView（Java/Kotlin で `WebView` を置いている） | 上のコードを自分で書く |
| **Capacitor** | 開発（デバッグビルド）時は自動で有効。リリースでも有効にしたい場合は `capacitor.config` の `android.webContentsDebuggingEnabled: true`（既定 `false`） |
| **Cordova** | デバッグビルドでは有効になる（`cordova run android` の既定はデバッグビルド） |
| ブラウザ（端末の Chrome）で開いているだけ | 設定不要 |

#### ② 接続して開く

1. アプリを起動し、**WebView が表示されている画面まで進める**（WebView が生成されないと一覧に出ない）。
2. PC の Chrome で `chrome://inspect/#devices` を開く。
3. 端末名の下に **「WebView in com.example.app (バージョン)」** が出るので、ページの下の **inspect** をクリック。

### 3.3 開発サーバーを端末から見る（Vue の `npm run dev` など）

PC で動いている Vite などの開発サーバーに、端末の WebView / Chrome から `localhost` でアクセスしたい場合:

**方法 A: adb reverse**

```bash
adb reverse tcp:5173 tcp:5173      # 端末の localhost:5173 → PC の 5173
```

**方法 B: chrome://inspect の Port forwarding**

chrome://inspect の **Port forwarding...** ボタンで `5173` → `localhost:5173` を登録し、**Enable port forwarding** にチェック（Chrome が adb reverse 相当のことをする。chrome://inspect のタブを開いている間だけ有効）。

> Capacitor のライブリロード（`npx cap run android --livereload` など）を使う場合も、端末から PC の開発サーバーに届くこと（同じ Wi‑Fi、または adb reverse）が前提になる。

---

## 4. トラブルシューティング

| 症状 | 確認すること / 対処 |
|---|---|
| 端末名すら出ない | `adb devices` で `device` になっているか。Discover USB devices がオンか。PC 側で別の adb が動いて競合していないか（Android Studio の adb と Chrome が使う adb は同じサーバーを共有する） |
| 端末は出るが WebView が出ない | `setWebContentsDebuggingEnabled(true)` が呼ばれているか（**リリースビルドではないか**）。WebView を表示する画面まで進んでいるか。上の `/proc/net/unix` の確認コマンドでソケットがあるか |
| 「Pending authentication」と出る | 端末側の USB デバッグ許可ダイアログで許可する |
| inspect を押すと DevTools が真っ白 / 404 / 「HTTP/1.1 404 Not Found」 | PC の Chrome と端末の WebView のバージョン差が大きいと、DevTools のフロントエンド取得に失敗することがある。PC の Chrome と端末の **Android System WebView / Chrome を両方最新に更新**。オフライン環境だと失敗しやすい |
| 一覧に出たり消えたりする | ケーブル・USB ハブを疑う。ワイヤレスデバッグなら有線で試す |
| `console.log` が出ない | Console パネルのログレベルフィルタ（Verbose 等）と、上部のコンテキスト選択（top / iframe）を確認 |
| 起動直後のログを取り逃す | DevTools を開いたあと Console で `location.reload()` を実行し、最初から読み込み直す |

---

## 5. Microsoft Edge でも使える

Edge は `edge://inspect` で同じことができる（Chromium ベースのため）。

## 参考

- [Remote debugging WebViews（Chrome for Developers）](https://developer.chrome.com/docs/devtools/remote-debugging/webviews)
- [Debug using Chrome DevTools（Android Developers）](https://developer.android.com/develop/ui/views/layout/webapps/debug-chrome-devtools)
- [Capacitor Configuration（loggingBehavior / webContentsDebuggingEnabled）](https://capacitorjs.com/docs/config)
