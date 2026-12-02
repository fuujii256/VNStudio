# VNStudio ドキュメント

VNStudio は、レトロスタイルとモダンな演出を組み合わせたノベルゲームエンジンです。
シンプルなスクリプトで台詞・背景・立ち絵・演出・分岐を書き、同じスクリプトを複数のランタイムで動かせます。

| ランタイム | 画面 | 入手方法 |
|---|---|---|
| Windows (Unity) | 1920×1080 基準 (16:9) | 基本セットに同梱 (ベータ版) |
| PSP (α版) | 480×272 | 初めて選んだときに自動でダウンロード |
| X68000 (α版) | 320×256 | 同上 (RetroArch などの準備が必要) |
| MSX (V9990) (α版) | 384×240 | 同上 (openMSX などの準備が必要) |
| XZ80 (α版) | 256×212 / 384×240 | 同上 (準備は不要。0.93.9-beta 以降のエディタ) |

!!! warning "Windows (Unity) 以外のランタイムは α 版です"
    PSP・X68000・MSX・XZ80 のランタイムは **α 版** で、一部の機能が未実装です。未実装のコマンドは書き出すときに読み飛ばされるので、スクリプトはそのまま進行します。
    作品として完成させる場合は、Windows (Unity) ランタイムをお使いください。対応状況は [ランタイム対応表](reference/runtime-support.md) を参照してください。

ダウンロード型のランタイムの準備は [ほかのランタイムを使う](getting-started/runtimes.md) を参照してください。

## まずはここから

- [インストール](getting-started/install.md)
- [SmartScreen の警告が出たとき](getting-started/smartscreen.md)
- [ほかのランタイムを使う](getting-started/runtimes.md)
- [作品を配布する](getting-started/distribute.md)
- [はじめてのスクリプト](getting-started/first-project.md)

## リファレンス

- [コマンドリファレンス](reference/index.md) — すべてのコマンドの書式と例
- [ランタイム対応表](reference/runtime-support.md) — ランタイムごとの対応状況

## お問い合わせ

不具合報告やご質問は、[しるふぁ工房のお問い合わせページ](https://fuujii256.github.io/sylfa-studio/contact.html) からお願いします。詳しくは [お問い合わせ](support.md) を参照してください。
