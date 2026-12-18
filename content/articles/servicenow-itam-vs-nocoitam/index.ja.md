ServiceNow ITAM と NocoITAM は、どちらも IT 資産の調達から廃棄までの全プロセスを管理できるシステムです。ただし、機能の範囲、導入形態、利用コストには大きな違いがあります。

ServiceNow ITAM は、ハードウェア、ソフトウェア、クラウドコスト、契約の管理に対応しています。企業の既存の IT サービス管理や構成管理データベース（CMDB）と連携でき、管理する資産の規模が大きく、管理プロセスが複雑な大規模組織に適しています。

NocoITAM は、NocoBase をベースに構築されたオープンソースの IT 資産管理システムです。セルフホストに対応し、内蔵の AI エージェントが調達承認、モバイルデバイス管理（MDM）のデータ照合、新入社員の入社手続きなどで提案を行います。企業は自社のニーズに合わせてソースコードを変更し、資産管理フローをカスタマイズすることもできます。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---

本記事では、主要機能、実際の業務フロー、AI 機能、カスタマイズ方法、利用コストなどを比較し、どちらが自分のチームにより適しているかを判断するための情報を紹介します。

## ServiceNow ITAM

**[ServiceNow ITAM](https://www.servicenow.com/products/it-asset-management.html) は、ServiceNow AI プラットフォーム上で動作する IT 資産管理アプリケーション群です。** 主な機能には、ハードウェア資産管理（HAM）、ソフトウェア資産管理（SAM）、クラウドコスト管理、契約管理、調達、製品カタログ、監査管理などがあります。

これらのアプリケーションは企業の ServiceNow インスタンス上で動作し、CMDB、IT サービス管理（ITSM）、ワークフローなどのプラットフォーム機能と組み合わせて利用できます。IT 資産以外については、ServiceNow は企業資産管理（EAM）製品も提供しています。

![1-1-servicenow-hardware-workspace-q5yiyj.png](https://static-docs.nocobase.com/1-1-servicenow-hardware-workspace-q5yiyj.png)

ServiceNow ITAM は主にクラウド SaaS として導入されます。具体的な料金やオンプレミスでの導入条件については、営業チームに問い合わせる必要があります。

## NocoITAM

**[NocoITAM](https://www.nocobase.com/ja-JP/solution-itam/) は、NocoBase をベースに構築されたオープンソースの IT 資産管理システムです。現在はベータ版で、[Apache License 2.0](https://github.com/nocobase/NocoITAM/blob/main/LICENSE) を採用しています。**

NocoITAM はセルフホストに対応し、デバイス、アクセサリ、消耗品、部品、ソフトウェアライセンスを一元管理できます。調達、入荷・入庫、割り当て、貸出、修理、棚卸し、廃棄までの全プロセスをカバーします。

システムには資産管理エージェント、承認アシスタント、MDM 差異のフォローアップエージェントなどの AI エージェントが搭載されています。それぞれ、資産情報の照会と操作の提案、承認に関する分析、デバイスデータの差異対応を担当します。

![1-2-nocoitam-to-dos-5jfeur.png](https://static-docs.nocobase.com/1-2-nocoitam-to-dos-5jfeur.png)

[NocoBase](https://www.nocobase.com/ja-JP/) は、AI による開発のためのオープンソースのアプリケーション基盤です。現在のバージョンは NocoBase 3 です。企業は NocoITAM の既存機能をベースに、Claude Code や Codex などのコーディングツールを使って、自社の資産管理ニーズに合わせたカスタマイズ開発を行えます。

## 主要機能の比較

**ServiceNow ITAM** は、ハードウェア、ソフトウェア、クラウドリソース、契約など、幅広い領域をカバーします。

- **ハードウェア資産管理**：ハードウェアや消耗品の申請から利用終了までの全プロセスをカバーします。更新、回収、修理、返品などのフローに加え、モバイル端末を使った現地での棚卸しにも対応します。
- **ソフトウェア資産管理**：ソフトウェア名の正規化、ライセンスとインストール状況の照合、未使用ライセンスの回収、SAP などの大手ソフトウェアベンダーに特化したライセンス管理に対応します。

![2-1-servicenow-ibm-compliance-blyl5i.png](https://static-docs.nocobase.com/2-1-servicenow-ibm-compliance-blyl5i.png)

- **SaaS 管理**：Zoom や Smartsheet などの SaaS アプリケーションの利用状況を集計し、企業が未使用のサブスクリプションを特定できるよう支援します。

![2-2-servicenow-saas-usage-imtuuj.png](https://static-docs.nocobase.com/2-2-servicenow-saas-usage-imtuuj.png)

- **クラウドコスト管理**：パブリッククラウドリソースの利用状況と関連する支出を追跡します。
- **契約管理**：サプライヤーとの契約や、それに関連する資産・ライセンス情報を管理します。

資産レコードを CMDB の構成項目と関連付けて同期することもでき、IT サービス管理や変更管理などのプロセスと連携できます。

**NocoITAM** は、主に中小規模の IT チームが日常的に必要とする資産管理機能をカバーします。

- **ハードウェア資産管理**：デバイスは 1 台ずつ、アクセサリ、消耗品、部品は数量単位で管理します。
- **ソフトウェアライセンス管理**：永続ライセンスとサブスクリプションに対応し、ライセンスのシートを従業員またはデバイスに割り当てられます。

![2-3-nocoitam-subscription-seats-zqzicb.png](https://static-docs.nocobase.com/2-3-nocoitam-subscription-seats-zqzicb.png)

- **資産ライフサイクル管理**：業務伝票を通じて調達、修理、棚卸し、廃棄などのプロセスを管理します。
- **従業員の資産管理**：従業員に割り当てられた資産を確認し、新入社員へのデバイス支給や退職時の資産回収を行います。
- **リスク通知とレポート**：資産のリスク通知、チームの ToDo、10 種類の組み込みレポートを提供します。

![2-4-nocoitam-reports-overview-01ymhg.png](https://static-docs.nocobase.com/2-4-nocoitam-reports-overview-01ymhg.png)

NocoITAM には現在、独立した CMDB、IT サービスデスク、クラウドコスト管理、大手ソフトウェアベンダーに特化したライセンスコンプライアンス分析は含まれていません。これらが企業の主要な要件である場合は、ServiceNow ITAM の方が幅広い機能をカバーしています。

## 資産ライフサイクル管理とカスタマイズ方法

両製品は IT 資産の調達から廃棄までのライフサイクルをカバーしますが、業務フローの管理やカスタマイズ方法には違いがあります。

**ServiceNow ITAM** は、ハードウェアの申請、更新、回収、修理、返品など、設定可能な資産管理フローを複数提供しています。調達、契約、サービスカタログとの連携も可能です。

![3-1-servicenow-disposed-assets-28br9e.png](https://static-docs.nocobase.com/3-1-servicenow-disposed-assets-28br9e.png)

企業は部門、地域、事業部門ごとの管理要件に応じて、ワークフローや承認ルールを設定できます。すでに ServiceNow を利用している企業は、資産管理を既存の IT サービス管理の仕組みに組み込むこともできます。

**NocoITAM** は、あらかじめ用意された資産管理フローを提供します。デバイスのステータスは割り当て、貸出、返却、移管などの操作によって更新されます。調達、修理、棚卸し、廃棄はそれぞれ独立した業務伝票で管理し、調達と廃棄は承認に対応しています。

![3-2-nocoitam-disposal-board-t0j2m6.png](https://static-docs.nocobase.com/3-2-nocoitam-disposal-board-t0j2m6.png)

システムは資産の減価償却を毎月自動計算し、貸出期限の超過、保証期限の到来、サブスクリプションの更新などを通知します。

個別の要件がある企業では、NocoITAM のアプリケーションのソースコードが公開されているため、開発者は Claude Code や Codex などのコーディングツールを使い、既存システムをベースに資産のフィールドを追加したり、承認ロジックを調整したり、社内の他の業務システムと連携したりできます。

![3-3-nocoitam-reports-overview-lbuuub.png](https://static-docs.nocobase.com/3-3-nocoitam-reports-overview-lbuuub.png)

## 調達フロー

**ServiceNow ITAM** は調達や製品カタログなどの機能を提供しており、サービスカタログ内の申請・承認フローと組み合わせて利用できます。

![4-1-servicenow-procurement-workspace-cvj6zn.png](https://static-docs.nocobase.com/4-1-servicenow-procurement-workspace-cvj6zn.png)

ソフトウェアの調達を例にとると、従業員がソフトウェアの利用を申請した後、AI エージェントは既存のライセンス状況に応じて利用可能なライセンスを割り当てられます。ライセンスが不足している場合は、対応する発注書を作成できます。Microsoft のソフトウェアについてもライセンスの割り当てに対応しています。

![4-2-servicenow-software-sourcing-77aqn9.png](https://static-docs.nocobase.com/4-2-servicenow-software-sourcing-77aqn9.png)

**NocoITAM** では、発注書を提出すると承認に進み、承認後に発注します。商品が到着すると、調達明細に沿って入庫し、システムによってデバイスの資産番号が自動で生成されます。

![4-3-nocoitam-purchase-order-d39bu9.png](https://static-docs.nocobase.com/4-3-nocoitam-purchase-order-d39bu9.png)

AI モデルを設定し、承認アシスタントを有効にすると、発注書が承認に提出された際に、既存の在庫、未使用のデバイス、過去の購入単価、類似する申請を確認します。その上で、承認者への提案や承認コメントの下書きを作成します。

例えば、ある部門がノートパソコン 5 台の購入を申請したとします。承認アシスタントが要件を満たすデバイスが在庫に 3 台あることを確認した場合、既存の在庫を優先的に活用し、残りの 2 台のみ購入するよう提案できます。

承認者はこれらの情報を参考にして、購入申請を承認するかどうかを判断できます。

![4-4-nocoitam-approval-advice-u3ebls.png](https://static-docs.nocobase.com/4-4-nocoitam-approval-advice-u3ebls.png)

## デバイスデータの同期と照合

**ServiceNow ITAM** は、Service Graph Connector を通じて Jamf や Microsoft Intune などのデバイス管理プラットフォームと連携し、デバイスデータを CMDB に取り込めます。

![5-1-servicenow-connector-overview-kf9iyr.png](https://static-docs.nocobase.com/5-1-servicenow-connector-overview-kf9iyr.png)

ソフトウェアのインストールデータは、ServiceNow Discovery、Agent Client Collector、SCCM などのツールを通じて取得でき、ソフトウェア資産の特定、ライセンスの照合、コンプライアンス分析に活用できます。

![5-2-servicenow-discovered-inventory-ta8c9m.png](https://static-docs.nocobase.com/5-2-servicenow-discovered-inventory-ta8c9m.png)

**NocoITAM** は Microsoft Intune と Jamf Pro との連携に対応しています。接続を設定すると、システムが毎晩デバイスデータを自動で同期し、デバイスのシリアル番号をもとに資産台帳と照合します。

![5-3-nocoitam-mdm-connections-t5cra3.png](https://static-docs.nocobase.com/5-3-nocoitam-mdm-connections-t5cra3.png)

同期が完了すると、MDM 差異のフォローアップエージェントがデータの差異を分析し、対応案を生成します。その後、差異の種類に応じて適切な担当者に割り当てます。

例えば、次のようなケースです。

- デバイス管理プラットフォーム上の実際の使用者と台帳の記録が一致しない場合は、デバイスの担当者が確認します。
- デバイス管理プラットフォームに存在するデバイスが資産台帳に登録されていない場合は、資産管理者が対応します。

関係者は受信トレイで対応案を確認し、確認した後、それぞれの方法で差異に対応できます。

![5-4-nocoitam-mdm-review-8c4cby.png](https://static-docs.nocobase.com/5-4-nocoitam-mdm-review-8c4cby.png)

## AI エージェントと自動化機能

**ServiceNow ITAM** は、ハードウェア資産管理とソフトウェア資産管理にそれぞれ AI エージェントのワークフローを提供しています。

![6-1-servicenow-hardware-analysis-g05e9z.png](https://static-docs.nocobase.com/6-1-servicenow-hardware-analysis-g05e9z.png)

ハードウェア資産管理では、AI エージェントがデバイスの申請を処理し、修理のガイダンスを提供できます。ソフトウェア資産管理では、複数のエージェントが連携して、既存ライセンスの割り当て、発注書の作成、Microsoft ライセンスの割り当てなどのソフトウェア申請を処理できます。

ServiceNow は、複数の AI エージェントが協力して業務タスクを完了するための AI Agent Orchestrator も提供しています。利用可能な AI 機能、モデルサービス、ライセンスの範囲は、利用する製品のバージョンやサブスクリプションプランによって異なります。

**NocoITAM** には資産管理業務に特化した AI エージェントが搭載されており、AI モデルを設定すると対応する AI 機能を利用できます。

- **資産管理エージェント**：自然言語で資産情報を照会し、ユーザーの要望に応じて操作案を生成し、ユーザーの確認後に実行します。

![6-3-nocoitam-asset-steward-vroez1.png](https://static-docs.nocobase.com/6-3-nocoitam-asset-steward-vroez1.png)

- **承認アシスタント**：調達や廃棄の申請が承認に提出された後、関連する業務データを分析し、承認に関する提案と承認コメントの下書きを作成します。
- **MDM 差異のフォローアップ**：デバイスデータの同期後、デバイス管理プラットフォームと資産台帳の差異を分析し、対応案を生成します。

さらに、NocoITAM は見積書から情報を抽出して発注書に入力したり、既存の在庫や会社のデバイス構成基準に基づいて新入社員に適したデバイスを提案したりできます。

![6-4-nocoitam-onboarding-kit-isrjb4.png](https://static-docs.nocobase.com/6-4-nocoitam-onboarding-kit-isrjb4.png)

管理者は**業務ガイダンス**を通じて、会社の調達予算、デバイス構成基準、交換周期などのルールを設定できます。AI エージェントは分析や提案の生成時にこれらを参照します。

![6-5-nocoitam-business-guidance-2i3gk1.png](https://static-docs.nocobase.com/6-5-nocoitam-business-guidance-2i3gk1.png)

企業は DeepSeek、OpenAI、Claude、Gemini、Qwen などのモデルを自由に選択できます。自社でデプロイしたモデルを接続することもでき、自社のデータセキュリティ要件に合わせて適切なモデルサービスを選べます。

## 料金と導入形態

**ServiceNow ITAM** は商用サブスクリプションモデルを採用しています。公式サイトでは一律のサブスクリプション料金を公開していないため、営業チームに問い合わせて見積もりを取得する必要があります。

ハードウェア資産管理（HAM）とソフトウェア資産管理（SAM）は、いずれもサブスクリプションユニット（Subscription Units）単位で課金されます。エンドポイントのコンピューター、サーバー、ソフトウェアのサブスクリプションユーザーなど、異なる種類の管理対象リソースは、それぞれの比率でサブスクリプションユニットに換算されます。具体的な費用は、選択した製品や管理規模によって異なります。

**NocoITAM は Apache License 2.0 を採用した無料のオープンソース製品で、セルフホストに対応し、ユーザー数や資産数に応じた課金はありません。** 企業は既存機能を無料で利用でき、業務要件に合わせてソースコードを変更することもできます。


| 比較項目     | ServiceNow ITAM                                                                | NocoITAM                                                                                                              |
| ------------ | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| 製品料金     | 商用サブスクリプション。営業チームに見積もりを依頼                             | 無料、オープンソース                                                                                                  |
| 課金方式     | サブスクリプションユニット単位で課金。管理対象リソースの種類に応じた比率で換算 | ユーザー数や資産数に応じた課金なし                                                                                    |
| 導入形態     | 主にクラウド SaaS                                                              | セルフホスト                                                                                                          |
| AI 利用料金  | 選択した製品と AI 機能のライセンスプランによって異なる                         | AI 機能は標準搭載。モデルの利用料金は選択したサービスプロバイダーによって異なる。自社でモデルをデプロイすることも可能 |
| その他の費用 | 導入、システム連携、カスタマイズ開発など                                       | サーバー、デプロイと保守、カスタマイズ開発など                                                                        |

企業が管理するデバイスやソフトウェアライセンスの数が増えると、ServiceNow ITAM ではサブスクリプションユニットを追加購入する必要が生じる場合があります。NocoITAM は資産規模が拡大しても追加のソフトウェアライセンス料金は発生しませんが、サーバーリソースを増やす必要が生じる場合があります。

当面 AI 機能が不要な場合は、AI モデルを接続せずに、NocoITAM の資産台帳、調達、修理、棚卸し、廃棄、デバイスデータ同期などの機能を通常通り利用できます。

## 製品選定のポイント

**ServiceNow ITAM** は、資産の規模が大きく、複数の地域や部門で事業を展開している大規模組織に適しています。特に、すでに ServiceNow の IT サービス管理や CMDB を利用しており、ソフトウェアライセンスのコンプライアンスやクラウドコストをさらに管理し、既存の IT 業務フローと資産管理を統合したい企業に適しています。

企業が複雑な IT インフラとソフトウェアライセンスを一元管理する必要がある場合は、ServiceNow ITAM を優先的に検討しつつ、サブスクリプション料金、導入期間、その後の保守コストも考慮するとよいでしょう。

**NocoITAM** は、自社でシステムをデプロイし、IT 資産を管理したい中小規模のチームに適しています。主なニーズが資産台帳の管理、調達承認やデバイスの移動管理、Intune や Jamf のデバイスデータの定期的な照合であり、自社の業務要件に応じてシステムを調整したい場合は、NocoITAM を検討できます。

一定の技術力を持つチームにとっては、NocoITAM のアプリケーションのソースコードが公開されているため、既存機能をベースに継続的な開発や保守を行いやすくなっています。

NocoITAM は現在ベータ版です。[オンラインデモ](https://solutions.nocobase.com/itam/)で実際の業務フローを確認したり、[GitHub](https://github.com/nocobase/NocoITAM) からソースコードを取得して、自社の環境でデプロイ・評価したりできます。

本記事がお役に立ちましたら、IT 資産管理システムの選定を進めている同僚や友人にもぜひ共有してください。


**関連記事**

* [Snipe-IT vs NocoITAM：IT 資産管理機能・AI・料金を比較](https://www.nocobase.com/ja-JP/blog/snipe-it-vs-nocoitam/)
* [InvGate vs NocoITAM：IT 資産管理機能・AI・料金を比較](https://www.nocobase.com/ja-JP/blog/invgate-vs-nocoitam/)
* [Coding Agent で開発した企業の社内システムを長期的に安全かつ適切に管理・保守する方法](https://www.nocobase.com/ja-JP/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：オープンソース AI CRM の比較](https://www.nocobase.com/ja-JP/blog/twenty-vs-nococrm/)
* [企業で AI を安全に活用するには？オープンソース・セルフホスト AI プラットフォーム 7 選](https://www.nocobase.com/ja-JP/blog/secure-ai-platforms-for-business/)
* [24 のオープンソース AI プラットフォーム：個人・チーム・企業向け](https://www.nocobase.com/ja-JP/blog/open-source-ai-platforms-individuals-teams/)
* [企業の AI 導入に使えるセルフホスト対応オープンソースプロジェクト 10 選](https://www.nocobase.com/ja-JP/blog/open-source-enterprise-ai-platforms-github/)
* [AI Coding からアプリケーションガバナンスへ：増え続ける社内アプリをどう管理するか](https://www.nocobase.com/ja-JP/blog/from-ai-coding-to-application-governance/)
* [NocoBase を活用して既存の企業システムに AI を導入する方法](https://www.nocobase.com/ja-JP/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [AI と NocoBase で実際の業務システムを構築する方法：レンタカー管理システムの事例](https://www.nocobase.com/ja-JP/blog/build-car-rental-management-system-with-ai-and-nocobase/)
