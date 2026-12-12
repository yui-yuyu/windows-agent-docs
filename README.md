# windows-agent-docs

Windows向け従業員型 自律エージェントの**設計文書**です。このリポジトリが設計の正本です。

- ドキュメントサイト: [https://yui-yuyu.github.io/windows-agent-docs/](https://yui-yuyu.github.io/windows-agent-docs/)（GitHub Pages。push のたびに自動で再生成されます）
- コード: [yui-yuyu/windows-autonomous-agent](https://github.com/yui-yuyu/windows-autonomous-agent)
- 直近の TODO・不具合・要望: コード側リポジトリの GitHub Issues で管理します

## このリポジトリの役割

- 設計判断・役割定義・統治方針・未決定事項を、コードとは分けてレビューできる形で保持します
- コード側の `docs/design.md` はこのリポジトリへの案内のみとし、設計の全文はここに置きます（二重管理をしない）
- 設計文書の本体は [`docs/`](docs/index.md) 配下にあり、MkDocs Material でサイト化しています。GitHub 上でもそのまま読めます

## 目次

1. [全体像と目的](docs/01-overview.md) — 従業員型エージェントとは何か、ゴールサイクル、上司役との統治方針
2. [役割構成](docs/02-roles.md) — 窓口・プランナー・ワーカー・検証者、指示役と整理役
3. [枠組み](docs/03-framework.md) — 長期ゴール1つに枠組み1つ、登録簿と切り替え、目的の深掘り
4. [共有ナレッジ](docs/04-shared-knowledge.md) — 役割横断の記憶、分類・目次・配布・整理役・更新履歴
5. [ツールとスキル](docs/05-tools-and-skills.md) — 登録済みCLIのみ実行、スキル＝手順・判断のマニュアル
6. [状態とセッション](docs/06-state-and-sessions.md) — 状態ストア、store=false、文脈圧縮、トークン会計
7. [未決定事項](docs/07-open-questions.md) — 保留中の設計判断、実機確認待ちの項目

## 更新運用

- 大きな設計変更や Issue クローズのタイミングで、このリポジトリの設計文書も更新します
- レビューする側は、このリポジトリの差分（コミット履歴）で設計の変化を追えます
- 実装が先行して設計文書が古くなった場合は、現状に合わせて直し、未確定の点は[未決定事項](docs/07-open-questions.md)に明記します。推測で設計を書かないことが原則です
