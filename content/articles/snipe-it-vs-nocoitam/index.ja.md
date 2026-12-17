Snipe-IT と NocoITAM は、どちらもセルフホストに対応したオープンソースの IT 資産管理システムです。デバイス、アクセサリ、消耗品、部品、ソフトウェアライセンスなどの資産管理に対応しています。

主な違いは、業務フロー、AI 機能、システムのカスタマイズ方法にあります。Snipe-IT は成熟した資産管理機能を備えており、API、同期アダプター、MCP を通じて自動化機能を拡張できます。一方、NocoITAM は調達承認、MDM の差異対応、従業員の入社手続きなどの業務に AI エージェントを組み込んでいます。また、コーディングエージェントを使って既存システムをカスタマイズできるため、自社の業務により適したシステムにできます。

本記事では、IT 管理者の日常業務から、デバイスの調達、MDM データの照合、従業員の入社・退職、ソフトウェアサブスクリプションの更新という 5 つの代表的なシーンを取り上げ、Snipe-IT と NocoITAM の業務フローと自動化機能を比較します。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---

## Snipe-IT

![1-1-snipe-it-dashboard-ocph28.png](https://static-docs.nocobase.com/1-1-snipe-it-dashboard-ocph28.png)

Snipe-IT は、Grokability が開発したオープンソースの IT 資産管理システムで、AGPL-3.0 ライセンスを採用しています。資産、ソフトウェアライセンス、アクセサリ、消耗品、部品の管理に加え、貸出・返却、棚卸しのリマインダー、メンテナンス記録、カスタムフィールド、CSV のインポート・エクスポート、LDAP、SAML シングルサインオン、REST API に対応しています。

- 公式サイト：[https://snipeitapp.com/](https://snipeitapp.com/)
- GitHub：[https://github.com/grokability/snipe-it](https://github.com/grokability/snipe-it)
- 料金：[https://snipeitapp.com/pricing](https://snipeitapp.com/pricing)
- 導入形態：公式ホスティング、セルフホスト

## NocoITAM

![1-2-nocoitam-dashboard-zmv8a9.png](https://static-docs.nocobase.com/1-2-nocoitam-dashboard-zmv8a9.png)

**NocoITAM は NocoBase をベースに構築されたオープンソースの IT 資産管理システムです。現在はベータ版で、Apache License 2.0 を採用しています。**

NocoBase は、AI による開発のためのオープンソースのアプリケーション基盤です。現在のバージョンは NocoBase 3 で、従来の AI + ノーコード開発プラットフォームである NocoBase 2 も引き続きメンテナンスされています。

NocoITAM は、調達、入荷、割り当て、貸出、修理、棚卸し、廃棄まで、資産のライフサイクル全体をカバーします。3 つの AI エージェントが搭載されており、対話形式で利用できる資産管理エージェントと、バックグラウンドで動作する承認アシスタント、MDM 差異のフォローアップエージェントがあります。チームのニーズに合わせて AI モデルを設定できます。

NocoITAM では、既存システムをベースに、Claude Code や Codex などのコーディングエージェントを使って自社の業務要件に合わせてカスタマイズする方法が推奨されています。データモデルの調整、画面の変更、承認フローの改善、新たな業務モジュールや AI エージェントの追加など、AI を活用して開発できます。

企業は IT 資産管理システムをゼロから構築する必要がなく、従来のソフトウェアがあらかじめ用意している機能や設定範囲に縛られることもありません。

- 公式サイト：[https://www.nocobase.com/solution-itam/](https://www.nocobase.com/solution-itam/)
- 製品ドキュメント：[https://docs.nocobase.com/ja-JP/apps/itam/](https://docs.nocobase.com/ja-JP/apps/itam/)
- 導入形態：セルフホスト

## 1. デバイスの調達：ノートパソコン 5 台の購入

**Snipe-IT では**、従業員が申請可能に設定された資産を申請し、管理者が支給するかどうかを判断できます。注文番号、仕入先、日付、明細などの注文情報や入出庫を記録できますが、現時点ではステータスの遷移、承認、入荷を含む一連の調達フローは提供されていません。在庫が十分にあるか、同じモデルの過去の購入価格はいくらかといった情報は、管理者が自分で確認する必要があります。

![2-1-snipe-it-order-management-z7oajp.png](https://static-docs.nocobase.com/2-1-snipe-it-order-management-z7oajp.png)

**NocoITAM では**、発注書の提出、承認、発注、入荷・入庫といったフローに対応しています。デバイスの入庫時には資産番号が自動で生成されます。

![2-2-nocoitam-purchase-order-xt2fmp.png](https://static-docs.nocobase.com/2-2-nocoitam-purchase-order-xt2fmp.png)

発注書の提出後、承認アシスタントが以下の情報を自動的に分析します。

- 同じモデルまたは同じカテゴリのデバイスの在庫状況と未使用のデバイスの有無
- 同じモデルのデバイスの過去の購入価格
- 類似する購入申請の承認履歴
- 購入申請の説明に不足がないか

承認者は発注書を開くと、エージェントが生成した購入に関する提案と承認コメントの下書きを確認できます。例えば、「同じモデルがすでに 3 台在庫にあるため、購入は 2 台に抑えることを推奨します」といった提案です。最終的な承認の判断は承認者が行います。

![2-3-nocoitam-ai-purchase-approval-cuke0n.png](https://static-docs.nocobase.com/2-3-nocoitam-ai-purchase-approval-cuke0n.png)

## 2. MDM 同期と資産データの照合

**Snipe-IT では**、Microsoft Intune、Jamf Pro、Jamf School、Fleet、Addigy、Sophos など、20 種類以上の同期アダプター（現在はベータ版）が提供されており、カスタム HTTP アダプターにも対応しています。コミュニティからも Jamf や Intune 向けの同期ツールが複数提供されています。

![3-1-snipe-it-sync-adapters-4h0bt4.png](https://static-docs.nocobase.com/3-1-snipe-it-sync-adapters-4h0bt4.png)

**NocoITAM では**、現在 Microsoft Intune と Jamf Pro に対応しており、毎晩デバイスデータを同期し、シリアル番号をもとに資産台帳と照合します。

![3-2-nocoitam-mdm-integration-wmoam6.png](https://static-docs.nocobase.com/3-2-nocoitam-mdm-integration-wmoam6.png)

同期が完了すると、MDM 差異のフォローアップエージェントがデータの差異を分析し、対応案を生成して該当する担当者に割り当てます。

- デバイスの実際の使用者と台帳の記録が一致しない場合：MDM のデータに基づいて使用者の情報を更新するよう、デバイスの担当者に提案します。
- MDM にデバイスが存在するものの、資産台帳に対応する記録がない場合：資産管理者に資産レコードの追加を提案します。
- デバイスが長期間オフラインで、すでに返却されたか判断できない場合：「手動対応が必要」としてマークし、その理由を示します。

担当者は受信箱で対応案を確認し、実行する操作を選択して確定できます。照合結果は毎回デバイスの履歴に記録されます。

![3-3-nocoitam-mdm-difference-review-2qt4k1.png](https://static-docs.nocobase.com/3-3-nocoitam-mdm-difference-review-2qt4k1.png)

## 3. 新入社員の入社手続きと資産の割り当て

**Snipe-IT では**、管理者が事前定義キット（Predefined Kits）を使って、新入社員に複数の資産をまとめて割り当てられます。従業員情報も SCIM を通じてシステムに同期できます。具体的なデバイスの構成や在庫からの選定は管理者が行います。

![4-1-snipe-it-predefined-kits-i2985d.png](https://static-docs.nocobase.com/4-1-snipe-it-predefined-kits-i2985d.png)

**NocoITAM では**、管理者が部門や役職に応じて入社時の設定を事前に用意し、新入社員に支給するデバイス、アクセサリ、ソフトウェアライセンスのシートを指定できます。

従業員レコードに入社日を設定すると、関連する入社手続きがタスクリストに表示されます。資産管理エージェントは入社時の設定、現在の在庫、デバイスの状態に基づいて適切なデバイスを提案し、その理由も説明します。例えば、ドット抜けのあるモニターを避けるといった提案です。在庫が不足している物品については、管理者が直接発注書を作成できます。

![4-2-nocoitam-employee-onboarding-ea5gti.png](https://static-docs.nocobase.com/4-2-nocoitam-employee-onboarding-ea5gti.png)

## 4. 従業員の退職手続きと資産の回収

**Snipe-IT では**、管理者が退職する従業員に割り当てられた資産をまとめて返却処理したり、他の従業員に引き継いだりできます。MCP サーバーを通じて、Claude などの外部 AI クライアントから資産の返却処理を行うことも可能です。一括で破壊的な操作を行う場合は、操作内容のプレビューと確認の仕組みが用意されています。現時点では、公式ドキュメントに退職管理専用の業務フローについての記載はありません。

![5-1-snipe-it-asset-check-in-g0n2qn.png](https://static-docs.nocobase.com/5-1-snipe-it-asset-check-in-g0n2qn.png)

**NocoITAM では**、退職する従業員に割り当てられたデバイス、アクセサリ、ソフトウェアライセンスのシートや、その従業員が担当する資産の棚卸しなどの関連事項を一覧化します。資産の回収、ライセンスシートの解放、担当業務の引き継ぎが完了したかどうかを項目ごとに追跡できます。

![5-2-nocoitam-employee-offboarding-dc8jed.png](https://static-docs.nocobase.com/5-2-nocoitam-employee-offboarding-dc8jed.png)

## 5. ソフトウェアライセンスとサブスクリプションの更新

**Snipe-IT では**、ソフトウェアライセンスの有効期限が切れる前にリマインダーが送信されます。管理者はライセンス一覧で各ライセンスの利用可能な残りのシート数を確認でき、更新時の判断材料にできます。

![6-1-snipe-it-license-seats-ullmcx.png](https://static-docs.nocobase.com/6-1-snipe-it-license-seats-ullmcx.png)

**NocoITAM では**、ソフトウェアライセンスを永続ライセンスとサブスクリプションライセンスに分けて管理し、シートを従業員またはデバイスに割り当てられます。シートが契約数を超えて割り当てられていないか、サブスクリプションライセンスに十分活用されていないシートがないかを確認し、更新前に見直しを提案します。

![6-2-nocoitam-subscription-seats-hsly65.png](https://static-docs.nocobase.com/6-2-nocoitam-subscription-seats-hsly65.png)

例えば、あるソフトウェアのサブスクリプションで 12 シートを購入し、現在 8 シートしか割り当てられていない場合、更新時に 4 シート減らせるかどうかを検討するよう管理者に通知します。

![6-3-nocoitam-subscription-renewal-rp7dhw.png](https://static-docs.nocobase.com/6-3-nocoitam-subscription-renewal-rp7dhw.png)

## AI 機能と自動化

両製品は、AI の連携に異なるアプローチを採用しています。

Snipe-IT は MCP サーバーを通じて、Claude などの外部 AI クライアントからユーザーの権限範囲内で資産データを照会・操作できるようにしています。チームは既存の AI ツールに Snipe-IT を接続し、API やその他の連携方法を組み合わせて自動化機能を拡張できます。

NocoITAM には、具体的な業務シーンに対応するエージェントが搭載されています。承認アシスタントと MDM 差異のフォローアップエージェントは、それぞれのタスクをバックグラウンドで処理します。資産管理エージェントは、対話を通じた資産情報の照会、問題の分析、操作の提案に対応します。

![7-2-nocoitam-agent-team-xq7iwc.png](https://static-docs.nocobase.com/7-2-nocoitam-agent-team-xq7iwc.png)

さらに NocoITAM では、業務画面から AI 機能を利用できます。例えば、見積書や納品書からの調達情報の抽出、修理時の診断支援、新しい資産モデルを作成する際にインターネットで仕様情報を調べて補完する機能などがあります。

![7-3-nocoitam-asset-steward-mgzvwi.png](https://static-docs.nocobase.com/7-3-nocoitam-asset-steward-mgzvwi.png)

管理者は業務ガイダンスを通じて、会社の調達予算、デバイスの構成基準、交換周期などのルールを設定できます。エージェントは業務タスクを処理する際にこれらを参照します。業務レコードの変更は、該当する担当者が確認した後に実行されます。

![7-4-nocoitam-business-guidance-k7em3e.png](https://static-docs.nocobase.com/7-4-nocoitam-business-guidance-k7em3e.png)

## 料金とカスタマイズ

Snipe-IT は AGPL-3.0 ライセンスを採用しており、セルフホスト版は無料で、ユーザー数や資産数に制限はありません。公式の基本ホスティングサービスは月額 39.99 米ドル、または年額 399.99 米ドルです。開発者は REST API、サードパーティ連携、ソースコードの変更を通じて機能を拡張できます。

NocoITAM は Apache License 2.0 を採用しており、無料でセルフホストできます。AI による開発を想定した NocoBase のアーキテクチャにより、企業は Claude Code や Codex などのコーディングエージェントを使って、既存システムを直接変更・拡張できます。

例えば、自社の管理要件に合わせて、多段階の調達承認を追加したり、専用の資産管理画面を設計したり、他のデバイス管理プラットフォームと連携したり、新しい AI エージェントを追加したりできます。業務要件が変化しても、引き続き AI を活用してシステムの調整や開発を行えます。

どちらの製品もセルフホストする場合は、サーバーや日常の運用・保守にかかるコストを考慮する必要があります。AI 機能を使う場合は、モデルの利用料金も考慮する必要があります。

## まとめ

**成熟したオープンソースの IT 資産管理システムを必要とするチームには、Snipe-IT が選択肢になります。**

Snipe-IT はデバイス管理プラットフォームとの連携、モバイルでの操作、コミュニティエコシステムに強みがあり、公式ホスティングサービスも提供しています。成熟した資産管理システムをすばやく導入したいチームに適しています。

**日常の資産管理に AI を活用し、AI を使って自社の業務システムを継続的にカスタマイズしたいチームには、NocoITAM が選択肢になります。**

企業は NocoITAM に備わっている調達承認、MDM の差異対応、従業員の入退社手続き、ソフトウェアライセンス管理の機能をそのまま利用できます。また、コーディングエージェントを使って、自社の業務要件に合わせてシステム全体を変更・拡張することもできます。

これは NocoITAM と NocoCRM に共通する製品設計の考え方でもあります。すぐに使える業務システムを提供し、ユーザーがそれをベースに AI を活用して継続的に開発することで、自社の業務に本当に合った企業向けアプリケーションを構築できるようにしています。

NocoITAM は現在ベータ版です。製品の機能や導入方法については、[NocoITAM の公式サイト](https://www.nocobase.com/solution-itam/) をご覧ください。

オープンソースの IT 資産管理システムの選定を進めている同僚や友人がいれば、ぜひこの記事を共有してください。


**関連記事**

* [InvGate vs NocoITAM：IT 資産管理機能・AI・料金を比較 ](https://www.nocobase.com/ja-JP/blog/invgate-vs-nocoitam/)
* [Coding Agent で開発した企業の社内システムを長期的に安全かつ適切に管理・保守する方法](https://www.nocobase.com/ja-JP/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：オープンソース AI CRM の比較](https://www.nocobase.com/ja-JP/blog/twenty-vs-nococrm/)
* [企業で AI を安全に活用するには？オープンソース・セルフホスト AI プラットフォーム 7 選](https://www.nocobase.com/ja-JP/blog/secure-ai-platforms-for-business/)
* [24 のオープンソース AI プラットフォーム：個人・チーム・企業向け](https://www.nocobase.com/ja-JP/blog/open-source-ai-platforms-individuals-teams/)
* [企業の AI 導入に使えるセルフホスト対応オープンソースプロジェクト 10 選](https://www.nocobase.com/ja-JP/blog/open-source-enterprise-ai-platforms-github/)
* [AI Coding からアプリケーションガバナンスへ：増え続ける社内アプリをどう管理するか](https://www.nocobase.com/ja-JP/blog/from-ai-coding-to-application-governance/)
* [NocoBase を活用して既存の企業システムに AI を導入する方法](https://www.nocobase.com/ja-JP/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [AI と NocoBase で実際の業務システムを構築する方法：レンタカー管理システムの事例](https://www.nocobase.com/ja-JP/blog/build-car-rental-management-system-with-ai-and-nocobase/)
* [企業向けオープンソース AI Agent プラットフォーム 10 選：自動化から社内アプリまで](https://www.nocobase.com/ja-JP/blog/open-source-ai-agent-platforms-for-business/)
