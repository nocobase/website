Twenty と NocoCRM は、どちらもセルフホスティングに対応したオープンソース CRM です。チームはシステムを自社で導入し、データを管理しながら、業務ニーズに合わせてカスタマイズできます。Twenty は設定可能な CRM、AI エージェント、ワークフローを提供し、NocoCRM はリードのフォローアップ、商談管理、タスクの準備、承認などを直接支援する専用の営業エージェントを備えています。

## Twenty

Twenty は Notion のようなインターフェースを持つオープンソース CRM です。連絡先、企業、商談、カスタムオブジェクトの管理に対応し、複数のデータビュー、API、ワークフローエンジンを提供します。チームは AI チャット、カスタムエージェント、ワークフローを活用して営業タスクを自動化し、自社の業務に合わせて CRM を設定できます。

- 公式サイト：[https://twenty.com/](https://twenty.com/)
- GitHub：[https://github.com/twentyhq/twenty](https://github.com/twentyhq/twenty)
- 製品ドキュメント：[https://docs.twenty.com/](https://docs.twenty.com/)
- 導入形態：クラウド、セルフホスティング

![1-1-twenty-sales-dashboard-lxjffj.png](https://static-docs.nocobase.com/1-1-twenty-sales-dashboard-lxjffj.png)

## NocoCRM

NocoCRM は NocoBase 3 を基盤とするオープンソースの AI CRM です。リードのフォローアップ、商談のフォローアップ、承認審査、タスクの準備、企業シグナル、フォーム整理を担当する6つの営業エージェントを備えています。エージェントは業務ガイドラインやトリガー条件に従ってバックグラウンドでタスクを実行し、営業担当者が提案やデータの変更を確認します。チームは Coding Agent を利用して、業務ロジック、データモデル、画面をソースコードレベルでカスタマイズすることもできます。

- 公式サイト：[https://www.nocobase.com/solution-crm/](https://www.nocobase.com/solution-crm/)
- GitHub：[https://github.com/nocobase/NocoCRM](https://github.com/nocobase/NocoCRM)
- 製品ドキュメント：[https://docs.nocobase.com/apps/crm/](https://docs.nocobase.com/apps/crm/)
- 導入形態：セルフホスティング

![1-2-nococrm-overview-rbglz8.png](https://static-docs.nocobase.com/1-2-nococrm-overview-rbglz8.png)

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---


| 比較項目                       | Twenty                                                                                        | NocoCRM                                                                           |
| ------------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 主要画面と使いやすさ           | モダンな CRM 画面、複数のデータビューとキーボードショートカット                               | 営業プロセスを中心とした設計、エージェントの提案、受信箱、承認モジュールを搭載    |
| AI と自動化                    | AI チャット、カスタムエージェント、インテリジェントワークフロー、MCP 連携                     | 6つの営業エージェントと営業エキスパートを搭載、イベントトリガーと定期タスクに対応 |
| コミュニケーションチャネル連携 | Google・Microsoft のメールとカレンダーの同期、サードパーティアプリによる拡張                  | メール、WhatsApp                                                                  |
| 承認と権限管理                 | ロールベースの権限管理。Organization プランではカスタムロール、フィールド・行単位の権限を提供 | 営業承認とロールベースの権限管理を搭載、業務ルールに基づく AI の承認提案に対応    |
| 拡張性                         | カスタムオブジェクト、フィールド、REST/GraphQL API、TypeScript によるアプリ拡張               | NocoBase 3 を基盤とし、Coding Agent によるソースコードレベルのカスタマイズに対応  |
| 導入形態                       | クラウド、セルフホスティング                                                                  | セルフホスティング                                                                |

## 主な機能と実際のワークフロー

**Twenty** は連絡先、企業、商談の管理、営業パイプラインのボード、カスタムダッシュボードなど、一般的な CRM 機能を提供します。テーブルやカンバンなどのデータビューに加え、フィルタリング、グループ化、並べ替えに対応しています。ユーザーはカスタムオブジェクトやフィールドを作成し、業務に合わせてデータモデルを調整できます。Google または Microsoft のアカウントを接続すると、メールやカレンダーのアクティビティを対応する CRM レコードに関連付けられます。ダッシュボードやグラフで売上高、成約件数などの主要指標を確認することもできます。

![2-1-twenty-create-company-workflow-cba4aw.png](https://static-docs.nocobase.com/2-1-twenty-create-company-workflow-cba4aw.png)

**NocoCRM** はリード、商談、顧客、タスク、承認などの標準的な CRM モジュールを備え、各業務プロセスに営業エージェントを組み込んでいます。顧客からのメールやチャット履歴を貼り付けると、フォーム整理エージェントが情報を抽出し、フィールドに入力して重複の可能性があるレコードを特定します。ユーザーの確認後にレコードが作成されます。

![2-2-nococrm-ai-lead-capture-tbyh1v.png](https://static-docs.nocobase.com/2-2-nococrm-ai-lead-capture-tbyh1v.png)

リード登録、商談のフォローアップ、タスクの準備、承認まで、エージェントは業務イベントや定期タスクに応じて関連情報を分析し、対応するレコードや受信箱に営業担当者向けの提案を表示します。

## 導入のしやすさとユーザー体験

**Twenty** はシンプルな画面設計で、複数のデータビューやキーボードショートカットに対応しています。新規ユーザーは公式サイトで登録してクラウドサービスを試すことも、オープンソース版を自社で導入することもできます。公式ドキュメントには CSV データのインポートや移行の手順が掲載されています。チームは画面上でデータオブジェクト、フィールド、ワークフローを設定できます。セルフホスティングの場合はサーバーと実行環境を自社で用意する必要があり、公式の導入ドキュメントや Docker による導入方法が提供されています。

![3-1-twenty-opportunities-kanban-3u37ct.png](https://static-docs.nocobase.com/3-1-twenty-opportunities-kanban-3u37ct.png)

**NocoCRM** は登録不要のオンラインデモを提供しています。あらかじめ用意された営業データを使って、CRM の画面や各エージェントの動作を確認できます。リード、商談、承認、タスク、エージェント設定など複数のモジュールがあり、新規ユーザーがそれぞれの関係を理解するにはある程度の時間が必要です。

![3-2-nococrm-inbox-pending-task-spdsh1.jpg](https://static-docs.nocobase.com/3-2-nococrm-inbox-pending-task-spdsh1.jpg)

メールや WhatsApp を接続すると、関連する顧客レコードでやり取りの内容を確認できます。エージェントもこれらの情報を活用し、顧客の状況を分析してフォローアップを提案できます。管理者は業務ガイドライン、指示、Skills を通じてエージェントの動作を調整でき、より高度な機能のカスタマイズには Coding Agent を利用できます。

![3-3-nococrm-lead-follow-up-agent-settings-s50am9.jpg](https://static-docs.nocobase.com/3-3-nococrm-lead-follow-up-agent-settings-s50am9.jpg)

## AI 機能と自動化

Twenty と NocoCRM は、どちらも AI エージェントと営業プロセスの自動化に対応しています。Twenty は設定可能な AI エージェントとワークフローを提供し、チームが自社の営業プロセスに合わせて自動化タスクを設計できます。NocoCRM は明確な業務上の役割を持つ複数の営業エージェントを搭載し、一般的な B2B 営業シーンに対応しています。

![4-1-twenty-quick-lead-workflow-83zumy.png](https://static-docs.nocobase.com/4-1-twenty-quick-lead-workflow-83zumy.png)

**Twenty** は AI チャット、カスタムエージェント、インテリジェントワークフローを提供します。ユーザーは自然言語で CRM データを照会し、商談の進捗確認、顧客情報の分析、フォローアップタスクの生成などを行えます。

ワークフローで AI を利用して、リードの分類、情報抽出、フィールドの補完、コンテンツ生成などを行うこともできます。開発者は Twenty のアプリ開発ツールでエージェントや Skills を定義し、MCP インターフェースを通じて外部 AI ツールと連携できます。

![4-2-twenty-ai-campaign-draft-0d0rwh.png](https://static-docs.nocobase.com/4-2-twenty-ai-campaign-draft-0d0rwh.png)

**NocoCRM** では AI が営業プロセスに直接組み込まれています。各工程を担当する6つのエージェントと、対話型アシスタントの「営業エキスパート」で構成されます。エージェントはイベントやスケジュールに従ってバックグラウンドで動作し、結果は提案カードとしてレコードや受信箱に表示されます。営業担当者が提案を採用するかどうかを判断します。

![4-3-nococrm-sales-agents-overview-6oxwcb.png](https://static-docs.nocobase.com/4-3-nococrm-sales-agents-overview-6oxwcb.png)

- リードの整理とフォローアップ：顧客のメールやチャット履歴を貼り付けると、フォーム整理エージェントがリードフォームに情報を入力し、重複の可能性があるレコードを提示します。リード登録後は、フォローアップエージェントが企業情報をオンラインで調査し、継続フォロー、長期的な育成、商談化、無効のいずれが適切かを判断して、次のアクションを提案します。

![4-4-nococrm-inbox-opportunity-suggestion-f7aj1d.png](https://static-docs.nocobase.com/4-4-nococrm-inbox-opportunity-suggestion-f7aj1d.png)

- 商談の定期チェックと企業シグナル：企業シグナルエージェントは毎朝、顧客企業に関する公開ニュース（資金調達、経営陣の交代、経営リスクなど）を検索します。その後、商談フォローアップエージェントが商談を確認し、進捗の停滞、成約予定日の接近、顧客に関する重要なニュースがあれば、商談の進行、一時停止、取り下げを提案します。

![4-5-nococrm-opportunity-follow-up-zpsjcj.png](https://static-docs.nocobase.com/4-5-nococrm-opportunity-follow-up-zpsjcj.png)

- メールと WhatsApp：顧客から返信やメッセージが届くと、フォローアップエージェントがやり取りを読み取り、状況を再評価します。返信が必要な場合は、未処理タスクにメールの下書きを作成し、営業担当者が確認して自分で送信します。

![4-6-nococrm-discount-approval-review-qpmosz.png](https://static-docs.nocobase.com/4-6-nococrm-discount-approval-review-qpmosz.png)

- 承認とタスクの準備：割引などの条件が基準を超える場合、承認審査エージェントが承認、条件付き承認、却下のいずれかを提案し、承認者向けにコメントの下書きも用意します。電話や訪問の前には、タスク準備エージェントが目的、現在の進捗、確認すべき質問、リスクを整理します。

管理者は業務ガイドラインに製品情報、価格ルール、割引の上限、フォローアップ要件を設定し、指示や Skills で各エージェントの動作を調整できます。エージェントはそれぞれのデータアクセス権限の範囲内で動作し、提案内容は該当する営業担当者や承認者が確認します。

![4-7-nococrm-business-guidance-42puur.jpg](https://static-docs.nocobase.com/4-7-nococrm-business-guidance-42puur.jpg)

## 料金・プラン・制限

**Twenty CRM** は無料のオープンソースコアをセルフホスティング向けに提供しています。クラウドサービスはユーザー単位のサブスクリプション制で、主に3つの商用プランがあります。

- Pro：1ユーザーあたり月額9米ドル。カスタムデータモデル、メールとカレンダーの同期、インテリジェントワークフロー、一定の AI 利用枠を提供。
- Organization：1ユーザーあたり月額39米ドル。カスタムロール、フィールド・行単位の権限、SSO、監査ログ、より多くの AI 利用枠を追加。
- Enterprise：年額50,000米ドルから。専用コンピューティングリソース、シングルテナント環境、企業向けテクニカルサポートを提供。

上記の Pro と Organization の料金は年払いの場合の月額換算です。セルフホスティングのユーザーはオープンソースのコア機能を無料で利用できますが、一部の商用機能には別途ライセンスが必要です。また、サーバー、AI モデル、運用保守の費用も負担する必要があります。

**NocoCRM** は NocoBase 3 を基盤とする無料のオープンソースアプリケーションです。セルフホスティングで導入でき、ユーザー数に応じた CRM ソフトウェアのサブスクリプション料金はかかりません。サーバー、AI モデルの利用、導入、保守の費用はチームが負担します。

高度な承認機能、企業向け SSO、包括的な監査ログ、高可用性クラスターなどが必要な場合は、要件に合わせて NocoBase 3 の商用版を選択できます。商用版は一括購入型の永久ライセンスを採用しています。

- Twenty 公式料金：[https://twenty.com/pricing](https://twenty.com/pricing)
- NocoBase 3 公式料金：[https://www.nocobase.com/pricing](https://www.nocobase.com/pricing)

## オープンソースとアーキテクチャ

**Twenty** のコアコードは主に AGPL-3.0 ライセンスを採用し、一部のコードには MIT または商用ライセンスが適用されています。フロントエンドには React、バックエンドには NestJS、データベースには PostgreSQL を使用し、Docker によるセルフホスティングに対応しています。

![6-1-twenty-custom-data-model-mu2pdw.png](https://static-docs.nocobase.com/6-1-twenty-custom-data-model-mu2pdw.png)

チームは画面上でカスタムオブジェクト、フィールド、ワークフローを設定し、REST、GraphQL API、MCP を通じて他のシステムや AI ツールと連携できます。さらに高度なカスタマイズが必要な場合、開発者は公式のアプリ開発ツールを利用して、TypeScript で業務ロジック、UI コンポーネント、AI エージェントの拡張機能を作成できます。

**NocoCRM** は NocoBase 3 を基盤とする完成したアプリケーションです。ソースコードは GitHub で公開され、[NocoBase License Agreement（NocoBase ライセンス契約）](https://www.nocobase.com/license/) が適用されています。フロントエンドには React、サーバー側には Node.js と Hono を使用し、SQLite、PostgreSQL、MySQL に対応しています。

![6-2-nococrm-database-schema-rfc1fy.png](https://static-docs.nocobase.com/6-2-nococrm-database-schema-rfc1fy.png)

ログイン認証、権限管理、エージェント、メール、通知、定期タスクなどの共通機能は NocoBase Core が提供し、リード、商談、承認などの業務機能は NocoCRM 自体のアプリケーションコードで実装されています。

チームは普段使っている Coding Agent を直接接続してアプリケーションのソースコードを変更したり、NocoBase Studio で開発タスク、コードレビュー、テスト、リリースを管理したりできます。

カスタム開発については、Twenty は画面上での設定とアプリ拡張の仕組みを提供し、既存の CRM に機能を追加できます。一方、NocoCRM は独立したアプリケーションとして提供され、NocoBase 3 の共通基盤上でソースコードを直接変更・保守できます。

## CRM 選定のポイント

Twenty と NocoCRM はどちらもセルフホスティングと高度なカスタマイズに対応していますが、適した営業管理ニーズは異なります。

### Twenty が適しているチーム

- モダンな画面、視覚的なボード、柔軟なデータモデルを持つ CRM を利用したい。
- 営業プロセスが明確になっており、ワークフローや AI エージェントを自社で設定したい。
- 既存の業務システム、サードパーティアプリ、外部 AI ツールと連携したい。
- クラウドサービスとセルフホスティングを柔軟に選択したい。

Twenty は充実した CRM 設定機能とアプリ拡張機能を提供し、チームは自社のニーズに合わせて段階的に営業自動化の仕組みを構築できます。

### NocoCRM が適しているチーム

- リードの整理、商談のフォローアップ、会議の準備など、日常的な営業業務の負担を減らしたい。
- 複数の専用営業エージェントを連携させ、異なる業務タスクを処理したい。
- 業務ガイドラインで営業ルールを統一しながら、重要な業務操作では人による確認を維持したい。
- Coding Agent を活用して CRM をソースコードレベルでカスタマイズしたい。

NocoCRM は AI エージェントを B2B 営業プロセスに直接組み込みたいチームに適しています。現在はベータ版のため、正式導入前に自社の業務プロセスに照らして機能の成熟度や導入・保守コストを評価する必要があります。

[Twenty 公式サイト](https://twenty.com/) では CRM の設定や拡張機能を確認できます。また、[NocoCRM オンラインデモ](https://www.nocobase.com/solution-crm/) では実際の業務プロセスにおける営業エージェントの動作を確認できます。

ほかの AI CRM も比較している方は、[Clarify vs. NocoCRM の製品比較](https://www.nocobase.com/zh-CN/blog/clarify-vs-nococrm) もご覧ください。クラウド型とセルフホスティング型の AI CRM の違いを詳しく紹介しています。

この記事が役に立ったら、CRM の選定を進めている同僚や友人にもぜひシェアしてください。


**関連記事**

* [企業で AI を安全に活用するには？オープンソース・セルフホスト AI プラットフォーム 7 選](https://www.nocobase.com/ja-JP/blog/secure-ai-platforms-for-business/)
* [24 のオープンソース AI プラットフォーム：個人・チーム・企業向け](https://www.nocobase.com/ja-JP/blog/open-source-ai-platforms-individuals-teams/)
* [企業の AI 導入に使えるセルフホスト対応オープンソースプロジェクト 10 選](https://www.nocobase.com/ja-JP/blog/open-source-enterprise-ai-platforms-github/)
* [AI Coding からアプリケーションガバナンスへ：増え続ける社内アプリをどう管理するか](https://www.nocobase.com/ja-JP/blog/from-ai-coding-to-application-governance/)
* [NocoBase を活用して既存の企業システムに AI を導入する方法](https://www.nocobase.com/ja-JP/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [AI と NocoBase で実際の業務システムを構築する方法：レンタカー管理システムの事例](https://www.nocobase.com/ja-JP/blog/build-car-rental-management-system-with-ai-and-nocobase/)
* [企業向けオープンソース AI Agent プラットフォーム 10 選：自動化から社内アプリまで](https://www.nocobase.com/ja-JP/blog/open-source-ai-agent-platforms-for-business/)
* [AI と NocoBase で本番運用できるチケット管理システムを構築する方法](https://www.nocobase.com/ja-JP/blog/build-production-ready-ticketing-system-with-ai/)
