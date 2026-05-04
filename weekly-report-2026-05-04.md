# 生成AI・AIエージェント動向 ウィークリーレポート
**対象期間：2026年4月28日〜5月4日**

---

## 🥇 1位 Googleが「企業向けAIエージェント統合基盤」を全面公開 ー 複数メーカーのAIが連携して業務を自律実行する時代へ

### 【ひとこと要約 / Summary】
Google（IT大手）が4月22〜24日の大規模発表イベントで、異なるメーカーのAIが互いに通信・連携して業務を自動処理する基盤と、専門知識なしで社内業務用AIエージェントを作れるツールを、一般企業向けに正式公開しました。すでに世界150社以上が本番業務で稼働中です。

---

### 【内容 / What】
- 4月22〜24日開催の「Google Cloud Next 2026」で、企業向けAIエージェント統合基盤「Gemini Enterprise Agent Platform（ジェミニ・エンタープライズ・エージェント・プラットフォーム、Googleが提供するAIエージェントの統合管理基盤）」を正式発表。従来の開発者向けサービス「Vertex AI（バーテックスAI、Googleのクラウド向けAI開発基盤）」を再構築した形での提供となる。
- AIエージェント同士の通信規格「A2A（Agent-to-Agent、異なるメーカーのAI同士が直接やり取りできるオープンプロトコル）」がバージョン1.2にアップグレード。Salesforce（セールスフォース、顧客管理ソフト大手）、SAP（エスエーピー、基幹業務システム大手）、ServiceNow（サービスナウ、IT業務自動化ソフト大手）など50社以上が対応済みで、すでに150社が本番環境で稼働中。
- ノーコード（プログラミング不要）でエージェントを作れる「Workspace Studio（ワークスペース・スタジオ）」をGmail・Docs・Sheets内に統合。業務担当者が普通の言葉でワークフローを記述すると、AIが実行可能なエージェントとして自動生成し、IT部門が中央管理画面から承認・監視する仕組み。
- パートナー企業12万社のエージェント開発支援に向け7億5,000万ドルの基金を設立。Bain & Company（ベイン・アンド・カンパニー、大手経営コンサルティングファーム）はGoogle Cloud Next 2026を「企業AIのコントロールプレーンが初めて明確になった発表」と評価している。

### 【実装方法 / How】
まず自社で使っているシステム（例：Salesforce、SAP、Google Workspace）がA2AおよびMCP（AIと外部ツールをつなぐ共通規格）に対応しているかを確認します。対応済みであれば、Workspace StudioでGmailやSheetsの中から「毎週月曜に売上データをまとめてチームに送付する」といった普通の言葉で指示を入力するだけで、エージェントが自動で生成・設定されます。
技術面では、各種エージェントをAPI（外部システムと連携するための接続口）で接続し、Agent Registry（エージェントの一覧管理・承認機能）で運用管理します。IT部門が承認フローを整備すれば、業務部門が主体的にエージェントを作成・運用できる体制が整います。

### 【それによって可能になること / So What】
- **今まで：** 異なるシステム間（例：SalesforceとSAP）でのデータ連携には、それぞれカスタム開発が必要だった
- **これから：** A2A対応のシステムであれば、AIエージェントが互いに直接やり取りし、プログラミングなしで横断的な業務フローが構築できる
- **今まで：** 業務自動化ツールの導入には専門エンジニアが必要で、導入まで数ヶ月かかるケースが多かった
- **これから：** Workspace Studioで業務担当者が自分でエージェントを作成・テストし、IT部門が承認するだけで即日運用開始できる

### 【出典】
https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2026-wrap-up
https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/next-2026/
https://www.bain.com/insights/google_cloud_next_2026_the_agentic_enterprise_control_plane_comes_into_view/
https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/
https://workspace.google.com/blog/product-announcements/10-more-announcements-workspace-at-next-2026

---

## 🥈 2位 Microsoft 365 CopilotにAnthropicのClaudeが統合、カレンダー自動管理機能も本格提供開始

### 【ひとこと要約 / Summary】
マイクロソフトが提供するオフィスソフト一式「Microsoft 365（ワード・エクセル・アウトルック等）」に、Anthropic社（アンソロピック社）のAI「Claude（クロード）」が搭載され、カレンダー管理の自動化機能も4月下旬から順次提供が始まりました。有料ユーザーは世界2,000万人を超え、Fortune 500（米大手500社）の60%以上が導入しています。

---

### 【内容 / What】
- マイクロソフトが4月30日に発表した業績で、AI事業の年換算売上が370億ドル（前年比123%増）に達した。Microsoft 365 Copilot（コパイロット、マイクロソフトが提供するAIアシスタント）の有料ユーザーは2,000万人を突破し、Fortune 500の60%以上が10,000席以上を導入済み。
- Anthropic社（アンソロピック社、Claude（クロード）シリーズのAIを開発する米国のAI企業）のClaudeが4月にMicrosoft 365 CopilotのChat機能に統合され、WordやCopilot Chat上で選択して利用可能になった。同社はClaude技術を使った業務自動化エージェント「Copilot Cowork（コパイロット・コワーク）」も提供開始。
- カレンダー管理を自動化する「Calendar Agent（カレンダー・エージェント）」が4月下旬から5月上旬にかけて順次提供中。「この週の会議はすべて受け入れ、月曜の午前は集中時間として確保する」といった普通の言葉での指示でカレンダーを自律管理する機能。
- 会議・メール・PowerPoint・Teamsチャット・財務データベースを横断して情報を集約し、四半期報告書の草案作成から報告会議の設定まで自律的に実行できる機能が追加。平均的なCopilotユーザーが月10.5時間を節約（メール整理・会議準備・文書レビューの削減分）しているとマイクロソフトが公表。

### 【実装方法 / How】
すでにMicrosoft 365（Business Premium以上のプラン）を契約している企業であれば、IT管理者がMicrosoft 365管理センターからCopilotのライセンスを付与するだけで利用開始できます。Calendar AgentはテナントへのロールアウトがAI機能を順次提供する形で進んでおり、到達まで数週間かかる場合があります。
Claudeの利用はCopilot ChatのモデルセレクターでAnthropicモデルを選択するだけで切り替え可能です。追加のシステム開発は不要で、既存のコンプライアンス設定や情報管理ポリシーが自動的に引き継がれます。

### 【それによって可能になること / So What】
- **今まで：** 会議の受諾・辞退・スケジュール調整は個人が手動で管理し、カレンダー確認・調整に1日複数回の手間がかかっていた
- **これから：** Calendar Agentが設定したルールに基づき自律的にカレンダーを管理し、集中時間の確保や定型的な会議対応を自動化できる
- **今まで：** 四半期報告書の作成には複数ツールからのデータ集約と担当者の手作業が不可欠だった
- **これから：** Copilotがメール・Teamsチャット・会議録・財務データを横断して自動集約し、報告書の草案と報告会議の設定まで一括で処理できる

### 【出典】
https://techcrunch.com/2026/04/29/microsoft-says-it-has-over-20m-paid-copilot-users-and-they-really-are-using-it/
https://theaiinsider.tech/2026/04/30/microsofts-ai-business-hits-37b-run-rate-as-copilot-adoption-surges/
https://techcommunity.microsoft.com/blog/microsoft365copilotblog/what%E2%80%99s-new-in-microsoft-365-copilot--april-2026/4510935
https://support.microsoft.com/en-us/topic/use-claude-with-researcher-in-microsoft-365-copilot-23e2503b-d73e-4abb-902d-b9814205a38a
https://m365admin.handsontek.net/introducing-calendar-agent-capabilities-microsoft-365-copilot/

---

## 🥉 3位 OpenAIのモデル・コーディングAI・AIエージェントがAmazonのAWSで利用開始、企業の導入選択肢が拡大

### 【ひとこと要約 / Summary】
OpenAI（オープンエーアイ、ChatGPTを開発した会社）が4月28日に、これまでMicrosoftとの専属に近い関係だったサービス提供体制を刷新し、世界最大規模のクラウド基盤「AWS（アマゾン・ウェブ・サービス、Amazonが提供する企業向けクラウドサービス）」でも最新のAIモデルやエージェント機能が使えるようになりました。AWSを利用する企業は、追加契約なしにOpenAIのAIを既存の社内システムに組み込めます。

---

### 【内容 / What】
- 4月28日、AWSがOpenAIとの提携を正式発表。「Amazon Bedrock（ベドロック、複数のAIモデルを統一的に管理・利用できるAWSのサービス）」上でOpenAIの最新モデル「GPT-5.5」、コーディングAI「Codex（コーデックス、プログラミングを自動実行するAI）」、業務自動化AIサービス「Managed Agents（マネージド・エージェント、AIエージェントを企業が簡単に展開・管理できるサービス）」が限定プレビューとして提供開始。
- これまでOpenAIのモデルはMicrosoftの「Azure（アジュール、Microsoftのクラウドサービス）」が主な提供場所だったが、4月27日のMicrosoft-OpenAI提携見直し（AzureへのRevenue Share終了）を受け、他クラウドへの展開が可能となった。TechCrunch・CNBCが複数の独立した記事で報道。
- 既存のAWS利用料金枠（コミットメント）に充当可能なため、新たな別途契約が不要。AWS標準のIAM（アイアム、アクセス権限管理の仕組み）・暗号化・ログ管理（CloudTrail）などのセキュリティ設定がそのまま引き継がれる。
- Codeは企業のAWS環境内でCLI（シーエルアイ、コマンドによる操作ツール）やVS Code（ブイエスコード、AI搭載の標準的な開発環境）から直接利用可能。Managed Agentsは長時間・複数ステップの業務タスクを自律実行させる環境を短期間で構築できる。

### 【実装方法 / How】
すでにAWSを利用している企業であれば、Amazon BedrockのコンソールからOpenAIモデルへのアクセスを申請（現在は限定プレビュー、順次一般公開予定）するだけで導入できます。セキュリティ面では既存のAWS設定がそのまま適用されるため、新規のセキュリティ評価にかかる工数が軽減されます。
Managed Agentsを活用する場合は、エージェントに実行させる業務タスク（例：社内データベースを参照して月次レポートを作成する）を定義し、API（外部システムと連携するための接続口）経由で社内システムと連携させます。

### 【それによって可能になること / So What】
- **今まで：** OpenAIのモデルを使うにはMicrosoftのAzureを選ぶか、OpenAIへの直接API契約が必要で、AWS中心の企業には導入の手間やコスト面での障壁があった
- **これから：** AWSを既に使っている企業は、追加の契約・認証手続きなしにOpenAIのモデルを既存環境でそのまま使い始められる
- **今まで：** AIモデルの選択肢は利用中のクラウドに依存することが多かった（Azureを使えばOpenAI、GCPを使えばGeminiが選ばれやすいなど）
- **これから：** AWS上でOpenAI・Anthropic（Claude）・Google（Gemini）など複数のAIモデルを同一プラットフォームで比較・使い分けできるようになり、用途や精度に応じた柔軟な選択が可能になる

### 【出典】
https://aws.amazon.com/about-aws/whats-new/2026/04/bedrock-openai-models-codex-managed-agents/
https://openai.com/index/openai-on-aws/
https://techcrunch.com/2026/04/28/amazon-is-already-offering-new-openai-products-on-aws/
https://www.cnbc.com/2026/04/28/openai-brings-models-to-aws-after-ending-exclusivity-with-microsoft.html
https://www.aboutamazon.com/news/aws/bedrock-openai-models
