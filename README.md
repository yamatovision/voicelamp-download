# VoiceLamp ダウンロード

VoiceLamp（音声入力デスクトップアプリ）の公式ダウンロード置き場です。

> ⚠️ **準備中** — 配布物の公開はまもなく開始します。下記リンクは最初のリリース公開後に有効になります。

## ダウンロード（常に最新版）

| OS | リンク |
| --- | --- |
| macOS（Apple Silicon） | [VoiceLamp_aarch64.dmg](https://github.com/yamatovision/voicelamp-download/releases/latest) |
| macOS（Intel） | [VoiceLamp_x64.dmg](https://github.com/yamatovision/voicelamp-download/releases/latest) |
| Windows（x64） | [VoiceLamp_x64-setup.exe](https://github.com/yamatovision/voicelamp-download/releases/latest) |
| Windows（ARM64） | [VoiceLamp_arm64-setup.exe](https://github.com/yamatovision/voicelamp-download/releases/latest) |
| Linux | [.deb / .rpm / .AppImage](https://github.com/yamatovision/voicelamp-download/releases/latest) |

VoiceLamp の利用には BlueLamp のアカウントが必要です。

## 仕組み（運用者向け）

- ビルド元: `yamatovision/voicelamp`（private）
- ビルドとコード署名は**ビルド元リポジトリの中で完結**し、このリポジトリへは**署名済みの成果物だけ**が転載されます
  （署名鍵・CI 資格情報はこのリポジトリには存在しません）
- 公開されるのはビルド済みインストーラのみで、**ソースコードは公開されません**

## 署名の状況

- **Windows**: GlobalSign OV コードサイニング証明書（`MIKOTO, K.K.`）で Authenticode 署名済み
- **macOS**: Apple Developer ID 署名 + notarization を**対応作業中**。対応完了までは、ダウンロード後の初回起動時に macOS の警告が表示される場合があります
