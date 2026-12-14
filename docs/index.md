# windows-agent-docs

Windows向け従業員型 自律エージェントの**設計文書**です。このリポジトリが設計の正本です。

- ドキュメントサイト: [https://yui-yuyu.github.io/windows-agent-docs/](https://yui-yuyu.github.io/windows-agent-docs/)（GitHub Pages。push のたびに自動で再生成されます）
- コード: [yui-yuyu/windows-autonomous-agent](https://github.com/yui-yuyu/windows-autonomous-agent)
- 直近の TODO・不具合・要望: コード側リポジトリの GitHub Issues で管理します

## このリポジトリの役割

- 設計判断・役割定義・統治方針・未決定事項を、コードとは分けてレビューできる形で保持します
- コード側の `docs/design.md` はこのリポジトリへの案内のみとし、設計の全文はここに置きます（二重管理をしない）

## 目次

1. [全体像と目的](01-overview.md) — 従業員型エージェントとは何か、ゴールサイクル、上司役との統治方針
2. [役割構成](02-roles.md) — 窓口・プランナー・ワーカー・検証者、指示役と整理役
3. [枠組み](03-framework.md) — 長期ゴール1つに枠組み1つ、登録簿と切り替え、クラス図と情報へのアクセス、目的の深掘り
4. [共有ナレッジ](04-shared-knowledge.md) — 役割横断の記憶、分類・目次・配布・整理役・更新履歴
5. [ツールとスキル](05-tools-and-skills.md) — 登録済みCLIのみ実行、スキル＝手順・判断のマニュアル
6. [状態とセッション](06-state-and-sessions.md) — 状態ストア、store=false、文脈圧縮、トークン会計
7. [未決定事項](07-open-questions.md) — 保留中の設計判断、実機確認待ちの項目

### エージェント別プロンプトとツール

各役割に設定している指示文（システムプロンプト）全文、動的に差し込まれる文脈、渡しているツールを役割ごとにまとめたもの。コードが正本で、指示文を変更したら合わせて更新する。

- [窓口（フロント）](agents/front.md)
- [プランナー](agents/planner.md)
- [ワーカー](agents/worker.md)
- [検証者（方向確認）](agents/verifier.md)
- [整理役](agents/curator.md)

## 更新運用

- 大きな設計変更や Issue クローズのタイミングで、このリポジトリの設計文書も更新します
- レビューする側は、このリポジトリの差分（コミット履歴）で設計の変化を追えます
- 実装が先行して設計文書が古くなった場合は、現状に合わせて直し、未確定の点は[未決定事項](07-open-questions.md)に明記します。推測で設計を書かないことが原則です
