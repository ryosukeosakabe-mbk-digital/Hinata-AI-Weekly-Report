# 生成AI・AIエージェント動向 ウィークリーレポート
**対象期間：2026年5月12日〜5月18日**

---

## 🥇 1位 Anthropic社のAI「Claude」が企業採用でOpenAIを初めて逆転 ー 業務用AIエージェントを自社管理不要で導入できる新サービスも正式公開

### 【ひとこと要約 / Summary】
AIサービス会社Anthropic（アンソロピック）社が提供するAI「Claude（クロード）」が、企業での採用率でOpenAI（オープンエーアイ、ChatGPTを開発した会社）を史上初めて上回りました（34.4% 対 32.3%）。同時期に、AIエージェントをAnthropicが代わりに管理・運用してくれる新サービスも正式公開され、企業が自社でシステムを構築することなくAIエージェントを業務に導入できるようになりました。

---

### 【内容 / What】
- 企業の法人カード発行会社Ramp（ランプ）が5月に公表した「Ramp AI Index（ランプ・エーアイ・インデックス、法人カードの実際の支出データを基に企業のAI採用率を集計したレポート）」によると、ClaudeがOpenAIを初めて上回り企業採用率1位（34.4%、OpenAI 32.3%）となった。AnthropicのARR（エーアールアール、年間換算売上）は300億ドルを超え、OpenAIの約240億ドルを初めて逆転している。
- Anthropicは「Claude Managed Agents（クロード・マネージド・エージェント、Anthropicが企業に代わってAIエージェントの構築・管理・運用を提供するサービス）」を正式公開。企業はエージェント基盤を自社で設計・構築することなく、すぐ動作するAIエージェントをそのまま業務に導入できる。
- 金融機関向けには事前設定済みの10種類のエージェントを公開。ピッチブック（事業提案書）の作成、KYC（ケーワイシー、顧客の身元確認・リスク審査の業務）ファイルの精査、月次決算処理などの作業に対応している。
- 中小企業向けには「Claude for Small Business（クロード・フォー・スモールビジネス）」として、QuickBooks（クイックブックス、会計ソフト）・PayPal・HubSpot（ハブスポット、マーケティング管理ソフト）・DocuSign（ドキュサイン、電子署名サービス）・Google Workspace・Microsoft 365と連携した15種類のあらかじめ設定済みのワークフローを提供開始。
- 大手コンサルティング会社PwC（プライスウォーターハウスクーパース、四大会計コンサルのひとつ）とのパートナーシップも正式発表。金融・ライフサイエンス分野の大企業向けAIエージェント導入支援を共同提供する。VentureBeat・TechRadar・The New Stackが独立した記事として報道。

### 【実装方法 / How】
まず、自社がどの業務領域でAIエージェントを活用したいかを確認します。金融業であれば、Anthropicが用意した事前設定済みの10種類のエージェントから用途に合うものを選び「Claude Managed Agents」に申し込む形で導入できます。中小企業向けには、すでに使っているQuickBooksやGoogle Workspaceなどのツールにワークフローが組み込まれるため、新システムの構築は不要です。
技術的には、Claude Managed AgentsはAPI（外部システムと連携するための接続口）経由で既存のシステムに接続します。エージェントの稼働・監視・更新はAnthropicが担うため、企業はエージェントの「目的」と「権限範囲」を設定するだけで運用を開始できます。

### 【それによって可能になること / So What】
- **今まで：** AIエージェントを業務に導入するには自社でエージェント基盤を設計・構築する必要があり、エンジニアリソースと数ヶ月の開発期間が必要だった
- **これから：** Claude Managed Agentsにより、エンジニアなしで事前設定済みのエージェントをそのまま業務に導入し、即日運用を開始できる
- **今まで：** 金融業のKYC審査や月次決算処理は担当者が手動で書類を確認・入力しており、大量処理に多くの工数がかかっていた
- **これから：** 事前設定済みの金融業向けエージェントが書類の精査・分類・入力を自動処理し、担当者は例外ケースの判断に集中できる

### 【出典】
https://www.anthropic.com/news/finance-agents
https://venturebeat.com/orchestration/anthropics-claude-managed-agents-gives-enterprises-a-new-one-stop-shop-but
https://thenewstack.io/with-claude-managed-agents-anthropic-wants-to-run-your-ai-agents-for-you/
https://www.pwc.com/us/en/about-us/newsroom/press-releases/pwc-anthropic-ai-native-finance-life-sciences-enterprise-agents.html
https://www.eweek.com/artificial-intelligence/anthropic-overtakes-openai-enterprise-ai-adoption-neuron/

---

## 🥈 2位 Notionがドキュメント管理ツールから「AIエージェント連携ハブ」へ転換 ー 議事録・社内データをAIと連動させる開発者向けプラットフォームを5月13日に正式公開

### 【ひとこと要約 / Summary】
社内Wikiや議事録管理に使われているツール「Notion（ノーション）」が5月13日、AIエージェントを呼び込んで社内データと連動させるための開発者向けプラットフォームを正式公開しました。SalesforceやZendeskなど外部サービスのデータをリアルタイムでNotionに取り込み、AIに自動処理させる仕組みが整い、Notionが「書く場所」から「AIが働く場所」に変わりつつあります。

---

### 【内容 / What】
- 5月13日のライブストリーム発表で、Notionは開発者向けプラットフォームを正式公開。中心となる3機能は、Workers（ワーカーズ、Notion内でカスタムプログラムを安全に実行するクラウド実行環境）、External Agents API（エクスターナル・エージェント・エーピーアイ、外部のAIエージェントがNotionのデータを操作できるようにするインターフェース）、Database Sync（データベース・シンク、外部サービスのデータをリアルタイムでNotionに同期させる機能）。
- Database Syncにより、Salesforce（セールスフォース、顧客管理ソフト大手）・Zendesk（ゼンデスク、カスタマーサポートソフト）・Postgres（ポストグレス、企業向けデータベース）などのデータをAPIで接続し、Notionのデータベースにリアルタイムで取り込めるようになった。
- Notion上にカスタムAIエージェントを構築できる機能は2026年2月の提供開始から約3ヶ月で100万体を超えるエージェントが作成され、External Agents APIで外部のAIエージェントもNotionのデータを操作できるようになった。
- Workers（プログラム実行環境）は2026年8月11日まで開発者に無料提供。Business・EnterpriseプランでWorkersを本格利用可能で、全プランでCLI（シーエルアイ、コマンドによる操作ツール）が使える。
- TechCrunch・InfoWorld・Dataconomyが独立した記事として報道。

### 【実装方法 / How】
まず、Notionで管理したい社内データの取り込み元（例：Salesforceの顧客情報、社内のデータベース、Zendeskの問い合わせ履歴）を選び、Database Syncで接続します。次に、そのデータに対してどんな処理をAIに任せるか（例：毎週の議事録から課題一覧を自動抽出してNotionのタスクページに反映する）を定義し、Workersに実行コードを登録します。
技術的には、Notion CLIを使ってWorkersのコードをデプロイし、External Agents APIで社外のAIエージェントと連携させます。Business・EnterpriseプランのIT管理者がWorkers設定を管理し、業務担当者はエージェントの実行結果をNotion上で確認・編集できる体制になります。

### 【それによって可能になること / So What】
- **今まで：** 会議の議事録はNotionに書き込まれても、課題整理や担当割り振りは担当者が手動で別途作業していた
- **これから：** 議事録の内容をAIエージェントが自動で読み込み、課題・担当者・期日をNotionのタスク管理ページに自動作成し、Salesforceの顧客情報と紐づけて更新させることができる
- **今まで：** Salesforceや社内DBのデータとNotionの情報を突き合わせるには、手動でエクスポート・コピーする作業が必要だった
- **これから：** Database Syncで各ツールのデータをリアルタイムで同期し、AIが常に最新情報を参照しながら資料作成・要約・アラート通知を自動実行できる

### 【出典】
https://techcrunch.com/2026/05/13/notion-just-turned-its-workspace-into-a-hub-for-ai-agents/
https://www.notion.com/releases/2026-05-13
https://dataconomy.com/2026/05/14/notion-launches-developer-platform-for-ai-workflows-and-agents/
https://www.infoworld.com/article/4171166/notion-courts-developers-with-platform-for-ai-agents-and-workflow-automation.html

---

## 🥉 3位 「2026年末には企業アプリの40%にAIエージェントが組み込まれる」ガートナー予測が現実に進行 ー 一方で試験導入から本格稼働に移れているのは10〜14%にとどまる

### 【ひとこと要約 / Summary】
IT調査会社ガートナーが示した「2026年末には企業向けソフトウェアの40%にAIエージェントが組み込まれる」という予測が、実際のデータで裏付けられつつあります。調査対象企業の96%がすでに何らかのAIエージェントを使っていますが、試験運用から本格稼働に移行できているのは10〜14%にとどまり、「エージェントが増えすぎて管理できない」という懸念も94%の企業が抱えています。

---

### 【内容 / What】
- IT調査会社Gartner（ガートナー、エンタープライズIT分野の権威ある調査会社）が発表した予測によると、2026年末には企業向けアプリケーションの40%に業務特化型のAIエージェントが組み込まれる見込み（2025年時点は5%未満）で、1年間で8倍以上の急増が予測されている。
- ローコード開発プラットフォーム（専門知識がなくてもソフトウェアを作れるツールを提供する企業）OutSystems（アウトシステムズ）が実施した調査では、対象企業の96%がすでにAIエージェントを何らかの形で使用しており、97%が全社的なAIエージェント戦略の検討を進めていると回答。
- 同調査では、試験導入しているAIエージェントプロジェクトの86〜89%が「本格稼働・継続的な成果創出」には至っていないと報告。94%が「エージェントスプロール（エージェントが組織内で無秩序に増え、どこで何が動いているか管理できない状態）」を懸念している。
- アジェンティックAI（Agentic AI、指示を受けて自律的に判断・行動するAIの総称）の市場規模は2026年に約108億ドル（2025年の75億ドルから約44%増）と推計。企業のAIエージェント投資に対するROI（アールオーアイ、投資対効果）は平均171%と報告されている。
- Gartnerは「適切なガバナンス（管理体制）とROIフレームワーク（費用対効果の評価基準）がなければ、2027年までにアジェンティックAIプロジェクトの40%以上が中止になる」とも指摘している。

### 【実装方法 / How】
まず「AIエージェントで自動化したい業務」を1〜2個に絞り込み、小規模な試験導入から始めることが、本格稼働に移行できている企業に共通した特徴として報告されています。試験段階では成果の測定基準（例：処理件数・処理時間・エラー率）をあらかじめ設定しておくことが重要です。
管理体制としては、IT部門が各エージェントの一覧を管理する「エージェントレジストリ（AIエージェントの目録・権限・稼働状況を一元管理する台帳）」を整備し、エージェントが操作できる範囲とデータへのアクセス権限を明示的に設定することが、ガバナンス上の推奨事項として挙げられています。

### 【それによって可能になること / So What】
- **今まで：** 企業内のAI利用は「ひとつのAIに質問して回答をもらう」形が主流であり、業務フロー全体の自動化には至っていなかった
- **これから：** 複数のAIエージェントが連携して多段階の業務フロー（例：問い合わせ受付→分類→担当振り分け→回答案生成→記録）を自律実行できるようになる
- **今まで：** 試験導入したAIツールが組織内で管理されずに増え、セキュリティリスクや重複コストが生じるケースが報告されていた
- **これから：** エージェントレジストリとガバナンスフレームワークを設けることで、どのエージェントが何のデータにアクセスしているかを可視化・統制できるようになる

### 【出典】
https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025
https://www.prnewswire.com/apac/news-releases/agentic-ai-goes-mainstream-in-the-enterprise-but-94-raise-concern-about-sprawl-outsystems-research-finds-302739251.html
https://www.lyzr.ai/blog/how-agentic-ai-is-transforming-enterprise-operations-in-2026
https://tech-insider.org/agentic-ai-enterprise-2026-market-analysis/
