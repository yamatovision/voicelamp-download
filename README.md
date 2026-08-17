# VoiceLamp ダウンロード

VoiceLamp（音声入力デスクトップアプリ）の公式ダウンロード置き場です。

## ダウンロード

**[→ 最新版のダウンロードページを開く](https://github.com/yamatovision/voicelamp-download/releases/latest)**

ページ下部の **Assets** から、お使いの OS に合うファイルを 1 つ選んでください。
ファイル名の `<version>` はその版の番号（例: `1.0.0-beta.1`）に置き換わります。

| OS | 選ぶファイル |
| --- | --- |
| macOS（Apple Silicon / M1 以降） | `VoiceLamp_<version>_aarch64.dmg` |
| macOS（Intel） | `VoiceLamp_<version>_x64.dmg` |
| Windows（64bit） | `VoiceLamp_<version>_x64-setup.exe` |
| Windows（ARM64） | `VoiceLamp_<version>_arm64-setup.exe` |
| Linux（Debian / Ubuntu） | `VoiceLamp_<version>_amd64.deb` / `VoiceLamp_<version>_arm64.deb` |
| Linux（Fedora / RHEL） | `VoiceLamp-<version>-1.x86_64.rpm` / `VoiceLamp-<version>-1.aarch64.rpm` |
| Linux（その他） | `VoiceLamp_<version>_amd64.AppImage` / `VoiceLamp_<version>_aarch64.AppImage` |

### 自分の OS がどれか分からないとき

- **macOS**: 画面左上の  → 「このMacについて」→ **チップ**が `Apple M…` なら Apple Silicon、`Intel …` なら Intel
- **Windows**: 設定 → システム → バージョン情報 → **システムの種類**が `64 ビット` なら x64、`ARM ベース` なら ARM64

### インストール

- **macOS**: `.dmg` を開き、VoiceLamp を「アプリケーション」フォルダへドラッグ
- **Windows**: `-setup.exe` を実行（`.msi` も同梱していますが、通常は `-setup.exe` を使ってください）

VoiceLamp の利用には BlueLamp のアカウントが必要です。

## 署名

- **Windows**: GlobalSign OV コードサイニング証明書（`MIKOTO, K.K.`）で Authenticode 署名済み
- **macOS**: Apple Developer ID で署名し、Apple の notarization を通しています

## 仕組み（運用者向け）

- ビルド元: `yamatovision/voicelamp`（private）
- ビルドとコード署名は**ビルド元リポジトリの中で完結**し、このリポジトリへは**署名済みの成果物だけ**が転載されます
  （署名鍵・CI 資格情報はこのリポジトリには存在しません）
- 公開されるのはビルド済みインストーラのみで、**ソースコードは公開されません**
- 転載されるのは両 OS の署名が揃った版だけです（片方だけ警告が出る状態で公開しません）
