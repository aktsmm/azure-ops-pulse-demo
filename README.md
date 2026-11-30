# Azure運用を、GitHub ActionsとAgentic Workflowsで自動化するデモ

Azure Ops Pulse は、Azure の公開可能な運用情報を **GitHub Actions で定期収集**し、
**GitHub Agentic Workflows で根拠付き分析**を作り、**決定論的な再検証を通してから自動で
GitHub Pages へ公開**する一連の流れを示す公開デモです。

**ライブサイト:** <https://aktsmm.github.io/azure-ops-pulse-demo/>

![Azure Ops Pulse の運用概要](docs/azure-ops-pulse-desktop.png)

## 対象読者・課題・得られる価値

| 対象 | よくある課題 | このデモで確認できること |
| --- | --- | --- |
| Azure 運用担当 | Portal の確認と共有資料作成が分断される | 読み取り専用収集から公開用スナップショット作成までの自動化 |
| セキュリティ・ガバナンス担当 | AI に渡るデータと権限が見えにくい | 匿名化、Schema、Privacy、根拠、権限分離の各ゲート |
| 意思決定者 | 数値の出所と更新経路を短時間で把握しにくい | 8画面の公開ビューと、Actions実行・commit履歴で追跡できる更新プロセス |
| GitHub / Platform 担当 | 決定論的 CI と AI reasoning の境界を設計したい | Actions、Agentic Workflow、trusted publisher、Pages の責務分離 |

このサイトは Azure Portal の代替ではありません。公開可能な集計値だけを扱い、
「何が分かるか」と同時に「何が未収集か」も表示します。

## ダッシュボードの見方

- **優先アクション**: AI の結論・理由・次の行動を先に表示し、観測内容と順位の説明は展開して
  確認できます。Advisor の確認ガイドは「ルールベース」と明示し、AI 分析とは区別します。
- **リソース**: `VM`、`NW`、`DB`、日本語の一般名、公開 ID、タグで検索できます。
  カテゴリ・種別・リージョン・リソース グループ・Resource Health 状態を組み合わせて
  絞り込み、カテゴリ・種別・リージョン・リソース グループでまとめて表示できます。
- **ネットワーク**: VNet・サブネット・NIC・関連リソースの構成参照を相関図に表示します。
  VNet の関連範囲を選択し、ノードの直接の関連を強調表示できます。点線は参照のみの
  ノードです。線は通信経路・通信の許可・正常性を示すものではありません。
- **推奨事項**: Advisor を内容別にまとめ、確認理由・具体的な確認事項・保留を検討できる条件を
  表示します。カテゴリは一行に集約し、影響度は内訳として表示します。件数は障害件数ではなく
  推奨レコード数です。重複を除いた対象数とは分け、未分類の内容を推測しません。
  従来のカテゴリ集計は全状態を含み、内容カードは完了・却下・延期を除いた対象です。
  「内容分類済み＋内容未確認＋詳細から除外＝全状態の集計」を画面上で照合できます。
  確認ガイドはレビュー済みカタログによるルールベースの説明で、AI が発見した事実ではありません。
- **セキュリティ**: Defender の取得状態を項目別に表示し、Advisor はセキュリティ分類のみを
  掲載します。他カテゴリは独立した「推奨事項」画面から確認できます。両者の件数は合算しません。
  Defender の公開グループ数・評価レコード数を、全推奨数・対象リソース数として表示しません。
- **コスト・AI 分析**: 未収集を 0 円・問題なしとは扱いません。コストは現在期間と
  前期間の理由コードを個別表示します。AI 分析がない場合は、生成した分析と混同しない
  ように、既存スナップショットから確認できる事実を別枠で表示します。

古い公開スナップショットには Advisor・相関図・診断理由が含まれないことがあります。
UI の更新だけでは実データは増えず、更新後の収集ワークフローを実行する必要があります。

## 何が自動か

AI インサイトは、根拠のある比較・偏り・関連から確認の優先順位を説明するものに限定します。
一般的な注意書き、単なる件数の言い換え、収集範囲だけの指摘は生成対象外です。
対象外・取得失敗は、AI の有無に関係なく「収集範囲・制約（自動集計）」で分離表示します。
対象外を障害や監視不備とみなさず、有用な候補がなければ 0 件を許容します。

新規 AI 候補の `--insights-only` 公開ゲートでは、通常は異なる数値根拠を 2 パス以上要求します。
具体的な内容を収集できた Advisor 推奨は、その内容に基づく条件付き判断を説明する場合に限り
数値根拠 1 パスでも対象にします。同じ件数や無関係な数値を追加して水増しする必要はありません。
取得済みの正のアラート数・状態低下数なども、具体的な切り分け判断がある場合は 1 パスで扱えます。
Defender の一部項目が未取得でも、個別に取得成功した項目まで一律に分析対象外にはしません。
評価状態に不明値が混ざっても、取得済みの正の `Unhealthy` 評価数は保持します。
不明件数や掲載範囲だけを指摘へ昇格させず、不明を正常・確認済みの問題・対応作業中と
読み替えません。評価レコード件数から重複を除いた対象数や非公開の問題内容も推測しません。
任意の `security.vulnerabilities` は独立した取得状態を持ち、実際に掲載された CVE と
対象参照・スコアなどから具体的な確認判断を説明できます。別の Defender 項目の取得失敗で
取得済みの脆弱性まで無効にせず、成功時のゼロ件も「安全」とは断定しません。
確認できた CVE の判断には実数値 1 パスでも使えますが、悪用・外部露出・業務影響・
更新の安全性は推測せず、件数だけから架空の脆弱性を補いません。
日本語監査でも、そのスナップショットに掲載された正規の CVE 識別子だけを識別子として
扱います。未観測の番号、数字の接尾辞による別番号、識別子に続く英語文は免除しません。
`unmappedTargetSubAssessments` は対象をインベントリに照合できなかった CVE 付き評価レコード数で、
未対応の内容を示す `unmappedSubAssessments` とは区別します。参照が空なら対象を推測せず、
運用担当者による外部確認へ案内します。
根拠が収集範囲やイベントの状態別総数だけではないこと、影響説明に根拠の数値を含むことも
機械的に判定します。過去の生成文に引きずられないよう、AI 入力から既存の `aiInsights` だけを
取り除き、収集値は維持して分析し直します。生成時と trusted publisher の両方で
同じ判定を実行します。タイトル・観測・影響・推奨の数値も根拠に照合し、
根拠外の削減率・期限・閾値・計算結果を本文へ追加した候補は拒否します。
対象参照や構造化アドレスは関係を確認する情報であり、文字列に含まれる数字を件数などの
数値根拠へ転用できません。Advisor の対象掲載範囲・未解決参照などの収集範囲カウンター
だけを、運用上の不具合を示す AI 分析へ昇格させることも拒否します。
数値の符号を「減少」と言い換える表現は許容しますが、その解釈は後段のレビュー対象です。
Advisor のカテゴリ件数だけによる「多いから先に確認」は拒否します。対応する具体的な
推奨内容を必須とし、影響度が低い・件数が少ないという理由だけで対応不要とは判断しません。
Advisor だけを根拠にする分析は実際の掲載先 `/recommendations` へ案内します。
この画面にない使用量や原因を観測済みとする主張は拒否しますが、追加調査の場所と不足情報を
明記した外部確認（例: Azure portal のコスト分析）は許容します。
推奨手順は操作ごとに確認場所を明記します。`/reliability` の Service Health 表示は
継続中／解決済み件数とカテゴリ集計であり、個別イベントの対象サービス・リージョンや
通知設定・テスト結果は含みません。それらは [Azure ポータルの Service Health](https://learn.microsoft.com/ja-jp/azure/service-health/service-health-overview)
で運用担当者が追加確認する情報として区別します。Advisor のガイドも実際の保護設定を
示すものではありません。生成側は各手順と画面の機能を照合してから候補を提出し、
決定論的チェック成功だけで意味レビューにも合格したとは扱いません。
デモの判断材料を減らさないよう、具体的な改善案・費用との比較・条件付きの見送り判断を
優先し、注意書きだけの文章にはしません。Azure 設定の自動変更は行いません。
生成時は、復旧・継続性・互換性・支出などの**異なる運用判断**を選び、結論・対象・根拠・
次の確認と判断条件の順に説明します。カタログの確認ガイドに件数を添えただけの文章ではなく、
このスナップショットの比較、または確認結果によって対応／保留が変わる前提条件を求めます。
同じ種類・似た別名・同じ件数だけで対象を結び付けません。デモ用途でも再生成可能性や
代替策の確認なしに「対応不要」とせず、保留するなら再評価の条件を示します。
任意の `advisor.details.groups[].resourceRefs`／`targets` は取得済みインベントリに一致する
対象の参照・種類・リージョンであり、リソースやトポロジーノードの ID と完全一致する場合だけ
関係を説明できます。掲載範囲・切り詰めと、推奨レコードのスコープ別件数はリスクとは分けます。
構造化ネットワーク情報はアドレスの観測であり、疎通・許可通信・保護設定の証明ではありません。
対象の詳細には、公開スキーマで許可した構造化構成情報だけを表示します。承認済みの
private IPv4／CIDR・部分マスク public IPv4 は表示しますが、生の構成ダンプ・アプリ設定・認証秘密は表示しません。
旧スナップショットに任意項目がない場合は不明として扱い、対象ゼロや正常へ読み替えません。
過去のスナップショットは再生成まで読み込み・ビルド可能とし、手作業で分析を書き換えません。

### 最新収集と直近の分析を分離

最新データは `public/data/snapshot.json` に公開し、生成入力から旧 `aiInsights` を除く動作は
維持します。新しい収集の前に、公開済みの非空分析を**当時のスナップショット全体**として
`public/data/last-analysis.json` に保持します。古い分析だけを新しい根拠へ移植しません。
最新の分析が空の場合、画面はこのファイルを当時の収集日時付きの過去分析として参照できます。
その対象や詳細も当時の根拠であり、現在の状態・生成中・失敗を推測する表示にはしません。

分析の保持は最大 1 MiB の単一ファイルです。独立レビューまで通過した非空分析の公開で更新し、
生成失敗・レビュー否認・ゼロ件の結果では前の有用な分析を消しません。旧分析がない場合は
通常の空状態です。保持時と CI で JSON Schema・runtime schema・日時・ID・数値根拠・
日本語・privacy を検証し、公開データ全体とビルド出力も privacy scan の対象にします。
既存ファイルの破損・非互換スキーマを無視して空状態へ落とすことはなく、公開処理は失敗します。
スキーマ変更時は旧ファイルを互換にできるか確認する必要があります。

スコープの匿名ラベルや部分マスクが同じだけでは、過去分析を現在のデータへ関連付けません。
信頼された公開処理だけが最大 2 KiB の `public/data/analysis-continuity.json` を発行し、
旧スナップショット全体と、実スコープのダイジェストを含む最新の AI 除外済み根拠を
canonical JSON の SHA-256 で結び付けます。収集ごとに設定済みの完全な tenant/subscription ID の
ダイジェストと既存の来歴を照合します。生の ID はこのファイルへ出力しません。
画面も両スナップショットのハッシュを照合し、対応ファイルの欠損・変更・古い組み合わせを拒否します。
ブラウザーの描画用形状・数値整合チェックは、公開側の完全な検証や独立レビューの再実行ではありません。
これは署名ではなく、保護された公開ワークフローを信頼元とする整合性検証です。

旧マスク形式からの初回移行は、凍結済み公開コミット `df41093` の根拠と、
読み取り確認済みの実スコープを明示的に固定した移行許可に限ります。旧分析の根拠や ID は
書き換えません。異なる実スコープへの変更は、匿名表示が同じでも公開を停止します。

### 独立した意味レビュー

生成用 AI の自己チェックとは別の `review-ai-insights` ワークフローで、
匿名化済み候補全体を新しいコンテキストで評価します。各インサイトについて、
**主張の根拠・根拠同士の関連性・推奨の実行可能性・断定の範囲**を判定します。
正しい数値を挿入しただけの一般論、無関係な根拠の水増し、削減効果の捏造、
期間・分母・増減方向の誤読、画面にないデータをあるとする主張は拒否対象です。

レビュー用モデルは `review-ai-insights.md` の `model:` で明示的に固定し（現在は `gpt-5.6-sol`）、
自動ルーティングによる判定モデルの変動を避けます。
件数だけの推奨を誤って通した自動選択モデルから切り替えていますが、判定基準や合成例の
正解は変更していません。モデル固定後も、毎回の独立レビューと以下の照合を省略しません。

固定したモデルが Copilot のカタログから外れると、agent ジョブが
`known alias '<model>' did not resolve against catalog` で起動前に失敗し、独立レビューを
通らない AI 分析は公開されません（過去の分析は保持され、収集データだけが更新されます）。
`gpt-5.4` はこの理由で 2026-10-20 以降のレビューが失敗しました。
Actions の Copilot CLI は `/chat/completions` 経由で呼ぶため、手元の `copilot --model` で
使えても `400 model "<model>" is not accessible via the /chat/completions endpoint` で拒否される
モデルがあります（`gpt-6.1-sol` / `gpt-6.2-sol` で確認）。置き換えるときは、リポジトリ変数
`GH_AW_MODEL_AGENT_COPILOT` に候補を設定して `ai-insights` を `main` で 1 回実行し、
agent ジョブが `attempt 1: process closed exitCode=0` で終わることを確認してから変数を削除します。
そのうえで `model:` を更新し、`npm run compile:ai-insights` で lock を再生成します
（テストは source と lock の一致だけを検査します）。
定期収集が失敗すると `Collect Azure snapshot is failing` Issue が自動で起票・追記されます。

レビューには、同じ基準で判定する固定の合成例 9 件（適切な例 4 件、不適切な例 5 件）も
渡します。正解は入力に含めず、trusted publisher が判定結果を照合します。
内容重視の要件変更に合わせ、以前は許容していたカテゴリ件数だけの優先順位付けを不適切な例へ
変更しました。具体的な冗長化推奨の条件付き判断を適切な例、低影響だから放置する判断を
不適切な例として追加しています。また、具体的な外部調査と一部取得済みのアラートまで
過剰に排除しないことも確認します。実行結果を合格させるために判定を変更するものではありません。
合成例は公開スナップショットへ混ぜません。レビューの欠落・失敗・否認・合成例の判定失敗は
公開を止め、否認された文章を黙って削除して合格扱いにはしません。

判定は候補ファイル全体の SHA-256 とインサイト ID 集合へ紐付けます。
trusted publisher は別 run の結果や変更された候補を拒否し、最新 main との baseline、
数値根拠、privacy、レビューを公開直前にも再検証します。判定 artifact は 1 日保持です。
これは独立した AI 判定と回帰例による品質向上であり、**意味の正しさを数学的に保証する
ものではありません**。レビューモデルも誤る可能性があり、実データ不足は補えません。
公開までに AI レビュー 1 回分の時間と利用量が追加されます。

| 工程 | 実行主体 | 現在の動作 | 公開前の境界 |
| --- | --- | --- | --- |
| Azure 収集 | GitHub Actions | 火・金 06:00（JST）と手動実行 | OIDC、読み取り専用 RBAC |
| 匿名化 | 決定論的 TypeScript | 収集プロセス内で公開表現へ変換 | 生の応答は保存・artifact化しない |
| Validation | 決定論的 TypeScript | JSON Schema、runtime schema、evidence、privacy を検証 | 失敗時は候補を公開領域へ昇格しない |
| snapshot 公開 | GitHub Actions | 検証済み差分だけを `main` へ直接commitし、AI分析とPagesを明示的に起動 | Schema、evidence、privacy の全ゲート成功 |
| AI 分析 | GitHub Agentic Workflow | 新しいsnapshotの公開後、最新 `main` で起動 | 入力は `public/data/snapshot.json` だけ |
| AI 意味レビュー | 独立した Agentic Workflow | 候補と固定合成例を評価し、判定だけを出力 | 候補の変更・再生成・repository write は不可 |
| AI 分析公開 | trusted publisher | AI候補と独立判定を再検証し、差分があれば `main` へ直接commit | Schema、Japanese、evidence、baseline、privacy、意味レビュー・合成例の全ゲート成功 |
| Pages deploy | GitHub Actions | 検証済みの各公開commit後に build・検証・deploy | GitHub Pages environment |

**公開更新は人の都度承認なしで実行しますが、成功は保証しません。**
現在の定期収集は火・金 06:00 JST（cron: `0 21 * * 1,4`）であり、常時監視や連続更新では
ありません。収集・匿名化・公開前検証が失敗すれば新しい収集は公開しません。
収集公開後に AI 生成・独立レビュー・配信が失敗する場合は、収集済みデータが先に更新されて
いることがあります。その場合も旧分析は当時の根拠とともに保持し、各 run の失敗を報告します。
ブラウザーはスナップショットを自動ポーリングしません。経過時間の表示は 60 秒ごとに更新しますが、
読み込み済みデータはページの再読み込みまで変わりません。

## イベント駆動の更新シーケンス

```mermaid
sequenceDiagram
  participant Azure as Azure read APIs
  participant Collect as [決定論的] Collect Actions
  participant Agent as [AI reasoning] Agentic Workflow
  participant Publish as [決定論的] Trusted publisher
  participant Review as [独立 AI] Semantic reviewer
  participant Pages as [決定論的] GitHub Pages

  Note over Collect: 火・金 06:00 JST
  Collect->>Azure: OIDC + read-only RBAC
  Azure-->>Collect: 運用シグナル
  Collect->>Collect: 匿名化 + Schema + Evidence + Privacy
  Collect->>Collect: 検証済みsnapshotをmainへ直接commit
  Collect->>Agent: workflow_dispatch on latest main
  Collect->>Pages: workflow_dispatch
  Agent->>Agent: 公開JSONだけを根拠付き分析
  Agent-->>Publish: bounded candidate artifact
  Publish->>Publish: fresh checkoutで全ゲート再実行
  Publish->>Review: 正確なrun IDを指定し候補をレビュー
  Review-->>Publish: 候補SHA・全件判定・合成例判定
  Publish->>Publish: 判定照合 + 最新mainで公開直前の再検証
  Publish->>Publish: 検証済みAI分析をmainへ直接commit
  Publish->>Pages: workflow_dispatch
  Pages->>Pages: quality gates + build + privacy scan
  Pages-->>Pages: 公開サイト更新
```

従来の 06:45 JST 独立 schedule はありません。収集runがすべての決定論的ゲートを通過して
検証済みsnapshotを`main`へ直接commitした場合だけ、固定名の`ai-insights.lock.yml`と
`pages.yml`を`workflow_dispatch`します。AI候補も再検証を通過した場合だけ`main`へ直接
commitし、Pagesを明示的に再配信します。

GitHub 公式仕様では、`GITHUB_TOKEN` が発生させる多くのイベントは再帰実行を抑止しますが、
`workflow_dispatch` と `repository_dispatch` は例外として実行されます。このデモは
collectionとtrusted publisherだけに`actions: write`を付与して、Token起点の公開commit後も
AI分析とPages配信を明示的に実行します。Agentic Workflowの権限は読み取りと候補artifactの
アップロードに限定します。

## GitHub Actions workflow の役割

| Workflow | 役割 | 主な権限 |
| --- | --- | --- |
| [`collect-azure.yml`](.github/workflows/collect-azure.yml) | OIDC収集、匿名化候補の検証、snapshotの直接公開、AI/Pagesのdispatch | `id-token: write`、`contents: write`、`actions: write` |
| [`ai-insights.md`](.github/workflows/ai-insights.md) / `.lock.yml` | 公開JSONだけを読む根拠付き分析 | `contents: read`、`copilot-requests: write` |
| [`review-ai-insights.md`](.github/workflows/review-ai-insights.md) / `.lock.yml` | 別コンテキストで意味レビュー、合成例を同時評価 | `contents: read`、`actions: read`、`copilot-requests: write` |
| [`publish-ai-insights.yml`](.github/workflows/publish-ai-insights.yml) | 候補・独立レビューを再検証し公開、Pagesをdispatch | review dispatchに`actions: write`、publish jobだけ`contents: write` |
| [`ci.yml`](.github/workflows/ci.yml) | lint、typecheck、tests、schema、build、privacy | `contents: read` |
| [`pages.yml`](.github/workflows/pages.yml) | 検証済みproduction buildをPagesへdeploy | `pages/id-token: write` |

すべての参照 Action は immutable SHA に固定しています。

## Agentic Workflow とは

GitHub Agentic Workflows（gh-aw）は、Markdown の宣言と指示から、AI coding agent を
GitHub Actions 上で実行する hardened `.lock.yml` を生成する仕組みです。このリポジトリは
`gh-aw v0.88.7` を固定し、strict compile と検証を行います。gh-aw は Public Preview
として扱い、仕様変更を前提に固定versionと生成差分をレビューします。

### AI に渡す入力

`public/data/snapshot.json` だけです。Azure、workflow secrets、logs、他artifact、
commit history、外部サービスは分析対象にしません。入力はすでに公開用匿名化境界を通過しています。
独立レビュー用 AI には、その検証済み候補と固定合成例だけを別コンテキストで渡します。

### AI ができること / できないこと

| できること | できないこと |
| --- | --- |
| 既存の数値とsource pathを使った0〜4件の日本語分析候補 | Azure APIやsecretへの接続 |
| 相関と確認事項を、限定表現で提示 | 未収集値、root cause、識別子、正確な金額の捏造 |
| `aiInsights` 配列だけを変更 | Azure remediation、auto-merge、Pagesへの直接公開 |

### safe / trusted publisher 境界

Agent job は repository write 権限を持ちません。候補は1日保持・1MiB以下・単一の
`snapshot.json` artifact に限定されます。別workflowの trusted publisher が最新
default branchをfresh checkoutし、JSON Schema、runtime schema、日本語、数値根拠、
baseline差分、privacyと独立レビュー判定を再検証します。
repositoryのwrite権限はすべての検証後の公開jobだけにあります。

公開更新に毎回の人間承認は挟みません。ただし、分析が提案する運用上の優先度や
対処の妥当性は人間が判断し、Azureへの変更を自動実行することはありません。

## セットアップ

### 1. Azure OIDC と RBAC

Microsoft Entra application または user-assigned managed identity に GitHub Actions 用の
federated identity credential を設定し、次の repository secrets を登録します。

| Secret | 用途 |
| --- | --- |
| `AZURE_CLIENT_ID` | application / managed identity の client ID |
| `AZURE_TENANT_ID` | tenant ID |
| `AZURE_SUBSCRIPTION_ID` | 対象subscription ID |

workflow が OIDC token を取得するため `id-token: write` が必要です。RBAC は有効化する
sourceに必要な最小read roleから始めます。例は subscriptionの `Reader`、
cost用の `Cost Management Reader`、組織承認済みのDefender read roleです。

#### 任意データの収集結果と診断

`collect-azure.ts` は任意ソースの失敗を、認証・読み取り拒否・要求数制限・
請求スコープ/契約種別・非対応API・応答形式不正・原因不明の定型文に分類します。
CLI の stderr、例外本文、トークン、請求識別子は公開しません。
分類は応答に基づくもので、アクセス権や契約状態を推測して断定するものではありません。

UIの診断表示には `sources[].reason?` の固定コードを使用し、`.message` をそのまま描画しません。
コードは `authentication | forbidden | throttled | billing-scope | unsupported |
invalid-response | unknown | empty | unsupported-columns | currency-mismatch |
invalid-rows | partial-collection | not-collected` のみです。
後方互換な任意フィールド `cost.periodDiagnostics?` は
`{ current: { availability, reason? }, previous: { availability, reason? } }` で、
期間ごとの `availability` は `available | unavailable`、公開金額の状態と一致します。
利用不可の期間は原因コードを必須とし、成功した期間ではコードを省略します。
例えば現在が取得済みで前期間だけ読み取り拒否の場合、前期間に `forbidden` を保持し、
現在の金額を非表示にしません。古いスナップショットでコードがない場合は原因未特定として扱い、
自由文から原因を推測して確定しません。

- **Cost Management**: 現在/前期間を独立して取得します。空の成功応答は費用ゼロではなく未取得です。
  HTTP 429/503 は自動再試行します。`Retry-After` と Cost Management の quota 別
  `retry-after` ヘッダーの最大待機時間を守り、ヘッダーがない場合は15・30・60・120秒へ
  待機を延ばします（最大1秒のランダムな追加待機）。1ページ最大6回、1期間全ページで10分の
  予算と1要求60秒のタイムアウトを設けています。予算を超えるサーバー指定の待機を短縮して
  再要求することはありません。現在/前期間は直列に取得し、上限到達時は未取得のまま次の
  定期実行で再度取得します。認証・権限エラーは再試行しません。
  トークンは既存 OIDC の CLI セッションからメモリ上で取得し、応答ヘッダーを直接読める
  HTTP クライアントで問い合わせます。ログはステータス・再試行回数・待機秒数だけです。
  詳細は[公式のレート制限と待機指示](https://learn.microsoft.com/ja-jp/azure/cost-management-billing/costs/manage-automation#data-latency-and-rate-limits)を参照してください。
  API は既存の `2025-03-01` を維持し、ページ継続の完了・列順・全行の JPY と有限の金額を
  検証します。通貨混在/欠落、未知の列、壊れた金額、不完全なページでは総額を公開しません。
  為替換算は行わず、従来の概算表示・少額非開示・比較値の制限を維持します。
- **Defender for Cloud**: 評価、セキュア スコア、アクティブなアラートを独立して読み取ります。
  成功した空の評価/ゼロアラートと読み取りエラーを区別し、空の結果からプラン無効を推定しません。
  一部失敗時も読めたフィールドだけ公開します。セキュア スコアを規制コンプライアンスの
  達成率として流用しません。
- **Azure Advisor**: `AdvisorResources` のカテゴリ・影響度別集計に加えて、
  レビュー済みの公開カタログに対応する推奨を内容別に表示します。生の推奨文・対象名/IDは
  公開せず、公開文はカタログ内の固定された日本語だけを使用します。対応しない内容は
  未分類として保持し、具体的な問題や低リスクを推定しません。レコード数と重複を除いた
  対象リソース数を区別し、対象を特定できない場合は対象数を不明にします。
  未知の分類は `Other` / `Unknown` に集約し、成功して0件だった結果は読み取り失敗と区別します。
  `Completed` / `Dismissed` / `Postponed` は内容カードから除外し、除外数を別表示します。
  ライフサイクルがないレコードは未確認として保持し、全件を未解決と断定しません。
  詳細の `partial` がカタログ未分類や対象数未確認だけを表す場合は、取得済みで内容分類済みの
  個別グループを AI の根拠にできます。収集ソース自体の失敗・一部取得は引き続き拒否します。
  ガイドは読み取り・確認の支援だけです。本番/検証の用途、停止許容、代替策、追加費用を
  観測していない限り、条件を満たす・対応不要とは判断しません。
- **Network topology**: ARG の構成プロパティに明示された参照だけを使用します。
  VNet/サブネット、NIC/VM、Private Endpoint、ピアリング、NSG、ルートテーブル、
  NAT Gateway、Load Balancer/Application Gateway のフロントエンド/バックエンド参照を対象にします。
  グループ/リージョン一致やARMパスの類似から線を生成しません。
  ルート規則、IP/FQDNだけのバックエンド、NSGの許可判定、通信経路/正常性は収集対象外です。
  一部のネットワーク製品や構成参照は未対応であり、Azure 全体の完全な接続図ではありません。
  公開上限は400ノード/800辺で、重複を除去し、欠けた端点への辺は公開しません。
  上限による省略、未取得の構成、参照だけの端点がある場合は `partial` です。

これらは公開スキーマ **1.4.0 の後方互換な任意フィールド**です。
古いスナップショットでフィールドがない場合は「未収集」であり、「正常」「0件」ではありません。

```text
advisor?: {
  availability, message,
  recommendations: [{ category, impact, count }],
  details?: {
    availability, message, mappedRecommendationCount, withheldRecommendationCount,
    excludedRecommendationCount, lifecycleUnknownCount, affectedResourceCount,
    groups: [{
      id, category, contentStatus, count, impacts, affectedResourceCount, resourceTypes,
      title, description, recommendedAction, deferWhen, caveat, sourceUrl
    }]
  }
}
network.topology?: {
  availability, message, truncated,
  nodes: [{ id, type, region?, referenceOnly, scope }],
  edges: [{ source, target, kind }]
}
security.fieldAvailability?: { secureScore, assessments, activeAlerts }
```

`availability` は `available | partial | unavailable`、
Advisor の `category` は `Cost | HighAvailability | Performance | Security |
OperationalExcellence | Other`、`impact` は `High | Medium | Low | Unknown` です。
トポロジーの `scope` は `inventory | external | uncollected`。
`inventory` はインベントリまたは埋め込み構成で存在を確認できたノードを指します。
同一スコープで参照しか取得できない端点は `uncollected`、別サブスクリプションの参照は
`external` とし、いずれも `referenceOnly: true`、未取得リージョンは省略します。
ID は既存インベントリと同じ `res-<stableHash>` で、ARM参照は大文字小文字を無視して照合します。
生の ARM ID／名前／構成ダンプはメモリ内だけに保ち、JSON には書き出しません。
公開する構成情報は、上記の許可済み構造化フィールドに限定します。
辺の `kind` は `contains | subnet | virtual-machine | peering | network-security-group |
route-table | nat-gateway | backend | frontend | public-ip | private-link` です。
ZodとJSON Schemaは未知フィールドを拒否し、Zodは端点整合・重複・ソース状態も検証します。
AIの数値根拠は引き続き実在する値と利用可能なソースを必須とします。
`advisor.recommendations.<index>.count` はカテゴリ・影響度の集計値であり、それだけでは
AI 分析の根拠として不十分です。具体的な判断には、内容を確認できた
`advisor.details.groups.<index>` の推奨を参照します。

再収集には既存の認証情報、対象スコープの読み取り権限、利用可能な請求データが必要です。
この拡張は Azure への書き込み、Defenderプランの有効化、ロール付与、課金設定変更を行いません。
日本リージョン固有の提供可否を推定せず、選択したサブスクリプションから実際に読めた構成のみを扱います。

公式根拠（日本語URL、2026-09-09確認）:

- [ARG のカテゴリ別クエリ（Advisor・ネットワーク）](https://learn.microsoft.com/ja-jp/azure/governance/resource-graph/samples/samples-by-category)
- [Defender for Cloud の ARG クエリ](https://learn.microsoft.com/ja-jp/azure/defender-for-cloud/resource-graph-samples)
- [Cost Management Query API 2025-03-01](https://learn.microsoft.com/ja-jp/rest/api/cost-management/query/usage?view=rest-cost-management-2025-03-01)

### 2. GitHub repository

1. 収集・trusted publisherの公開jobが、検証済み差分をdefault branchへpushできるようにします。
2. **Settings → Pages** でsourceに **GitHub Actions** を選びます。
3. コード変更のPRにはCI成功と人間レビューを要求し、検証済みデータの自動公開経路とは分離します。
4. Agentic Workflowを使うorganizationでは、Copilot billing/policyを確認します。

### 3. gh-aw Preview prerequisites

GitHub CLI、Node.js 22、GitHub Copilotを利用できるorganization設定が必要です。
このリポジトリのcompile scriptは固定release binaryをchecksum検証して使うため、
global extensionのversionを変更しません。

```bash
npm run compile:ai-insights
gh aw validate ai-insights --strict --no-check-update
```

手動実行は `workflow_dispatch` を維持しているため、Actions画面または
`gh aw run ai-insights --ref main` を使えます。

## ローカル実行

要件: Node.js 22、npm 10 以降。

```bash
npm ci --ignore-scripts
npm run dev
```

開発用の合成データが必要な場合だけ次を実行します。

```bash
npm run generate:demo    # .candidate/demo-snapshot.json に出力（公開ファイルは触りません）
npm run preview:demo     # 公開ファイルを DEMO で上書きし、ローカル画面で確認する場合のみ
```

現在commitされているsnapshotは `mode: AZURE` です。synthetic generatorはAzure未接続時の
UI開発・schema検証用fallbackであり、現在データの出所を表すものではありません。
`preview:demo` で上書きしたまま commit しても、`npm test` の公開snapshot契約チェックが
PRとPagesデプロイの両方で止めます。

## 品質Gate

```bash
npm run lint
npm run typecheck
npm test
npm run validate:data
npm run scan:privacy -- public
npm run build
npm run scan:privacy -- dist
npm run compile:ai-insights
gh aw validate ai-insights --strict --no-check-update
actionlint
```

CI、Pages、Azure候補、AI候補のすべてでprivacy gateを実行します。production buildは
`dist/` に出力され、GitHub Pagesのbase pathとsnapshot同梱も検証します。

## 匿名化と公開データ契約

| データ | 公開表現 |
| --- | --- |
| subscription / tenant GUID | 先頭8桁と末尾8桁を残し、中間をmask |
| resource name | `<type末尾>-<stable hash8>` のdeterministic pseudonym。prefixは同じrecordで公開済みの `type` から導出し、Azure上の名前は一切入力にしない |
| resource group | `rg-<stable hash8>` のdeterministic pseudonym。同じresource groupのresourceは同じaliasを共有するので、所属関係は保ったまま名前だけを落とす |
| IPv4 / IPv6 | 利用可能なendpointにならない形へmask。IPv6は8 hextetに展開してから先頭2つだけを公開するので、先頭の `::` 圧縮でhost bitが前に出ることはない |
| URL / FQDN | service / provider分類だけ |
| user / email | deterministic identity alias |
| tags | `environment`、`team`、`workload`、`criticality` のallowlist |
| Defender | 集計件数と、識別子を含まないrecommendation titleだけ |
| Cost | 前期間比と丸めた概算JPY labelだけ |
| Network | inventoryとflow telemetryを分離し、inventoryからhealthを推定しない |

匿名化境界が連続して出力する16進は最大8桁（alias suffix、およびGUIDの先頭 / 末尾）です。
そのためprivacy gateは9桁以上の16進連続を`recoverable hex fragment`として拒否します。
公開JSONはparseした文字列だけを走査するので、bare numberと識別子を取り違えません。
parseできない `.json` はgateが内容を保証できないため、raw scanに緩めずそのまま失敗させます。
resource nameを部分開示していた頃は、Azureが自動生成する名前
（`DefaultWorkspace-<subscriptionId>-<region>` など）にsubscription GUIDの断片が埋め込まれ、
完全形GUIDだけを見ていたgateをすり抜けていました。

Defenderのrecommendation titleは、収集側がAzureから受け取る唯一の「人が書いた自由文」です。
運用者は`PUT /subscriptions/{id}/providers/Microsoft.Security/assessmentMetadata/{key}`で
custom assessmentを作成でき、そこでは`displayName`も`assessmentType`も呼び出し側が指定する
リクエストフィールドで、`assessmentType`には`BuiltIn`も指定できます
（[Create In Subscription](https://learn.microsoft.com/rest/api/defenderforcloud/assessments-metadata/create-in-subscription)）。
つまりレスポンスのどのフィールドでも著作者を証明できません。
snapshotのどこにも現れないproject名や人名はマスク側から認識できないため、
**収集側はAzure由来のtitleを一切公開しません**。
推奨事項は個別の行として残しつつ、titleはリポジトリ内の定型文＋連番に置き換えます
（`Defender の推奨事項（タイトル非公開） #1`）。
これにより公開される文字列の集合はリポジトリ内の定数だけに閉じます。
Microsoft組み込みのtitleを復活させるには、レビュー済みの文字列カタログをリポジトリに持ち
APIの戻り値ではなくカタログ側の文字列を公開する必要があり、継続的な保守コストを伴うため
リポジトリ所有者の判断に委ねています。
公開境界のsanitizerには従来のdenylist（title内にresource名 / resource group名 / identity /
subscription / tenant GUID / 9桁以上の16進が含まれないことの確認）を残していますが、
これはDEMOとfixture経路のためのbackstopであり、主たる制御ではありません。
それ以外の自由文はすべて収集側が件数から組み立てる集計文であり、Azure由来の文字列を含みません。

aliasの`stableHash`は鍵を持たない32-bit FNV-1aなので、正確にはirreversibleではなく
deterministic pseudonymです。名前そのものは公開値から復元できませんが、
候補の名前を推測できる相手（Azureの命名規約は推測しやすい）はhashを再計算して
オフラインで一致を確認できます。aliasは「名前を知らない相手に名前を教えない」ための境界であって、
「所属の証明不可能性」ではありません。これを閉じるには公開できないkeyを使ったHMACが必要で、
公開saltでは意味がありません。同じ制約は既存の `res-` / `identity-` にも当てはまります。

privacy gateは既知の漏洩パターンを拒否する仕組みであって、任意のテキストを安全にする仕組みでは
ありません。Azure由来の自由文はscanに頼らず、上記のようにallowlistまたは定型ラベルで扱います。

現在の正本は [`schemas/public/v1.4`](schemas/public/v1.4) と
`schemaVersion: 1.4.0` です。`schemas/public/v1` はimmutableな1.1 compatibility alias、
`schemas/public/v1.1` / `schemas/public/v1.2` / `schemas/public/v1.3` はその明示version pathです。
nullable値は「未収集 / 未評価」を表し、根拠のある数値 `0` と区別します。

1.4.0 では `inventory.resources[].name` / `resourceGroup` をdeterministic pseudonymに限定します。
1.3 で有効だった部分開示の値は1.4では拒否されるため、version pathを分けています。

1.3.0 では Resource Health の適用範囲を明示するため、resource statusに `NotApplicable`
（Resource Healthがそもそも評価しない種別＝対象外）を追加し、`Unknown`（対応種別だが状態を
取得できなかった＝未評価）と区別します。あわせて `reliability.coverage`、
`reliability.serviceHealth`、`network.metricCoverage` を追加し、source availabilityが
`available` なのに評価件数が `0` といった矛盾はschema違反として拒否します。

raw Azure response、完全なID、名前、address、正確なcost、token、secretはcommit、
artifact、log、AI入力に含めません。

## 制約

- 公開ビューは意図的に情報を削減しており、Azure Portalやprivate observabilityを置き換えません。
- source availabilityはprovider registration、subscription種別、RBAC、plan、retentionに依存します。
- Cost forecast、budget、network flow healthはauthoritative sourceがない限り推定しません。
- static siteは最後に検証済みのsnapshotを表示し、72時間超をUIで期限超過として扱います。
- AI出力は助言であり、root causeの確定やAzure変更を行いません。

## FAQ / トラブルシュート

### 収集に失敗したら公開データは消えますか

消えません。候補の生成・検証に失敗したrunは`main`を更新せず、最後に検証済みのsnapshotを維持します。

### snapshotが公開されてもAIが起動しません

`collect-azure.yml`の「Dispatch AI analysis and Pages deployment」stepを確認してください。
Actions設定でworkflow実行と`actions: write`が許可されているかも確認します。

### AI分析も自動で公開されますか

はい。trusted publisherは、候補artifactをfresh checkoutで再検証した後だけ`main`へ直接commitします。

### Pagesが更新されません

Pages sourceがGitHub Actionsになっていること、`pages.yml`のquality gate、`github-pages`
environment、base path検証を確認してください。

### Azureに接続せずUIを開けますか

可能です。`npm run generate:demo` は開発用fallbackを生成します。公開snapshotのmodeとは明確に分離されます。

## 公式リファレンス

- Azure Login with OIDC:
  <https://learn.microsoft.com/azure/developer/github/connect-from-azure-openid-connect>
- Azure Monitor operational excellence:
  <https://learn.microsoft.com/azure/azure-monitor/fundamentals/best-practices-operation>
- GitHub Actionsからworkflowを起動する際の`GITHUB_TOKEN`例外:
  <https://docs.github.com/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow>
- GitHub Pages custom workflow:
  <https://docs.github.com/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages>
- GitHub Agentic Workflows - creating workflows:
  <https://github.github.com/gh-aw/setup/creating-workflows/>
- GitHub Agentic Workflows - security architecture:
  <https://github.github.com/gh-aw/introduction/architecture/>
- GitHub Agentic Workflows - safe outputs:
  <https://github.github.com/gh-aw/reference/safe-outputs/>
- gh-aw v0.88.7 release:
  <https://github.com/github/gh-aw/releases/tag/v0.88.7>

## License

[MIT](LICENSE)
