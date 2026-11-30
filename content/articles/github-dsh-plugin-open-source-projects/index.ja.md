## 1. はじめに

DeepSeek の進化に伴い、日々の開発業務に活用する開発者が増えています。DeepSeek Harness（DSH）のプラグインベースのアーキテクチャには幅広い拡張性があり、オープンソースコミュニティからも、さまざまな開発ニーズに応える実用的なツールが登場しています。

Reddit の r/DeepSeek コミュニティでは、[DeepSeek Harness でおすすめのプラグインは？](https://www.reddit.com/r/DeepSeek/comments/1xakeuy/which_plugins_are_the_best_in_deepseek_harness/) といった議論がよく見られます。開発者はさまざまなツールで Agent の機能を拡張し、日々の開発を効率化したいと考えています。

![画像](https://static-docs.nocobase.com/image-b0rtiq.png)

GitHub の [dsh-plugin Topic](https://github.com/topics/dsh-plugin?o=desc&s=stars) を調べると、注目すべきオープンソースプロジェクトが数多く見つかりました。DeepSeek Harness 向けのモバイル・デスクトップクライアントに加え、AI Agent のメモリ管理、知識検索、マルチ Agent オーケストレーションを支援するツールや、ソフトウェア開発、製品デザイン、企業向けアプリケーション開発のプラットフォームもあります。

これらのプロジェクトは、AI の機能をより具体的な開発や業務の場面で活用できるようにするものです。開発者は実際のニーズに合うツールを選び、既存の開発ワークフローに組み込むことができます。

本記事では、その中から注目すべき 12 のオープンソースプロジェクトを選び、各ツールの位置づけ、主な機能、活用シーンを紹介します。個人やチームに合った AI ツールを探す際の参考にしてください。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---

## 2. DeepSeek Harness（DSH）とは？

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) は、DeepSeek が公開したオープンソースの Agent Harness です。「Everything is a Plugin（すべてはプラグイン）」という設計思想のもと、プラグインを中心としたアーキテクチャを採用しています。

![DeepSeek Harness 公式バナー：Everything is a Plugin](https://repository-images.githubusercontent.com/1333065091/05ca062c-0277-415c-90b5-f43277f73436)

DeepSeek Harness を理解するには、まず大規模言語モデルと Agent Harness の関係を押さえておくとよいでしょう。

大規模言語モデルはユーザーの要望を理解し、推論やコンテンツ生成を行います。一方、Agent Harness はモデルがタスクを実行するための環境を提供し、ツール呼び出し、コンテキスト管理、外部リソースとのやり取りを担います。

たとえば、AI にコードベースを分析して特定の機能を修正するよう依頼すると、モデルは関連ファイルを取得し、プロジェクトの構造を理解し、開発ツールを呼び出して、その結果に基づいて次の操作を判断する必要があります。こうした作業には Harness の支援が必要です。

DeepSeek Harness のプラグイン設計により、開発者は Agent の実行基盤全体を作り直すことなく、タスクに応じて新しいツール、知識リソース、操作方法などを追加できます。

## 3. GitHub の dsh-plugin トピックで注目のオープンソースプロジェクト

以下のプロジェクトは、企業向けアプリケーション開発、Agent 基盤、クライアント、知識管理、情報調査、ビジュアルデザインなど、幅広い分野をカバーしています。

まずは次の表で各プロジェクトの主な用途を確認し、興味のあるツールを詳しく見ていきましょう。


| プロジェクト                                                      | 主な用途                                  | 対象ユーザー                     | GitHub Stars |
| ----------------------------------------------------------------- | ----------------------------------------- | -------------------------------- | -----------: |
| [NocoBase](https://github.com/nocobase/nocobase)                  | 企業向けアプリケーション開発とガバナンス  | 企業 IT チーム、開発者           |        25.0k |
| [DSH Go](https://github.com/ccch1mneyyy/dsh-go)                   | DeepSeek Harness モバイルクライアント     | 開発者、モバイルワーカー         |        33.7k |
| [DSH Desktop](https://github.com/anywhere-labs/dsh-desktop)       | DeepSeek Harness デスクトップクライアント | AI Agent ユーザー                |        37.0k |
| [Next AI Draw.io](https://github.com/DayuanJiang/next-ai-draw-io) | AI による図の生成・編集                   | 開発者、プロダクトマネージャー   |        37.2k |
| [WeKnora](https://github.com/Tencent/WeKnora)                     | 企業向けナレッジベースと RAG              | 企業の知識管理チーム             |        38.4k |
| [OpenViking](https://github.com/volcengine/OpenViking)            | Agent のコンテキスト管理                  | AI Agent 開発者                  |        43.0k |
| [Hindsight](https://github.com/vectorize-io/hindsight)            | Agent の長期記憶                          | AI アプリケーション開発者        |        64.0k |
| [Last30Days](https://github.com/mvanhorn/last30days-skill)        | 直近の情報検索と調査                      | 研究者、マーケティングチーム     |        76.7k |
| [Ruflo](https://github.com/ruvnet/ruflo)                          | マルチ Agent オーケストレーションと協調   | ソフトウェア開発チーム           |        82.6k |
| [Archify](https://github.com/tt-a1i/archify)                      | ソフトウェアアーキテクチャ分析と可視化    | ソフトウェアアーキテクト、開発者 |       101.2k |
| [Open Design](https://github.com/nexu-io/open-design)             | AI デザインとプロトタイプ開発             | デザイナー、プロダクトチーム     |       110.0k |
| [REA](https://github.com/morluto/rea)                             | AI によるリバースエンジニアリング支援     | ソフトウェアセキュリティ研究者   |         482k |


### 1. NocoBase

- **GitHub:** [https://github.com/nocobase/nocobase](https://github.com/nocobase/nocobase)
- **Website:** [https://www.nocobase.com/](https://www.nocobase.com/)
- **GitHub Stars:** 25.0k

![NocoBase のロール編集画面：業務操作とデータ範囲の権限設定](https://docs.nocobase.com/assets/core/developing-apps/authentication-and-permissions/permissions.png)

NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。

Coding Agent を活用すれば、業務要件を短時間で動作するアプリケーションへと変換できます。ただし、長期的に利用する業務システムでは、データ管理、アクセス権限、業務プロセス、システム連携、継続的な保守も必要です。アプリケーションを毎回ゼロから開発すると、こうした共通機能を繰り返し実装することになりがちです。

NocoBase は企業向けアプリケーションの共通開発基盤を提供し、開発規約や Skills を通じて、その基盤上で Coding Agent が業務アプリケーションを構築できるようにします。開発者は普段使っている AI Agent を接続し、実際の業務要件に応じてアプリケーションの開発や機能拡張を行えます。

基盤機能を再利用しながらも、NocoBase はコードによる開発の柔軟性を維持しています。アプリケーションごとに独自の業務ロジック、画面、操作方法を持たせることができ、固定機能や既定の業務テンプレートに縛られず、必要に応じてカスタマイズできます。

**主な機能：**

- **NocoBase Core：** データ、権限、ワークフローと承認、ファイル、操作ログなどの企業向けアプリケーションの基盤機能を提供し、開発者と Coding Agent が具体的な業務要件に集中できるようにします。
  ![NocoBase の注文支払いワークフロー定義：状態とパラメーターの設定](https://static-docs.nocobase.com/20261108090920.png)
- **AI によるアプリケーション開発支援：** Skills を通じて Coding Agent に開発規約や操作ガイドを提供し、アプリケーションの作成、機能拡張、継続的な改善を支援します。
- **NocoBase Studio：** Coding Agent の開発タスクを一元的に管理し、タスクの進捗確認、アプリケーションのプレビュー、人による受け入れ確認と承認、リリース管理を支援します。チームは重要な開発判断に参加し、アプリケーションの提供プロセスを把握できます。
  ![NocoBase Studio のタスク詳細：現在のステップ、Agent の説明、チェック項目](https://static-docs.nocobase.com/studio-en-req-now-20261111-normal-2x.webp)

**活用シーン：**

NocoBase は、個人開発者、ソフトウェアサービス事業者、AI を活用して業務システムを構築・管理したい企業チームに適しています。

- **個人・独立開発者：** Coding Agent を使ってアイデアを短時間で動作するアプリケーションにし、基盤機能の開発工数を減らして、製品のアイデアやユーザーニーズに集中できます。
- **企業の IT 部門・業務部門：** 自社の業務要件に合った CRM、購買管理、在庫管理、チケット管理などの社内システムを構築し、共通の開発規約とガバナンスの仕組みで複数のアプリケーションを長期的に保守できます。
- **ソフトウェアサービス事業者・導入チーム：** 再利用可能なアプリケーション基盤上で顧客ごとの業務システムを構築し、プロジェクトの提供効率を高められます。

### 2. DSH Go

- **GitHub:** [ccch1mneyyy/dsh-go](https://github.com/ccch1mneyyy/dsh-go)
- **Website:** https://go.dshtui.com/
- **GitHub Stars:** 33.7k

![スマートフォンとタブレットで DeepSeek Harness を実行する DSH Go](https://raw.githubusercontent.com/ccch1mneyyy/dsh-go/main/docs/assets/hero-en-light.webp)

DSH Go は DeepSeek Harness 向けのサードパーティ製モバイルクライアントです。Android 端末上で DSH エンジンを直接実行できるほか、PC やサーバー上の DSH 環境にも接続できます。

特徴は、2 通りの使い方ができることです。スマートフォンを独立した Agent 実行端末として利用することも、スマートフォンからリモートの開発環境を操作することもできます。

すでに PC で DeepSeek Harness を使っている開発者にとって、モバイルクライアントは日常の開発を補助する手段となり、PC から離れている間も Agent のタスクを継続して扱えます。

**主な機能：**

- **Android でのローカル実行：** Linux 実行環境を内蔵し、root 化や Termux の追加インストールなしで Android 上の DSH を実行できます。
- **リモート接続：** SSH などを通じて PC やサーバーの DSH 環境へ接続できます。
- **モバイル操作：** スマートフォンやタブレット向けの UI を備え、音声入力、画像入力、ツール呼び出しの承認に対応します。

![DSH Go でモバイルと PC の会話を切り替える](https://raw.githubusercontent.com/ccch1mneyyy/dsh-go/main/docs/assets/f-remote-en-light.webp)

**活用シーン：**

外出先で作業したいユーザーや、AI 開発タスクをリモート管理したいユーザーに適しています。たとえば、Agent がサーバー上で時間のかかる開発タスクを実行している間に、開発者はスマートフォンで進捗を確認し、承認リクエストに対応したり、追加の指示を出したりできます。

### 3. DSH Desktop

- **GitHub:** [anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop)
- **Website:** https://dshdesktop.cn/
- **GitHub Stars:** 37.0k

![DSH Desktop：DeepSeek Harness ベースのオープンソースデスクトップクライアント](https://raw.githubusercontent.com/anywhere-labs/dsh-desktop/master/assets/desktop-hero-en.png)

DSH Desktop は DeepSeek Harness 向けのコミュニティ主導のオープンソースデスクトップクライアントです。DSH の実行環境、Web UI、プラグインシステムをデスクトップアプリケーションに統合しています。

コマンドラインツールに慣れていないユーザーや、DeepSeek Harness を日常的な開発ツールとして使いたいチームに、一般的なデスクトップソフトウェアに近い操作体験を提供します。

デスクトップアプリケーションをインストールすることで、実行環境の手動設定や起動コマンドの管理を減らしながら、DSH のプラグインによる拡張性も維持できます。

**主な機能：**

- **統合された実行環境：** 指定バージョンの DeepSeek Harness をデスクトップアプリケーションに組み込み、インストールと起動を簡素化します。
- **クロスプラットフォーム対応：** Windows、macOS、Linux に対応し、ウィンドウ管理、システムトレイ、ターミナルなどのデスクトップ機能を提供します。
- **プラグインによる拡張：** DeepSeek Harness のプラグイン機構を通じてクライアントの機能を拡張できます。

**活用シーン：**

グラフィカルな画面で DeepSeek Harness を使いたい開発者や、日々の開発・業務で AI Agent と頻繁にやり取りするユーザーに適しています。

DSH Go はモバイル利用とリモート操作に重点を置き、DSH Desktop は主にデスクトップでのインストール、実行、操作体験を改善します。

### 4. Next AI Draw.io

- **GitHub:** [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)
- **Website:** https://next-ai-drawio.jiang.jp/
- **GitHub Stars:** 37.2k

![Next AI Draw.io 公式ギャラリー：AWS の高可用性 Web アプリケーション構成図](https://raw.githubusercontent.com/DayuanJiang/next-ai-draw-io/main/public/gallery/aws-ha.svg)

Next AI Draw.io は、大規模言語モデルと Draw.io を統合したオープンソースの作図ツールです。自然言語を使ってフローチャート、システム構成図、シーケンス図などを作成できます。

静止画像を直接生成する AI 作画ツールとは異なり、Next AI Draw.io で生成した図は編集可能です。Draw.io のキャンバス上でノード、接続関係、レイアウトを調整したり、自然言語で既存の図を修正したりできます。

技術文書や業務フロー図を頻繁に更新するチームにとって、この操作方法は繰り返し作図する手間を減らすのに役立ちます。

**主な機能：**

- **マルチモーダルな図の生成：** 自然言語、スクリーンショット、スケッチ、コードから構造化された図を生成します。たとえば既存のシステム設計スケッチを編集可能な構成図に変換できます。
- **AI による編集支援：** 既存の図に対して修正を指示でき、手動編集や履歴からの復元も可能です。
- **複数の連携方法：** Web アプリケーション、デスクトップクライアント、MCP Server を提供し、さまざまな開発環境で利用できます。

**活用シーン：**

ソフトウェア開発者、プロダクトマネージャー、技術文書の作成担当者に適しています。たとえば、開発者はシステム設計から構成図を生成でき、プロダクトマネージャーは業務要件をフローチャートに変換して、その後の要件レビューで継続的に調整できます。

### 5. WeKnora

- **GitHub:** [Tencent/WeKnora](https://github.com/Tencent/WeKnora)
- **GitHub Stars:** 38.4k

![WeKnora の機能概要：RAG、Agent、Wiki](https://raw.githubusercontent.com/Tencent/WeKnora/main/docs/images/readme/capabilities-en-light.svg)

WeKnora は Tencent が公開したオープンソースの LLM 知識管理プラットフォームです。文書理解、セマンティック検索、RAG（Retrieval-Augmented Generation、検索拡張生成）による知識ベースの質問応答に特化しています。

企業に蓄積された製品資料、技術文書、社内規程などの非構造化情報を検索可能なナレッジベースに整理します。ユーザーが質問すると、関連情報を検索し、大規模言語モデルが回答を生成するための参考資料を提供します。

WeKnora は文書処理、知識の整理、検索、推論まで複数の工程をカバーしており、独自の AI ナレッジベースを構築・運用したいチームに適しています。

**主な機能：**

- **文書理解と知識の整理：** 元の文書を解析・処理し、複数のファイルに分散した情報を検索可能な知識リソースに変換します。
- **RAG による知識検索：** セマンティック検索などを用いて質問に関連する内容を探し、モデルの回答に根拠となる知識を提供します。
- **Agent による推論：** ナレッジベースを活用した複雑な情報検索・分析や、複数の資料を総合する必要がある質問に対応します。

![WeKnora のアーキテクチャ図](https://raw.githubusercontent.com/Tencent/WeKnora/main/docs/images/readme/architecture-en-light.svg)

**活用シーン：**

企業内ナレッジベース、AI カスタマーサポート、技術サポートなどに適しています。

たとえばソフトウェア企業の技術サポートチームは、製品マニュアル、FAQ、社内技術文書をナレッジベースに登録できます。顧客から問い合わせがあった際、担当者は自然言語で関連資料を検索でき、複数の文書を繰り返し探す時間を減らせます。

### 6. OpenViking

- **GitHub:** [volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- **GitHub Stars:** 43.0k

![OpenViking Studio Filesystem：ディレクトリツリーでメモリとリソースを閲覧](https://raw.githubusercontent.com/volcengine/OpenViking/main/docs/images/studio-filesystem.png)

OpenViking は Volcano Engine（火山引擎）が公開したオープンソースの AI Agent 向けコンテキストデータベースです。主に複雑なタスクにおける Agent のコンテキスト整理と管理を支援します。

実際の利用では、Agent が必要とするコンテキストは過去の会話、プロジェクトファイル、外部の知識リソース、Skills など、複数の場所に分散しています。タスクが複雑になるほど、情報をどう整理し、現在のタスクに関連する内容をどう判断するかが、Agent の実行効率に直接影響します。

OpenViking はファイルシステムに似た構造を採用し、異なる種類のコンテキストリソースを一元管理します。階層的な読み込みにより、Agent はタスクに応じて必要な情報を段階的に取得できます。

**主な機能：**

- **ファイルシステム型のコンテキスト管理：** ディレクトリ階層でメモリ、リソース、Skills を整理し、異なる種類のコンテキストへの統一的なアクセス方法を提供します。
- **3 段階のコンテキスト読み込み：** 内容を L0 の要約、L1 の概要、L2 の全文に分けます。Agent はまずリソースの基本情報を確認し、必要に応じて詳細を取得できます。
- **メモリとリソースの検索：** 関連する過去の情報や知識リソースを検索し、継続的なやり取りの中で新しいメモリを蓄積できます。

![OpenViking README 掲載のベンチマーク結果（公式データ、本記事での実測ではない）](https://raw.githubusercontent.com/volcengine/OpenViking/main/docs/images/benchmark-light.svg)

階層的な読み込みは OpenViking の特徴的な設計です。Agent は要約と概要を先に読み、関連リソースを特定してから全文を取得できるため、タスクごとに大量の無関係な情報をモデルに渡すことを避けられます。

**活用シーン：**

長期間稼働する AI Agent、複雑なコードベースを扱うアシスタント、複数の知識ソースを管理する必要がある AI アプリケーションの開発に適しています。

たとえば大規模なソフトウェアプロジェクトでは、開発 Agent がコード、開発規約、過去のタスク記録、技術文書を同時に参照することがあります。OpenViking はこれらのリソースを統一的にコンテキストとして管理し、現在の開発タスクに必要な情報の取得を支援します。

### 7. Hindsight

- **GitHub:** [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)
- **GitHub Stars:** 64.0k

![Hindsight の Agent メモリグラフ](https://raw.githubusercontent.com/vectorize-io/hindsight/main/hindsight-docs/static/img/memory-graph.jpg)

Hindsight は AI Agent の長期記憶に特化したオープンソースシステムです。過去のやり取りに含まれる情報を保存し、後続のタスクで検索・活用できるようにします。

同じユーザーを継続的に支援したり、長期的な業務に関わったりする Agent では、現在の会話のコンテキストだけに頼ることには限界があります。ユーザーの好み、過去の判断、完了済みのタスクも、今後の作業で重要な参考情報になり得ます。

Hindsight はメモリの保存、検索、推論に関する一連の仕組みを備えています。過去の情報を取り出すだけでなく、既存のメモリを分析して現在の問いに対する新たな判断を導くこともできます。

**主な機能：**

- **Retain：** 過去のやり取りやタスク実行から有用な情報を抽出・保存し、後続のタスクに向けてメモリを蓄積します。
- **Recall：** 現在の問いに応じて関連する過去のメモリを検索し、タスクに必要な背景情報を Agent に提供します。
- **Reflect：** 既存のメモリを総合して分析・推論し、過去に得た情報を用いてより複雑な問いに回答します。

OpenViking と比較すると、Hindsight は対象をより絞っています。OpenViking は Agent が必要とする各種コンテキストリソースを管理し、Hindsight は長期記憶をどのように蓄積・検索・活用するかに重点を置いています。

**活用シーン：**

長期利用のパーソナルアシスタント、企業向け AI アシスタント、継続的なやり取りを必要とする AI アプリケーションに適しています。

たとえば法人顧客向けの AI アシスタントは、過去のやり取りに含まれる業務要件、顧客の好み、以前の問題を保存できます。その後のやり取りでは、こうしたメモリによって顧客の要望をより早く理解し、背景情報を繰り返し尋ねる必要を減らせます。

### 8. Last30Days

- **GitHub:** [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **GitHub Stars:** 76.7k

![Last30Days 公式リポジトリのデモ](https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/media/pr-assets/last30days-ad.gif)

Last30Days は直近の情報調査に特化したオープンソースの Agent Skill です。指定したテーマについて複数のプラットフォームから情報を検索し、総合的な調査結果にまとめます。

最近公開された AI ツール、開発者コミュニティで議論されている技術課題、特定製品への最近のユーザーフィードバックなど、変化の速いテーマの調査に特に適しています。

Last30Days の特徴は、コミュニティでの議論も調査対象に含めることです。一般的な Web コンテンツに加え、Reddit、X、YouTube、Hacker News などでのユーザーの議論や実際の利用経験も情報源として活用できます。

**主な機能：**

- **複数プラットフォームの最新情報調査：** 指定したテーマについてソーシャルメディア、開発者コミュニティ、Web ページから直近の情報を収集し、それぞれのプラットフォームで個別に検索する手間を減らします。
- **情報の選別と総合分析：** 情報の新しさやコミュニティでの反応をもとに関連情報を選別し、複数の情報源の内容を調査概要にまとめます。

*【画像挿入予定：Last30Days の複数プラットフォームの直近情報をまとめた結果（公式英語 UI のスクリーンショット）】*

**活用シーン：**

市場調査、競合分析、技術選定、ユーザーフィードバック調査、SEO コンテンツの企画に適しています。

たとえば新しく公開された AI Coding ツールを評価する場合、開発チームは Last30Days で機能、安定性、使用感に関する最近の議論を確認し、公式ドキュメントや実際のテストと合わせて判断できます。

一部のプラットフォームで情報を取得できるかどうかは、API、アカウントの認可、実行環境に依存します。コミュニティでの注目度がそのまま情報の正確性を示すわけではないため、重要な結論は一次資料で確認する必要があります。

### 9. Ruflo

- **GitHub:** [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
- **GitHub Stars:** 82.6k

![Ruflo の Agent チーム](https://raw.githubusercontent.com/ruvnet/ruflo/main/docs/assets/readme/card-swarm.svg)

Ruflo はマルチ Agent 協調のためのオープンソースフレームワークです。Agent のオーケストレーション、タスク調整、メモリ管理、自動化ワークフローなどを提供します。

複数の開発工程にまたがる複雑なタスクでは、Agent ごとに比較的明確な役割を割り当てられます。たとえばある Agent が要件分析とアーキテクチャ設計、別の Agent がコード実装を担当し、専門の Agent がテストやコードレビューを行うといった構成です。

Ruflo はこうした Agent が協調して作業する仕組みを提供し、開発者がタスク全体を軸に複数の Agent の役割分担や実行プロセスを管理できるようにします。

**主な機能：**

- **専門 Agent：** コーディング、テスト、アーキテクチャ設計、セキュリティチェック、文書作成など、異なるタスクに対応する Agent を提供します。
- **マルチ Agent オーケストレーション：** 異なる組織構造でのタスク割り当てと協調を支援し、複数の Agent が複雑なタスクを共同で完了できるようにします。
- **メモリとタスク管理：** タスクの実行状態を管理し、過去のタスク情報を後続の作業に活用します。

![Ruflo コンソール：サンプルプロジェクトの概要、Swarm ビュー、タスク](https://raw.githubusercontent.com/ruvnet/ruflo/main/docs/assets/ruflo-console-tour.gif)

**活用シーン：**

ソフトウェア開発に複数の専門 Agent を取り入れたい技術チームに適しています。

たとえば新しい業務モジュールを開発する際、チームはアーキテクチャ設計、コード実装、テストを別々の Agent に割り当て、開発者が重要な技術判断やコード変更をレビューできます。すべての作業を単一の Agent に任せる場合と比べ、役割分担が明確になる一方、タスク間の依存関係や調整コストにも注意する必要があります。

### 10. Archify

- **GitHub:** [tt-a1i/archify](https://github.com/tt-a1i/archify)
- **Website:** https://archify.si/
- **GitHub Stars:** 101.2k

![Archify のインタラクティブな図](https://raw.githubusercontent.com/tt-a1i/archify/main/docs/assets/archify-readme-hero.png)

Archify は AI Agent 向けの可視化 Skill です。プロジェクトの計画、コードベース、技術的な概念をインタラクティブな図や HTML ページに変換できます。

大規模なソフトウェアプロジェクトを保守する際、開発者はモジュール間の依存関係、データフロー、コード変更の影響を理解する必要があります。コードと静的な技術文書だけでは、システム全体を短時間で把握するのが難しいこともあります。

Archify はソフトウェアアーキテクチャ分析と可視化を組み合わせ、コードベースを直感的に理解できるよう支援します。構成図の生成に加え、モジュール間の結合や循環依存などの潜在的なアーキテクチャ上の問題を見つけるのにも役立ちます。

**主な機能：**

- **コードベースの可視化：** 実際のコードに基づいてシステム構造、モジュール間の関係、データフローを表示し、コンポーネント同士のつながりを理解できるようにします。
- **アーキテクチャ診断：** モジュールの依存関係や結合を分析し、循環依存や複雑度の高いコード領域の特定を支援します。
- **PR の可視化：** コード変更と影響を受ける可能性があるモジュールを図で表示し、コードレビューの参考情報を提供します。

![Archify Code Analysis Atlas ビュー：分析結果とモジュール間の結合](https://raw.githubusercontent.com/tt-a1i/archify/main/docs/assets/code-analysis-views/atlas.png)

**活用シーン：**

複雑なコードベースを保守するソフトウェア開発チームやアーキテクトに適しています。

たとえば新しいメンバーが大規模なプロジェクトを引き継ぐ際、可視化された構成図で主要モジュールの関係を理解できます。コードレビュー時には、PR の可視化によって変更の影響を受ける可能性があるコンポーネントも把握できます。

主な目的がフローチャートの作成・編集であれば、Next AI Draw.io が柔軟な編集環境を提供します。コードベースの理解、アーキテクチャ診断、コード変更の分析を重視するなら、Archify の機能がより適しています。

### 11. Open Design

- **GitHub:** [nexu-io/open-design](https://github.com/nexu-io/open-design)
- **Website:** https://open-design.ai/
- **GitHub Stars:** 110.0k

![Open Design のホームワークスペース](https://raw.githubusercontent.com/nexu-io/open-design/main/docs/screenshots/product-tour/home-workspace-2026-09-30-220844.png)

Open Design は Local-first（ローカルファースト）の設計を採用したオープンソースの AI デザインプラットフォームです。ユーザーと AI Agent が協力して Web ページ、アプリケーション UI、製品プロトタイプ、プレゼンテーションなどをデザインできます。

ユーザーは自然言語で製品要件を説明し、ビジュアルワークスペースで生成結果を確認して、実際のニーズに合わせてデザインを調整できます。

Open Design は `DESIGN.md` によるデザイン規約の管理にも対応し、色、フォント、デザインスタイルなどの参考情報を Agent に提供します。複数のページを継続的にデザインしたり、既存製品の UI を保守したりするチームにとって特に有用で、タスクごとのデザインのばらつきを抑えられます。

**主な機能：**

- **AI によるプロトタイプ設計：** 要件に応じて Web ページ、モバイルアプリ、デスクトップアプリ、ダッシュボードなどをデザインし、製品アイデアの迅速な検証を支援します。
- **デザイン規約の管理：** `DESIGN.md` を通じて Agent に共通のデザイン指針を提供し、生成内容を既存製品のデザインスタイルに合わせやすくします。
- **編集可能なデザイン成果物：** 生成されたプロトタイプやページをさらに修正でき、デザインの過程で内容や操作方法を継続的に調整できます。

![Open Design Studio の製品プロトタイプ](https://raw.githubusercontent.com/nexu-io/open-design/main/docs/screenshots/product-tour/studio-prototype-2026.webp)

**活用シーン：**

プロダクトマネージャー、デザイナー、製品案を迅速に検証したい開発チームに適しています。

たとえば新しい企業向け管理システムを本格的に開発する前に、プロダクトマネージャーは Open Design でデータ一覧、詳細ページ、分析ダッシュボードを含むプロトタイプを生成し、業務担当者とレイアウトや操作要件を確認したうえで開発に進めます。

### 12. REA

- **GitHub:** [morluto/rea](https://github.com/morluto/rea)
- **Website:** https://rea.tools/
- **GitHub Stars:** 482k

![REA が Hopper で分析ブリッジを起動しネイティブバイナリを調査](https://raw.githubusercontent.com/morluto/rea/main/docs/assets/rea-hopper-analysis.png)

REA（Reverse Engineer Anything）は AI Agent 向けのオープンソースのリバースエンジニアリングツールです。MCP（Model Context Protocol、モデルコンテキストプロトコル）を通じて、Agent にプログラム分析機能を提供します。

リバースエンジニアリングでは通常、コンパイル済みプログラム、実行時の挙動、内部構造を分析します。研究者は複数の専門ツールを組み合わせて情報を取得し、分析結果をもとにソフトウェアの実装方法を理解する必要があります。

REA は関連する分析機能を Agent が呼び出せるツールインターフェースにまとめ、AI Agent がプログラム分析、情報整理、調査結果の解釈などに関われるようにします。

専門的なリバースエンジニアリングツールと AI Agent を連携させ、一部の繰り返し分析作業を減らせる点に価値があります。具体的な分析結果は、専門知識と元の証拠に照らして検証する必要があります。

**主な機能：**

- **バイナリ分析：** コンパイル済みプログラムの内部構造や関連コード情報の理解を支援します。
- **実行時分析：** プログラム実行中の挙動に関する情報を取得し、ソフトウェアの機能や実行ロジックを理解するための参考情報を提供します。
- **MCP 連携：** MCP 対応の AI Agent に分析ツールを提供し、調査時にこれらの機能を呼び出して活用できるようにします。

![REA の調査フロー：Agent が質問し、REA が調査・追跡し、Agent が証拠を読む](https://raw.githubusercontent.com/morluto/rea/main/website/public/assets/figures/rea-investigation-flow.svg)

**活用シーン：**

ソフトウェアセキュリティ研究者、リバースエンジニア、自社ソフトウェアやレガシーシステムの分析が必要な技術チームに適しています。

たとえば十分な技術文書が残っていない旧システムを保守する企業では、適切な許可を得たうえで分析ツールを活用し、プログラムの挙動を理解して、保守や今後の技術的な改修に役立てることができます。

## 4. まとめ

AI Agent の能力が高まるにつれ、オープンなアーキテクチャ、豊富なツールエコシステム、開発者同士の協力も AI 活用の発展を支える重要な要素になります。開発者は自身のニーズに合わせてツールを組み合わせ、個人やチームに適した AI 開発ワークフローを段階的に作り上げることができます。

個人開発者や企業チームにとって重要なのは、こうしたオープンソースツールを活用して実際の課題を解決し、開発コストを抑えながら、長期的に利用・改善できるアプリケーションを作ることです。

AI 開発の可能性をさらに探っている方は、[GitHub の dsh-plugin Topic](https://github.com/topics/dsh-plugin?o=desc&s=stars) を継続的にチェックし、価値のあるオープンソースプロジェクトを見つけてみてください。

**この記事が参考になれば幸いです。AI Agent やオープンソースの開発ツールに関心のある方にもぜひ共有してください。**

## 関連記事

- [GitHub で人気のオープンソース AI ツール 6 選：AI Agent の機能を強化](https://www.nocobase.com/zh-CN/blog/6-github-top-open-source-ai-tools-for-ai-agents)
- [社内ツール向けオープンソース AI Agent プラットフォーム 8 選](https://www.nocobase.com/zh-CN/blog/8-open-source-ai-agent-platforms-for-internal-tools)
- [GitHub Stars 上位 5 つのオープンソース AI 社内ツール](https://www.nocobase.com/zh-CN/blog/top-5-open-source-ai-internal-tools-on-github)
- [WorkBuddy と組み合わせて使えるオープンソースツール 6 選](https://www.nocobase.com/zh-CN/blog/workbuddy-open-source-tools)
- [繰り返しの CRUD 作業を減らすオープンソースツール 10 選](https://www.nocobase.com/zh-CN/blog/10-open-source-tools-developers-use-to-reduce-repetitive-crud)
