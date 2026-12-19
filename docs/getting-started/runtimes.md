# ほかのランタイムを使う

基本セットに入っているのは Windows (Unity) ランタイムだけです。PSP・X68000・MSX・WebGL・XZ80 のランタイムは、エディタで **初めて選んだときに自動でダウンロード** します (0.91.0-beta 以降。WebGL は 0.93.1-beta 以降、XZ80 は 0.93.9-beta 以降)。

!!! warning "Windows (Unity) 以外のランタイムは α 版です"
    PSP・X68000・MSX・XZ80・WebGL のランタイムは **α 版** で、一部の機能が未実装です。未実装のコマンドは書き出すときに読み飛ばされるので、スクリプトはそのまま進行します。
    作品として完成させる場合は、Windows (Unity) ランタイムをお使いください。対応状況は [ランタイム対応表](../reference/runtime-support.md) を参照してください。

| ランタイム | 状態 | 利用者が用意するもの |
|---|---|---|
| PSP | α 版 | なし (エミュレータ PPSSPP も自動でダウンロードします) |
| X68000 | α 版 | RetroArch と PX68k コア、X68000 の IPL/CG ROM、Human68k 3.02 のシステムディスク (無償公開物。起動 HDF はエディタが作ります) |
| MSX (V9990 / V9968) | α 版 | V9968 は blueMSX+ (システム ROM 不要)。V9990・内蔵 VDP・DOS2/SD は openMSX と MSX turboR (Panasonic FS-A1GT) のシステム ROM |
| WebGL (ブラウザ) | α 版 | なし (Unity は不要です。公開先のアカウントは必要です) |
| XZ80 | α 版 | なし (エミュレータ xz80core も一緒にダウンロードします) |

## ダウンロードのしくみ

1. エディタでランタイムを選ぶと、必要なもの (ランタイム本体・共通ツールなど) の一覧とライセンスが表示されます。
2. 「はい」を押すと、GitHub の VNStudio 公式配布ページ (Releases) からダウンロードします。
3. ダウンロードしたファイルは、署名付きの配布情報に書かれたハッシュ値 (SHA-256) と照合してから使います。一致しないファイルは破棄します。

ダウンロードしたものは `%LOCALAPPDATA%\VNStudio\components` に保存され、次回からはダウンロードせずに使います。新しい版が公開されたときは、ランタイムを選んだときに更新するかどうかを確認します。
ランタイムごとに別々に更新されるので、基本セットを入れ直す必要はありません。

!!! note "共通ツールについて"
    PSP・X68000・MSX では、共通ツール (`vnstudio-tools.exe`、約 33 MB) も一緒にダウンロードします。最初のランタイムで一度ダウンロードすれば、ほかのランタイムでも使い回します。

作業ファイルは `%LOCALAPPDATA%\VNStudio\work` に作られます。

## PSP

!!! note "PSP ランタイムの主な未実装機能 (α 版)"
    セーブ・ロード、システムメニュー、FM 音源 (`fm`)、小数・文字列の変数。

追加の準備は要りません。
初めて PSP を選んだとき、ランタイムと一緒に PSP エミュレータ **PPSSPP** (GPL-2.0 以降) を [PPSSPP の公式サイト](https://www.ppsspp.org/) からダウンロードします。VNStudio は PPSSPP を再配布しておらず、公式サイトの配布物をそのまま取得します。

## X68000

!!! note "X68000 ランタイムの主な未実装機能 (α 版)"
    セーブ・ロード画面 (`call savemode` / `call loadmode`)、画面上の MENU / AUTO ボタン (`sysmenu`。システムメニューは台詞待ち中の左右キーで開けます)、`menuwindow`、FM 音源 (`fm`)。一部の演出・サウンド命令は部分対応です。

X68000 のプレビューには、エミュレータ **RetroArch** と **PX68k コア** を使います。次のものを用意してください。

1. RetroArch をインストールします。libretro 公式の配布サーバー [buildbot.libretro.com](https://buildbot.libretro.com/stable/1.22.2/windows/x86_64/) から `RetroArch-Win64-setup.exe` をダウンロードして実行してください。
    - 検索で出てくる「RetroArch ダウンロード」系のサイトには、公式ではないものや広告の多いものがあります。上のリンク (公式) を使ってください。
    - RetroArch のソースコードと公式情報は [GitHub の libretro/RetroArch](https://github.com/libretro/RetroArch) にあります (GitHub には Windows 版のインストーラーは置かれていません)。
2. RetroArch を起動し、「オンラインアップデータ」→「コアダウンローダー」から **Sharp - X68000 (PX68k)** を入れます。
3. RetroArch のフォルダにある `system\keropi` フォルダに、X68000 の `iplrom.dat` と `cgrom.dat` を置きます (フォルダがなければ作ります)。
4. 起動用のハードディスクイメージ (HDF) を作ります。
    1. [X68000 LIBRARY の「Human68k version 3.02 のシステムディスク」](http://retropc.net/x68000/software/sharp/human302/) から、**ディスクイメージ版** `HUMN302I.LZH` をダウンロードします (展開は不要です)。
    2. X68000 を選んだときに表示される設定画面で、「Boot HDF template」の下の **「Human68k 3.02 から作成...」** を押し、ダウンロードした `HUMN302I.LZH` を選びます。
    3. 利用条件を確認して「はい」を押すと、PX68k で起動する HDF (60MB) を自動で作り、設定に書き込みます。

X68000 を初めて選んだとき、見つからなかった項目を指定する設定画面が表示されます。
ゲームのファイルを HDF に書き込むためのツール **rb-cli** ([rusty-backup](https://github.com/danifunker/rusty-backup)、AGPL-3.0) は、公式の配布ページから自動でダウンロードします。

!!! note "X68000 で使える機能"
    - X68000 では、台詞の中の `\n` (改行) に対応していません。そのまま文字として表示されます (長い台詞は自動で折り返されます)。
    - `config text size` で本文の文字サイズを変えられます (0.93.4-beta 以降)。X68000 の 8〜16 ドットに換算して表示し、名前・選択肢・メニューは標準サイズのままです。ロードした直後は、次の `config text size` まで標準サイズで表示します。
    - `config volume` の音量は、書き出すときに音声データへ反映します (0.93.4-beta 以降。チャンネルごとに、スクリプトで最初に指定した値)。ゲーム中の設定画面では、チャンネルごとの ON / OFF だけを切り替えられます。
    - これらには、エディタ・X68000 ランタイム・共通ツールの **0.93.4-beta** が必要です。エディタの「コンポーネント」から更新し、プレビュー・配布用ファイルを作り直してください。
    - 各コマンドの対応状況は [ランタイム対応表](../reference/runtime-support.md) を参照してください。

!!! note "Human68k の利用条件"
    Human68k 3.02 は、シャープが無償公開したソフトウェアです。同梱の [許諾条件](http://retropc.net/x68000/software/sharp/license.htm) に従ってください。
    シャープ X シリーズとそのエミュレータ上でのみ使え、作ったものの配布は無償に限られます。起動 HDF はプレビュー用です。有償の作品には同梱しないでください (VNStudio が書き出す X68000 の配布用ファイルには、HDF は含まれません)。

!!! warning "ROM と HDF について"
    X68000 の ROM と Human68k は VNStudio には含まれていません。ROM はご自身で権利をお持ちのものを使ってください。

## MSX (V9990 / V9968)

!!! note "MSX ランタイムの主な未実装機能 (α 版)"
    背景レイヤー `bg2` / `bg3`、録音した BGM (`bgm`)、小数・文字列の変数。`call savemode` / `call loadmode` は非対応です。

MSX の映像方式は、エディタの MSX 設定で **V9990 (GFX9000)** / **V9968** / **内蔵 VDP (V9938/V9958)** から選べます。プレビューのエミュレータは **blueMSX+ (既定)** と **openMSX** から選べ、blueMSX+ が見つからないときは openMSX へ自動で切り替わります。準備ができていないときは、MSX を選んだときに案内が表示されます。

### blueMSX+ (V9968 の既定)

V9968 は blueMSX+ で起動します (C-BIOS 同梱のため、システム ROM は不要です)。

!!! warning "blueMSX+ の版に注意"
    V9968 は、動作確認済みの **blueMSX+ v3.2.0-alpha**(commit `62368a3`、zip 名 `blueMSX+-v3.1.1-develop-62368a3-x64.zip`、ファイルのプロパティの「製品バージョン」は `3.1.1`)をお使いください。**別の版(`v3.2.0-pre-alpha` など)では、V9968 の背景などの描画が崩れることがあります。** releases ページには複数の版が並ぶので、下記のタグのものを選んでください。

1. [blueMSX+ v3.2.0-alpha (Hesoten 版)](https://github.com/Hesoten/blueMSX-plus/releases/tag/v3.2.0-alpha) の **x64 版** zip (`blueMSX+-v3.1.1-develop-62368a3-x64.zip`) をダウンロードします。
2. 次のどれかに `blueMSX+.exe` が来るように展開します。
    - `%LOCALAPPDATA%\VNStudio\Tools\blueMSXplus\blueMSX+.exe`
    - `C:\Program Files\blueMSX+\blueMSX+.exe`
    - 環境変数 `VNSTUDIO_BLUEMSXPLUS` に指定した場所
3. 既存の blueMSX をお使いの場合は、設定ファイルを共有しないよう、**別の専用フォルダ**に置いてください。

blueMSX+ は VNStudio には同梱していません (GPLv2)。入手先リンクから利用者ご自身で配置してください。

### openMSX (V9990・内蔵 VDP・DOS2/SD)

V9990・内蔵 VDP の起動と、DOS2/SD (Nextor) プレビューには openMSX を使います。GFX9000 (V9990) を載せた MSX turboR (Panasonic FS-A1GT) として起動します。

1. [openMSX](https://openmsx.org/) の Windows 版をインストールします。次のどれかの場所にあれば自動で見つけます。
    - `C:\Program Files\openMSX\openmsx.exe` (インストーラーの既定の場所)
    - `%LOCALAPPDATA%\VNStudio\Tools\openMSX\openmsx.exe`
    - 環境変数 `VNSTUDIO_OPENMSX` に指定した場所
2. Panasonic FS-A1GT のシステム ROM `fs-a1gt_firmware.rom` と `fs-a1gt_kanjifont.rom` を、openMSX の `share\systemroms` フォルダ、または `ドキュメント\openMSX\share\systemroms` に置きます。
    - openMSX は ROM をファイル名ではなく中身で見分けます。VNStudio も同じ方法で確認し、足りないときは MSX を選んだときに不足しているファイル名を表示します。

### V9968 (α版)

V9968 は、HRa! 氏の V9968 カートリッジ (VRAM 4MB) と blueMSX+ 向けの、現行レジスタ仕様で配布します。

- `config MSX char_sprite on` を書いた行で、作品の全背景・全立ち絵・選択肢画像・メニュー背景を 4MB VRAM へまとめて転送します。以後の `bg` / `show` はほぼ一瞬で切り替わります。転送中は次の行へ進まないので、前の行にローディング用の画像を表示しておきます (BGM は鳴り続けます)。詳しくは [`config MSX char_sprite`](../reference/commands/config.md#config-msx-char-sprite) を参照してください。
- この機能には MSX ランタイム **0.93.7-beta**・共通ツール **0.93.7-beta** と、**エディタ 0.93.8-beta 以降**が必要です（エディタで V9968 を選べるのは 0.93.8-beta 以降です）。
- 0.94.0-beta から、`menu lock`・`config volume`・`cg persist`・`config char_text size` も使えます。`cg persist` は、セーブに対応した 8M ROM (ASCII16-X) だけで使えます。

    !!! warning "0.94.0-beta のエディタで V9968 を使うとき"
        MSX ランタイムと共通ツールも **0.94.0-beta** に更新してください。共通ツールが古いままだと、V9968 のビルドに失敗します。エディタの「コンポーネント」から更新できます。

- 既知の制限 (α版):
    - 起動には **blueMSX+** が必要です (旧 openMSX-V9968 フォークでは現行レジスタ仕様が動きません)。
    - 実機 V9968 の R#18 (SET ADJUST) による画面シェイクは未検証です (blueMSX+ では動作確認済み)。
    - V9968 の配布 ROM は暗号化されません (V9990 のみ暗号化します)。
    - DOS2/SD (Nextor) は V9968 では選べません (V9990 専用です)。

!!! note "MSX で使える機能"
    - `bg1` / `bgp1` で、背景に透過画像を重ねられます (透明／不透明の2段階)。エディタを **0.92.25-beta**、MSXランタイムを **0.92.25-beta** に更新し、プレビュー・配布用ROMを作り直してください。`clearbg1` または画像名のない `bgp1` で消せます。
    - `bg_scroll bg0` では静止画の `bg1` を再合成しません。静止画の `bg1` と `bg_scroll bg1` は同じレイヤーを使います。
    - `save` / `load`、`savegrid` / `loadgrid`、`settingsmenu`、`cg0`〜`cg255`、`cggrid` を利用できます。セーブ画面とCG画面のサムネイルは 56×32 ドットで、背景の中央16:9部分から作成します。
    - セーブ・ロード・CG・設定画面を閉じると、ゲーム画面と設定を復元します。セーブデータの破損は読み込みません。
    - この更新には MSXランタイム **0.92.25-beta** と共通ツール **0.92.25-beta** が必要です。エディタは **0.92.25-beta** 以降に更新し、配布用ファイルを作り直してください。
    - `fade in` などで、背景や立ち絵が一瞬現れてからフェードが始まるちらつきを解消しました。V9990 ではフェードによる明暗演出は行わず、指定した時間だけ待って、背景などの切り替えは即座に反映されます。
    - `clear` が立ち絵も消すようになり、イベントCGなどで前の立ち絵が残る問題を修正しました。
    - 4M ROM (標準ASCII16・セーブなし)、8M ROM (ASCII16-X)、DOS2/SD (Nextor・最大64MiB) のパッケージ形式を選べます。MSXを選ぶと右側の「Controls」に表示される「MSX package」で選択します。DOS2/SDはV9990専用です。
    - turboR向けVOICEの先読みと、DOS2/SDプレビューのopenMSX起動に対応しています。
    - 映像方式は V9990 (GFX9000)・V9968・内蔵 VDP (V9938/V9958) に対応しています。エディタの MSX の映像設定で選びます。
    - MSX では、録音した BGM (`bgm`) は再生できず、読み飛ばされます。MSX で曲を鳴らすには [`fm`](../reference/commands/audio.md#fm-play) コマンドで MML を再生してください。
    - 台詞の中の `\n` は改行になります (エディタ 0.93.9-beta 以降)。
    - 各コマンドの対応状況は [ランタイム対応表](../reference/runtime-support.md) を参照してください。

## WebGL (ブラウザ) { #webgl }

!!! note "WebGL ランタイムの主な制限 (α 版)"
    - 動画 (webm) の背景は表示されません。
    - セーブ・ロードはブラウザ向けの調整をしていません (動作は確認中です)。
    - ブラウザのタブに表示される名前は「Unity Web Player | VNStudio」で、まだ作品名に変えられません。

WebGL ランタイムは、作品をブラウザで遊べる形に書き出します (0.93.1-beta 以降)。中身は Windows (Unity) ランタイムと同じなので、スクリプトのコマンドは基本的に Windows (Unity) と同じように動きます。
追加の準備は要りません。Unity をインストールする必要もありません。スマートフォン・タブレットにも対応していて、**タップで会話を進め、長押し (約 0.6 秒) でメニュー** を開けます (0.93.2-beta 以降)。

1. エディタでランタイムの矢印を押して **「WebGL」** を選びます。
2. 右側の「公開先」で、**GitHub Pages / itch.io / unityroom** のどれか 1 つを選びます。
    - **GitHub Pages / itch.io**: 同じ形式です (Brotli 圧縮)。GitHub Pages へは下記の「ワンクリック公開」も使えます。
    - **unityroom**: unityroom 専用の形式です (Gzip 圧縮)。
3. 中央の「WebGL」のボタンを押します。初めてのときは、WebGL ランタイム (約 40 MB) をダウンロードしてよいか確認されます。
4. 書き出しが終わると、公開物のフォルダが開き、同時にブラウザでプレビューが始まります (エディタの中の簡易サーバーで表示しています)。「クリックして開始」と表示されたら、画面をクリックしてください。

公開物は `%USERPROFILE%\VNStudio\WebGL` の中の、公開先ごとのフォルダ (`GitHubPages`・`itch.io`・`unityroom`) にできます (0.93.3-beta 以降。それより前は `%LOCALAPPDATA%\VNStudio\work\webgl\publish`)。公開先ごとのアップロード手順書 (`公開手順_GitHubPages.txt`・`公開手順_itch.io.txt`・`公開手順_unityroom.txt`) が同じフォルダに入っているので、それに沿ってアップロードしてください。

GitHub Pages には、リポジトリの URL を入れてボタンを押すだけの **ワンクリック公開** も使えます (0.93.2-beta 以降)。配り方とワンクリック公開の手順は [作品を配布する](distribute.md#webgl) を参照してください。

!!! note "WebGL の書き出しで行う変換"
    - WAV の音声は MP3 に変換します (0.93.3-beta 以降は Windows 標準の Media Foundation を使います。追加のソフトは不要です)。MP3・OGG はそのまま使います。
        - Windows の **N / KN エディション** では MP3 変換の機能が入っていないため、変換に失敗します。その場合は Microsoft の「メディア機能パック」を追加してください (Windows の「設定」→「アプリ」→「オプション機能」から追加できます)。
    - `fm` コマンドの MML の曲は、書き出すときに録音して MP3 にします。ブラウザでは録音した曲を繰り返し再生します。
    - 素材とスクリプトは、20 MB ごとに分けたファイル (`game.pak`) にまとめます。

!!! warning "WebGL の素材の保護について"
    WebGL の公開物は、Windows (Unity) のような **作品ごとの鍵** を使いません。すべての作品に共通の鍵で簡易的に暗号化しているだけなので、素材やスクリプトを抜き出されないようにする効果はほとんどありません。また、音声ファイル (MP3 など) は暗号化せずにそのまま公開物に入ります。公開して困る素材は入れないでください。

!!! warning "音声ファイル名の大文字・小文字 (Web で公開するとき)"
    WebGL では、音声 (BGM・SE) は暗号化せずそのまま個別ファイルとして公開物に入り、ブラウザが URL で読み込みます。GitHub Pages など多くの Web サーバーは **ファイル名の大文字・小文字を区別する** ため、スクリプトで指定する音声名は、実際のファイル名と大文字・小文字まで一致させてください。

    - 例: ファイルが `bgm1.mp3` なら、スクリプトは `bgm play bgm1` と書きます。`bgm play BGM1` と書くと、Windows (Unity) では鳴りますが、公開後のブラウザでは見つからず無音になります (ブラウザのデバッグコンソールに `[AudioManager] Error loading BGM: … not Found` と出ます)。
    - 背景・立ち絵・UI などの画像は `game.pak` にまとめられるため、この影響は受けません。音声名は小文字でそろえておくと安全です。

## XZ80

XZ80 は、VNStudio 用に作った架空のパソコン (Z80 CPU と V9990 風の映像・FM 音源) です。XZ80 ランタイムには、XZ80 を動かすエミュレータ `xz80core.exe` が入っているので、ほかに用意するものはありません。

1. エディタを **0.93.9-beta 以降** に更新します (エディタ右上の「コンポーネント」から)。
2. ランタイムで **XZ80** を選び、実行ボタンを押します。初回は XZ80 ランタイム (約 2 MB) をダウンロードします。
3. 作品が XZ80 の画面で起動します。画面モードは [configXZ80](../reference/commands/xz80.md) で設定できます。

作品の配り方は [作品を配布する](distribute.md#xz80) を参照してください。

!!! note "XZ80 ランタイムは α 版です"
    一部のコマンドが未実装です (`ui_anim`、`save` / `load`、`menuwindow`、`config volume`、小数・文字列の変数など)。対応状況は [ランタイム対応表](../reference/runtime-support.md) の XZ80 の列を参照してください。配布する前に、XZ80 で最後まで遊べることを確認してください。

## ダウンロードしたランタイムを削除するには

`%LOCALAPPDATA%\VNStudio\components` の中の、ランタイムの名前のフォルダを削除してください。次に選んだときに、もう一度ダウンロードします。
