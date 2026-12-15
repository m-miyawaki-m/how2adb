# 11. WebView で動かすときの注意点（Capacitor + Vue / Vuetify）

## 概要

- Capacitor のアプリは、**Android の WebView（中身は Chrome）の中で Vue + Vuetify の画面を動かす**。PC のブラウザで動いた画面でも、WebView では「見た目」「操作」「通信」「保存」の 4 か所でずれが出やすい。
- 特に気をつけること（上から優先度順）:
  1. **通信**: アプリの画面は `https://localhost` から読まれている扱いになる。API 側の **CORS** と、**HTTP（平文）が使えない**ことに注意。
  2. **画面の端**: 新しい Android は画面いっぱい（edge-to-edge）に描くので、**ステータスバーやナビゲーションバーに画面が隠れる**。セーフエリアの CSS が必要。
  3. **戻るボタン**: Android の戻る操作を**自分で処理しないと、アプリが閉じたりダイアログが残ったりする**。
  4. **キーボード**: 入力欄がソフトキーボードに隠れることがある。
  5. **WebView の版**: 端末ごとに WebView の版が違う。古い端末で新しい JS / CSS が動かないことがある。
  6. **復帰と保存**: バックグラウンドから戻ったときの再取得、保存先の選び方（`localStorage` に秘密情報を置かない）。
- 「オフライン非対応」のアプリでも、**電波が切れたときの表示**だけは用意する（[10 の 6 章](10-concerns-mindmap.md) も参照）。
- 最後に [チェックリスト](#12-チェックリスト) を付けた。
- バージョンの前提: Capacitor 8 / 9（2026 年 12 月時点の公式ドキュメントで確認）。Capacitor は **Android 8（API 26）以上、WebView は Chrome 60 以上**に対応する。版によって違う点は本文に書いた。

---

## 1. WebView は「端末ごとに違う Chrome」

```mermaid
flowchart LR
    subgraph APK["アプリ（APK / AAB）"]
      W["dist/ の HTML・JS・CSS<br/>（npm run build → npx cap sync）"]
      N["Java / Kotlin<br/>（Capacitor・プラグイン）"]
    end
    subgraph OS["端末の OS"]
      WV["Android System WebView<br/>（Play ストアで別に更新される）"]
    end
    W -- "https://localhost/ として読み込む" --> WV
    WV <-- "ブリッジ" --> N
```

- WebView はアプリに入っているのではなく、**端末の「Android System WebView」アプリ**を使う。Play ストアで自動更新されるので、多くの端末では新しいが、**更新を止めている端末・古い端末では古い**ままのことがある。
- 版の確かめ方:

```bash
# 端末で使われている WebView の版
adb shell dumpsys webviewupdate | grep -i "version"
```

  JS からは `navigator.userAgent` の `Chrome/1xx` の部分で分かる。chrome://inspect（[04](04-chrome-inspect.md)）の一覧にも表示される。

---

## 2. 画面の読み込み方（同梱かサーバーか）

| 方式 | 設定 | 使いどころ | 注意 |
|---|---|---|---|
| **同梱**（既定） | `webDir: 'dist'` | 本番 | `npm run build` の後に **`npx cap sync android`** を忘れると、古い画面のまま |
| **開発サーバー** | `server.url: 'http://192.168.x.x:5173'` | 開発中のライブリロード | **本番ビルドに残さない**。`cleartext: true` も開発中だけにする |
| **本番もサーバーから読む** | `server.url: 'https://...'` | 画面を頻繁に更新したい | 電波がないと何も出ない。HTTPS 必須、`allowNavigation` を絞る |

- 同梱の場合、画面のオリジンは **`https://localhost`**（Capacitor 6 以降の既定。`android.androidScheme` で変更できる）。
- **オリジンを変えると `localStorage` や IndexedDB が別物になる**。`androidScheme` や `hostname` を後から変えると、保存データが見えなくなるので、最初に決めたら変えない。
- Vue Router は通常 `createWebHistory()` のままで動く。

---

## 3. 対応する WebView の版と、ビルドの対象

- Vite は既定で**新しめのブラウザ**向けに出力する（Vite 7 の既定 `build.target` は `'baseline-widely-available'`、Chrome 107 相当）。それより古い WebView では、構文エラーで**真っ白な画面**になることがある。
- 決め方:
  1. 対応する最低の Android 版と、そこで想定する WebView の版を決める。
  2. それに合わせて `vite.config.ts` の `build.target` を下げる（例: `'chrome87'`）。さらに古い版まで対応するなら `@vitejs/plugin-legacy` を検討。
  3. CSS も同じで、新しい機能（`:has()`、コンテナクエリなど）は古い WebView で効かない。
- 白い画面になったら、まず chrome://inspect の Console で構文エラーが出ていないか見る。

---

## 4. 画面の端（edge-to-edge・セーフエリア）

### 4.1 何が起きるか

- Android 15（API 35）以降を対象（targetSdk 35 以上）にすると、アプリは**ステータスバーやナビゲーションバーの下まで描く（edge-to-edge）**のが強制される。Android 16 では無効にする方法もなくなった。Google Play は 2026 年 8 月 31 日から新規・更新アプリに targetSdk 36 を求めているので、**今から作るアプリは必ずこの状態になる**。
- その結果、Vuetify の `v-app-bar` がステータスバーに、`v-bottom-navigation` がナビゲーションバー（ジェスチャーバー）に重なる。

### 4.2 対応

- `index.html` の viewport に `viewport-fit=cover` を付ける。

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```

- CSS では、Capacitor が入れる変数と `env()` の両方を受けられる書き方にする。

```css
.app-top    { padding-top:    var(--safe-area-inset-top,    env(safe-area-inset-top, 0px)); }
.app-bottom { padding-bottom: var(--safe-area-inset-bottom, env(safe-area-inset-bottom, 0px)); }
```

- Capacitor 8 以降は、コアの **SystemBars** がバーの扱いを持つ（`capacitor.config` の `plugins.SystemBars`）。

| 設定 | 値 | 意味 |
|---|---|---|
| `insetsHandling` | `'css'` / `'native'` / `'disable'` | `'css'` は `--safe-area-inset-*` を CSS 変数として入れる。`'native'` は WebView 自体に任せる。**既定は Capacitor 8 が `'css'`、Capacitor 9 が `'native'`** |
| `style` | `'DARK'` / `'LIGHT'` / `'DEFAULT'` | バーの文字色 |
| `hidden` | `true` / `false` | 起動時にバーを隠す |

- **WebView 140 未満は `env(safe-area-inset-*)` が正しい値を返さない**。Capacitor はこの場合 WebView 側に余白を付け、`env()` を `0px` にする。上の `var(..., env(...))` の書き方なら、どちらの場合も崩れにくい。
- Capacitor 8 → 9 に上げると既定が `'native'` に変わり、`--safe-area-inset-*` が入らなくなる。**上げたら上下の余白を必ず実機で確認**する。

---

## 5. 戻るボタン

- `@capacitor/app` を入れていないと、戻る操作は WebView の履歴を戻り、履歴がなければアプリを閉じる。
- `backButton` を **listen すると既定の動作が止まる**ので、自分で全部書く。

```ts
import { App } from '@capacitor/app'
import router from './router'

App.addListener('backButton', ({ canGoBack }) => {
  // 1. 開いているダイアログ・ナビゲーションドロワーがあれば閉じる（アプリの状態管理で判定）
  if (closeTopOverlay()) return
  // 2. 履歴があれば戻る
  if (canGoBack) { router.back(); return }
  // 3. 最初の画面ならアプリを閉じる（確認を挟んでもよい）
  App.exitApp()
})
```

- Vuetify の `v-dialog` / `v-navigation-drawer` / `v-bottom-sheet` は戻るボタンで自動では閉じない。**開いているものをストア（Pinia など）で管理**しておくと 1 の判定が書きやすい。
- Capacitor 7.1 以降は `plugins.App.disableBackButtonHandler` / `App.toggleBackButtonHandler()` で、プラグインの戻る処理そのものを止められる。

---

## 6. ソフトキーボード

- Android ではキーボードが出たときの画面の縮み方は **`AndroidManifest.xml` の `android:windowSoftInputMode`**（Capacitor の雛形は `adjustResize`）で決まる。
- よくある症状と対処:

| 症状 | 対処 |
|---|---|
| 画面下の入力欄がキーボードに隠れる | フォーカス時に `el.scrollIntoView({ block: 'center' })`。固定フッター内の入力は避ける |
| キーボードの上に余白ができる | edge-to-edge とナビゲーションバーの余白が二重になっている。Capacitor 8.6.1 以降で改善されたので更新を検討 |
| キーボード表示に合わせて UI を変えたい | `@capacitor/keyboard` の `keyboardWillShow` / `keyboardWillHide` を使う |

- edge-to-edge 対応のプラグインと一緒に使うときは、`@capacitor/keyboard` の `resizeOnFullScreen` は既定の `false` のままにする。

---

## 7. 通信（CORS・平文・Cookie）

| 注意点 | 何が起きるか | 対処 |
|---|---|---|
| **CORS** | 画面のオリジンが `https://localhost` なので、API サーバーから見ると「別サイトからの fetch」。許可がないと失敗する | API 側で `Access-Control-Allow-Origin: https://localhost` を許可する。または `plugins.CapacitorHttp.enabled: true` で `fetch` / XHR をネイティブ経由にする |
| **HTTP（平文）** | `https://` のページから `http://` の API は混在コンテンツとしてブロックされる。Android 9 以降は平文通信自体も既定で禁止 | API は HTTPS にする。開発中だけ `server.cleartext: true` |
| **Cookie** | WebView の Cookie とネイティブ側の通信の Cookie が別になる | セッションは Cookie よりトークン方式が扱いやすい。Cookie を使うなら `CapacitorCookies` を検討 |
| **ネットワークの調査** | どこで失敗しているか分からない | chrome://inspect の Network（[04](04-chrome-inspect.md)）。`CapacitorHttp` を有効にした通信は WebView の Network には出ないので logcat も見る |

---

## 8. 復帰とプロセスの終了

- バックグラウンドに回ったアプリは、OS の都合で**プロセスごと終了**されることがある。戻ってきたときはアプリが最初から起動し直す。
- 対策:
  - `App.addListener('resume', ...)` で、画面に出ているデータを取り直す（トークンの期限切れもここで確認）。
  - 入力途中の内容など、消えて困るものは保存しておく。
  - カメラなど**別の画面（Activity）を開くプラグイン**は、戻る前にアプリが終了すると結果が失われる。`appRestoredResult` で受け取り直せる。
- 長くバックグラウンドにいた後に**真っ白な画面**になったら、WebView の描画プロセスが落ちた可能性がある。logcat（[06](06-log-collection.md)）で `chromium` や `WebView` のエラーを見る。

---

## 9. 保存場所

| 保存先 | 向いているもの | 注意 |
|---|---|---|
| `localStorage` / IndexedDB | 画面の設定、キャッシュ | オリジン（`https://localhost`）に結び付く。アプリのデータ消去で消える |
| `@capacitor/preferences` | 小さな設定値 | ネイティブの SharedPreferences に保存。暗号化はされない |
| Android Keystore を使うプラグイン | **トークン・パスワードなどの秘密情報** | 公式プラグインにはないので、コミュニティ製を選ぶか自作する |

- **秘密情報を `localStorage` に置かない**。WebView 内で XSS が起きると、そのまま読まれる。

---

## 10. セキュリティ（WebView ならではの点）

- **WebView の中の JS はプラグインを呼べる**。つまり XSS は「画面の改ざん」では済まず、ネイティブ機能まで使われうる。
  - Vue の `v-html` に外部の文字列を入れない。
  - 可能なら CSP（`index.html` の `<meta http-equiv="Content-Security-Policy">`）で読み込み元を絞る。
- **ナビゲーションの制限**: `server.allowNavigation` は必要なドメインだけにする。外部サイトは WebView で開かず、`@capacitor/browser` か端末のブラウザで開く。
- **本番でデバッグを切る**: `android.webContentsDebuggingEnabled` は release で `false`（既定はビルドの debuggable に従う）。[04](04-chrome-inspect.md) 参照。
- **混在コンテンツ**: `android.allowMixedContent` は `true` にしない。

---

## 11. 見た目・操作感の細かい点

| 現象 | 原因 | 対処 |
|---|---|---|
| 文字が大きすぎてレイアウトが崩れる | 端末の「フォントサイズ」設定が WebView の文字倍率に反映される | `rem` ベースで崩れにくく作る。固定したいなら `@capacitor/text-zoom` で倍率を扱う |
| タップ時に青い枠が出る | WebView の既定のタップハイライト | `-webkit-tap-highlight-color: transparent;` |
| 長押しで文字が選択される・端で引っ張れる | ブラウザの既定の動作 | 必要な所だけ `user-select: none;`、`overscroll-behavior: none;` |
| 起動直後に白い画面が一瞬出る | JS の読み込み中 | スプラッシュ画面（`@capacitor/splash-screen`）を Vue の初期化後に閉じる |
| 動作が重い | 端末の性能が PC よりずっと低い | Vuetify の自動インポート（`vite-plugin-vuetify`）で使う部品だけ入れる、長い一覧は `v-virtual-scroll`、chrome://inspect の Performance で計測 |

---

## 12. チェックリスト

リリース前に実機で確認する項目。

- [ ] `npm run build` → `npx cap sync android` をしてから release ビルドしている
- [ ] `server.url` と `cleartext: true` が本番の設定に残っていない
- [ ] 対応する最低 Android 版の端末（またはエミュレータ）で白い画面にならない（`build.target` が合っている）
- [ ] 画面の上下がステータスバー・ナビゲーションバーに隠れていない
- [ ] 戻るボタンで、ダイアログ → 前の画面 → アプリ終了 の順に動く
- [ ] 入力欄がキーボードに隠れない
- [ ] API が CORS エラーにならない。すべて HTTPS
- [ ] 機内モードにしたとき「接続してください」などが出て、戻すと再試行できる
- [ ] 長時間バックグラウンドに置いてから戻っても、データが古くない・白い画面にならない
- [ ] 端末のフォントサイズを最大にしても操作できる
- [ ] release ビルドで chrome://inspect に表示されない（デバッグが無効）
- [ ] 秘密情報を `localStorage` に置いていない

---

## 参考

- [Capacitor: Android の対応環境](https://capacitorjs.com/docs/android)
- [Capacitor: App プラグイン（backButton / resume / appRestoredResult）](https://capacitorjs.com/docs/v8/apis/app)
- [Capacitor: 9.0 への更新ガイド（SystemBars の既定変更）](https://capacitorjs.com/docs/updating/9-0)
- [Capacitor: 8.0 への更新ガイド](https://capacitorjs.com/docs/updating/8-0)
- [Capawesome: Capacitor の edge-to-edge とセーフエリアのガイド](https://capawesome.io/blog/capacitor-edge-to-edge-and-safe-areas-guide/)
- [Chromium: Android WebView & Insets](https://chromium.googlesource.com/chromium/src.git/+/main/android_webview/docs/insets.md)
- [Android Developers: edge-to-edge 表示](https://developer.android.com/develop/ui/views/layout/edge-to-edge)
