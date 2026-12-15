# how2adb

Android Studio の **Android SDK** と **adb（Android Debug Bridge）** を基礎から学ぶための日本語ノート。

## 概要

| # | ドキュメント | 内容 |
|---|---|---|
| 01 | [概念編](docs/01-concepts.md) | SDK のパッケージ構成（Platform / Build-Tools / Platform-Tools / Emulator / cmdline-tools）、API レベル、adb のクライアント・サーバー・adbd 構成、認証、USB と Wi‑Fi 接続の違い |
| 02 | [利用方法編](docs/02-usage.md) | SDK のインストール、`ANDROID_HOME` と PATH の設定、USB / ワイヤレスデバッグでの接続、エミュレータ、典型的なワークフロー、トラブルシューティング |
| 03 | [主なコマンド編](docs/03-commands.md) | adb（devices / install / shell / logcat / push / pull / pm / am / dumpsys / screencap / forward / reverse など）、sdkmanager、avdmanager、emulator |

## おすすめの読み方

1. **01 概念編** で「何がどこにあって、どう繋がっているか」をつかむ。
2. **02 利用方法編** を見ながら、実際に自分の PC と端末で環境を作る。
3. **03 主なコマンド編** の「よく使う 20 個」から手を動かし、必要に応じて各節を引く。

## 前提バージョン（2026 年 12 月時点）

- Android 17（API レベル 37）
- SDK Platform-Tools 37 系（最新は 37.0.3、Canary で 37.0.4）
- 情報は [Android Developers](https://developer.android.com/tools) の公式ドキュメント・リリースノートで確認している。
