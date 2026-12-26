# 第三者のデータ・ライセンス表示 (Third-Party Notices)

グラボードのソースコードは MIT OR Apache-2.0([LICENSE-MIT](LICENSE-MIT)・[LICENSE-APACHE](LICENSE-APACHE))。
ただし、次のファイルは第三者のデータから作ったもので、それぞれのライセンスに従う。
ソースコードのライセンスはこれらのファイルには及ばない。

## リポジトリに含めているもの

### 手書き文字認識の見本 `crates/board-core/src/handwriting/glyphs.bin`

端末内の手書き文字認識(`board_core::handwriting`)が比べる文字の見本(筆画の折れ線)。
`include_bytes!` で `board-core` に埋め込まれるので、`board-core` を含む配布物(Web クライアントの wasm、それを埋め込んだサーバー・デスクトップアプリ、Docker イメージなど)に入る。
作り方は [crates/board-core/src/handwriting/README.md](crates/board-core/src/handwriting/README.md)、作り直すツールは `tools/handwriting-data`。

| 文字 | 元のデータ | 著作者 | ライセンス |
| --- | --- | --- | --- |
| ひらがな・カタカナ・記号・小学校で習う漢字 | [KanjiVG](https://kanjivg.tagaini.net/) | © Ulrich Apel | [Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/) |
| 英数字・記号 | Hershey フォント(`futural.jhf`) | Dr. A. V. Hershey / U.S. National Bureau of Standards | 出典を示せば自由に使える(Hershey フォントの利用条件) |

- KanjiVG の SVG の筆画(path)を折れ線に変換し、文字の枠を 0〜255 とする座標に量子化して独自の形式で保存している(元のデータに変更を加えている)。
- 「」〜 は KanjiVG にないため、`tools/handwriting-data` の中で手で定義している。
- このファイルは CC BY-SA 3.0 で配布する(同じフォルダの README.md の記載どおり。変えて配るときも同じ条件)。

Attribution (English):

> `glyphs.bin` contains stroke data derived from KanjiVG (https://kanjivg.tagaini.net/),
> Copyright (C) Ulrich Apel, licensed under the Creative Commons Attribution-ShareAlike 3.0
> license (https://creativecommons.org/licenses/by-sa/3.0/). The data was modified
> (SVG stroke paths converted to quantized polylines) by the Graboard project.
> Latin letters, digits and symbols are derived from the Hershey fonts
> (Dr. A. V. Hershey, U.S. National Bureau of Standards).

### 日本語フォント `crates/board-web/assets/fonts/NotoSansJP-Regular.ttf`

| 項目 | 内容 |
| --- | --- |
| 元のデータ | [Noto Sans JP](https://fonts.google.com/noto/specimen/Noto+Sans+JP)(Google Fonts の可変フォント `NotoSansJP[wght].ttf`) |
| 著作権 | Copyright 2014-2021 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source' |
| ライセンス | SIL Open Font License 1.1(全文は同じフォルダの [OFL.txt](crates/board-web/assets/fonts/OFL.txt)) |
| 変更 | Regular(wght=400)を切り出し、JIS 第1・第2水準 + かな + 記号にサブセット化(`tools/subset-font.sh`、文字の一覧は `tools/font-unicodes.txt`) |
| 入る先 | Web クライアント(`trunk build` の出力)、`embed` 付きのサーバー・デスクトップアプリ、CLI(`board-cli` が `include_bytes!` で埋め込む)、Docker イメージ |

## リポジトリには含めず、ビルドや実行のときに取り込むもの

| もの | ライセンス | 取り込み方 | 配布物に入るか |
| --- | --- | --- | --- |
| [ONNX Runtime Web](https://github.com/microsoft/onnxruntime)(`onnxruntime-web`) | MIT(© Microsoft Corporation) | `tools/fetch-ort.sh` が npm から取得して `crates/board-web/assets/ort/` に置く | Docker イメージ(既定の `LOCAL_AI_ORT=1`)と、取り込んだうえでビルドした Web クライアント・`embed` 版バイナリに入る |
| AWS・Azure・Google Cloud の公式アイコン | 各社の利用条件(再配布の許可がないので含めない) | `tools/fetch-cloud-icons.sh` | 各自が取り込んだときだけ、その人のビルドに入る。公式のビルド・Docker イメージには入らない |
| 音声認識モデル(Whisper など) | 各モデルのライセンス | 実行時にブラウザが `LOCAL_AI_MODEL_URL` などから取得する | 入らない |

## Rust のクレート

バイナリと wasm には、`Cargo.lock` に載っている多数のクレート(MIT・Apache-2.0 など)が静的にリンクされる。
各クレートのライセンスは `cargo deny check licenses`([deny.toml](deny.toml))で確認できる。
