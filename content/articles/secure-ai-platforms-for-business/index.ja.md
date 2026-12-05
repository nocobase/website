Reddit の [r/mlops](https://www.reddit.com/r/mlops/comments/1v4e9nm/why_is_ai_agent_governance_in_the_enterprise_so/) で、あるユーザーが企業向け AI Agent を導入する際にチームが直面した課題を共有していました。

当初はシンプルな AI チャットボットを利用していましたが、次第に社内の顧客データの参照、IT チケットの作成・更新、社内サービスの呼び出しなども AI に任せるようになりました。もともとセキュリティポリシー、ID 管理、ログ管理の仕組みは整備されていたものの、AI が関わる業務が増えるにつれ、これらの仕組みにも課題が見え始めました。

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=M2Q5ZWVlZGQ2NTBlMzlhOGQwNGM1ZTQxNDE1MGUyOWFfYWZiYzE1NTY0NmQ4YTBjZDMyMDJhZGUxMGNmNDlmMDZfSUQ6NzcxNTEwNjY1MDc1MDc0OTcxOV8xNzk2NDAxOTExOjE3OTY0ODgzMTFfVjM)

複数の Agent がアクセス認証情報を共有し、実行記録も異なるシステムに分散していました。問題が発生すると、AI がどの ID でどのデータにアクセスし、どのような操作を実行したのかを特定するまでに、かなりの時間がかかることがありました。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---

**企業が AI プラットフォームを選ぶ際には、モデルの能力だけでなく、データへのアクセス権限を適切に管理できるか、AI の操作範囲を制御できるか、問題発生時に実行プロセス全体を追跡できるかも考慮する必要があります。**

企業の業務に AI を安全に取り入れたい場合は、セルフホストに対応したオープンソースプラットフォームから検討を始めるのも一つの方法です。本記事では 7 つのオープンソース AI プラットフォームを取り上げ、セキュリティとガバナンスの特徴、および適した業務シーンを紹介します。自社の業務要件に合ったプラットフォームを選ぶ際の参考にしてください。

## 01｜企業が AI プラットフォームを選ぶ際に確認すべきセキュリティ機能

セルフホストは、企業がデプロイ環境とデータを自ら管理するのに役立ちます。ただし、自社サーバーに AI アプリケーションをデプロイしても、外部モデルの呼び出し、サードパーティツールとの連携、自動化タスクの実行などに伴い、データ転送や権限管理が必要になる場合があります。企業向け AI プラットフォームを選ぶ際は、次の点に注目するとよいでしょう。


| **セキュリティの観点**                       | **主な確認事項**                                 | **具体的な業務シーン**                                          |
| -------------------------------------------- | ------------------------------------------------ | --------------------------------------------------------------- |
| **プライベートデプロイとデータプライバシー** | デプロイ環境、データ保存、外部へのデータ転送     | 顧客情報や財務データが社内環境の外に出るか                      |
| **認証とアクセス権限**                       | ユーザー認証、ロール権限、データへのアクセス範囲 | 営業担当者が AI で照会できるのは自身の担当顧客のみ              |
| **AI Agent と実行制御**                      | Agent の権限、ツール呼び出し、業務操作の範囲     | AI は在庫を照会できるが、許可なく変更することはできない         |
| **人による介入と承認**                       | 人による確認、承認ワークフロー、重要な意思決定   | AI が発注書を作成し、責任者の承認後に実行する                   |
| **監査と運用監視**                           | 操作ログ、実行記録、異常時の追跡                 | AI が変更したデータや呼び出したツールを追跡する                 |
| **モデルとインフラの管理**                   | ローカルモデル、複数モデルとの連携、API 管理     | データの機密性に応じてローカルモデルまたは商用モデルを選ぶ      |
| **アプリケーション変更のガバナンス**         | コードレビュー、バージョン管理、テストとリリース | AI が業務システムを変更した後、確認を経て本番環境にリリースする |

## 02｜おすすめのオープンソース・セルフホスト AI プラットフォーム 7 選

### 1. NocoBase

- **GitHub：** [https://github.com/nocobase/nocobase](https://github.com/nocobase/nocobase)
- **公式サイト：** [https://www.nocobase.com/](https://www.nocobase.com/)
- **GitHub Stars：** 25.1k
- **関連ドキュメント：** [https://docs.nocobase.com/core/](https://docs.nocobase.com/core/)

**製品概要**

NocoBase は、企業が AI を活用して業務システムを構築・運用し、継続的に改善するためのオープンソースプラットフォームです。

NocoBase 3 は、2 つの主要製品を提供しています。

- [**NocoBase Core**](https://www.nocobase.com/core/)：AI による開発を想定したオープンソースのアプリケーション基盤です。データモデル、ロール権限、認証、ワークフロー、承認、AI 連携などの基本機能を備えており、Agent は共通モジュールを繰り返し開発することなく、企業固有の業務ロジックに集中できます。
- [**NocoBase Studio**](https://www.nocobase.com/studio/)：人と Agent の共同開発を支援する商用ガバナンスプラットフォームです。要件定義、開発、コードレビュー、テスト、受け入れ確認、リリースを一つのプロセスにまとめ、チームが AI で開発した業務システムを継続的に管理できるようにします。

企業は NocoBase を使って CRM、購買管理、IT 資産管理、チケット管理などの業務システムを構築し、業務アプリケーションのソースコード、データ、実行環境を自ら管理できます。

[NocoBase 2](https://nocode.nocobase.com/) は、主にノーコード・ローコードの開発方式を採用し、画面上の設定によってデータモデル、ページ、権限、ワークフローを構築します。NocoBase 3 はさらに AI 主導のソフトウェア開発に対応し、ソースコードをベースとした開発方式を採用しています。Agent が業務機能の開発を担当し、人が要件を定め、重要な意思決定を行います。

![nocobase-01-core-business-application-m1x2jt.png](https://static-docs.nocobase.com/nocobase-01-core-business-application-m1x2jt.png)

![nocobase-02-studio-development-c9iast.png](https://static-docs.nocobase.com/nocobase-02-studio-development-c9iast.png)

**セキュリティとガバナンスの特徴**

- **開発段階：AI が生成したコードやシステム変更を管理された開発プロセスに組み込む。** NocoBase Core は統一されたアプリケーションアーキテクチャと、継続的に保守される基盤モジュールを提供します。AI が権限管理や承認などの複雑な機能を繰り返し実装することで生じるセキュリティリスクを抑えられます。さらに NocoBase Studio では、Agent の開発プロセスを管理し、コードレビュー、異なるモデルによるレビュー、自動テスト、人による受け入れ確認、リリース承認を開発フローに組み込めます。検証されていない変更が直接本番環境に反映されることを防ぎます。

![nocobase-03-development-governance-0oiw3k.png](https://static-docs.nocobase.com/nocobase-03-development-governance-0oiw3k.png)

- **運用段階：明確な権限と業務ルールのもとで AI を活用する。** NocoBase Core で構築した業務システムでは、ロール権限、データへのアクセス範囲、ツールの利用許可、承認ワークフロー、実行記録を通じて AI の業務上の操作を管理できます。たとえば、AI 営業アシスタントは紐づくユーザーの権限に従って顧客情報を照会します。AI 購買アシスタントは発注書の作成を支援できますが、重要な操作は企業が定めた承認ルールに従って実行する必要があります。ワークフロー、承認、Agent の実行記録から関連する業務操作を追跡することもできます。

![nocobase-04-core-role-permissions-qrjaht.png](https://static-docs.nocobase.com/nocobase-04-core-role-permissions-qrjaht.png)

**適した利用シーン**

AI を使って企業の業務システムを構築・改善しながら、開発、本番リリース、日常運用の各段階でコード変更、データアクセス、業務権限、AI の実行内容を一元管理したい企業に適しています。

### 2. Sim

- **GitHub：** [https://github.com/simstudioai/sim](https://github.com/simstudioai/sim)
- **公式サイト：** [https://www.sim.ai/](https://www.sim.ai/)
- **GitHub Stars：** 30.2k
- **関連ドキュメント：** [https://docs.sim.ai/platform/enterprise/access-control](https://docs.sim.ai/platform/enterprise/access-control)

**製品概要**

Sim はチーム向けの AI Agent・ワークフロー開発プラットフォームです。ビジュアルエディターで大規模言語モデル、データベース、API、MCP、サードパーティアプリケーションを接続し、複数ステップのタスクを実行できる AI Agent を構築できます。セルフホストにも対応しており、チームは自ら管理する実行環境で AI ワークフローの開発、テスト、管理を行えます。

![sim-01-agent-workflow-33wj8j.png](https://static-docs.nocobase.com/sim-01-agent-workflow-33wj8j.png)

**セキュリティとガバナンスの特徴**

- **AI Agent が利用できるモデルとツールを一元管理する。** Sim では権限グループを通じて、メンバーが利用できるモデルプロバイダー、ワークフローノード、外部ツールを制限できます。たとえば、一般社員には文書処理ワークフローの構築を許可しつつ、特定モデルや機密データを扱う業務ツールの利用を制限できます。

![sim-02-connected-tool-permissions-kz6v49.png](https://static-docs.nocobase.com/sim-02-connected-tool-permissions-kz6v49.png)

- **チームの共同作業とワークフロー設定を一元管理する。** 組織、ワークスペース、メンバー権限を通じて各チームの共同作業の範囲を管理できます。企業版のシングルサインオン、メンバー同期、監査ログなどを組み合わせることで、ユーザーのアクセス管理や設定変更の追跡も行えます。

**適した利用シーン**

複数部門で AI Agent を共同開発・運用し、ワークフロー、モデル利用、外部ツールへのアクセス権限を一元管理したい企業に適しています。

### 3. Onyx

- **GitHub：** [https://github.com/onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)
- **公式サイト：** [https://www.onyx.app/](https://www.onyx.app/)
- **GitHub Stars：** 33.6k
- **関連ドキュメント：** [https://github.com/onyx-dot-app/documentation/blob/main/security/architecture/access_controls.mdx](https://github.com/onyx-dot-app/documentation/blob/main/security/architecture/access_controls.mdx)

**製品概要**

Onyx（旧 Danswer）は、企業向け AI 検索・ナレッジアシスタントプラットフォームです。Google Drive、Confluence、Slack、Salesforce などの企業データソースと連携し、社員が自然言語で社内情報を検索したり、文書を分析したり、業務に関する回答を得たりできます。セルフホストと複数モデルとの連携に対応しているため、自社インフラ上に AI を活用した統一的なナレッジアクセス環境を構築できます。

![onyx-01-enterprise-knowledge-assistant-xnoz58.png](https://static-docs.nocobase.com/onyx-01-enterprise-knowledge-assistant-xnoz58.png)

**セキュリティとガバナンスの特徴**

- **AI による検索でも既存の文書アクセス権限を維持する。** 企業内では部門によって情報へのアクセス範囲が異なります。Onyx は一部のデータソースについて、既存の文書アクセス権限を同期できます。たとえば、財務文書と一般業務文書が同じナレッジ検索プラットフォームに取り込まれていても、一般社員が検索できるのはアクセス権限を持つコンテンツのみです。データソースの権限同期は企業版の機能です。
- **AI からナレッジにアクセスする経路を増やしても権限の境界を維持する。** Onyx はユーザー、ユーザーグループ、データソースへのアクセス設定を通じてナレッジリソースを管理できます。MCP 経由で他の AI クライアントと連携する場合も、アクセス認証情報に紐づくユーザーの文書権限を適用できます。新しい AI アクセス経路を追加しただけで、すべてのナレッジリソースが公開されることを防げます。

![onyx-02-group-permissions-rksw1t.png](https://static-docs.nocobase.com/onyx-02-group-permissions-rksw1t.png)

**適した利用シーン**

さまざまなプラットフォームに大量の社内文書が分散しており、既存の文書アクセス権限を維持しながら、統一的な企業向け AI 検索・ナレッジアシスタントを構築したいチームに適しています。

### 4. LibreChat

- **GitHub：** [https://github.com/LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)
- **公式サイト：** [https://www.librechat.ai/](https://www.librechat.ai/)
- **GitHub Stars：** 41.9k
- **関連ドキュメント：** [https://www.librechat.ai/docs/features/access_control](https://www.librechat.ai/docs/features/access_control)

**製品概要**

LibreChat は複数の大規模言語モデルに対応したオープンソースの AI チャット・アシスタントプラットフォームです。統一された対話インターフェースを備え、カスタム Agent、ファイル検索、MCP ツール、モデルの切り替えにも対応しています。企業は LibreChat をセルフホストすることで、社員一人ひとりが異なる AI サービスに登録して管理することなく、共通の AI 利用環境を提供できます。

![librechat-01-ai-assistant-5e4wf5.png](https://static-docs.nocobase.com/librechat-01-ai-assistant-5e4wf5.png)

**セキュリティとガバナンスの特徴**

- **社員の AI 利用を企業の ID・権限管理に組み込む。** LibreChat は OAuth、OIDC、SAML、LDAP などの認証方式に対応し、ユーザー、ユーザーグループ、ロールに応じて機能ごとの権限を設定できます。たとえば、一般社員には既存の AI Agent の利用を許可し、Agent の作成、MCP ツールの設定、リソースの共有は特定のチームだけに許可できます。
- **AI Agent や内部リソースの共有範囲を制御する。** LibreChat は Agent、プロンプト、MCP サーバーなどのリソースにアクセス制御機能を提供します。企業は、どのリソースを個人利用に限定するか、どのリソースを特定部門に公開するか、誰に編集・共有権限を付与するかを決められます。

![librechat-02-agent-sharing-permissions-x12vpd.png](https://static-docs.nocobase.com/librechat-02-agent-sharing-permissions-x12vpd.png)

**適した利用シーン**

社員向けに統一された AI アシスタントを提供し、ユーザー ID、AI 機能、モデル設定、チーム内のリソース共有を一元管理したい企業に適しています。

### 5. ToolJet

- **GitHub：** [https://github.com/ToolJet/ToolJet](https://github.com/ToolJet/ToolJet)
- **公式サイト：** [https://tooljet.com/](https://tooljet.com/)
- **GitHub Stars：** 38.3k
- **関連ドキュメント：** [https://docs.tooljet.com/docs/user-management/role-based-access/access-control/](https://docs.tooljet.com/docs/user-management/role-based-access/access-control/)

**製品概要**

ToolJet は企業の社内ツールや業務アプリケーションを構築するための開発プラットフォームです。データベース、API、サードパーティサービスとの連携に対応し、ビジュアル開発、AI によるアプリ生成、Agent、ワークフローなどの機能を使って社内管理システムを構築できます。企業は ToolJet で業務ダッシュボード、データ管理ツール、管理画面、AI を活用した業務アプリケーションを構築し、必要に応じてセルフホストで運用できます。

![tooljet-01-visual-app-builder-k1i4pm.png](https://static-docs.nocobase.com/tooljet-01-visual-app-builder-k1i4pm.png)

**セキュリティとガバナンスの特徴**

- **アプリケーションへのアクセス権限とデータソースの権限を個別に管理する。** ToolJet はアプリケーション、データソース、モジュールごとに細かなアクセス権限を設定できます。たとえば、業務担当者が社内ツールから注文情報を照会し、業務を処理できても、アプリケーションの変更、データベース接続の設定、データクエリの作成ができるとは限りません。企業は職務に応じて、アプリケーション利用者と開発者のアクセス範囲を個別に設定できます。

![tooljet-02-data-source-permissions-74bx6x.png](https://static-docs.nocobase.com/tooljet-02-data-source-permissions-74bx6x.png)

- **環境管理と監査の仕組みによってアプリケーション変更のリスクを抑える。** ToolJet は開発、テスト、本番の各環境の管理に対応し、GitSync や監査ログなどのガバナンス機能も提供します。チームは独立した環境でアプリケーションを構築・テストし、検証済みのバージョンを本番環境にリリースできます。また、監査記録から権限や設定の変更を追跡できます。一部の機能には商用版のライセンスが必要です。

**適した利用シーン**

社内ツール、データ操作画面、AI 業務アプリケーションを迅速に開発しつつ、データソースへのアクセス、開発権限、アプリケーションのリリースプロセスを管理したいチームに適しています。

### 6. AnythingLLM

- **GitHub：** [https://github.com/Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)
- **公式サイト：** [https://anythingllm.com/](https://anythingllm.com/)
- **GitHub Stars：** 64.6k
- **関連ドキュメント：** [https://docs.anythingllm.com/features/security-and-access](https://docs.anythingllm.com/features/security-and-access)

**製品概要**

AnythingLLM はローカル実行とプライベートな AI 利用を重視したオープンソースプラットフォームです。複数モデルによるチャット、文書ナレッジベース、RAG、AI Agent などの機能を統合しています。デスクトップ版と Docker によるデプロイ方式を提供しており、個人向けのローカル AI アシスタントとしても、企業内のマルチユーザー対応ナレッジベースや AI ワークスペースとしても利用できます。

![anythingllm-01-private-document-workspace-fr3muq.png](https://static-docs.nocobase.com/anythingllm-01-private-document-workspace-fr3muq.png)

**セキュリティとガバナンスの特徴**

- **AI によるナレッジ処理の全工程をローカルにデプロイできる。** AnythingLLM はローカルの大規模言語モデル、Embedding モデル、ベクトルデータベースと連携できます。これらのコンポーネントと関連ツールをすべてローカルにデプロイすれば、外部モデル API に依存せず、社内文書の処理、ナレッジベースの構築、AI との対話を行えます。機密文書を社内環境の外に出したくないチームにとって、特に有用です。
- **ワークスペースを通じてチームごとのナレッジアクセス範囲を管理する。** AnythingLLM の Docker 版はマルチユーザーモードとワークスペースへのアクセス管理に対応しています。財務、人事、営業などの部門ごとにナレッジ用ワークスペースを作成し、ユーザーのロールに応じてアクセス権限を割り当てられます。各チームは AI インフラを共有しながら、それぞれのナレッジリソースを管理できます。

![anythingllm-02-docker-multi-user-mode-6sptr6.png](https://static-docs.nocobase.com/anythingllm-02-docker-multi-user-mode-6sptr6.png)

**適した利用シーン**

ローカル環境で社内文書を処理し、プライベートなナレッジベースや AI アシスタントを構築したい企業で、データプライバシーの確保や外部サービスへの依存を抑えることを重視する場合に適しています。

### 7. LiteLLM

- **GitHub：** [https://github.com/BerriAI/litellm](https://github.com/BerriAI/litellm)
- **公式サイト：** [https://www.litellm.ai/](https://www.litellm.ai/)
- **GitHub Stars：** 64k
- **関連ドキュメント：** [https://docs.litellm.ai/docs/proxy/virtual_keys](https://docs.litellm.ai/docs/proxy/virtual_keys)

**製品概要**

LiteLLM は、大規模言語モデルへのアクセスを一元管理するためのオープンソース AI ゲートウェイです。共通のインターフェースを通じてさまざまな商用モデルやローカルモデルに接続し、社内アプリケーション、開発チーム、AI Agent に一元管理されたモデルアクセスサービスを提供します。複数のモデルプロバイダーを利用する企業は、LiteLLM でモデル連携、API キー、呼び出しコスト、利用記録をまとめて管理できます。

**セキュリティとガバナンスの特徴**

- **チームやアプリケーションごとのモデルアクセス権限を一元管理する。** LiteLLM は仮想 API キーを使い、ユーザー、チーム、アプリケーションごとに利用可能なモデルの範囲、利用予算、有効期限を設定できます。たとえば、機密データを扱うアプリケーションには指定した内部モデルの呼び出しだけを許可し、その他のアプリケーションには承認済みの商用モデルの利用を許可できます。開発チームも、各モデルプロバイダーの元の API キーを個別に保有する必要がありません。

![litellm-01-gateway-usage-dashboard-xlywz2.jpg](https://static-docs.nocobase.com/litellm-01-gateway-usage-dashboard-xlywz2.jpg)

- **モデル呼び出しの段階でセキュリティルールの適用と運用監視を一元化する。** LiteLLM は Guardrails の設定、モデル呼び出しログ、利用状況の監視に対応しています。企業は連携する Guardrails に応じて、機密情報やモデルへの入力・出力をチェックし、アプリケーションごとの呼び出し状況をまとめて確認できます。一部の高度な監査・ID 管理機能は企業版の機能です。

![litellm-02-virtual-key-model-access-iswd8q.png](https://static-docs.nocobase.com/litellm-02-virtual-key-model-access-iswd8q.png)

**適した利用シーン**

複数の部門、業務システム、AI アプリケーションですでに異なるモデルを利用しており、モデルアクセス権限、API キー、セキュリティルール、呼び出し記録を一元管理したい企業に適しています。

## まとめ

AI の利用方法は企業によって異なり、それに応じて必要なセキュリティ対策も変わります。以下の具体的な要件に合わせて、適切なプラットフォームを選ぶことができます。


| 企業の要件                                                                                                                       | おすすめのプラットフォーム       |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| **AI を活用した業務システムを構築・改善する** とともに、データ権限、業務承認、操作監査、アプリケーション変更を管理する           | NocoBase、ToolJet                |
| **AI Agent と自動化ワークフローを開発する** とともに、モデル、ツール呼び出し、タスクの実行範囲を管理する                         | NocoBase、Sim                    |
| **社内ナレッジベースと AI 検索機能を構築する** とともに、ユーザーごとのナレッジアクセス権限を管理する                            | Onyx、NocoBase、AnythingLLM      |
| **社員向けのプライベート AI アシスタントを構築する** とともに、ユーザー ID、モデル選択、リソースアクセス権限を一元管理する       | LibreChat、AnythingLLM、NocoBase |
| **複数の AI アプリケーションからのモデルアクセスを一元管理する**（API キー、モデル権限、呼び出しコスト、セキュリティルールなど） | LiteLLM                          |

AI が企業の業務に深く関わるようになるにつれ、管理すべき対象はデータやモデルだけでなく、業務権限、実行プロセス、システム自体の変更にも広がります。AI プラットフォームを選ぶ際には、現在の利用要件に加えて、今後の業務拡大、継続的な開発、セキュリティ管理にも対応できるかを評価しておくとよいでしょう。

この記事が参考になりましたら、企業での AI 活用やセキュリティガバナンスを検討している同僚や友人にもぜひ共有してください。


**関連記事**

- [24 のオープンソース AI プラットフォーム：個人・チーム・企業向け](https://www.nocobase.com/ja-JP/blog/open-source-ai-platforms-individuals-teams/)
- [企業の AI 導入に使えるセルフホスト対応オープンソースプロジェクト 10 選](https://www.nocobase.com/ja-JP/blog/open-source-enterprise-ai-platforms-github/)
- [AI Coding からアプリケーションガバナンスへ：増え続ける社内アプリをどう管理するか](https://www.nocobase.com/ja-JP/blog/from-ai-coding-to-application-governance/)
- [NocoBase を活用して既存の企業システムに AI を導入する方法](https://www.nocobase.com/ja-JP/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
- [AI と NocoBase で実際の業務システムを構築する方法：レンタカー管理システムの事例](https://www.nocobase.com/ja-JP/blog/build-car-rental-management-system-with-ai-and-nocobase/)
- [企業向けオープンソース AI Agent プラットフォーム 10 選：自動化から社内アプリまで](https://www.nocobase.com/ja-JP/blog/open-source-ai-agent-platforms-for-business/)
- [AI と NocoBase で本番運用できるチケット管理システムを構築する方法](https://www.nocobase.com/ja-JP/blog/build-production-ready-ticketing-system-with-ai/)
- [AI と NocoBase で 2 時間以内に企業 IT 運用システムを構築する方法](https://www.nocobase.com/ja-JP/blog/build-it-operations-system-with-ai-nocobase/)
