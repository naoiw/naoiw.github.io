<!-- naoiw:managed:start -->
# naoiw共通開発規約（GitHub Copilot）

特別な指示がないとき、naoiw/.githubの共通規約を開発時の既定値として使用してください。優先順位は今回のユーザー指示、対象リポジトリ固有規約、共通規約です。

- https://github.com/naoiw/.github/blob/main/standards/AI_DEVELOPMENT.md
- https://github.com/naoiw/.github/blob/main/standards/GITHUB_FLOW.md
- https://github.com/naoiw/.github/blob/main/standards/TECH_STACK.md
- https://github.com/naoiw/.github/blob/main/standards/UI_STYLE.md

新規Reactアプリではpnpmを標準とし、既存アプリのパッケージマネージャーは維持する。

作業前にIssue/PR/README/docs/既存コードを確認。短命ブランチとPR、検証、承認後マージを基本にする。不要なdevelop、無関係な依存・UI/ライセンス変更、未確認結果の断定は禁止。外部規約へのアクセス不能時はその旨を記載し、確認できた規約を使用。
<!-- naoiw:managed:end -->

## naoiw.github.io 固有の承認境界

本リポジトリ固有の例外として、AIは個別承認なしで短命ブランチの作成・push、develop向けPR作成、CI成功後のdevelopへのマージまで実施できる。既存のRulesets・CIは迂回しない。develop反映後、検証・差分を確認してdevelop → mainのPRを作成（既存PRがあれば再利用）した時点で停止し、ユーザーに報告する。mainへの直接push・無断マージ・自動マージ有効化は禁止し、main向けPRのマージには当該PRに対するユーザーの明示的な許可が必要。個別指示があれば優先する。
詳細は `AGENTS.md` と `docs/DEVELOPMENT.md` を参照。
