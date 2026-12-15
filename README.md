# how2adb

Android Studio の **Android SDK** と **adb（Android Debug Bridge）** を基礎から学ぶための日本語ノート。

## 概要

| # | ドキュメント | 内容 |
|---|---|---|
| 01 | [概念編](docs/01-concepts.md) | SDK のパッケージ構成（Platform / Build-Tools / Platform-Tools / Emulator / cmdline-tools）、API レベル、adb のクライアント・サーバー・adbd 構成、認証、USB と Wi‑Fi 接続の違い |
| 02 | [利用方法編](docs/02-usage.md) | SDK のインストール、`ANDROID_HOME` と PATH の設定、USB / ワイヤレスデバッグでの接続、エミュレータ、典型的なワークフロー、トラブルシューティング |
| 03 | [主なコマンド編](docs/03-commands.md) | adb（devices / install / shell / logcat / push / pull / pm / am / dumpsys / screencap / forward / reverse など）、sdkmanager、avdmanager、emulator |
| 04 | [chrome://inspect 編](docs/04-chrome-inspect.md) | WebView・Chrome のリモートデバッグの仕組みと使い方、`setWebContentsDebuggingEnabled`、Capacitor / Cordova での状況、開発サーバーへの接続、トラブル対処 |
| 05 | [android.util.Log 編](docs/05-android-util-log.md) | 標準のログ API、ログレベルとタグ、リリースでの扱い、JS（Vue など）のログとの関係、Timber |
| 06 | [ログ取得方法まとめ](docs/06-log-collection.md) | Android Studio Logcat のフィルタ、adb logcat の絞り込み、WebView の JS ログ、クラッシュ・ANR、bugreport |
| 07 | [Log と Timber](docs/07-log-vs-timber.md) | android.util.Log と Timber の比較、Timber の導入方法（依存追加・Tree・ファイル / Crashlytics 出力・移行）、WebView アプリでの使い分け |
| 08 | [正式版への入れ替え手順書](docs/08-migrate-to-official-sdk.md) | 非公式・古い SDK / adb（社内 zip、Homebrew / apt / Chocolatey 版、他ツール同梱、古い構成）を公式配布物に統一する考え方と手順。事前調査、バックアップ、旧版の停止、導入、環境変数・PATH、Android Studio 設定、動作確認、切り戻し、OS 別の違い、トラブル |
| 09 | [プラグインのシーケンス図](docs/09-plugin-sequence.md) | Vue + Vuetify（WebView）から Capacitor プラグイン経由で Java / Kotlin を呼ぶ流れを Mermaid のシーケンス図で解説。resolve / reject、ネイティブからのイベント通知、console.log と Log.d / Timber のログの届き方、Vue から logcat に書くロガープラグイン、Cordova との違い |
| 10 | [懸念点マップ](docs/10-concerns-mindmap.md) | Capacitor + Vue / Vuetify のアプリ開発で気にすべき点を、開発環境・フロント・ブリッジ・ネイティブ・デバッグ・ビルド配布・セキュリティ・テスト・運用のマインドマップで整理。01〜09 でカバー済み / 一部のみ / 不足を区別し、次に書くノートの優先順位を提示 |
| 11 | [WebView で動かすときの注意点](docs/11-webview-cautions.md) | Capacitor + Vue / Vuetify を WebView で動かすときのずれと対処。WebView の版とビルド対象、同梱 / サーバー読み込み、edge-to-edge とセーフエリア（SystemBars）、戻るボタン、キーボード、CORS・平文通信、復帰とプロセス終了、保存場所、セキュリティ、見た目の細部、リリース前チェックリスト |

## おすすめの読み方

1. **01 概念編** で「何がどこにあって、どう繋がっているか」をつかむ。
2. **02 利用方法編** を見ながら、実際に自分の PC と端末で環境を作る。
3. **03 主なコマンド編** の「よく使う 20 個」から手を動かし、必要に応じて各節を引く。

## 前提バージョン（2026 年 12 月時点）

- Android 17（API レベル 37）
- SDK Platform-Tools 37 系（最新は 37.0.3、Canary で 37.0.4）
- 情報は [Android Developers](https://developer.android.com/tools) の公式ドキュメント・リリースノートで確認している。
