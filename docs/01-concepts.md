# 01. 概念編: Android SDK と adb の仕組み

## 概要

- **Android SDK** は「Android アプリを作る・動かす・調べる」ための道具箱で、役割ごとに **パッケージ** に分かれている（SDK Platform、Build-Tools、Platform-Tools、Emulator、Command-line Tools など）。
- Android Studio は、この SDK を GUI（SDK Manager）で管理しているだけで、中身は普通のフォルダとコマンドの集まり。Android Studio がなくても SDK だけで開発・操作できる。
- **adb（Android Debug Bridge）** は PC と Android 端末をつなぐ通信ツールで、**クライアント / サーバー / adbd（端末側デーモン）** の 3 つの部品で動く。
- 接続方法は **USB** と **Wi‑Fi（ワイヤレスデバッグ）** の 2 種類。どちらも「PC の鍵を端末が信頼する」という認証の仕組みがある。

このページでは「なぜそう動くのか」を理解することを目的にし、具体的な手順は [02. 利用方法編](02-usage.md)、コマンドは [03. 主なコマンド編](03-commands.md) で扱う。

---

## 1. Android SDK の全体像

### 1.1 SDK のフォルダ構成

SDK は 1 つのフォルダ（**SDK ルート**、環境変数 `ANDROID_HOME` で指す場所）にまとまっている。Android Studio で入れた場合の既定の場所は次のとおり。

| OS | 既定の SDK ルート |
|---|---|
| Windows | `%LOCALAPPDATA%\Android\Sdk` |
| macOS | `~/Library/Android/sdk` |
| Linux | `~/Android/Sdk` |

中身はおおよそ次のようになっている。

```
Sdk/
├── platforms/            # SDK Platform（API レベルごと）
│   └── android-37/       #   例: Android 17 = API 37 の android.jar など
├── build-tools/          # Build-Tools（バージョンごと）
│   └── 37.0.0/           #   aapt2, d8, apksigner, zipalign など
├── platform-tools/       # Platform-Tools（常に最新 1 つ）
│   ├── adb
│   └── fastboot
├── emulator/             # Android Emulator 本体
├── system-images/        # エミュレータ用 OS イメージ
│   └── android-37/google_apis/x86_64/
├── cmdline-tools/        # Command-line Tools
│   └── latest/bin/       #   sdkmanager, avdmanager など
├── sources/              # Android フレームワークのソース（任意）
├── ndk/                  # NDK（C/C++ 開発をする場合のみ）
└── licenses/             # 同意済みライセンスの記録
```

> **ポイント**: 「バージョンごとにフォルダが分かれるもの」（platforms, build-tools, system-images, ndk）と「最新 1 つだけを置くもの」（platform-tools, emulator）がある。前者はプロジェクトごとに必要なバージョンが違うので共存させ、後者は基本的に常に最新でよい。

### 1.2 各パッケージの役割

| パッケージ | sdkmanager でのパス例 | 役割 | いつ使うか |
|---|---|---|---|
| **SDK Platform** | `platforms;android-37` | その API レベルの `android.jar`（API の定義）。コンパイル時に参照される | ビルド時（`compileSdk`） |
| **Build-Tools** | `build-tools;37.0.0` | APK/AAB を作る道具。`aapt2`（リソース処理）、`d8`（dex 変換）、`zipalign`、`apksigner` など | ビルド時（Gradle が自動で使う） |
| **Platform-Tools** | `platform-tools` | 端末と通信する道具。**`adb`**、`fastboot`、`etc1tool` など | 実行・デバッグ時 |
| **Emulator** | `emulator` | 仮想端末（AVD）を動かす QEMU ベースのエミュレータ | 実機なしで動作確認 |
| **System Image** | `system-images;android-37;google_apis;x86_64` | エミュレータで動かす Android OS 本体 | AVD 作成時 |
| **Command-line Tools** | `cmdline-tools;latest` | `sdkmanager`（SDK 管理）、`avdmanager`（AVD 管理）、`apkanalyzer`、`lint` など | CI・ターミナルからの管理 |
| **NDK / CMake** | `ndk;<version>` | C/C++ のネイティブコードを使う場合 | ネイティブ開発時のみ |

#### API レベルとは

Android の各バージョンには整数の **API レベル** が割り当てられている。アプリの `build.gradle` ではこれを使って次の 3 つを指定する。

| 設定 | 意味 |
|---|---|
| `compileSdk` | どの API レベルの `android.jar` でコンパイルするか（= 使える API の上限）。対応する SDK Platform が必要 |
| `minSdk` | アプリをインストールできる最低の API レベル |
| `targetSdk` | アプリが「どのバージョンの挙動を前提にしているか」。OS はこれを見て互換動作を切り替える |

主な対応表（抜粋）:

| Android | API レベル |
|---|---|
| 11 | 30 |
| 12 / 12L | 31 / 32 |
| 13 | 33 |
| 14 | 34 |
| 15 | 35 |
| 16 | 36 |
| 17 | 37（2026 年 6 月リリース） |

### 1.3 Android Studio と SDK の関係

```
┌───────────────────────── Android Studio ─────────────────────────┐
│  エディタ / SDK Manager(GUI) / Device Manager(GUI) / Logcat 画面 │
└───────┬───────────────────┬──────────────────────┬──────────────┘
        │ Gradle 経由        │ 内部で呼び出し         │ 内部で呼び出し
        ▼                   ▼                      ▼
   build-tools          sdkmanager / avdmanager      adb / emulator
   platforms            （cmdline-tools 相当）     （platform-tools, emulator）
```

- Android Studio の **SDK Manager** 画面は `sdkmanager` と同じことをしている。
- **Device Manager** 画面は `avdmanager` + `emulator` と同じことをしている。
- **Logcat** 画面や「Run」ボタンは、裏で `adb` を使っている。

つまり、コマンドを覚えると **Android Studio が裏で何をしているかが分かる** し、Android Studio を開かずに CI やスクリプトで同じことができる。

### 1.4 新しい選択肢: Android CLI（`android` コマンド）

2026 年に Google から **Android CLI**（`android` コマンド、2026 年 5 月に 1.0 安定版）が提供された。AI エージェントや CI 向けに、SDK の導入（`android sdk`）、プロジェクト作成（`android create`）、エミュレータ管理（`android emulator`）、APK インストール（`android install`）などを 1 つのコマンドにまとめたもの。

- 従来の `sdkmanager` / `avdmanager` / `adb` を置き換えるものではなく、**それらの上に乗った高水準のラッパー** と考えるとよい。
- 仕組みを理解するには、まず従来のツール（このドキュメントの内容）を押さえるのがおすすめ。
- Platform-Tools 37.0.3 では `adb install --fastdeploy` が非推奨になり、代替として `android install` が案内されている。

---

## 2. adb の仕組み

### 2.1 3 つの部品

adb は 1 つのプログラムに見えるが、実際は 3 つの部品が協調して動いている。

```
        PC（ホスト）                                   Android 端末
┌──────────────────────────────┐                ┌──────────────────────┐
│ ① adb クライアント            │                │                      │
│   （ターミナルで打つ adb）     │                │  ③ adbd（デーモン）    │
│        │ TCP localhost:5037   │                │     │                │
│        ▼                      │   USB または    │     ├─ shell         │
│ ② adb サーバー（常駐）         │ ◀────────────▶ │     ├─ ファイル転送    │
│   ・端末の検出と管理           │   TCP (Wi‑Fi)  │     ├─ パッケージ管理  │
│   ・複数クライアントの仲介     │                │     └─ logcat など    │
└──────────────────────────────┘                └──────────────────────┘
```

| 部品 | どこで動く | 役割 |
|---|---|---|
| **① クライアント** | PC | ユーザーが打つ `adb ...` コマンド。サーバーに依頼を送るだけ |
| **② サーバー** | PC（バックグラウンド常駐） | ポート **5037** で待ち受け、USB/ネットワーク上の端末を検出・管理し、クライアントからの依頼を端末に中継する |
| **③ adbd** | 端末 | 端末側のデーモン。シェル実行、ファイル転送、アプリのインストールなどを実際に行う |

#### 動きの流れ（例: `adb shell ls`）

1. クライアントは、ポート 5037 でサーバーが動いているか確認する。動いていなければ **自動でサーバーを起動** する（`* daemon started successfully` と表示されるのはこれ）。
2. サーバーは USB をスキャンし、エミュレータ用にポート **5555〜5585** の奇数番もスキャンして端末を見つける。
3. クライアントの依頼（`shell:ls`）をサーバーが端末の adbd に転送する。
4. adbd が端末内で `ls` を実行し、結果がサーバー経由でクライアントに返る。

#### ここから分かること

- **サーバーは 1 台の PC に 1 つ**。Android Studio とターミナルが同じサーバーを共有する。バージョンの違う adb が混在すると「サーバーのバージョンが違う」と言って再起動し合い、接続が切れる原因になる（→ PATH は 1 つの platform-tools に統一する）。
- 接続がおかしいときに `adb kill-server` → `adb start-server` が効くのは、サーバーを作り直すから。
- エミュレータは「コンソールポート（偶数, 例 5554）」と「adb ポート（奇数, 例 5555）」のペアを使う。だから最初のエミュレータは `emulator-5554` という名前になる。

### 2.2 端末の状態（`adb devices` の表示）

| 状態 | 意味 | よくある対処 |
|---|---|---|
| `device` | 接続済みで操作可能 | ― |
| `unauthorized` | PC の鍵がまだ端末に許可されていない | 端末に出ている「USB デバッグを許可しますか？」で許可 |
| `offline` | 接続はあるが adbd と通信できていない | ケーブル抜き差し、`adb kill-server`、端末再起動 |
| `no permissions` | （Linux）USB デバイスへのアクセス権がない | udev ルールの設定、`plugdev` グループ |
| `recovery` / `sideload` / `bootloader` | 特殊モード | 通常の操作はできない（`bootloader` は `fastboot` で扱う） |

### 2.3 認証の仕組み（RSA 鍵）

USB デバッグは「誰でも繋げば操作できる」わけではない。

1. PC 側の adb は初回起動時に RSA 鍵ペアを作る（`~/.android/adbkey` と `adbkey.pub`、Windows は `%USERPROFILE%\.android\`）。
2. 端末に接続すると、端末は公開鍵の指紋を表示して「許可しますか？」と聞く。
3. 許可すると公開鍵が端末に保存され、以後その PC は `device` 状態になる。

- 端末の「開発者向けオプション → USB デバッグ承認を取り消す」で、保存された鍵をすべて消せる。
- PC を変えたり `~/.android/adbkey` を消したりすると、再度許可が必要になる。

### 2.4 接続方法の違い

| 方式 | 対応 Android | 仕組み | 特徴 |
|---|---|---|---|
| **USB** | 全バージョン | USB 経由で adbd と通信 | 最も安定・高速。初回の認証もここで行う |
| **ワイヤレスデバッグ（ペアリング）** | 11 以上 | ペアリングコード / QR コードで PC と端末を相互認証し、TLS で暗号化された TCP 接続。mDNS で端末を自動発見 | ケーブル不要。Android Studio の「Pair Devices Using Wi‑Fi」もこれ |
| **`adb tcpip`（旧方式）** | 全バージョン | 一度 USB で繋いで adbd を TCP 待ち受け（既定 5555）に切り替え、`adb connect IP:5555` | 古い端末でも使えるが、通信は暗号化されない。同じネットワーク上の誰でも接続を試みられる |

#### ワイヤレスデバッグのポート

ワイヤレスデバッグでは **2 種類のポート** が出てくる点が混乱しやすい。

- **ペアリング用ポート**: 「ペア設定コードによるデバイスのペア設定」画面に出る。`adb pair IP:ポート` で 1 回だけ使う。
- **接続用ポート**: 「ワイヤレスデバッグ」画面のトップに出る「IP アドレスとポート」。`adb connect IP:ポート` で使う。ワイヤレスデバッグをオンにするたびに変わることがある。

最近の Platform-Tools（37 系）では次の改善が入っている。

- `adb pair --qr`: ターミナルに QR コードを表示してペアリングできる（37.0.3〜）。
- 一時的な TCP 切断からの自動再接続（37.0.4 Canary〜、端末の IP とポートが同じで mDNS 広告が続いている場合）。

---

## 3. まとめ: 用語の早見表

| 用語 | 一言でいうと |
|---|---|
| SDK ルート / `ANDROID_HOME` | SDK 一式が入ったフォルダ |
| SDK Platform | API レベルごとの `android.jar`。`compileSdk` に対応 |
| Build-Tools | APK を作る道具（aapt2, d8, apksigner…） |
| Platform-Tools | 端末と話す道具（adb, fastboot） |
| cmdline-tools | SDK と AVD を管理する道具（sdkmanager, avdmanager） |
| Emulator / System Image / AVD | 仮想端末の本体 / その OS / その設定一式 |
| adb クライアント・サーバー・adbd | 依頼する人・仲介役（PC 常駐, 5037）・実行役（端末側） |
| `unauthorized` | 端末側でまだ PC を許可していない状態 |

## 参考

- [SDK Platform Tools release notes（Android Developers）](https://developer.android.com/tools/releases/platform-tools)
- [Android 17（Android Developers Blog, 2026-06）](https://android-developers.googleblog.com/2026/06/Android-17.html)
- [Android CLI の概要（Android Developers）](https://developer.android.com/tools/agents/android-cli)
- [Android CLI Now Stable 1.0（Android Developers Blog）](https://developer.android.com/blog/posts/android-cli-now-stable-1-accelerate-developing-for-android-using-any-agent)
