## 1. はじめに

DeepSeek の進化に伴い、日常の開発業務に DeepSeek を取り入れる開発者が増えています。DeepSeek Harness（DSH）のプラグイン型アーキテクチャも開発者に豊富な拡張の余地を提供しており、オープンソースコミュニティでは、さまざまな開発ニーズに応える実用的なツールが数多く生まれています。

Reddit の r/DeepSeek コミュニティでは、次のような議論をよく見かけます：[DeepSeek Harness で使う価値のあるプラグインは？](https://www.reddit.com/r/DeepSeek/comments/1xakeuy/which_plugins_are_the_best_in_deepseek_harness/) 開発者はさまざまなツールで Agent の能力を拡張し、日々の開発効率を高めたいと考えています。

![image](https://static-docs.nocobase.com/image-b0rtiq.png)

GitHub の [dsh-plugin Topic](https://github.com/topics/dsh-plugin?o=desc&s=stars) を見ていると、注目に値するオープンソースプロジェクトも数多く見つかります。DeepSeek Harness 向けのモバイルクライアントやデスクトップクライアント、AI Agent のメモリ管理・知識検索・マルチ Agent オーケストレーションを提供するツール、ソフトウェア開発・プロダクトデザイン・企業アプリケーション構築のためのプラットフォームなどがあります。

これらのプロジェクトは、AI の能力をより具体的な開発・業務シーンに応用しています。開発者は実際のニーズに応じてツールを選び、既存の開発ワークフローに組み込むことができます。

本記事では、その中から注目したいオープンソースプロジェクト 12 個を選び、製品の位置づけ、主な機能、適した利用シーンを紹介します。自分やチームに合った AI ツールを見つける一助になれば幸いです。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は、AI が業務システムの構築と継続的な改善に参加できる、企業アプリケーション開発向けのオープンソースプラットフォームです。[GitHub](https://github.com/nocobase/nocobase) でぜひご覧ください。

---



## 2. DeepSeek Harness（DSH）とは？

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) は、DeepSeek が公開したオープンソースの Agent Harness です。プラグインを中心としたアーキテクチャを採用し、「Everything is a Plugin（すべてはプラグイン）」を設計思想としています。

![DeepSeek Harness 公式バナー：Everything is a Plugin](https://repository-images.githubusercontent.com/1333065091/05ca062c-0277-415c-90b5-f43277f73436)

DeepSeek Harness を理解するには、まず大規模言語モデルと Agent Harness の関係を知っておくとよいでしょう。

大規模言語モデルは、ユーザーの要求を理解し、推論し、コンテンツを生成します。一方、Agent Harness はモデルがタスクを実行するための実行環境を提供し、ツール呼び出しの編成、コンテキスト管理、外部リソースとのやり取りを担います。

たとえば、AI にコードベースを分析させ、ある機能を修正させるとします。モデルは関連するファイルを取得し、プロジェクト構成を理解し、開発ツールを呼び出し、実行結果に応じて次の操作を決める必要があります。こうした作業はすべて Harness の支えによって成り立ちます。

DeepSeek Harness のプラグイン設計により、開発者はタスクに応じて Agent の能力を拡張できます。新しいツールや知識リソース、インタラクションの方法を追加する場合でも、Agent の実行基盤全体を作り直す必要はありません。

## 3. GitHub dsh-plugin トピックで注目したいオープンソースプロジェクト

以下では、企業アプリケーション開発、Agent インフラ、クライアント、知識管理、情報リサーチ、ビジュアルデザインなど、さまざまな分野のプロジェクトを紹介します。

まずは表で各プロジェクトの主な用途を把握し、気になるツールをさらに詳しく見てください。

| プロジェクト | 主な用途 | 向いている人 | GitHub Stars |
|---|---|---|---:|
| [NocoBase](https://github.com/nocobase/nocobase) | 企業アプリケーションの開発とガバナンス | 企業の IT チーム、開発者 | 25.0k |
| [DSH Go](https://github.com/ccch1mneyyy/dsh-go) | DeepSeek Harness のモバイルクライアント | 開発者、モバイルワークユーザー | 33.7k |
| [DSH Desktop](https://github.com/anywhere-labs/dsh-desktop) | DeepSeek Harness のデスクトップクライアント | AI Agent ユーザー | 37.0k |
| [Next AI Draw.io](https://github.com/DayuanJiang/next-ai-draw-io) | AI による図の生成と編集 | 開発者、プロダクトマネージャー | 37.2k |
| [WeKnora](https://github.com/Tencent/WeKnora) | 企業ナレッジベースと RAG | 企業のナレッジマネジメントチーム | 38.4k |
| [OpenViking](https://github.com/volcengine/OpenViking) | Agent のコンテキスト管理 | AI Agent 開発者 | 43.0k |
| [Hindsight](https://github.com/vectorize-io/hindsight) | Agent の長期記憶 | AI アプリケーション開発者 | 64.0k |
| [Last30Days](https://github.com/mvanhorn/last30days-skill) | 最新情報の検索とリサーチ | 研究者、マーケティングチーム | 76.7k |
| [Ruflo](https://github.com/ruvnet/ruflo) | マルチ Agent のオーケストレーションと連携 | ソフトウェア開発チーム | 82.6k |
| [Archify](https://github.com/tt-a1i/archify) | ソフトウェアアーキテクチャの分析と可視化 | ソフトウェアアーキテクト、開発者 | 101.2k |
| [Open Design](https://github.com/nexu-io/open-design) | AI デザインとプロトタイピング | デザイナー、プロダクトチーム | 110.0k |
| [REA](https://github.com/morluto/rea) | AI 支援のリバースエンジニアリング | ソフトウェアセキュリティ研究者 | 482k |

*注：GitHub Stars は時間とともに変化します。上記は事前調査時点の参考値であり、公開前に一括して更新します。*

### 1. NocoBase

- **GitHub:** [https://github.com/nocobase/nocobase](https://github.com/nocobase/nocobase)
- **Website:** [https://www.nocobase.com/](https://www.nocobase.com/)
- **GitHub Stars:** 25.0k

![NocoBase で構築した CRM アプリの顧客一覧（ステータス、営業担当、次回フォロー日）](https://docs.nocobase.com/assets/core/tutorials/crm/customer-list-en.png)

NocoBase は、AI が業務システムの構築と継続的な改善に参加できる、企業アプリケーション開発向けのオープンソースプラットフォームです。

Coding Agent を活用すれば、開発者は業務要件をすばやく動作するアプリケーションに変えられます。しかし、長年使う業務システムの開発には、データ管理、権限管理、業務プロセス、システム連携、その後の保守も関わってきます。アプリケーションを毎回ゼロから作ると、こうした共通機能を何度も作り直すことになりがちです。

NocoBase は企業アプリケーション向けに共通の開発基盤を提供し、開発標準と Skills によって Coding Agent がその上で業務アプリケーションを構築できるよう導きます。開発者は使い慣れた AI Agent を接続し、実際の業務ニーズに合わせてアプリケーションを開発・拡張できます。

共通機能を再利用しながら、NocoBase はコード開発の柔軟性も保ちます。アプリケーションごとに独自の業務ロジック、画面、インタラクションを持てるため、開発者は固定機能や既定の業務テンプレートに縛られず、実際のニーズに合わせてカスタマイズできます。

![NocoBase のロール編集画面：業務操作とレコード範囲を設定](https://docs.nocobase.com/assets/core/developing-apps/authentication-and-permissions/permissions.png)

**主な機能：**

- **NocoBase Core：** データ、権限、ワークフローと承認、ファイル、操作ログなど、企業アプリケーションの基盤機能を提供し、開発者と Coding Agent が具体的な業務要件に集中できるようにします。
- **AI によるアプリケーション開発支援：** Skills を通じて Coding Agent に開発標準と操作ガイダンスを提供し、アプリケーションの作成、機能拡張、継続的な改善を支えます。
- **NocoBase Studio：** Coding Agent の開発タスクを一元管理し、タスクの追跡、アプリケーションのプレビュー、人による検収と承認、リリース管理に対応します。チームが重要な開発判断に関わり、アプリケーションの提供プロセスを把握できるようにします。

![NocoBase Studio の課題画面：現在のステップ、Agent のメモ、チェック結果](https://static-docs.nocobase.com/studio-en-req-now-20261111-normal-2x.webp)

![NocoBase の注文支払いワークフロー定義：状態遷移とパラメーター設定](https://static-docs.nocobase.com/20261108090920.png)

**適した利用シーン：**

NocoBase は、個人開発者、ソフトウェアベンダー、そして AI を活用して業務システムを構築・管理したい企業チームに適しています。

- **個人・独立開発者：** Coding Agent を活用してアイデアをすばやく動くアプリケーションに変え、基盤機能の開発を減らして、製品のアイデアやユーザーニーズに集中できます。
- **企業の IT・業務チーム：** 自社の業務に合った CRM、購買管理、在庫管理、チケット管理などの社内システムを構築し、統一した開発標準とガバナンスの仕組みで複数アプリケーションの長期運用を支えます。
- **ソフトウェアベンダー・導入チーム：** 再利用可能なアプリケーション基盤をもとに、顧客ごとにカスタマイズした業務システムを構築し、プロジェクトの提供効率を高めます。

### 2. DSH Go

- **GitHub:** [https://github.com/ccch1mneyyy/dsh-go](https://github.com/ccch1mneyyy/dsh-go)
- **Website:** [https://go.dshtui.com/](https://go.dshtui.com/)
- **GitHub Stars:** 33.7k

![スマートフォンとタブレットで DeepSeek Harness を動かす DSH Go](https://raw.githubusercontent.com/ccch1mneyyy/dsh-go/main/docs/assets/hero-en-light.webp)

DSH Go は、DeepSeek Harness 向けのサードパーティ製モバイルクライアントです。Android 端末上で DSH エンジンを直接実行できるほか、パソコンやサーバー上の DSH 環境に接続することもできます。

特長は、2 通りの使い方を提供している点です。スマートフォンを独立した Agent 実行端末として使うことも、スマートフォンからリモートの開発環境とやり取りすることもできます。

すでにパソコンで DeepSeek Harness を使っている開発者にとって、モバイルクライアントは日々の開発作業を補完し、パソコンから離れた後も Agent のタスクを続けやすくします。

**主な機能：**

- **Android でのローカル実行：** 内蔵の Linux 実行環境により、Root 化や Termux の追加インストールなしで Android 端末上で DSH を実行できます。
- **リモート接続：** SSH などでパソコンやサーバー上の DSH 環境に接続できます。
- **モバイル向けインタラクション：** スマートフォンやタブレットに合わせた操作画面を提供し、音声入力、画像入力、ツール呼び出しの承認に対応します。

![DSH Go でスマートフォンとパソコンのチャットを切り替える画面](https://raw.githubusercontent.com/ccch1mneyyy/dsh-go/main/docs/assets/f-remote-en-light.webp)

**適した利用シーン：**

モバイルワークや AI 開発タスクのリモート管理が必要なユーザーに適しています。たとえば、Agent がサーバー上で時間のかかる開発タスクを実行しているとき、開発者はスマートフォンから進捗を確認したり、承認リクエストを処理したり、追加の指示を出したりできます。

### 3. DSH Desktop

- **GitHub:** [https://github.com/anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop)
- **Website:** [https://dshdesktop.cn/](https://dshdesktop.cn/)
- **GitHub Stars:** 37.0k

![DeepSeek Harness ベースのオープンソースデスクトップクライアント DSH Desktop](https://raw.githubusercontent.com/anywhere-labs/dsh-desktop/master/assets/desktop-hero-en.png)

DSH Desktop は、DeepSeek Harness 向けのコミュニティ製オープンソースデスクトップクライアントで、DSH の実行環境、Web UI、プラグインシステムをデスクトップアプリに統合しています。

コマンドラインツールに不慣れなユーザーや、DeepSeek Harness を日常の開発ツールとして使いたいチームにとって、DSH Desktop は一般的なデスクトップソフトに近い使用感を提供します。

デスクトップアプリをインストールするだけで DeepSeek Harness を使えるため、実行環境の手動設定や起動コマンドの管理の手間を減らしつつ、DSH のプラグイン拡張機能を保てます。

**主な機能：**

- **実行環境の統合：** 指定バージョンの DeepSeek Harness をデスクトップアプリに統合し、インストールと起動を簡単にします。
- **クロスプラットフォーム対応：** Windows、macOS、Linux に対応し、ウィンドウ管理、システムトレイ、ターミナルなどのデスクトップ機能を提供します。
- **プラグイン拡張：** DeepSeek Harness のプラグイン機構を通じてクライアントの機能を拡張できます。

![DSH Desktop のチャット画面（英語）](https://raw.githubusercontent.com/anywhere-labs/dsh-desktop/master/assets/desktop-chat-en.png)

**適した利用シーン：**

グラフィカルな画面で DeepSeek Harness を使いたい開発者や、日常の開発・業務で AI Agent と頻繁にやり取りするユーザーに適しています。

DSH Go はモバイルでの利用とリモートインタラクションに重点を置き、DSH Desktop は主にデスクトップでのインストール、実行、操作体験を改善します。

### 4. Next AI Draw.io

- **GitHub:** [https://github.com/DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)
- **Website:** [https://next-ai-drawio.jiang.jp/](https://next-ai-drawio.jiang.jp/)
- **GitHub Stars:** 37.2k

![Next AI Draw.io ギャラリーの図：AWS 上の高可用性 Web アプリ](https://raw.githubusercontent.com/DayuanJiang/next-ai-draw-io/main/public/gallery/aws-ha.svg)

Next AI Draw.io は、大規模言語モデルと Draw.io を統合したオープンソースの作図ツールで、自然言語からフローチャート、システム構成図、シーケンス図などのビジュアルコンテンツを作成できます。

静的な画像を直接生成する AI 描画ツールと比べ、Next AI Draw.io の特長は生成結果の編集可能性を保つことです。ユーザーは Draw.io のキャンバス上でノード、接続関係、レイアウトを調整でき、自然言語で既存の図をさらに修正することもできます。

技術ドキュメントや業務フロー図を頻繁に更新するチームにとって、この操作方法は作図の繰り返しを減らします。

**主な機能：**

- **マルチモーダルな図の生成：** 自然言語、スクリーンショット、スケッチ、コードから構造化された図を生成できます。たとえば、既存のシステム設計スケッチを編集可能な構成図に変換できます。
- **AI による編集支援：** 既存の図に対して修正を依頼でき、手動編集や過去バージョンの復元も可能です。
- **多彩な連携方法：** Web アプリ、デスクトップクライアント、MCP Server を提供し、さまざまな作業環境で利用できます。

![Next AI Draw.io ギャラリーの図：Web ショップの Kubernetes デプロイ](https://raw.githubusercontent.com/DayuanJiang/next-ai-draw-io/main/public/gallery/kubernetes.svg)

**適した利用シーン：**

ソフトウェア開発者、プロダクトマネージャー、テクニカルライターに適しています。たとえば、開発者はシステム設計から構成図を生成でき、プロダクトマネージャーは業務要件をフローチャートに変換し、要件レビューの過程で継続的に調整できます。

### 5. WeKnora

- **GitHub:** [https://github.com/Tencent/WeKnora](https://github.com/Tencent/WeKnora)
- **GitHub Stars:** 38.4k

![WeKnora の主な機能：RAG、Agent、Wiki](https://raw.githubusercontent.com/Tencent/WeKnora/main/docs/images/readme/capabilities-en-light.svg)

WeKnora は、Tencent がオープンソース化した LLM ナレッジマネジメントプラットフォームで、ドキュメント理解、意味検索、RAG（Retrieval-Augmented Generation、検索拡張生成）に基づく知識 Q&A に特化しています。

企業が蓄積してきた製品資料、技術ドキュメント、社内規定などの非構造化情報を、検索可能なナレッジベースとして整理します。ユーザーが質問すると、システムはナレッジベースから関連情報を探し、大規模言語モデルが回答を生成するための参考情報を提供します。

WeKnora は、ドキュメント処理、知識の整理から検索、推論までの複数の段階をカバーしており、AI ナレッジベースを自社で構築・運用したいチームに適しています。

**主な機能：**

- **ドキュメント理解と知識の整理：** 元のドキュメントを解析・処理し、複数ファイルに分散した情報を検索可能な知識リソースに変えます。
- **RAG による知識検索：** 意味検索などの技術を組み合わせて、ユーザーの質問に関連する内容を探し、モデルの回答に知識の根拠を提供します。
- **Agent 推論：** ナレッジベースをもとに、より複雑な情報検索や分析タスクに対応し、複数の資料を組み合わせて答える必要がある質問を処理します。

![WeKnora のアーキテクチャ](https://raw.githubusercontent.com/Tencent/WeKnora/main/docs/images/readme/architecture-en-light.svg)

**適した利用シーン：**

企業の社内ナレッジベース、インテリジェントカスタマーサポート、テクニカルサポートなどのシーンに適しています。

たとえば、ソフトウェア企業のテクニカルサポートチームは、製品マニュアル、よくある質問、社内技術ドキュメントをナレッジベースに登録できます。顧客から問い合わせがあったとき、スタッフは自然言語で関連資料を検索でき、複数のドキュメントを何度も探す時間を減らせます。

### 6. OpenViking

- **GitHub:** [https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- **GitHub Stars:** 43.0k

![OpenViking Studio の Filesystem：記憶とリソースをディレクトリツリーで閲覧](https://raw.githubusercontent.com/volcengine/OpenViking/main/docs/images/studio-filesystem.png)

OpenViking は、Volcano Engine（火山引擎）がオープンソース化した AI Agent のコンテキストデータベースで、複雑なタスクにおける Agent のコンテキスト整理と管理の課題を主に解決します。

実際の利用では、Agent が必要とするコンテキストは、過去の会話、プロジェクトファイル、外部の知識リソース、Skills など、さまざまな場所から集まります。タスクが複雑になるほど、これらの情報をどう整理し、どれが現在のタスクに関連するかを判断するかが、Agent の実行効率に直接影響します。

OpenViking はファイルシステムに似た構造で、異なる種類のコンテキストリソースを統一的な管理体系にまとめ、階層ローディングの仕組みによって、Agent がタスクの必要に応じて段階的に情報を取得できるようにします。

**主な機能：**

- **ファイルシステム型のコンテキスト管理：** ディレクトリ階層でメモリ、リソース、Skills を整理し、異なる種類のコンテキストに統一的なアクセス方法を提供します。
- **3 段階のコンテキストローディング：** コンテンツを L0 サマリー、L1 概要、L2 完全な内容に分け、Agent はまずリソースの基本情報を把握し、必要に応じて詳細を取得できます。
- **メモリとリソースの検索：** Agent が関連する過去情報や知識リソースを探せるようにし、継続的なやり取りの中で新しい記憶を蓄積します。

![OpenViking の README に掲載されたベンチマーク結果](https://raw.githubusercontent.com/volcengine/OpenViking/main/docs/images/benchmark-light.svg)

階層ローディングは OpenViking の特徴的な設計の一つです。まずサマリーと概要を読むことで、Agent は関連リソースを特定してから完全な内容を読み込め、タスクのたびに大量の無関係な情報をモデルに渡すことを避けられます。

**適した利用シーン：**

長期稼働する AI Agent、複雑なコードベースのアシスタント、複数の知識ソースを管理する必要がある AI アプリケーションの開発に適しています。

たとえば、大規模なソフトウェアプロジェクトでは、開発 Agent がコード、開発標準、過去のタスク記録、技術ドキュメントに同時にアクセスする必要があるかもしれません。OpenViking はこれらのリソースに統一的なコンテキスト管理方法を提供し、Agent が現在の開発タスクに必要な情報を取得できるよう支援します。

### 7. Hindsight

- **GitHub:** [https://github.com/vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)
- **GitHub Stars:** 64.0k

![Agent の記憶グラフを表示する Hindsight の UI](https://raw.githubusercontent.com/vectorize-io/hindsight/main/hindsight-docs/static/img/memory-graph.jpg)

Hindsight は、AI Agent の長期記憶に特化したオープンソースシステムで、Agent が過去のやり取りの情報を保存し、後のタスクでその記憶を検索・活用できるようにします。

同じユーザーに継続的にサービスを提供する Agent や、ある仕事に長期間関わる Agent にとって、現在のセッションのコンテキストだけに頼るのには限界があります。ユーザーの好み、過去の決定、完了したタスクは、いずれも後の作業の重要な参考になり得ます。

Hindsight は、記憶の保存、検索、推論をめぐる比較的整った仕組みを設計しています。過去の情報を思い出すだけでなく、Agent は既存の記憶を組み合わせて分析し、現在の問題に対する新しい判断を形成できます。

**主な機能：**

- **Retain：** 過去のやり取りやタスク実行から価値のある情報を抽出・保存し、後のタスクのために記憶を蓄積します。
- **Recall：** 現在の問題に基づいて関連する過去の記憶を検索し、Agent にタスクに関連する背景情報を提供します。
- **Reflect：** 既存の記憶を総合して分析・推論し、過去に得た情報を活用してより複雑な質問に答えます。

![Hindsight の概要：Retain、Recall、Reflect](https://raw.githubusercontent.com/vectorize-io/hindsight/main/hindsight-docs/static/img/hindsight-overview.webp)

OpenViking と比べると、Hindsight の焦点はより絞られています。OpenViking は Agent が必要とするさまざまなコンテキストリソースを管理するのに対し、Hindsight は Agent が長期記憶をどう蓄積し、検索し、活用するかにより注目しています。

**適した利用シーン：**

長期的なパーソナルアシスタント、企業向け AI アシスタント、継続的なやり取りが必要な AI アプリケーションに適しています。

たとえば、企業顧客向けの AI アシスタントは、以前のやり取りで触れた業務要件、顧客の好み、過去の課題を保存できます。後のやり取りで、これらの記憶は Agent が顧客のニーズをより早く理解し、背景を何度も聞き返すことを減らす助けになります。

### 8. Last30Days

- **GitHub:** [https://github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **GitHub Stars:** 76.7k

![公式リポジトリの Last30Days デモ](https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/media/pr-assets/last30days-ad.gif)

Last30Days は、最新情報のリサーチ向けのオープンソース Agent Skill で、指定したテーマについて複数のプラットフォームの情報を検索し、総合的なリサーチ結果として整理できます。

変化の速いテーマ、たとえば最近リリースされた AI ツール、開発者コミュニティで議論されている技術的な課題、ある製品が最近受けたユーザーフィードバックなどの調査に特に適しています。

Last30Days の特長は、コミュニティの議論をリサーチ範囲に含めることです。通常の Web コンテンツに加え、Reddit、X、YouTube、Hacker News などのプラットフォームでのユーザーの議論や実際の使用体験も、情報源として活用できます。

**主な機能：**

- **複数プラットフォームの最新情報リサーチ：** 指定したテーマについて、ソーシャルメディア、開発者コミュニティ、Web の最新コンテンツを収集し、複数のプラットフォームを個別に検索する手間を減らします。
- **情報の絞り込みと総合分析：** 情報の新しさやコミュニティでの反応データを組み合わせて関連情報を絞り込み、複数の情報源の内容をリサーチサマリーに整理します。

*【画像：Last30Days の複数プラットフォームにわたる最新情報の集約結果（公式の英語 UI スクリーンショット）】*

**適した利用シーン：**

市場調査、競合分析、技術選定、ユーザーフィードバック調査、SEO コンテンツのテーマ選定に適しています。

たとえば、新しくリリースされた AI Coding ツールを評価するとき、開発チームは Last30Days でその機能、安定性、使用体験に関する最近の議論を把握し、公式ドキュメントや実際のテストと合わせて判断できます。

一部のプラットフォームへのアクセス可否は、API、アカウント認証、実行環境によって決まります。コミュニティでの議論の多さだけで情報の正確性を判断することはできず、重要な結論は元の資料と照らし合わせて確認する必要があります。

### 9. Ruflo

- **GitHub:** [https://github.com/ruvnet/ruflo](https://github.com/ruvnet/ruflo)
- **GitHub Stars:** 82.6k

![Ruflo の Agent チーム](https://raw.githubusercontent.com/ruvnet/ruflo/main/docs/assets/readme/card-swarm.svg)

Ruflo は、マルチ Agent の連携に向けたオープンソースフレームワークで、Agent のオーケストレーション、タスク調整、メモリ管理、ワークフローの自動化などの機能を提供します。

複数の開発段階にまたがる複雑なタスクでは、Agent ごとに比較的明確な役割を割り当てられます。たとえば、ある Agent が要件を分析してアーキテクチャを設計し、別の Agent がコードを実装し、専用の Agent がテストやコードレビューを担当します。

Ruflo はこれらの Agent が協力して動くための仕組みを提供し、開発者が全体のタスクを中心に複数 Agent の役割分担と実行プロセスを管理できるようにします。

**主な機能：**

- **専門化された Agent：** コーディング、テスト、アーキテクチャ設計、セキュリティチェック、ドキュメント作成など、異なるタスク向けの Agent を提供します。
- **マルチ Agent オーケストレーション：** 異なる組織構造でのタスク割り当てと連携を支援し、複数の Agent が協力して複雑なタスクを完了できるよう調整します。
- **メモリとタスク管理：** タスクの実行状態を管理し、過去のタスク情報を後の作業の参考として活用します。

![Ruflo コンソール：サンプルプロジェクトの概要、Swarm ビュー、ミッション](https://raw.githubusercontent.com/ruvnet/ruflo/main/docs/assets/ruflo-console-tour.gif)

**適した利用シーン：**

ソフトウェア開発に複数の専門 Agent を導入したい技術チームに適しています。

たとえば、新しい業務モジュールを開発するとき、チームはアーキテクチャ設計、コード実装、テストをそれぞれ別の Agent に任せ、開発者が重要な技術方針やコード変更をレビューできます。すべての作業を単一の Agent に任せる場合と比べ、マルチ Agent の連携は役割分担が明確になる一方、タスク間の依存関係や調整コストに注意する必要もあります。

### 10. Archify

- **GitHub:** [https://github.com/tt-a1i/archify](https://github.com/tt-a1i/archify)
- **Website:** [https://archify.si/](https://archify.si/)
- **GitHub Stars:** 101.2k

![Archify のインタラクティブな図](https://raw.githubusercontent.com/tt-a1i/archify/main/docs/assets/archify-readme-hero.png)

Archify は、AI Agent 向けの可視化 Skill で、プロジェクトの計画、コードベース、技術概念をインタラクティブな図や HTML ページに変換できます。

大規模なソフトウェアプロジェクトを保守するとき、開発者はモジュール間の依存関係、データの流れ、あるコード変更が与え得る影響を理解する必要がよくあります。コードと静的な技術ドキュメントだけでは、システム全体を素早く把握するのが難しい場合があります。

Archify はソフトウェアアーキテクチャの分析と可視化を組み合わせ、開発者がコードベースをより直感的に理解できるよう支援します。構成図の生成に加え、モジュールの結合や循環依存などの潜在的なアーキテクチャ問題の発見も支援します。

**主な機能：**

- **コードベースの可視化：** 実際のコードに基づいてシステム構造、モジュール関係、データフローを表示し、開発者がコンポーネント間のつながりを理解できるようにします。
- **アーキテクチャ診断：** モジュールの依存関係と結合を分析し、循環依存や複雑度の高いコード領域の特定を支援します。
- **PR の可視化：** コード変更と影響を受ける可能性のあるモジュールを図で示し、コードレビューの参考にします。

![Archify の Code Analysis（Atlas ビュー）：検出結果とモジュール結合度](https://raw.githubusercontent.com/tt-a1i/archify/main/docs/assets/code-analysis-views/atlas.png)

**適した利用シーン：**

複雑なコードベースを保守するソフトウェア開発チームやアーキテクトに適しています。

たとえば、新しいメンバーが大規模プロジェクトを引き継ぐとき、可視化された構成図で主要モジュール間の関係を理解できます。コードレビューのときには、PR の可視化で今回の変更が影響し得るシステムコンポーネントを把握できます。

主なニーズがフローチャートの作成・編集であれば、Next AI Draw.io が柔軟な作図体験を提供します。コードベースの理解、アーキテクチャ診断、コード変更の分析を重視する場合は、Archify がより的を絞った機能を提供します。

### 11. Open Design

- **GitHub:** [https://github.com/nexu-io/open-design](https://github.com/nexu-io/open-design)
- **Website:** [https://open-design.ai/](https://open-design.ai/)
- **GitHub Stars:** 110.0k

![Open Design のホームワークスペース](https://raw.githubusercontent.com/nexu-io/open-design/main/docs/screenshots/product-tour/home-workspace-2026-09-30-220844.png)

Open Design は、Local-first（ローカルファースト）で設計されたオープンソースの AI デザインプラットフォームで、ユーザーが AI Agent と共同で Web ページ、アプリ画面、製品プロトタイプ、プレゼンテーションなどのデザインタスクを進められます。

ユーザーは自然言語で製品要件を説明し、ビジュアルなワークスペースで生成結果を確認し、実際のニーズに合わせてデザインをさらに調整できます。

Open Design は `DESIGN.md` によるデザイン標準の管理にも対応し、色、フォント、デザインスタイルなどについて Agent に参考情報を提供します。複数のページを継続的にデザインするチームや、既存の製品画面を維持するチームにとって特に有用で、デザインタスク間のスタイルのばらつきを減らせます。

**主な機能：**

- **AI プロトタイピング：** 要件から Web ページ、モバイルアプリ、デスクトップアプリ、Dashboard などのデザインを生成し、製品アイデアの素早い検証を支援します。
- **デザイン標準の管理：** `DESIGN.md` で Agent に統一したデザインガイドを提供し、生成内容が既存製品のデザインスタイルに合いやすくします。
- **編集可能なデザイン成果物：** 生成したプロトタイプやページをさらに修正し、デザインの過程で内容やインタラクションを継続的に調整できます。

![Open Design スタジオのプロトタイプ](https://raw.githubusercontent.com/nexu-io/open-design/main/docs/screenshots/product-tour/studio-prototype-2026.webp)

**適した利用シーン：**

プロダクトマネージャー、デザイナー、製品案を素早く検証したい開発チームに適しています。

たとえば、新しい企業向け管理システムを本格開発する前に、プロダクトマネージャーは Open Design でデータ一覧、詳細ページ、統計ダッシュボードを含む製品プロトタイプを生成し、業務担当者とページレイアウトやインタラクション要件を確認してから、開発に進めます。

### 12. REA

- **GitHub:** [https://github.com/morluto/rea](https://github.com/morluto/rea)
- **Website:** [https://rea.tools/](https://rea.tools/)
- **GitHub Stars:** 482k

![ネイティブバイナリを調べる際に Hopper 内で分析ブリッジを起動する REA](https://raw.githubusercontent.com/morluto/rea/main/docs/assets/rea-hopper-analysis.png)

REA（Reverse Engineer Anything）は、AI Agent 向けのオープンソースのリバースエンジニアリングツールで、MCP（Model Context Protocol、モデルコンテキストプロトコル）を通じて Agent にプログラム分析能力を提供します。

リバースエンジニアリングでは通常、コンパイル済みプログラム、実行時の動作、内部構造の分析が必要で、研究者は複数の専門ツールを組み合わせて情報を集め、ソフトウェアの実装方法を理解します。

REA は関連する分析能力を Agent が呼び出せるツールインターフェースとしてまとめ、AI Agent がプログラム分析、情報整理、研究結果の解釈などに参加できるようにします。

その価値は、専門的なリバースエンジニアリングツールと AI Agent の連携方法を提供し、研究者の反復的な分析作業の一部を減らすことにあります。具体的な分析結論は、専門知識と元の証拠に照らして検証する必要があります。

**主な機能：**

- **バイナリ分析：** コンパイル済みプログラムの内部構造や関連するコード情報の理解を支援します。
- **実行時分析：** プログラム実行中の動作情報を取得し、機能や実行ロジックの理解の参考にします。
- **MCP 連携：** 関連する分析ツールを MCP 対応の AI Agent に提供し、研究中の呼び出しと整理を容易にします。

![REA の調査フロー：Agent が質問し、REA が検査・追跡し、Agent が結果を読む](https://raw.githubusercontent.com/morluto/rea/main/website/public/assets/figures/rea-investigation-flow.svg)

**適した利用シーン：**

ソフトウェアセキュリティ研究者、リバースエンジニア、自社製またはレガシーシステムの分析が必要な技術チームに適しています。

たとえば、企業が完全な技術ドキュメントのない旧システムを保守する場合、適切な許可を得たうえで分析ツールを活用し、プログラムの動作を理解して、保守や今後の改修の参考にできます。

## 4. まとめ

AI Agent の能力が高まるにつれ、オープンなアーキテクチャ、豊富なツールエコシステム、開発者同士の協力も、AI アプリケーションの発展を促す重要な力になっていきます。開発者は自分のニーズに合わせてさまざまなツールを組み合わせ、自分やチームに合った AI 開発ワークフローを少しずつ形成できます。

個人開発者にとっても企業チームにとっても、本当に重要なのは、これらのオープンソースツールを活用して実際の問題を解決し、開発コストを下げ、長く使えて継続的に改善できるアプリケーションを生み出すことです。

AI 開発のさらなる可能性を探求しているなら、[GitHub dsh-plugin Topic](https://github.com/topics/dsh-plugin?o=desc&s=stars) をぜひフォローして、価値あるオープンソースプロジェクトを見つけてください。

**この記事がお役に立てば幸いです。AI Agent やオープンソースの開発ツールに関心のある友人にもぜひ共有してください。**
