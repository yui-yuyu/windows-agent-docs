# 3. 枠組み

## 枠組みとは

**枠組み（フレームワーク）＝長期ゴール1つ分の束**である。長期ゴールは目標の文そのもの（「何を目指すか」）で、枠組みはそのゴールを追いかけるための束全体を指す。例えるなら、長期ゴールが「案件名」で、枠組みが「案件フォルダ」そのもの。

枠組みの中身:

- 長期ゴール本体（版管理つき）
- 目的（何のため／背景／誰が読むか／成功の定義／非ゴール）
- ロードマップと、その進捗
- 短期ゴール、バックログ、報告の履歴、教訓
- 上司指示・介入履歴、文脈圧縮の記録
- 枠組み単位のトークン累計
- プランナー／ワーカーのセッション（文脈）

関係は **長期ゴール1つに、枠組み1つ**。複数のゴールを管理する＝枠組みを複数立てて登録簿に並べる。

## 登録簿とアクティブな枠組み

- 状態は「枠組みの登録簿＋アクティブな枠組み1つ」で持つ
- エンジンがサイクルを回すのはアクティブな枠組みだけ。複数枠組みの並行実行は Phase B（並列ワーカー）の話として対象外（[未決定事項](07-open-questions.md)）
- 切り替えると、今の枠組みは進捗ごと保存されて寝て（Suspended）、別の枠組みが起きる。サイクル番号・報告・教訓・ロードマップ・確認待ち・介入・圧縮イベントは枠組み単位で分離され、混ざらない
- 実行中の切り替えは、現在の活動を中止（介入として記録）してから切り替える。実行中サイクルの報告・進捗は元の枠組みへ帰属する
- 達成／中止した枠組みはアーカイブして整理できる（記録は残る）。常駐ループはアクティブ無し／達成／アーカイブ中は待機し、ゴール登録・切り替えで自動的に回り始める（開始ボタンは無い。Issue #31）
- 窓口エージェントは枠組み横断で1つ。セッションはゴールに紐づけず、切り替えで会話が消えない。状態スナップショット（`get_status` で引く）には登録簿全体＋アクティブな枠組みを載せる。毎ターンのプロンプトには差し込まない（Issue #43）
- 作業ルートは当面共有のまま（ゴールごとのフォルダ分けは、成果物が混ざって困ってから検討する）
- トークンの全体累計は従来どおり保持し、枠組みごとの累計も持って表示する（窓口チャットの消費は枠組み横断のため全体累計のみに積む）

画面では、枠組み一覧と切り替え／アーカイブ、ゴール追加ができる。ゴールツリーは登録簿をルートにし、アクティブな枠組みだけ詳細展開、他は要約表示する。報告リストはアクティブな枠組みの分のみ表示する。稼働状態（一時停止中／待機中／稼働中／確認待ち／エラー停止）は画面上部に常時表示し、一時停止・再開は窓口チャットで指示する。

```mermaid
flowchart TB
    front["窓口<br/>枠組み横断で1つ"]
    engine["エンジン<br/>サイクルを回すのはアクティブ1つだけ"]

    subgraph registry["枠組みの登録簿"]
        direction TB
        subgraph active["アクティブな枠組み"]
            goal["長期ゴール本体（版管理）"]
            purpose["目的<br/>何のため／誰が読む／成功の定義／非ゴール"]
            roadmap["ロードマップと進捗"]
            work["短期ゴール・バックログ・報告・教訓"]
            records["上司指示・介入履歴・圧縮記録<br/>枠組み単位のトークン累計"]
            sessions["プランナー／ワーカーのセッション"]
        end
        suspended["寝ている枠組み<br/>進捗ごと保存"]
        archived["アーカイブ済み枠組み<br/>記録は残る"]
    end

    front -->|"add_goal / switch_goal / archive_goal など"| registry
    engine <-->|"実行・記録"| active
    active -.->|"切り替えで保存"| suspended
    suspended -.->|"切り替えで起きる"| active
    active -.->|"達成／中止で整理"| archived
```

## クラス図と情報へのアクセス

枠組みまわりの状態モデル（コードの `src/Agent.Core/Models/` が正本）のクラス関係と、各役割がその情報へどうアクセスするかを示す。状態の正本は `AgentState` 1つで、枠組みはその登録簿に並ぶ。実線は所有（プロパティとして保持）、破線は Id による参照。

```mermaid
classDiagram
    class AgentState {
        List~GoalFramework~ Frameworks
        string ActiveFrameworkId
        bool IsPaused
        List~GoalSchedule~ Schedules
        List~ScheduledRunQueueItem~ ScheduleQueue
        List~ChatMessageRecord~ ChatHistory
        List~ConversationChannelConfig~ ConversationChannels
        long TotalTokens ほか全体累計
    }
    class GoalFramework {
        string Id
        GoalFrameworkStatus Status
        int CycleCount
        string ParentFrameworkId
        string ParentContextSummary
        string WorkFolderName
        string ScheduleId
        int ScheduleRunCount
        int PendingAttentionCycleNumber
        int CyclesWithoutStepProgress
        List~string~ Lessons
        long TotalTokens ほか枠組み累計
    }
    class LongTermGoal {
        string Id
        string Title / Description
        List~string~ CompletionCriteria
        int Version
        LongTermGoalStatus Status
        List~GoalChangeRecord~ ChangeHistory
    }
    class GoalPurpose {
        string Why / Background
        string Audience
        string SuccessDefinition
        List~string~ NonGoals
    }
    class Roadmap {
        string GoalId / int GoalVersion
        int Version
        List~RoadmapRevisionRecord~ Revisions
    }
    class RoadmapStep {
        string Id / int Order
        string Title
        List~string~ CompletionCriteria
        RoadmapStepStatus Status
        string EvaluationNote
    }
    class ShortTermGoal {
        string Id / string Title
        string Rationale / ExpectedArtifact
        string SkillName
        string RoadmapStepId
        ShortTermGoalStatus Status
        string ResultSummary
        List~string~ Evidence
    }
    class BacklogItem {
        string Title / Reason
        int Priority
        BacklogItemStatus Status
    }
    class CycleReport {
        int CycleNumber
        string ShortTermGoalId / Title
        string CompletedSummary
        string FrontDeskHandover
        bool LongTermGoalAchieved
        bool StagnationDetected
        string EscalationReason
        long TotalTokens ほか
    }
    class FrameworkNote {
        DateTimeOffset RecordedAt
        string Author
        string Text
    }
    class ConversationOrigin {
        string ChannelId
        string ParticipantId
    }
    class GoalSchedule {
        string Id / string FrameworkId
        ScheduleRecurrence Recurrence
        List~DayOfWeek~ DaysOfWeek / string TimeOfDay
        bool Enabled
        DateTimeOffset LastFiredScheduledFor
    }
    class ScheduledRunQueueItem {
        string ScheduleId / string FrameworkId
        DateTimeOffset ScheduledFor
    }
    class ChatMessageRecord {
        ChatRole Role
        string Text
        string ChannelId / ParticipantId
    }
    class ConversationChannelConfig {
        string Id
        List~string~ AllowedSenders
        List~string~ AllowedTools
        bool RequireApprovalForGoalCreation
    }

    AgentState "1" *-- "0..*" GoalFramework : 登録簿
    AgentState "1" *-- "0..*" GoalSchedule
    AgentState "1" *-- "0..*" ScheduledRunQueueItem : 実行キュー
    AgentState "1" *-- "0..*" ChatMessageRecord : 会話履歴（入口・相手タグ付き）
    AgentState "1" *-- "0..*" ConversationChannelConfig : 入口設定
    AgentState ..> GoalFramework : ActiveFrameworkId で参照
    GoalFramework "1" *-- "1" LongTermGoal : Goal
    GoalFramework "1" *-- "1" GoalPurpose : Purpose
    GoalFramework "1" *-- "0..1" Roadmap
    GoalFramework "1" *-- "0..*" ShortTermGoal
    GoalFramework "1" *-- "0..*" BacklogItem
    GoalFramework "1" *-- "0..*" CycleReport : Reports
    GoalFramework "1" *-- "0..*" FrameworkNote : Notes
    GoalFramework "1" *-- "0..1" ConversationOrigin : Origin（出所）
    GoalFramework ..> GoalFramework : ParentFrameworkId（派生元）
    GoalFramework ..> GoalSchedule : ScheduleId
    GoalSchedule ..> GoalFramework : FrameworkId
    Roadmap "1" *-- "1..*" RoadmapStep : Steps
    ShortTermGoal ..> RoadmapStep : RoadmapStepId
    CycleReport ..> ShortTermGoal : ShortTermGoalId
    CycleReport ..> RoadmapStep : RoadmapStepId
```

報告（`CycleReport`）の中身と、枠組みが持つ記録系クラスは次のとおり。

```mermaid
classDiagram
    class GoalFramework
    class CycleReport {
        int CycleNumber
        string CompletedSummary / FrontDeskHandover
        string ProgressNote / RoadmapNote
        string NextProposal
        string LongTermGoalChangeProposal
        string InterventionNote
    }
    class CycleAttempt {
        int AttemptNumber
        string ExecutionSummary
        List~string~ Evidence
    }
    class AttemptStep {
        int Sequence
        string ToolName
        string ArgumentsSummary / ResultSummary
        bool Succeeded / double DurationMilliseconds
    }
    class PhaseRecord {
        CyclePhaseKind Kind / string Role
        double DurationMilliseconds
        List~string~ KnowledgeCategories
        double LlmWaitMilliseconds / ToolMilliseconds
    }
    class ApiCallTiming {
        string Role / Operation
        double DurationMilliseconds
        long RequestChars
        List~ContextPartSize~ ContextBreakdown
    }
    class DirectionCheckRecord {
        bool OnTrack
        DriftSeverity Severity
        string DriftReason / Evidence
    }
    class CriteriaFeasibilityRecord {
        int Round
        CriteriaFeasibilityDecision Decision
        List~string~ CriteriaBefore / After
    }
    class SupervisorResponseRecord {
        SupervisorResponseKind Kind
        string Note / RespondedBy
    }
    class SupervisorInstruction {
        string Text / Source
    }
    class SupervisorIntervention {
        SupervisorInterventionKind Kind
        string Detail
    }
    class CompactionEvent {
        CompactionRole Role
        int CycleNumber / int AttemptNumber
    }

    GoalFramework "1" *-- "0..*" CycleReport
    GoalFramework "1" *-- "0..*" SupervisorInstruction : 上司指示
    GoalFramework "1" *-- "0..*" SupervisorIntervention : 介入履歴
    GoalFramework "1" *-- "0..*" CompactionEvent : 圧縮記録
    CycleReport "1" *-- "0..*" CycleAttempt : Attempts
    CycleReport "1" *-- "0..*" PhaseRecord : Phases
    CycleReport "1" *-- "0..1" DirectionCheckRecord
    CycleReport "1" *-- "0..*" CriteriaFeasibilityRecord
    CycleReport "1" *-- "0..*" SupervisorResponseRecord : 上司応答
    CycleAttempt "1" *-- "0..*" AttemptStep : Steps（ツール呼び出し）
    CycleAttempt "1" *-- "0..1" DirectionCheckRecord
    PhaseRecord "1" *-- "0..*" ApiCallTiming : ApiCalls
    ShortTermGoal "1" *-- "0..*" CriteriaFeasibilityRecord : FeasibilityRecords
```

### クラスが持つ情報

| クラス | 持つ情報の要点 |
|---|---|
| `AgentState` | 状態全体。枠組み登録簿、アクティブ枠組みId、一時停止フラグ、スケジュールと実行キュー、窓口の会話履歴（入口・相手タグ付きで1本）、入口設定、全体のトークン累計 |
| `GoalFramework` | 枠組み1つ分。長期ゴール・目的・ロードマップ・短期ゴール・バックログ・報告・教訓（`Lessons`、文字列リスト）・枠組みメモ・上司指示・介入履歴・圧縮記録を所有。出所、派生元Idと親要約、専用フォルダ名、スケジュールIdと実行回、確認待ちサイクル番号、停滞カウンタ、枠組み単位のトークン累計も持つ |
| `LongTermGoal` | 目標の文。タイトル・説明・完了条件、版（`Version`）と変更履歴（承認者つき）、状態（Draft／Active／Achieved／Suspended） |
| `GoalPurpose` | 目的。何のため／背景／受け手／成功の定義／非ゴール。部分更新（`MergeFrom`）とプロンプト行への変換を持つ |
| `Roadmap` / `RoadmapStep` | ステップ列と各ステップの順序・完了条件・状態・評価根拠。紐づくゴールIdと生成時点の版（陳腐化判定用）、自律適用した改訂の記録 |
| `ShortTermGoal` | 狙い・期待成果物・使うスキル・紐づくステップId、状態、結果要約と証拠、実現可能性の申告・判断記録 |
| `BacklogItem` | 短期ゴール候補の落選分。タイトル・理由・優先度・状態 |
| `CycleReport` | サイクル1回分の報告。完了内容、窓口への申し送り、方向確認結果、試行・フェーズ記録、進捗・達成・停滞・確認待ち理由、次の提案、長期ゴール変更提案、上司応答、トークン。定時実行では実行回と発火時刻も刻む |
| `FrameworkNote` | 枠組みメモ1件。記録時刻・書き手（役割ラベル）・本文 |
| `ConversationOrigin` | 出所。入口Id＋相手Id。報告配達の宛先になる |
| `GoalSchedule` / `ScheduledRunQueueItem` | 定時実行の定義（曜日・時刻・毎週／一回限り・有効無効・発火済み予定時刻）と、発火済みで実行待ちのキュー項目 |
| `ChatMessageRecord` / `ConversationChannelConfig` | 会話履歴1件（役割・本文・入口・相手）と、入口ごとの許可リスト・使えるツールの絞り込み・承認必須フラグ |

関係の注意点:

- **枠組みIdと長期ゴールIdは同じ値**（`GoalFramework.Create` が揃える）。旧形式からの移行とセッションファイルの紐づけを引き継ぐため
- 所有でなく **Id参照** の関係が多い。アクティブ枠組み、派生元、スケジュール⇔枠組み（両方向にIdを持つ）、短期ゴール→ステップ、報告→短期ゴール／ステップ、確認待ち（`PendingAttentionCycleNumber` で報告を指す）、やり直し指定（`PendingRetryGoalId`）。参照先の実体は登録簿や各リストから引く
- `CycleReport` と `CycleAttempt` には旧検証方式（Issue #30 以前）のフィールド（`VerificationPassed`、`VerificationItems` 等）が互換のため残っている。新規サイクルでは方向確認（`DirectionCheck`）が正
- 教訓（`Lessons`）は文字列リストで、枠組みメモ（`FrameworkNote`、構造化）とは別物。教訓はエンジンが改訂申し送りや方向修正等から積み、メモはプランナー／ワーカーがツールで書く

### 誰がどうアクセスするか

原則は「**状態の読み書き主体はエンジン（と窓口の作用を受けるブリッジ）で、各AIは渡された文脈の中で判断して構造化された結果を返す**」。AIが状態オブジェクトを直接触ることはなく、書き込みはツール経由の限定された口だけ。

| 主体 | 読むもの・経路 | 書くもの・経路 |
|---|---|---|
| エンジン（`GoalCycleEngine`） | `AgentState` 全体を直接参照。サイクルの状態遷移、発火判定、停滞検知、確認待ち管理を担う | 状態遷移の全般。短期ゴール・報告・教訓・ロードマップ状態・累計・確認待ちなどを記録し、保存（`AgentStateStore`）を呼ぶ |
| 窓口（フロント） | 毎ターンは発話＋状態1行メモ＋ナレッジ目次だけ。詳細は `get_status`（スナップショット）／`list_goals`／`get_framework_report`（申し送り全文・直近メモ）／`list_schedules` ツールで引く | 枠組みツール経由のみ（`add_goal`／`reopen_goal`／`derive_goal`／`switch_goal`／`archive_goal`／`update_goal_purpose`／`inject_directive`／`respond_attention`／`pause_framework`／`resume_framework`／`cancel_current_activity`／スケジュール系）。作用は `IFrontDeskActions` ブリッジ経由でエンジン／状態ストアを通り、介入履歴に残る。会話履歴への追加と報告配達は会話層（`FrontDeskService`）が行う |
| プランナー | プロンプト差し込み（目的、ロードマップ、直近報告、教訓、上司指示、枠組みメモ直近10件、派生元の要約、共有ナレッジ）。成果物の実物は読み取り専用ファイルツール（`file_list`／`file_read`）で確認 | 構造化出力で返す（ロードマップ生成・提案・評価・申し送り・実現可能性判断）。エンジンが検証して状態へ反映する。直接書けるのは `framework_note_append`（枠組みメモ）と `knowledge_append`／`knowledge_update`（共有ナレッジ）だけ |
| ワーカー | プロンプト差し込み（目的、現在のステップ、短期ゴール、スキル本文、共有ナレッジ、派生元の要約）。ファイルは自枠組みフォルダ（読み書き）＋派生元（読み取り）＋共有領域（読み取り） | 作業結果は構造化出力と成果物ファイル。直接書けるのは `framework_note_append` と共有ナレッジ追記・更新。枠組みの状態そのものは見えないし触れない |
| 検証者 | プロンプト差し込みのみ（目的、長期ゴール、ステップ、短期ゴール、作業概要、成果物の所在、環境系ナレッジ）。ツールは一切無し | 方向確認の構造化出力（軌道上／逸脱）だけ。エンジンが報告へ記録する |
| 整理役 | 共有ナレッジの全文（`knowledge_read`） | 共有ナレッジの統合・失効・分類作成。枠組みの状態には触れない |
| 画面（WPF） | 同一プロセスで `AgentState` を直接参照して表示（ゴールツリー、報告、スケジュール、ナレッジ）。画面はデバッグ・観測用 | ゴール追加・切り替え・アーカイブ、確認待ちへの応答、ナレッジ整理の起動など、操作はエンジン／会話層の口を通す。状態の保存も画面側の契機（トレイ終了時等）で呼ぶ |

### 永続化との対応

| 情報 | 置き場所 |
|---|---|
| `AgentState` 全体（登録簿・スケジュール・会話履歴・入口設定・累計） | `%AppData%\WindowsAutonomousAgent\state.json`（[状態とセッション](06-state-and-sessions.md)） |
| プランナー／ワーカーの文脈 | `sessions/planner-<枠組みId>.json`／`worker-<枠組みId>.json`（枠組み単位。状態オブジェクトとは別ファイル） |
| 窓口の文脈 | `sessions/front-session.json`（画面チャット）、他の入口・相手は `sessions/front-<会話キー>.json` |
| 共有ナレッジ | `knowledge/` 配下の分類Markdown＋目次＋更新履歴（[共有ナレッジ](04-shared-knowledge.md)） |
| 中間ファイル・成果物 | 枠組み専用フォルダ `frameworks/<id先頭8>-<タイトル>/`（状態にはフォルダ名だけを持つ） |
| セッションログ・計測ログ | `logs/session-*.jsonl`、`logs/timing-*.jsonl`（記録用で、状態の正本ではない） |

## 目的の深掘り

ゴール登録時に、窓口が受け答えで目的を聞き取り、枠組みに構造化して保持する（Issue #22）。

- 聞くこと: 何のために使うか／誰が読むか／何が分かったら・できたら成功か／やらなくていいこと（＋背景）
- 上司が短文で答えても、窓口が目的文に整えて確認する。足りない項目だけ聞く。「任せる」と言われたら切り上げる
- 目的は会話の中だけに置かない。決定事項を文脈の中だけに置くと圧縮で消えるため、状態に残す
- 既存枠組み（移行分など目的が空のもの）へは、窓口の `update_goal_purpose` ツールで後から深掘りして記録できる。部分更新に対応し、既存の項目は勝手に消さない。更新は介入履歴に残る
- 目的が空／不足している枠組みでは、窓口は会話の流れに乗るときに足りない項目だけ短く聞く（毎ターンしつこく聞かない）

### 目的の使い道

ゴールが What、目的が Why。セットで全役割が見る。

- プランナー: 提案文脈、ロードマップ生成・評価の根拠
- ワーカー: 実行プロンプトに含める。短期ゴールの「狙い」の出所
- 検証者: 方向確認の判定材料として渡す。目的・非ゴールからの逸脱を見るのが検証者の仕事である（[役割構成](02-roles.md)）
- 短期ゴールの狙いと期待する成果物も目的から作ることで、「目的からずれている」を方向確認で検知できる

背景にある問題: 「要約レポートを作る」だけだと、モデルは資料の中で一番目立つ特徴（Excelなら構造や数式）を拾って分析を始めてしまう。中身の要約が欲しいのか構造の棚卸しが欲しいのかは、目的が無いと区別できない。目的の深掘りは、その目的ズレを入力段階で減らす対策である。

## ロードマップ

- 長期ゴールを仕事の大きさに合わせたステップに分解する（単純な依頼は1件、大きな仕事でも7件まで。Issue #44）。各ステップは順序、タイトル、完了条件（1〜2件に絞る）、状態（未着手／進行中／完了）、評価根拠を持つ。長期ゴール自体の完了条件も併せて定める
- 生成タイミング: サイクル開始前、現状把握の直後。ロードマップが無い、またはゴールId・版がずれて陳腐化した場合のみ生成する。生成失敗でもサイクルは止めず、次サイクルで再試行する
- 短期ゴールは最も手前の未完了ステップを前進させるものに限定し、ステップへ紐づける。リンク欠落・不正・完了済みステップへのリンクは、エンジンが現在のステップへフォールバックする
- 進捗評価: 振り返りでステップ状態と根拠を更新する。確認待ちサイクルでは評価を持ち越す
- 達成判定: 全ステップ完了し、長期ゴールの完了条件を満たすと判定した場合のみ達成へ遷移する。上司承認は挟まない
- 見直し: 軽微な改訂は自動適用、大きな改訂は確認待ちへ（[役割構成](02-roles.md)のプランナーを参照）。作業が始まった対象の物差しは作業途中で変えない

### 手段の目的化への注意

情報収集や整理のステップを完了せず、その中で短期ゴールを作って作業を続ける「手段の目的化」（活動の罠、productivity theater）が実機で観測されている。対策として入っているのは、プランナーが成果物の実物を見て判断することと、短期ゴールの目的をステップ完了に固定すること。ステップ完了条件への「十分の線引き」必須化、評価の問いを「次へ進むのに十分か」に変えること、1ステップにぶら下がれる短期ゴール数への上限は、未実装の検討事項として[未決定事項](07-open-questions.md)に残す。

## 定時実行（スケジュール実行、Issue #32）

「月曜9時に◯◯して」のような時刻指定の依頼を受ける仕組み。窓口チャットで登録し、常駐ループが時刻を見て実行する。

- **登録**: 窓口ツール `add_schedule`／`list_schedules`／`cancel_schedule`。指定できるのは曜日・時刻、毎週／一回限り（日付まで決まった一回限りは日時指定）、内容（ゴール文＋目的。目的の深掘りは通常ゴールと同じ作法）。登録時に枠組みを1つ作るが、発火時刻までは開始しない（アクティブ化もしない）
- **枠組みとゴールの管理**: スケジュール1つに枠組み1つ。長期ゴールは「繰り返しの仕事そのもの」、目的は毎回共通、ロードマップは実行回ごとに作り直す（版は実行回に揃える）、報告・履歴は実行回ごとに枠組みへ積み上がる。ワーカー／プランナーの文脈は枠組み単位で維持されるため、回をまたいで引き継がれる（前回との差分を見られる）
- **発火と実行キュー**: 発火判定はループ本体とは別のタスクで定期的に回し、サイクル実行中・一時停止中・確認待ち中でも発火分を実行キューへ入れる。現在の枠組みが回せない状態（達成・次回待ち・アクティブ無し）になったらキューの先頭を開始する。並列実行はしない。同じスケジュールの実行待ちが既にあれば1件に集約する
- **実行回管理**: 発火で新しい実行回（第N回）が始まり、ロードマップを作り直して今回分を進める。今回分が達成したら次回待ちへ戻り、次回発火までは待機して LLM を呼ばない。定時実行の枠組みは、実行回が始まっている間だけサイクルを回す（手動で切り替えても発火前・次回待ちでは回らない）
- **寝過ごし**: アプリ停止中に時刻を過ぎていたら、起動時に直近1回分だけ即実行する（溜まった分を全部実行しない）。発火済みの予定時刻を状態に記録し、同じ予定では二度発火しない
- **一回限り**: 実行開始で無効化される。取消（`cancel_schedule`）は以後の発火と実行待ち分を止め、実行中の回はそのまま続く。枠組みのアーカイブでもスケジュールは止まる
- **見える化**: 画面にスケジュールタブ（一覧・次回発火時刻・実行中／実行待ち／次回待ち・実行キュー）。報告詳細とゴールツリーには定時実行であることと実行回（第N回・発火時刻）を刻む。窓口スナップショット（`get_status`）にもスケジュールとキューの状態が載る

## 枠組みメモ（Issue #44）

ワーカーとプランナーが `framework_note_append` で枠組みの状態へ直接追記する時系列の記録。記録目的の作業ログ・中間メモをファイル量産せずここへ寄せ、成果物ファイルは従来どおり専用作業フォルダへ置く。上限は200件・1件2,000字。プランナーの文脈（直近10件）、窓口の報告要約（直近5件）、ゴールツリーと報告詳細で参照できる。再開ではそのまま、派生では親の直近分が引き継がれる。検証者には渡さない。詳細は[ツールとスキル](05-tools-and-skills.md)を参照。

## 再開・派生と専用作業フォルダ（Issue #35、置き場所は Issue #39）

長期ゴール完了後の追加調査を新しい枠組みで受けると、中間ファイルや文脈が活用されず同じ作業を繰り返す問題への対策。窓口は依頼を3分類して判断し、曖昧な場合は聞き返す。

- **再開・版上げ**（窓口ツール `reopen_goal`）: 同じ対象の続き・追加調査。同じ枠組みで長期ゴールを v+1 にし（変更履歴に記録）、目的・セッション文脈・成果物・作業フォルダを引き継いでロードマップだけ作り直す。達成済み・アーカイブ済みでも再開できる。定時実行の枠組みは対象外
- **派生**（窓口ツール `derive_goal`）: 目的は別だが素材が共通する依頼。親枠組みを参照する新しい枠組みを作り、親の直近報告要約と成果物の所在をプランナー・ワーカーの文脈へ入れ、親の作業フォルダを読み取り専用で参照できるようにする。目的を省略すると親の目的を引き継ぐ
- **新規**（`add_goal`）: 既存の枠組みと関係が薄い依頼

**枠組み専用の作業フォルダ**: sessions／logs／knowledge と同じ保存領域（既定 `%AppData%\WindowsAutonomousAgent\frameworks`、`.env`／環境変数 `AGENT_FRAMEWORKS_ROOT` で変更可）の配下に `<id先頭8>-<タイトル>` の枠組みごとのフォルダを作り、中間ファイルと成果物はそこへ置く。作業ルート（`AGENT_WORK_ROOT`）は入力文書の共有領域として読み取りのまま維持する。ファイルツールのアクセス範囲は、自枠組みフォルダ（絶対パス指定、読み書き）＋派生元フォルダ（絶対パス指定、読み取りのみ）＋共有領域（相対パスは作業ルート基準、読み取りのみ）で、他の枠組みのフォルダと範囲外の絶対パスは遮断する。共有領域への書き込み指定は自フォルダ配下へ振り替え、実際の保存先（絶対パス）を返す。プロンプト・スナップショット・ゴールツリーで案内するパスは実体の絶対パスに一致させる。旧形式の論理パス `frameworks/<名前>/...` は自・派生元分だけ新しい置き場所へ読み替える。CLIツールの作業ディレクトリは従来どおり作業ルートで、相対パスは作業ルート基準（doc-summary 等の既存スキルの入力パス指定を壊さないため。CLIの出力先は専用フォルダの絶対パスで指定する）。

状態に保存するフォルダ名は親フォルダからの相対名だけを持つ。旧形式（作業ルート配下 `frameworks/<名前>`）で保存された名前は読み込み時に正規化し、旧場所に実体が残っていれば初回実行時に新しい置き場所へ移す（両方にある場合は無いファイルだけを移し、上書きしない）。移行に失敗しても作業は止めず、旧場所は共有領域の読み取りで拾える。

派生関係と作業フォルダは、ゴールツリー・窓口スナップショット（登録簿一覧とアクティブ枠組み）で確認できる。

## 移行

旧形式（単一ゴール）の `state.json` は、枠組み1件の登録簿として読み込み、長期ゴール・ロードマップ・短期ゴール・バックログ・報告・サイクル数・確認待ち・教訓・上司指示・介入・圧縮イベント・トークン累計をすべて保持する。目的は旧形式に無いため空で始まる。保存は常に新形式で書く。

既存のプランナー／ワーカーのセッションファイルは、紐づけ（ゴールId・版／短期ゴールId）が一致する場合だけ移行先の枠組みへ引き継ぎ、以降は枠組み単位ファイル（`sessions/planner-<枠組みId>.json`／`worker-<枠組みId>.json`）へ保存する。窓口セッションはゴール紐づけを見ずに会話を引き継ぐ。
