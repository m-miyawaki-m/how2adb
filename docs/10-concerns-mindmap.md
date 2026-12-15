# 10. Android アプリ開発の懸念点マップ（Capacitor + Vue / Vuetify 想定）

## 概要

- 01〜09 のノートを見直し、「Android アプリ開発で気にすべきこと」を **アプリ → ハイブリッド → フロント / ブリッジ / ネイティブ …** の階層でマインドマップにした。
- 各項目には次の印を付けている。
  - ✅ **カバー済み**: このリポジトリのノートで説明している
  - 🔺 **一部のみ**: 触れてはいるが、手順や判断基準まではない
  - ❌ **不足**: まだノートがない
- ざっくりした結論:
  - **強い分野**: SDK / adb の環境、デバッグとログ（logcat・chrome://inspect・Log / Timber）、プラグインの呼び出しの流れ。ここは「開発中に端末の中を見る」ための材料がそろっている。
  - **手薄な分野**: **ビルド・配布**（release ビルド、署名、AAB、Play Console）、**セキュリティ**（通信、保存データ、本番での WebView デバッグ無効化）、**テスト**、**フロント側の WebView 特有の問題**（戻るボタン、セーフエリア、キーボード、古い WebView）、**運用・保守**（Capacitor / targetSdk の更新）。
- 次に書くとよいノートの優先順位は、最後の「[5. 次に書くノートの候補](#5-次に書くノートの候補)」にまとめた。

---

## 1. 全体マップ

GitHub ではそのまま図として表示される（Mermaid の `mindmap`）。

```mermaid
mindmap
  root((Android アプリ開発の懸念点))
    開発環境
      ✅ SDK と adb の仕組み 01
      ✅ 導入と PATH 設定 02
      ✅ 正式版への統一 08
      🔺 JDK と Gradle の版合わせ
      ❌ Node と npm の版固定
      ❌ チームで環境をそろえる
    ハイブリッド構成 Capacitor
      フロント Vue と Vuetify
        ✅ 開発サーバーを端末で見る 04
        ❌ ビルド成果物と cap sync の流れ
        ❌ Android 戻るボタンとルーター
        ❌ セーフエリアとステータスバー
        ❌ ソフトキーボードと入力欄
        ❌ 端末ごとの WebView の版差
        ❌ 表示速度とメモリ
        ❌ オフラインとキャッシュ
      ブリッジ プラグイン
        ✅ 呼び出しの流れ 09
        ✅ ネイティブからのイベント 09
        ✅ ログ用プラグイン 09
        🔺 自作プラグインの作り方
        ❌ 公式プラグインの選定と版合わせ
        ❌ エラーコードと型の設計
        ❌ 権限が必要なプラグイン
      ネイティブ Android
        🔺 targetSdk と API レベル 01
        🔺 実行時の権限 02 03
        🔺 Doze とバッテリー 03
        ❌ ライフサイクルと復帰
        ❌ プロセスが殺された後の復元
        ❌ ディープリンクと Intent
        ❌ プッシュ通知
        ❌ バックグラウンド処理
    デバッグ ログ
      ✅ logcat 03 06
      ✅ chrome inspect 04
      ✅ Log と Timber 05 07
      ✅ クラッシュと ANR 06
      ✅ bugreport と dumpsys 06
      ✅ JS とネイティブのログの流れ 09
      🔺 本番のクラッシュ収集
      ❌ 本番の JS エラー収集
      🔺 通信の調査
    ビルド 配布
      🔺 debug と release の違い
      ❌ 署名鍵の作成と保管
      🔺 R8 と難読化 05 07
      ❌ AAB と Play Console
      ❌ 内部テストと段階公開
      ❌ バージョン番号の付け方
      ❌ 開発 検証 本番の切り替え
      ❌ CI での自動ビルド
    セキュリティ
      🔺 本番で WebView デバッグを切る 04
      🔺 ログに個人情報を出さない 05 07
      ❌ HTTPS と平文通信の禁止
      ❌ 秘密情報の保存場所
      ❌ WebView の XSS と CSP
      ❌ 外部 URL とナビゲーション制限
      ❌ API キーの埋め込み
    テスト 品質
      🔺 エミュレータと実機 02
      ❌ Vue の単体テスト
      ❌ ネイティブの単体テスト
      ❌ E2E テスト
      ❌ 端末と OS の組み合わせ
      ❌ アクセシビリティ
      ❌ 性能の計測
    運用 保守
      ❌ Capacitor のメジャー更新
      ❌ targetSdk の毎年の引き上げ
      ❌ 依存ライブラリの脆弱性
      ❌ Play のポリシーとデータセーフティ
      ❌ ユーザーからの不具合報告の受け方
```

> 印の後ろの数字は、説明しているノートの番号（例: `04` = [04 chrome://inspect 編](04-chrome-inspect.md)）。

### カバー状況の集計

| 分野 | ✅ | 🔺 | ❌ | ひとこと |
|---|---|---|---|---|
| 開発環境 | 3 | 1 | 2 | SDK / adb は十分。JS 側のツールの版管理がない |
| フロント（Vue / Vuetify） | 1 | 0 | 7 | **最も手薄**。WebView で動かすときの癖がほぼ未整理 |
| ブリッジ（プラグイン） | 3 | 1 | 3 | 流れは図解済み。作り方・設計の指針がない |
| ネイティブ（Android） | 0 | 3 | 5 | OS の仕組み側（ライフサイクル等）が未整理 |
| デバッグ・ログ | 6 | 2 | 1 | **最も厚い**。本番での収集だけ残る |
| ビルド・配布 | 0 | 2 | 6 | リリースに向けた手順がない |
| セキュリティ | 0 | 2 | 5 | ログ以外の観点がない |
| テスト・品質 | 0 | 1 | 6 | ほぼ未着手 |
| 運用・保守 | 0 | 0 | 5 | 未着手 |

---

## 2. カバー済みの範囲（どこを読めばよいか）

| 懸念 | ノート | 押さえている点 |
|---|---|---|
| SDK・adb の構成 | [01](01-concepts.md) / [02](02-usage.md) | パッケージ構成、API レベル、adb の 3 部品、USB / Wi‑Fi 接続、エミュレータ |
| コマンド | [03](03-commands.md) | adb（install / shell / logcat / pm / am / dumpsys / forward / reverse）、sdkmanager、avdmanager |
| 古い・非公式 SDK の整理 | [08](08-migrate-to-official-sdk.md) | 現状調査、旧版の停止、正式版導入、切り戻し |
| WebView のデバッグ | [04](04-chrome-inspect.md) | chrome://inspect の仕組み、`setWebContentsDebuggingEnabled`、開発サーバー接続 |
| ネイティブのログ | [05](05-android-util-log.md) / [07](07-log-vs-timber.md) | ログレベル、リリースでの削除、Timber の導入と使い分け |
| ログの集め方 | [06](06-log-collection.md) | Logcat フィルタ、JS ログ、クラッシュ・ANR、bugreport |
| JS ⇔ ネイティブ | [09](09-plugin-sequence.md) | プラグイン呼び出し、イベント、ログの届き方、Cordova との違い |

---

## 3. 不足している懸念点の詳細

各分野で「何が困るのか」「最低限なにを決めればよいか」を短く書く。

### 3.1 フロント（Vue + Vuetify を WebView で動かす）

| 懸念 | 何が困るか | 最低限おさえること |
|---|---|---|
| ビルド成果物と `cap sync` | `npm run build` しただけでは端末のアプリは変わらない | `npm run build` → `npx cap sync android` → Android Studio で実行、の順番と `webDir` の設定 |
| 戻るボタン | Android の戻る操作でアプリが終了したり、ダイアログが閉じない | `@capacitor/app` の `backButton` イベントで Vue Router の `back()` やダイアログ閉じを処理する |
| セーフエリア・ステータスバー | 画面上部がステータスバーやノッチに隠れる（Android 15 以降は全画面表示が既定） | `env(safe-area-inset-*)`、`@capacitor/status-bar`、Vuetify の `v-app-bar` の位置 |
| ソフトキーボード | 入力欄がキーボードに隠れる、画面が押し上げられて崩れる | `@capacitor/keyboard` の resize 設定と、入力欄のスクロール |
| WebView の版差 | 端末によって WebView（Chrome）の版が古く、新しい JS / CSS が動かない | Vite の `build.target` / ブラウザ対象の設定、最低対応の WebView 版を決める |
| 表示速度・メモリ | 起動が遅い、一覧が重い | 遅延読み込み、Vuetify のツリーシェイク、`v-virtual-scroll` |
| オフライン | 電波がないと白い画面になる | 通信エラー時の表示、必要ならキャッシュ戦略 |

### 3.2 ブリッジ（プラグイン）

| 懸念 | 何が困るか | 最低限おさえること |
|---|---|---|
| 自作プラグインの作り方 | 09 は流れの図だけで、雛形から作る手順がない | `npm init @capacitor/plugin` の雛形、`definitions.ts` の型、Web 実装の扱い |
| 公式プラグインの版合わせ | `@capacitor/core` とプラグインのメジャー版がずれてビルドが通らない | Capacitor のメジャー版とプラグインの版をそろえる |
| エラー設計 | `reject` の中身がばらばらで、画面側で扱いにくい | エラーコードの一覧と、TypeScript の型を決める |
| 権限が必要な処理 | カメラ・位置情報などで、許可されないまま呼んで失敗する | `checkPermissions` / `requestPermissions` の流れと、拒否されたときの画面 |

### 3.3 ネイティブ（Android）

| 懸念 | 何が困るか | 最低限おさえること |
|---|---|---|
| ライフサイクル | バックグラウンドから戻ったときに状態が古い・通信が切れている | `@capacitor/app` の `appStateChange` / `resume` で再取得する |
| プロセスの終了 | 長くバックグラウンドにいると OS にプロセスを殺され、入力途中のデータが消える | `restoredResult` の扱い、重要な状態は保存しておく |
| ディープリンク | URL からアプリの特定画面を開きたい | `AndroidManifest.xml` の intent-filter、App Links の検証、`appUrlOpen` |
| プッシュ通知 | 通知が届かない、Android 13 以降で通知の許可が必要 | FCM の設定、`POST_NOTIFICATIONS` 権限 |
| バックグラウンド処理 | 画面を閉じると処理が止まる | WorkManager などに任せる範囲を決める |
| targetSdk / API レベル | targetSdk を上げると挙動が変わる（権限・全画面表示など） | 01 の用語説明に加え、**上げるときの確認項目** |

### 3.4 デバッグ・ログ（残りの穴）

| 懸念 | 何が困るか | 最低限おさえること |
|---|---|---|
| 本番のクラッシュ収集 | 利用者の端末で起きたクラッシュは logcat では見られない | Crashlytics などの導入（07 は Tree の書き方まで） |
| 本番の JS エラー収集 | Vue 側のエラーはネイティブのクラッシュとして記録されない | `app.config.errorHandler` / `window.onerror` から送る仕組み |
| 通信の調査 | API の失敗原因が分からない | chrome://inspect の Network タブ（04）に加え、ネイティブ側の通信（プラグイン内の HTTP）の見方 |

### 3.5 ビルド・配布

| 懸念 | 何が困るか | 最低限おさえること |
|---|---|---|
| debug と release | release でだけ動かない（R8・デバッグ無効・ログ削除の影響） | release ビルドを手元で入れて確認する手順 |
| 署名鍵 | 鍵をなくすと同じアプリとして更新できない | keystore の作り方、保管場所、Play App Signing |
| AAB と Play Console | 提出の手順が分からない | `bundleRelease`、内部テスト → クローズド → 本番 |
| バージョン番号 | 同じ `versionCode` だとアップロードできない | `versionCode` と `versionName` の付け方、`package.json` との対応 |
| 環境の切り替え | 開発用 API に本番アプリがつながる | Vite の `.env.*` と Android の productFlavors / buildTypes の対応 |
| CI | 人の PC でしかビルドできない | GitHub Actions などでのビルド（02 の方法 B が土台になる） |

### 3.6 セキュリティ

| 懸念 | 何が困るか | 最低限おさえること |
|---|---|---|
| WebView デバッグ | 本番で chrome://inspect から中身を見られてしまう | 04 の通り release では無効。設定がそうなっているかの確認手順 |
| ログの中身 | 個人情報・トークンが logcat に出る | 05 / 07 の通り。JS の `console.log` も対象に含める |
| 通信 | HTTP の平文通信、証明書の検証 | Network Security Config、`cleartext` を許可しない |
| 保存データ | `localStorage` や Preferences にトークンを平文で置く | 機密は Android Keystore を使う保存先にする |
| XSS と CSP | WebView 内の XSS は、プラグイン経由でネイティブ機能まで使われる | `v-html` を避ける、CSP の設定 |
| ナビゲーション | 外部サイトが WebView 内で開いてブリッジにアクセスできる | `server.allowNavigation` を絞る、外部 URL はブラウザで開く |
| API キー | アプリに埋め込んだキーは取り出せる | 秘密のキーはサーバー側に置く |

### 3.7 テスト・品質

| 懸念 | 何が困るか | 最低限おさえること |
|---|---|---|
| 単体テスト | 変更のたびに手で確認している | Vue は Vitest、ネイティブ（プラグイン）は JUnit |
| E2E テスト | 画面操作の回帰が見つからない | WebView を含めて操作できる仕組み（Appium など）の検討 |
| 端末・OS の組み合わせ | 特定機種・古い OS でだけ壊れる | 対応する最低 OS 版と、確認する端末の一覧 |
| アクセシビリティ | 文字拡大や TalkBack で使えない | Vuetify の ARIA、フォントサイズ設定での表示確認 |
| 性能 | 起動が遅い・重い | 起動時間、メモリ、Lighthouse / Performance タブでの計測 |

### 3.8 運用・保守

| 懸念 | 何が困るか | 最低限おさえること |
|---|---|---|
| Capacitor の更新 | メジャー更新でビルドや API が変わる | 公式の移行ガイドに沿った更新手順 |
| targetSdk の引き上げ | Google Play は新規・更新アプリの targetSdk 下限を毎年引き上げる | 期限の確認と、上げたときの動作確認 |
| 依存の脆弱性 | npm / Gradle の依存に脆弱性 | `npm audit`、Dependabot |
| Play のポリシー | データセーフティの申告漏れなどで公開が止まる | 申告内容とアプリの実装を合わせる |
| 不具合報告 | 利用者から再現情報が集まらない | 06 の「端末を PC に繋げない場面」を、アプリ内の報告機能まで広げる |

---

## 4. 分野どうしのつながり

懸念は独立していない。たとえば「ログ」はデバッグとセキュリティの両方にまたがる。

```mermaid
flowchart LR
    F[フロント Vue] -- プラグイン呼び出し --> B[ブリッジ]
    B --> N[ネイティブ Android]
    F -. "console.log" .-> L[デバッグ・ログ]
    N -. "Log / Timber" .-> L
    L -- 個人情報を出さない --> S[セキュリティ]
    R[ビルド・配布] -- release で R8 / デバッグ無効 --> L
    R -- 署名・通信設定 --> S
    T[テスト] --> F
    T --> N
    O[運用・保守] -- Capacitor / targetSdk 更新 --> B
    O --> N
```

---

## 5. 次に書くノートの候補

「リリースまでに困る順」で並べた。

| 優先 | 候補ノート | 理由 |
|---|---|---|
| 1 | **ビルドと配布**（`npm run build` → `cap sync` → release 署名 → AAB → Play 内部テスト） | いまのノートは開発中の話で止まっていて、リリースへの道筋がない |
| 2 | **WebView で動かすときの Vue / Vuetify の注意点**（戻るボタン、セーフエリア、キーボード、WebView の版） | ハイブリッドアプリで最初につまずく所で、ノートが一つもない |
| 3 | **セキュリティのチェックリスト**（通信、保存、CSP、ナビゲーション制限、デバッグ無効） | 04 / 05 / 07 に散らばった注意を一か所にまとめられる |
| 4 | **ライフサイクルと権限**（復帰、プロセス終了、実行時権限） | 「たまに状態がおかしい」系の不具合の原因になりやすい |
| 5 | **テスト方針**（Vitest、JUnit、E2E、端末一覧） | 品質の土台。1〜4 が固まってからでよい |
| 6 | **更新と運用**（Capacitor 更新、targetSdk 引き上げ、本番エラー収集） | 公開後に必要になる |

---

## 参考

- [Capacitor ドキュメント](https://capacitorjs.com/docs)（Android の設定、公式プラグイン、更新ガイド）
- [Android Developers: アプリの品質](https://developer.android.com/quality)
- [Android Developers: アプリのセキュリティに関するベスト プラクティス](https://developer.android.com/privacy-and-security/security-tips)
- [Google Play: 対象 API レベルの要件](https://developer.android.com/google/play/requirements/target-sdk)
- [Mermaid: Mindmap](https://mermaid.js.org/syntax/mindmap.html)
