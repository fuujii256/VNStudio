# VNStudio

VNStudio は、レトロスタイルとモダンな演出を組み合わせたノベルゲームエンジンです。
シンプルなスクリプトで台詞・背景・立ち絵・演出・分岐を書き、Windows (Unity) のほか、XZ80・MSX・PSP・X68000 向けのランタイムでも動かせます。

- **ドキュメント・コマンドリファレンス**: <https://fuujii256.github.io/VNStudio/>
- **ダウンロード**: [最新版 (0.96.0-beta)](https://github.com/fuujii256/VNStudio/releases/tag/v0.96.0-beta)
- **お問い合わせ・不具合報告**: [しるふぁ工房 お問い合わせページ](https://fuujii256.github.io/sylfa-studio/contact.html)

## 動作環境

- Windows 10 / 11 (64 ビット)

## ダウンロードしたら (SmartScreen について)

VNStudio の実行ファイルにはコード署名をしていないため、初めて起動するときに Windows の警告が表示されることがあります。
**zip を展開する前に、zip のプロパティで「許可する」にチェックを入れてください。**
詳しい手順は [SmartScreen の警告が出たとき](https://fuujii256.github.io/VNStudio/getting-started/smartscreen/) を参照してください。

## ランタイム

| ランタイム | 入手方法 |
|---|---|
| Windows (Unity) | 基本セットに同梱 |
| MSX (**β版**) / PSP・X68000・XZ80 (**α版**) | エディタで初めて選んだときに自動でダウンロード ([準備の手順](https://fuujii256.github.io/VNStudio/getting-started/runtimes/))。XZ80 は 0.93.9-beta 以降のエディタで使えます |

MSX の動作確認は blueMSX+ v3.2.0 のみです。実機での動作は未確認です。MSX 向けの書き出しにはエディタ・MSX ランタイム・共通ツールの 0.96.0-beta が必要です。

各ランタイムでのコマンド対応状況は [ランタイム対応表](https://fuujii256.github.io/VNStudio/reference/runtime-support/) を参照してください。

## 利用規約

[EULA.md](EULA.md) を参照してください。VNStudio で作ったゲームは、商用・非商用を問わず無料で配布・販売できます。クレジット表記は任意です。

## このリポジトリについて

このリポジトリは、VNStudio の配布物 (Releases)、ドキュメント、更新情報を置く場所です。ソースコードは公開していません。
お問い合わせは GitHub ではなく、上記のお問い合わせページからお願いします。
