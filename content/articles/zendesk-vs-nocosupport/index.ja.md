前回の「[Zendesk に代わるオープンソースのセルフホスト型 AI チケット管理システム](https://www.nocobase.com/ja-JP/blog/open-source-zendesk-alternatives-self-hosted-ai-ticketing-systems/)」では、自社で運用できる製品をいくつか取り上げ、チケット管理、権限、拡張性、AI 機能などを比較しました。

今回は、B2B サポートの具体例を通して Zendesk と NocoSupport を比較します。

[Zendesk](https://www.zendesk.com/) は、チケット管理、ライブチャット、電話サポート、ナレッジベース、AI エージェント、外部アプリとの連携などの機能を備えた商用のカスタマーサービスプラットフォームです。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---

[NocoSupport](https://github.com/nocobase/NocoSupport) は、NocoBase を基盤とするオープンソースの問い合わせチケット管理システムです。現在はベータ版で、主に B2B サポートチーム向けに設計されており、セルフホストに対応しています。

**法人顧客に技術サポートを提供するソフトウェア会社にとって、両者にはどのような違いがあるのでしょうか。**

ERP ソフトウェアを提供する会社を例に見てみましょう。

顧客の「北湾食品」が標準サポートを契約しているとします。対応時間は平日の 9:00～18:00 で、優先度の高いチケットには営業時間内で 4 時間以内に初回返信が必要です。

木曜日の午後 2 時、北湾食品の経理責任者が両社の共有 Slack チャンネルに次のような投稿をしました。

> 月次決算でエクスポートした請求書の金額が、総勘定元帳と一致しません。

この連絡を受けてから、開発チームがバグを修正し、サポート担当者が顧客に結果を伝えてチケットを閉じるまでの流れを両製品で追ってみます。担当者が 10 人の場合の費用も比較します。

## 1. 顧客はどのように問い合わせるのか

B2B サポートでは、Slack、Microsoft Teams、飛書などのグループで顧客と日常的にやり取りします。グループ内の問い合わせを、継続して追跡できるチケットにするにはどうすればよいでしょうか。

**Zendesk** はメール、Web フォーム、ライブチャット、WhatsApp、電話などに対応しています。

Slack を使うチームは公式の [Slack for Zendesk Support インテグレーション](https://support.zendesk.com/hc/en-us/articles/4408843621530-Using-the-Slack-for-Zendesk-Support-integration)を導入できます。設定が済むと、北湾食品の経理責任者は Slack Connect の共有チャンネルで `@zendesk` とメンションしてチケットを作成できます。

![1-1-zendesk-slack-ticket-61yfen.png](https://static-docs.nocobase.com/1-1-zendesk-slack-ticket-61yfen.png)

**NocoSupport** では、Slack、Microsoft Teams、Discord、飛書などのグループやチャンネルを顧客企業に紐付けられます。メール、WhatsApp、WeChat カスタマーサービス、顧客向けチケットポータルにも対応しています。

技術サポートチームは、共有 Slack チャンネルをあらかじめ北湾食品に紐付けておきます。顧客がチャンネルでボットにメンションして質問するとチケットが作成され、担当者がチケットから送った返信も元のチャンネルに届きます。

![1-2-nocosupport-slack-channel-binding-t468cc.png](https://static-docs.nocobase.com/1-2-nocosupport-slack-channel-binding-t468cc.png)

Web サイトのライブチャットや電話サポートも必要な場合は、Zendesk のほうがチャネルの選択肢が豊富です。

## 2. 契約サービスに応じて SLA の期限をどう計算するか

北湾食品の標準サポート契約では、木曜日の午後 2 時に届いたこの高優先度チケットには、当日の午後 6 時までに初回返信が必要です。

午後 5 時に同じ問い合わせが届いた場合、その日の営業時間は残り 1 時間です。残りの 3 時間は翌営業日に繰り越され、初回返信の期限は金曜日の正午になります。

どちらもこうした SLA（サービスレベル合意）を管理できますが、設定方法が異なります。

### Zendesk

Zendesk は「組織（Organization）」単位で顧客企業とその連絡先を管理します。メールアドレスのドメインに基づき、ユーザーを該当する組織に自動登録できます。

組織タグ、カスタムフィールド、ビジネスルールを使ってサービスのランクを記録できます。例えば、北湾食品に `standard` タグを付け、その条件に合わせて SLA ポリシーを設定します。

Zendesk ではチケットの優先度ごとに、初回返信時間、次回返信時間、定期的な進捗報告の間隔、解決時間などを設定できます。時間は営業時間または暦時間で計算します。

![2-1-zendesk-first-reply-targets-zff4x5.png](https://static-docs.nocobase.com/2-1-zendesk-first-reply-targets-zff4x5.png)

Zendesk の SLA は標準のチケット優先度フィールドを参照します。優先度が未設定の場合、該当する [SLA ポリシー](https://support.zendesk.com/hc/en-us/articles/4408829459866-Defining-SLA-policies)は適用されません。

### NocoSupport

NocoSupport は顧客企業と連絡先、契約サービスを紐付けます。サービスカタログでは、サービスのランクごとに営業時間を設定し、優先度別に初回応答、次回応答、解決の期限を指定できます。

![2-2-nocosupport-service-catalog-cjf72u.png](https://static-docs.nocobase.com/2-2-nocosupport-service-catalog-cjf72u.png)

契約後は、顧客企業のレコードにサービス名、開始日、有効期限を直接登録できます。

![2-3-nocosupport-customer-services-v7ugji.png](https://static-docs.nocobase.com/2-3-nocosupport-customer-services-v7ugji.png)

Slack チャンネルは北湾食品に紐付いているため、チケットの作成時に有効な標準サポート契約を特定し、優先度に応じて対応期限を計算できます。有効な契約がなければ、デフォルトのサービスを適用します。

担当者は一覧で期限間近のチケットや期限を過ぎたチケットを把握し、詳細画面で SLA の各指標の達成状況を確認できます。

詳しい設定方法は [NocoSupport の「サービスと SLA」](https://docs.nocobase.com/ja-JP/apps/support/services-and-sla/)をご覧ください。

## 3. チケットの割り当てと類似の問い合わせへの対応

月次決算の時期に、ほかの 2 社からも請求書のエクスポート金額が総勘定元帳と合わないという連絡がありました。3 社が別々にチケットを提出していますが、原因は同じバグかもしれません。

**Zendesk** では、ビジネスルールに従ってチームや担当者にチケットを割り当てられます。Copilot の[インテリジェントトリアージ](https://support.zendesk.com/hc/en-us/articles/4964463770650-About-intelligent-triage)は、メッセージから問い合わせの意図、言語、感情、カスタムエンティティを識別し、分類や振り分けを支援します。

![3-1-zendesk-tickets-by-intent-w6jz25.png](https://static-docs.nocobase.com/3-1-zendesk-tickets-by-intent-w6jz25.png)

複数の顧客から同じ報告があった場合は、問題チケット（Problem）を作成し、関連するインシデントチケット（Incident）を紐付けられます。問題チケットを解決済みにすると、関連するインシデントも解決済みになります。

![3-2-zendesk-linked-incidents-xqffya.png](https://static-docs.nocobase.com/3-2-zendesk-linked-incidents-xqffya.png)

**NocoSupport** のトリアージエージェントは、新規チケットにタグを付けて優先度を判定し、過去 30 日間に同じ問題が報告されたチケットを探します。

ほかの顧客にも同じ請求書のエクスポート問題が発生していれば、エージェントがチケットを一つのグループにまとめます。担当者は同じバグが原因かどうかを確認し、必要に応じてグループ分けを変更できます。

![3-3-nocosupport-similar-tickets-h0qqg6.webp](https://static-docs.nocobase.com/3-3-nocosupport-similar-tickets-h0qqg6.webp)

## 4. AI エージェントはサポートチームに何ができるか

請求書の金額が総勘定元帳と合わない場合、担当者は通常、顧客が使っている ERP のバージョン、過去の類似事例、開発チームがすでに解決策を提示しているかを確認します。

両製品とも AI エージェントを備えていますが、サポート業務での活用方法が異なります。


| 比較項目           | Zendesk                                                            | NocoSupport                                                                          |
| ------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| トリアージ         | 意図、言語、感情、カスタムエンティティを識別                       | タグ付け、優先度の判定、類似チケットの特定                                           |
| 問題調査           | ナレッジベース、業務フロー、設定済みの外部ツールを使って情報を収集 | 過去のチケット、ナレッジベース、関連タスク、アクセス権のある GitHub リポジトリを検索 |
| 担当者支援         | Copilot が返信内容と次の操作を提案                                 | 調査メモ、チケットの要約、次の対応案、返信案を作成                                   |
| 自動返信           | ナレッジベースと設定済みの業務フローに沿って対応                   | 試験運用と品質評価を経て、条件に合う問い合わせに自動返信を設定可能                   |
| 外部システムの操作 | 設定したアクションと外部ツールでデータを取得し、業務処理を実行     | 内蔵エージェントは主にトリアージ、調査、返信などを担当                               |
| AI のカスタマイズ  | 業務フロー、指示、アクションを設定                                 | Skills の編集、モデルの選択、スキル評価の実行                                        |

北湾食品のチケットに戻りましょう。

**Zendesk** では、設定済みの業務フローや外部ツールを使って、顧客の製品バージョンや契約サービスを調べられます。Copilot の Auto Assist は返信内容や次の操作を提案します。管理者が一部の操作を事前承認しておけば、自動実行も可能です。

![4-1-zendesk-auto-assist-efo6hc.png](https://static-docs.nocobase.com/4-1-zendesk-auto-assist-efo6hc.png)

**NocoSupport** の調査エージェントは、顧客の過去のチケット、他社での類似事例、ナレッジベース、関連タスク、アクセス権のある GitHub リポジトリを調べます。

![4-2-nocosupport-investigation-log-k2xt58.png](https://static-docs.nocobase.com/4-2-nocosupport-investigation-log-k2xt58.png)

関連する Issue、プルリクエスト、リリース履歴が見つかると、調査結果と参照元を社内メモにまとめ、担当者が確認、修正できる返信案を作成します。

![4-3-nocosupport-draft-review-4imq72.png](https://static-docs.nocobase.com/4-3-nocosupport-draft-review-4imq72.png)

製品やサービスの基準に合わせてエージェントの Skills を編集することもできます。AI モデルの切り替えや Skills の変更後は、既存の[評価ケース](https://docs.nocobase.com/ja-JP/apps/support/evaluations/)でトリアージ、調査、返信などの精度を確認できます。

![4-4-nocosupport-skill-evaluations-xnunjb.png](https://static-docs.nocobase.com/4-4-nocosupport-skill-evaluations-xnunjb.png)

## 5. 開発チームとどう連携するか

技術サポートチームが詳しく調べた結果、ERP で請求書をエクスポートする際と総勘定元帳を集計する際の四捨五入のルールが異なるため、金額に差が出ていたことがわかりました。

解決には開発チームによるコードの修正が必要です。正式な修正までの間、顧客に回避策を案内してよいか、担当者は責任者に確認する必要があります。

**Zendesk** の [Jira 連携](https://support.zendesk.com/hc/en-us/articles/4408827996058-Using-the-Zendesk-Support-for-Jira-integration)を使えば、チケットから直接 Issue を作成したり、既存の Issue を紐付けたりして、開発チームの対応状況を追えます。

![5-1-zendesk-jira-linked-tickets-y2sp84.png](https://static-docs.nocobase.com/5-1-zendesk-jira-linked-tickets-y2sp84.png)

サイドカンバセーション（Side Conversations）で他部門のメンバーを議論に招くこともできます。回避策に上司の確認が必要な場合は、承認機能から申請できます。

![5-2-zendesk-approval-request-d3qj4j.png](https://static-docs.nocobase.com/5-2-zendesk-approval-request-d3qj4j.png)

**NocoSupport** では、開発タスクを一つ作成し、北湾食品とほかの 2 社のチケットをそのタスクに紐付けられます。

![5-3-nocosupport-linked-tickets-cajcqm.png](https://static-docs.nocobase.com/5-3-nocosupport-linked-tickets-cajcqm.png)

開発チームが GitHub、Linear、Jira、NocoBase Studio を使っていれば、既存の課題を紐付けたり、新しい課題を作成したりして進捗を追えます。

タスクが完了すると、各チケットのタイムラインに完了が記録され、担当者に通知されます。担当者は 3 社に個別に連絡し、問題が解決したかを確認できます。

回避策に社内確認が必要な場合は、チケットから[承認を申請](https://docs.nocobase.com/ja-JP/apps/support/tasks-and-approvals/)し、申請内容と承認履歴を残せます。

![5-4-nocosupport-approval-history-yz4uml.png](https://static-docs.nocobase.com/5-4-nocosupport-approval-history-yz4uml.png)

## 6. 問題解決後にナレッジベースをどう更新するか

修正版のリリース後、担当者は元の Slack チャンネルで北湾食品に請求書の再エクスポートを依頼します。経理責任者が総勘定元帳と金額が一致することを確認し、チケットはクローズされます。

**Zendesk** の Admin Copilot は、最近のチケットに多い質問を分析し、既存のナレッジベースと照合します。まだ取り上げていない質問を特定し、記事の新規作成や更新を提案できます。

![6-1-zendesk-knowledge-recommendations-o7q7r6.png](https://static-docs.nocobase.com/6-1-zendesk-knowledge-recommendations-o7q7r6.png)

**NocoSupport** では、エージェントが返信案の作成時にナレッジベースで答えを見つけられなかった質問を「[ナレッジギャップ](https://docs.nocobase.com/ja-JP/apps/support/knowledge-gaps/)」として記録します。

担当者は元のチケットを確認し、エージェントに追記案の作成を依頼できます。今回の原因、影響を受ける ERP のバージョン、回避策、修正版をナレッジベースにまとめておけば、後から参照できます。

![6-2-nocosupport-knowledge-gaps-31jal2.png](https://static-docs.nocobase.com/6-2-nocosupport-knowledge-gaps-31jal2.png)

## 導入方法とカスタマイズ

**Zendesk** は SaaS のため、サーバーの構築や保守を自社で行う必要がありません。カスタムフィールド、ビジネスルール、API、[マーケットプレイス](https://www.zendesk.com/marketplace/)を使ってカスタマイズし、既存の業務システムと連携できます。

**NocoSupport** はセルフホストに対応しています。アプリケーション、データベース、実行環境を自社で構築、管理でき、ソースコードを入手してカスタマイズすることもできます。

NocoSupport は [NocoBase](https://www.nocobase.com/ja-JP/) を基盤としています。

**NocoBase は AI を活用した開発向けのオープンソースのアプリケーション基盤です。** 権限管理、ログイン認証、ワークフロー、ファイル管理、AI 連携など 30 を超える基本機能が揃っています。Claude Code や Codex などのコーディングツールを使って、共通のアーキテクチャ上で業務システムを開発できます。

企業は AI コーディングツールを使って、NocoSupport の既存機能を自社のサポート業務に合わせて拡張できます。

例えば、先ほどの ERP ベンダーなら、顧客の製品バージョン、購入済みモジュール、アップグレード履歴をチケットの詳細画面に追加できます。既存の CRM、契約管理システム、開発管理システムとの連携も可能です。

## Zendesk と NocoSupport の利用費用を比較

この ERP ベンダーにはサポート担当者が 10 人おり、チケット管理、SLA、部門間の連携、AI によるサポート支援が必要だとします。

Zendesk は Suite Professional に Copilot を追加する例で、公式の年払い料金をもとに計算します。


| 費用項目                      | Zendesk                         | NocoSupport                                    |
| ----------------------------- | ------------------------------- | ---------------------------------------------- |
| 課金方式                      | 担当者ごとのサブスクリプション  | アプリ自体は無料、席数による課金なし           |
| 基本ソフトウェア料金          | 1 席あたり月額 $115             | 無料                                           |
| AI による担当者支援           | Copilot は 1 席あたり月額 $50   | エージェント機能は無料                         |
| 10 人分の月額ソフトウェア料金 | $1,650                          | $0                                             |
| 10 人分の年間ソフトウェア料金 | $19,800                         | $0                                             |
| AI モデルと追加利用料         | プランと実際の利用量による      | モデルの呼び出しやローカル実行の費用は自社負担 |
| サーバーとインフラ            | SaaS 料金に基本の実行環境を含む | 自社負担                                       |
| 導入と保守                    | Zendesk が基盤を保守            | 自社で対応                                     |

Zendesk では、AI による自動解決の追加利用分、電話サービス、外部アプリ、カスタム開発などの費用が別途発生する場合もあります。

NocoSupport は [NocoBase License](https://github.com/nocobase/NocoSupport/blob/main/LICENSE.txt) を採用しており、アプリ自体には担当者数に応じた課金がありません。主な費用はサーバー、AI モデル、外部サービス、システムの導入と保守にかかります。商用機能を追加する場合は、ライセンス費用も考慮する必要があります。

## Zendesk と NocoSupport、どちらを選ぶべきか

メール、ライブチャット、電話、SNS などをまとめて管理できる実績のある SaaS を導入し、アプリマーケットプレイスや外部サービスとの連携で機能を拡張したい企業には **Zendesk** が向いています。

法人向け技術サポートが中心で、契約サービスに応じて SLA を管理し、開発チームと共同で問題に対処する機会が多い企業なら、**NocoSupport** が候補になります。特に、自社での運用や AI モデルの選択、AI コーディングツールによる業務フローのカスタマイズを希望する場合に適しています。

NocoSupport は現在もベータ版です。[オンラインデモ](https://www.nocobase.com/ja-JP/solution-support/)でチケット管理、AI による調査、開発チームとの連携を試せます。[GitHub](https://github.com/nocobase/NocoSupport) からソースコードを取得して自社環境で導入、テストすることもできます。

ほかのオープンソース製品も検討している方は「[Chatwoot vs NocoSupport：オープンソースのカスタマーサポートシステムの機能・SLA・費用を比較](https://www.nocobase.com/ja-JP/blog/chatwoot-vs-nocosupport/)」もご覧ください。会話を中心とする製品とチケットを中心とする製品の違いを、マルチチャネル対応、SLA 管理、AI エージェント、セルフホストの費用から比較しています。

この記事が参考になりましたら、サポートシステムを検討中の同僚やご友人にもぜひご紹介ください。



**関連記事**

* [Chatwoot vs NocoSupport：オープンソースのカスタマーサポートシステムの機能・SLA・費用を比較](https://www.nocobase.com/ja-JP/blog/chatwoot-vs-nocosupport/)
* [ServiceNow ITAM vs NocoITAM：IT 資産管理機能・AI・料金を比較](https://www.nocobase.com/ja-JP/blog/servicenow-itam-vs-nocoitam/)
* [Snipe-IT vs NocoITAM：IT 資産管理機能・AI・料金を比較](https://www.nocobase.com/ja-JP/blog/snipe-it-vs-nocoitam/)
* [InvGate vs NocoITAM：IT 資産管理機能・AI・料金を比較](https://www.nocobase.com/ja-JP/blog/invgate-vs-nocoitam/)
* [Coding Agent で開発した企業の社内システムを長期的に安全かつ適切に管理・保守する方法](https://www.nocobase.com/ja-JP/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：オープンソース AI CRM の比較](https://www.nocobase.com/ja-JP/blog/twenty-vs-nococrm/)
* [企業で AI を安全に活用するには？オープンソース・セルフホスト AI プラットフォーム 7 選](https://www.nocobase.com/ja-JP/blog/secure-ai-platforms-for-business/)
* [24 のオープンソース AI プラットフォーム：個人・チーム・企業向け](https://www.nocobase.com/ja-JP/blog/open-source-ai-platforms-individuals-teams/)
* [企業の AI 導入に使えるセルフホスト対応オープンソースプロジェクト 10 選](https://www.nocobase.com/ja-JP/blog/open-source-enterprise-ai-platforms-github/)
* [AI Coding からアプリケーションガバナンスへ：増え続ける社内アプリをどう管理するか](https://www.nocobase.com/ja-JP/blog/from-ai-coding-to-application-governance/)
