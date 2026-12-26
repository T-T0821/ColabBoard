# コントリビューションの手引き

グラボードへの Issue・Pull Request を歓迎します。

## はじめる前に

- 大きな変更(新しい機能、データ形式・通信プロトコルの変更など)は、先に Issue で相談してください。
- 脆弱性は Issue に書かず、[SECURITY.md](SECURITY.md) の手順で非公開で報告してください。
- 開発環境の作り方は [README.md の「はじめかた」](README.md#はじめかた)(Dev Container も使えます)。

## 開発のルール

- Pull Request は `main` から切ったブランチで作り、`main` に向けて出します。
- コミットメッセージ・ドキュメント・コード中のコメントは日本語で書きます(既存のものに合わせる)。
- 1 つの Pull Request には 1 つの目的だけを入れ、コミットは論理的な単位に分けます。
- 振る舞いを変えたら、テストと README / `docs/` も一緒に直します。
- 新しい依存クレートは必要なときだけ足し、`deny.toml` のライセンス・脆弱性のチェックを通るものにします。
- デスクトップアプリ(`crates/board-desktop`)は別のワークスペースです。触ったときは
  `cd crates/board-desktop && cargo clippy --all-targets -- -D warnings` も確かめてください(Linux では WebView の開発用ライブラリが要ります。[docs/desktop.md](docs/desktop.md))。

## 出す前に確かめること

CI と同じものを手元で通してください。

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo clippy -p board-web --target wasm32-unknown-unknown -- -D warnings
cargo test --workspace
(cd crates/board-web && trunk build --release)   # クライアントを触ったとき
cargo deny check                                  # 依存を変えたとき(cargo install cargo-deny --locked)
```

## ライセンス

コントリビューションは、明示しない限り、このリポジトリと同じ MIT OR Apache-2.0 のデュアルライセンスで提供したものとみなします
([LICENSE-MIT](LICENSE-MIT)・[LICENSE-APACHE](LICENSE-APACHE))。
第三者のデータ(フォント・辞書など)を足すときは、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) にも追記してください。
