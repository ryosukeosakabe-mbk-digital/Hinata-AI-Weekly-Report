# 生成AI・AIエージェント動向 ウィークリーレポート
**対象期間：2026年5月5日〜5月11日**

---

## 🥇 1位 Anthropicが金融業向けAIエージェント10種とMicrosoft Officeへの全面統合を発表

### 【ひとこと要約 / Summary】
AIアシスタント「Claude（クロード）」を開発するAnthropicが5月5日、銀行や証券会社など金融業界が日常的に行う10種類の業務を自動処理するAIエージェントを公開しました。同時に、世界で最も広く使われているオフィスソフト「Microsoft 365（ワード・エクセル・アウトルック等）」との直接連携も発表され、会社でMicrosoft Officeを使っている人ならすぐに活用できる形になります。

---

### 【内容 / What】
- 5月5日にAnthropicが「Agents for financial services（金融サービス向けエージェント）」を発表。ピッチブック（投資家向け提案資料）の作成、KYC（ケーワイシー、本人確認・マネーロンダリング防止に使う審査）ファイルの精査、月次決算処理など金融機関が多くの時間を費やす10種類の業務タスクに対応した、すぐ使えるエージェントテンプレートとして提供。
- 同時に、Microsoft 365の主要アプリ（Excel・PowerPoint・Word・Outlookに順次展開）向けのアドイン（追加機能プラグイン）が発表された。Excel上では決算書データから財務モデルを自動構築し、PowerPointでは数値が変わると資料が自動更新され、Wordでは自社テンプレートに合わせた文書編集ができる。
- 大手格付け会社のMoody's（ムーディーズ）が新たにMCP（エムシーピー、AIと外部ツールをつなぐ共通規格）アプリを提供し、6億社以上の企業の信用格付けデータをClaude上で直接参照できるようになった。FactSet（ファクトセット）、S&P Global（エスアンドピー・グローバル）、PitchBook（ピッチブック）などの主要金融データとも連携。
- Fortune（米経済誌）やCNBC（米ビジネスニュース局）など複数の大手メディアが独立した報道を行っており、JP Morgan（ジェイピーモルガン）のCEOがAnthropicとの協業について言及したと報じられた。エージェントテンプレートは現在すでに利用可能で、Microsoft 365統合は順次公開の段階。

### 【実装方法 / How】
まず「Claudeを自社の業務でどこに使うか」を決めます。金融機関であればエージェントテンプレートをそのまま試すことができ、一般企業であればMicrosoft 365のアドインから始めるのが最短です。
Microsoft 365のアドインはAnthropicの管理画面から申請して有効化するだけで、既存のOffice環境に追加機能として組み込まれます。特別なシステム開発は不要です。技術面では、Claude Cowork（コワーク）またはClaude Code（コード）向けのプラグインか、Claude Managed Agents（マネージド・エージェント、企業が自社システムにAIエージェントを組み込むためのAPI基盤）向けのコードセットとして提供されており、数日以内に本番業務への組み込みが可能な設計になっています。

### 【それによって可能になること / So What】
- **今まで：** 投資家向け提案資料や月次決算書の作成は、担当者が複数のシステムからデータを集め、手作業で資料に転記する作業が必要で数日かかることもあった
- **これから：** AIエージェントがデータの収集・整理・資料作成を自律実行し、担当者は確認・修正のみに専念できる
- **今まで：** Excelのモデルを更新するたびに、連携するPowerPoint資料を手動で修正し直す必要があった
- **これから：** Excel上の数値が変わると、連動するPowerPoint資料が自動的に更新され、常に最新の内容が維持される
- **今まで：** 外部金融データベースへのアクセスには専用ツールのログインが必要で、資料作成とは別の画面操作が発生していた
- **これから：** Moody's・S&P Global等の信用格付けや財務データをClaude上で直接呼び出し、資料作成と一体的に活用できる

### 【出典】
https://www.anthropic.com/news/finance-agents
https://fortune.com/2026/05/05/anthropic-wall-street-financial-services-agents-jamie-dimon/
https://winbuzzer.com/2026/05/06/anthropic-ships-ten-ai-agents-for-finance-as-both-xcxwbn/
https://www.how2shout.com/news/anthropic-claude-agent-templates-financial-services-microsoft-365.html

---

## 🥈 2位 IBM Think 2026 ＆ ServiceNow Knowledge 2026 ー 「複数のAIが連携して仕事をする」時代の管理基盤が相次いで正式公開

### 【ひとこと要約 / Summary】
5月5日前後に開催された2つの大型カンファレンス（IBM・ServiceNow）で、複数のAIが連携して業務を動かす「マルチエージェント（複数AIの連携）」環境を企業が安全に管理するための基盤製品が、相次いで正式提供開始されました。AIの「使う」段階から「組織として管理する」段階へ移行したことを、大手IT企業が揃って明確に示した週です。

---

### 【内容 / What】
- 5月5日のIBM年次カンファレンス「Think 2026（シンク2026）」でIBMが「AI Operating Model（AIオペレーティングモデル、企業全体でAIを一貫して運用するための設計モデル）」の青写真を公開。IBMの調査では、AI活用で成果を出している企業とそうでない企業の差（AI Divide）が急速に拡大しており、成功企業はAI・データ・自動化・ガバナンス（統治）の4要素を統合した運用体制を持つとされる。
- IBMが次世代版の「watsonx Orchestrate（ワトソンエックス・オーケストレート、複数のAIエージェントを統合管理するIBMのサービス）」をプライベートプレビュー（招待制の先行利用）として公開。どのメーカーが作ったエージェントでも一元的に管理・監視・ポリシー適用できるコントロールプレーン（制御基盤）として機能する。また「IBM Bob（IBMボブ、企業向けAI開発パートナー）」および「IBM Sovereign Core（ソブリン・コア、AI統治基盤）」が正式に一般提供（GA）開始。
- ServiceNow（サービスナウ、IT業務自動化ソフト大手）が5月5日からの年次イベント「Knowledge 2026（ナレッジ2026）」でAI統治基盤「AI Control Tower（AIコントロールタワー）」を発表。社内で稼働するすべてのAIエージェントを一か所で可視化・承認・監視できる機能で、MicrosoftやNVIDIA（エヌビディア）との協業強化も同時に公表された。
- 複数の独立したIT専門メディア（Fortune・TechInformed・CX Today等）が5月5〜8日に報道。業界アナリストは「エンタープライズAIにおいて統治・管理が主テーマとなった初の週」と位置づけている。

### 【実装方法 / How】
まず「今、社内でどんなAIツールが使われているか」を棚卸しするところから始まります。利用部門・目的・データアクセス範囲を一覧化した上で、IBMやServiceNowのような統治基盤を通じて承認・監視のフローを整備する流れです。
技術面では、watsonx OrchestrateはプライベートプレビューへのAIへの参加申請が必要です。ServiceNowのAI Control Towerは既存のServiceNow契約がある企業向けに順次展開されます。どちらもAPI（外部システムと連携するための接続口）を通じてサードパーティのエージェントと接続できる設計になっています。

### 【それによって可能になること / So What】
- **今まで：** 部門ごとに異なるAIツールを個別に導入しており、どこでどんなAIが動いているかIT部門でも全体像を把握できないケースが増えていた
- **これから：** AI統治基盤を通じて、全社で稼働中のエージェントを一覧化し、権限・利用ログ・コストを一元管理できるようになる
- **今まで：** 特定ベンダーのAI管理ツールは自社製品のエージェントしか管理できず、複数ベンダーを横断する管理が困難だった
- **これから：** IBMやServiceNowの基盤はメーカーを問わず複数のAIエージェントを統合管理できるため、ベンダーロックイン（特定製品への依存）を回避しながら全社ガバナンスが実現できる

### 【出典】
https://newsroom.ibm.com/2026-05-05-think-2026-ibm-delivers-the-blueprint-for-the-ai-operating-model-as-the-ai-divide-widens
https://www.ibm.com/new/announcements/ibm-announcements-at-think-2026
https://fortune.com/2026/05/05/servicenow-knowledge-2026-autonomous-workforce-microsoft-nvidia-ai-announcements/
https://newsroom.servicenow.com/press-releases/details/2026/ServiceNow-turns-enterprise-AI-chaos-into-control-with-the-platform-for-governed-autonomous-work/default.aspx
https://techinformed.com/ibm-pitches-operating-layer-for-enterprise-ai/

---

## 🥉 3位 会議録・社内文書がAIによって「動く知識基盤」へ ー MicrosoftがRAGを超えた自律エージェント連携を本格化

### 【ひとこと要約 / Summary】
Microsoft（マイクロソフト）が5月初旬の自社カンファレンスで、社内の会議録・文書・データを単に検索するだけでなく、AIが能動的に業務プロセスを実行する「自律エージェントワークフロー（AIが段階的な作業を自動実行する仕組み）」への転換を正式に打ち出しました。企業向けAIアプリの85%がすでに採用しているRAG（社内文書をAIに検索させて回答させる仕組み）の次の段階として、AIが情報を取得するだけでなく業務を完結させる段階に移行しつつあります。

---

### 【内容 / What】
- Microsoftの2026年M365（エムスリーシックスファイブ、MicrosoftのOffice・クラウドサービス一式）カンファレンスで、AIの役割が「情報を探して提示するアシスタント」から「複数ステップの業務を自律実行するエージェント」へ移行する戦略が明示された。4月3日に正式公開済みの「Microsoft Agent Framework 1.0（エージェント・フレームワーク）」を中核とし、社内ナレッジ検索から業務実行への接続が可能となる。
- 業界調査では、エンタープライズAIアプリのうちRAGを採用する割合が2023年の40%から2026年には85%に拡大。しかしRAGは「検索して回答する」という受動的な仕組みにとどまり、「検索→判断→実行→確認」という一連の業務フローをAIが担う要求が高まっている。
- 会議音声・録画をリアルタイムで文字起こしし、発言内容をRAG対応ナレッジ基盤（社内検索に対応した情報データベース）に自動登録することで、過去の会議内容が後日の別プロジェクトの文脈でも検索・活用できるようになるアーキテクチャが普及。製品としては「Agent 365（エージェント365）」が5月1日に正式提供開始（GA）。
- ServiceNow・IBM・Microsoftの三社が同一週に統治付き自律エージェント関連の発表を行ったことは、複数のIT専門メディアが「エンタープライズAIのガバナンス元年」を示す象徴的な動きとして報じている。

### 【実装方法 / How】
まず「会議録や社内文書がどこに蓄積されているか（Teams・SharePoint・社内Wikiなど）」を整理します。次に、それらの文書を横断して検索できるRAG基盤を構築（または既存のCopilot機能を活用）し、その上でAgent 365から業務アクション（例：議事録に記載されたタスクを自動でチケット登録する）を実行させる順序になります。
技術面では、Microsoft Agent Framework 1.0が.NET（ドットネット）・Python（パイソン）の両言語に対応した開源（オープンソース）ツールとして提供されており、既存システムとのAPI連携が設計段階から考慮されています。Agent 365はすでにGA（一般の誰でも使える正式公開）状態のため、Microsoft 365契約のある企業はIT管理者設定から導入を開始できます。

### 【それによって可能になること / So What】
- **今まで：** 会議で出た決定事項は議事録に記録されるものの、後日の検索が難しく「あの会議でどう決めたか」を確認するには関係者への問い合わせが必要だった
- **これから：** 会議音声が自動でナレッジ基盤に登録され、数週間後に別チームが同じ議題を扱う際もAIが過去の決定内容を即座に引き出して文脈とともに提示できる
- **今まで：** 議事録にアクションアイテムが記録されても、担当者へのタスク割当やチケット起票は手動で行う必要があり、フォローアップ漏れが発生していた
- **これから：** Agent 365が議事録の内容を解析し、タスク割当・期限設定・関連システムへの登録まで自律的に実行できるため、アクションの実行率と追跡精度が向上する

### 【出典】
https://windowsnews.ai/article/enterprise-ai-knowledge-management-2026-microsofts-shift-from-search-to-governed-agent-workflows.410816
https://windowsnews.ai/article/microsoft-2026-m365-conference-reveals-ai-evolution-from-copilot-assistants-to-governed-autonomous-a.414501
https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/
https://techcommunity.microsoft.com/blog/azuredevcommunityblog/the-future-of-agentic-ai-inside-microsoft-agent-framework-1-0/4510698
https://www.umevo.ai/blogs/ume-all-posts/how-rag-architecture-powers-searchable-cross-meeting-memory-in-ai-recorders
