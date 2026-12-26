# セキュリティポリシー (Security Policy)

## 脆弱性の報告

脆弱性を見つけたら、**公開の Issue や Pull Request には書かず**、GitHub の
[Security Advisories(非公開の脆弱性報告)](https://github.com/T-T0821/ColabBoard/security/advisories/new)
から報告してください(リポジトリの「Security」タブ →「Report a vulnerability」)。
報告の内容はメンテナーだけが見られます。

報告には、わかる範囲で次を書いてください。

- 影響を受けるもの(サーバー・Web クライアント・デスクトップアプリ・CLI・プラグインなど)とバージョン(コミット)
- 再現手順、または概念実証(PoC)
- 想定される影響(情報漏えい・権限の昇格・サービス停止など)
- 関係する設定(環境変数、リバースプロキシの有無など)

受け取ったら内容を確認して返信し、修正と公開の時期を報告者と相談します。
修正を公開するまでは、内容を公表しないようお願いします。

Please report vulnerabilities privately via
[GitHub Security Advisories](https://github.com/T-T0821/ColabBoard/security/advisories/new)
instead of opening a public issue. Reports in English or Japanese are welcome.

## 対象のバージョン

セキュリティ修正は `main` ブランチの最新版にだけ入れます。リリースのタグを打った後は、最新のリリースも対象です。

## セルフホストするときの注意

公開前の設定(HTTPS と `COOKIE_SECURE=1`、`TRUST_PROXY`、各種の上限など)は
[docs/self-hosting.md の「公開前の守り」](docs/self-hosting.md#公開前の守り)を見てください。
