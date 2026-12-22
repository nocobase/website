自社で運用できるオープンソースのカスタマーサポートシステムをお探しなら、Chatwoot と NocoSupport が候補に挙がります。

どちらもメールや WhatsApp など複数のチャネルに対応し、AI によるサポート支援機能を備えています。違いは、顧客とのやり取り、問い合わせへの継続対応、社内連携の仕組みにあります。

- **[Chatwoot](https://www.chatwoot.com/)** は、Intercom などの商用製品の代替となるオープンソースのマルチチャネル対応サポートプラットフォームです。**リアルタイムの会話**を軸に、Web サイトのライブチャット、メール、WhatsApp、SNS に届いたメッセージを一つの受信トレイに集約します。
- **[NocoSupport](https://www.nocobase.com/ja-JP/solution-support/)** は [NocoBase](https://www.nocobase.com/ja-JP/) をベースに開発されたオープンソースの問い合わせチケット管理システムです。現在はベータ版で、主に B2B サポートチーム向けです。**チケット**を軸に、顧客の契約サービスに応じて SLA を管理でき、社内承認、開発チームとのタスク共有、AI エージェントなどの機能を備えています。

どちらも自社サーバーに無料で導入できますが、無料版で使える機能には大きな違いがあります。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---

Chatwoot の Community Edition では、複数のチャネルをまとめた受信トレイを利用できます。Captain AI、SLA、SAML SSO などを使うには有料プランの契約が必要です。NocoSupport ではチケット管理、SLA、AI エージェントなどを無料で利用できますが、現時点では Chatwoot のような Web サイト用のライブチャットウィジェットはありません。

## Chatwoot と NocoSupport の主な機能を比較


| 比較項目                   | Chatwoot                                                                      | NocoSupport                                                                            |
| -------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 製品の位置づけ             | オープンソースのマルチチャネル対応サポートプラットフォーム                    | オープンソースの B2B 向けチケット管理システム                                          |
| 主な管理対象               | 顧客との会話                                                                  | 問い合わせチケット                                                                     |
| Web サイトのライブチャット | 対応                                                                          | 現時点では内蔵ウィジェットなし                                                         |
| 対応チャネル               | メール、WhatsApp、Facebook、Instagram、Telegram、SMS など                     | メール、WhatsApp、Slack、Microsoft Teams、Discord、飛書、WeChat カスタマーサービスなど |
| 顧客管理                   | 連絡先、顧客属性、会話履歴                                                    | 顧客企業、連絡先、契約サービスと有効期間                                               |
| 顧客向けセルフサービス     | ヘルプセンター、ナレッジベース                                                | 顧客向けチケットポータル、ヘルプセンター、ナレッジベース                               |
| チーム連携                 | 会話の割り当て、チーム管理、社内メモ                                          | チケットの割り当て、社内メモ、関連タスク、社内承認                                     |
| SLA 管理                   | セルフホスト版では Enterprise Edition で自動化ルールにより SLA ポリシーを適用 | 契約サービスとチケットの優先度に応じて対応期限を算出                                   |
| 開発チームとの連携         | Linear などとの連携で Issue を作成、紐付け                                    | タスク管理を内蔵し、GitHub、Jira、Linear と連携                                        |
| AI 機能                    | Captain AI Assistant、Copilot など                                            | チケットのトリアージ、問題調査、返信案の作成、自動返信、翻訳など                       |
| AI の利用条件              | セルフホスト版では有料プランで提供。モデルサービスの設定が必要                | エージェント機能は無料。AI モデルは自社で接続                                          |
| 導入形態                   | クラウド SaaS、セルフホスト                                                   | セルフホスト                                                                           |
| ライセンス                 | MIT ライセンスと企業向け独自ライセンス                                        | NocoBase License                                                                       |
| GitHub                     | Chatwoot                                                                      | NocoSupport                                                                            |

## 顧客とのやり取りとチケット管理

### Chatwoot

Chatwoot は各チャネルに届いた顧客のメッセージを一つの受信トレイにまとめます。

例えば越境 EC では、商品の仕様はサイトのライブチャット、キャンペーンは Instagram、注文状況は WhatsApp で問い合わせる顧客もいます。

Chatwoot なら、担当者は SNS やチャットアプリを切り替えることなく、問い合わせへの対応、過去のやり取りの確認、他チームへの会話の割り当て、社内メモを使った情報共有ができます。

![1-1-chatwoot-conversation-inbox-pede25.png](https://static-docs.nocobase.com/1-1-chatwoot-conversation-inbox-pede25.png)

メッセージの送信元や顧客属性などに応じて、会話の割り当てやタグ付けを自動化することもできます。

![1-2-chatwoot-team-routing-sekyy1.png](https://static-docs.nocobase.com/1-2-chatwoot-team-routing-sekyy1.png)

### NocoSupport

NocoSupport は主に法人顧客に技術サポートやアフターサービスを提供するチーム向けです。

メール、チケットポータル、チャットツールから寄せられた問い合わせは、一つのチケット一覧に集約されます。担当者はチケット上で対応し、顧客が問い合わせに使ったチャネルから返信できます。

例えば、ソフトウェア会社の顧客から、システム更新後に一部の従業員がログインできないと連絡があったとします。担当者はまず製品のバージョンや契約サービス、過去に同様の問題があったかを確認し、開発チームと原因を調べる必要があるかもしれません。

NocoSupport では、顧客とのやり取り、社内メモ、対応タスク、承認履歴、AI エージェントの調査結果を同じチケットに紐付けられます。

![1-3-nocosupport-ticket-workspace-oju274.png](https://static-docs.nocobase.com/1-3-nocosupport-ticket-workspace-oju274.png)

顧客もチケットポータルにログインし、問い合わせ内容の確認、情報の追記、進捗の確認ができます。

![1-4-nocosupport-customer-portal-iyh9pj.png](https://static-docs.nocobase.com/1-4-nocosupport-customer-portal-iyh9pj.png)

## SLA と部門間の連携

B2B サポートでは、顧客ごとに契約サービスが異なり、応答や解決までに求められる時間も変わります。

例えば、ソフトウェア会社が標準サポートとプレミアムサポートを提供しているとします。標準プランでは営業時間内に技術サポートを受けられ、プレミアムプランでは週 7 日、24 時間対応で、応答時間も短くなります。

どちらも SLA（Service Level Agreement、サービスレベル合意）を管理できますが、設定方法と適用方法が異なります。

### SLA 管理

**Chatwoot**

Chatwoot では、初回応答時間（FRT）、次回応答時間（NRT）、解決時間（RT）の 3 指標を設定できます。管理者は複数の SLA ポリシーを作成し、自動化ルールで条件に合う会話に適用できます。

![2-1-chatwoot-sla-policy-zijbti.png](https://static-docs.nocobase.com/2-1-chatwoot-sla-policy-zijbti.png)

例えば、特定の技術サポートチームに会話を割り当てると、対応する SLA ポリシーが自動で適用されます。担当者は期限までの残り時間を確認でき、管理者は SLA レポートでチームの達成状況を把握できます。

![2-2-chatwoot-sla-report-6hq2ap.png](https://static-docs.nocobase.com/2-2-chatwoot-sla-report-6hq2ap.png)

[Chatwoot の公式 SLA ドキュメント](https://app.chatwoot.com/hc/user-guide/articles/1713167310-service-level-agreemtns)によると、作成済みの SLA ポリシーは直接編集できず、会話に適用すると解除できません。

セルフホスト版の Chatwoot で SLA ポリシーを利用できるのは Enterprise Edition です。

**NocoSupport**

NocoSupport では、SLA が顧客の契約サービスに直接紐付きます。

サービスカタログでサービスのランクを分け、サービスごとに営業時間とタイムゾーンを設定できます。初回応答時間、次回応答時間、解決時間はチケットの優先度別に指定できます。

![2-3-nocosupport-service-catalog-9h24b6.png](https://static-docs.nocobase.com/2-3-nocosupport-service-catalog-9h24b6.png)

例えば、次のように 2 種類のサービスを設定できます。


| サービス種別       | 対応時間               | 緊急チケットの初回応答時間 | 緊急チケットの解決時間 |
| ------------------ | ---------------------- | -------------------------- | ---------------------- |
| 標準サポート       | 月曜～金曜 9:00–18:00 | 1 時間                     | 1 営業日               |
| プレミアムサポート | 週 7 日、24 時間       | 15 分                      | 4 時間                 |

*上記は設定例です。実際のサービス契約に合わせて変更できます。*

顧客がサービスを契約したら、顧客企業のレコードに契約サービスとその開始日、終了日を登録できます。

![2-4-nocosupport-customer-service-dates-xm6ou2.png](https://static-docs.nocobase.com/2-4-nocosupport-customer-service-dates-xm6ou2.png)

チケットの受け付け時に、有効な契約サービス、チケットの優先度、営業時間に基づいて対応期限を算出します。有効なサービスがない場合はデフォルトのサービスを適用します。

担当者は一覧で期限間近のチケットや期限を過ぎたチケットを把握し、詳細画面で SLA の各指標の達成状況を確認できます。

詳しい設定方法は [NocoSupport のサービスと SLA に関するドキュメント](https://docs.nocobase.com/ja-JP/apps/support/services-and-sla/)をご覧ください。

### 開発タスクと社内承認

問い合わせには、担当者だけで解決できるものもあれば、開発、プロダクト、営業、経理などの部門の協力が必要なものもあります。

例えば、3 社がそれぞれメール、Slack、飛書で同じ不具合を報告したとします。修正は 1 回で済みますが、サポートチームは各社に進捗と最終結果を伝える必要があります。

**Chatwoot** では、社内メモや会話の割り当てを通じて連携できます。開発側の対応が必要な場合は、[Linear 連携](https://app.chatwoot.com/hc/user-guide/articles/1739949089-how-to-track-issues-and-features-with-linear-integration)を使い、会話画面から直接 Issue を作成したり、既存の Issue を紐付けたりできます。

![3-1-chatwoot-linear-issue-muxzls.png](https://static-docs.nocobase.com/3-1-chatwoot-linear-issue-muxzls.png)

**NocoSupport** では、担当者が開発タスクを一つ作成し、3 件のチケットをまとめて紐付けられます。タスクが完了すると各チケットの担当者に通知が届き、それぞれの顧客に返信できます。

![3-2-nocosupport-linked-tickets-soashc.png](https://static-docs.nocobase.com/3-2-nocosupport-linked-tickets-soashc.png)

開発チームがすでに GitHub、Jira、Linear を使っていれば、そこにタスクを同期することもできます。

NocoSupport には社内承認機能もあります。

例えば、製品の不具合による返金やサービス料金の追加割引を顧客から求められた場合、担当者はチケットから承認を申請し、責任者に審査を依頼できます。承認結果は顧客とのやり取りと同じチケットに残るため、後から簡単に確認できます。

![3-3-nocosupport-discount-approval-rim2au.png](https://static-docs.nocobase.com/3-3-nocosupport-discount-approval-rim2au.png)

## AI エージェントと自動化

Chatwoot と NocoSupport はどちらも、よくある質問への対応、資料の検索、返信案の作成を AI で支援します。

主な違いは、日々の業務のどこで AI を活用するか、どのような業務情報を参照できるかにあります。

### Chatwoot の Captain AI

Chatwoot の [Captain AI](https://app.chatwoot.com/hc/user-guide/articles/1738101283-captain-_-introduction) には、顧客向けの AI Assistant と担当者向けの Copilot があります。

**AI Assistant** は社内のナレッジベースや業務資料を参照し、管理者が設定した指示やルールに沿って回答します。対応できない場合は、会話を有人サポートに引き継げます。

![4-1-chatwoot-captain-handoff-wz2iaz.png](https://static-docs.nocobase.com/4-1-chatwoot-captain-handoff-wz2iaz.png)

**Captain Copilot** は、顧客とやり取りしている担当者を次のように支援します。

- 長い会話を要約する。
- 関連するナレッジベースの記事を探す。
- 文脈に沿った返信案を作成する。
- 返信の口調や表現を調整する。
- 顧客のメッセージや返信を翻訳する。

![4-2-chatwoot-copilot-draft-84bw9w.png](https://static-docs.nocobase.com/4-2-chatwoot-copilot-draft-84bw9w.png)

担当者は Copilot の返信案を入力欄に挿入し、確認や修正をしてから顧客に送信できます。

### NocoSupport のチケットのトリアージ、調査、返信

先ほどの、システム更新後に一部の従業員がログインできなくなった例を見てみましょう。

チケットが届くと、AI エージェントは顧客の説明をもとにトリアージを行い、次のような情報を調べます。

- 同じ顧客の過去のチケット。
- 他の顧客で発生した類似の問題。
- 社内ナレッジベースと公開ヘルプドキュメント。
- 関連する開発タスクと、アクセス権のある GitHub リポジトリ。

エージェントは調査結果と参照元をチケットに記録し、得られた情報から返信案を作成します。担当者は調査結果を確認し、必要に応じて返信案を修正してから送信できます。

![4-3-nocosupport-ticket-investigation-52d7q3.png](https://static-docs.nocobase.com/4-3-nocosupport-ticket-investigation-52d7q3.png)

**自動返信と担当者による確認**

まずは試験運用で返信の質を評価できます。システムが担当者による返信案の採用状況を記録し、所定の条件を満たすと自動返信を有効にできます。

担当者が返信したチケットには、以降エージェントは自動返信しません。

![4-4-nocosupport-trial-reply-2uruvg.png](https://static-docs.nocobase.com/4-4-nocosupport-trial-reply-2uruvg.png)

**エージェントの設定と評価**

企業は製品情報、サービスポリシー、業務の背景をエージェントに伝え、使用する Skills の確認や編集もできます。

![4-5-nocosupport-agent-background-09yzvi.png](https://static-docs.nocobase.com/4-5-nocosupport-agent-background-09yzvi.png)

Skills の変更や AI モデルの切り替え後は、既存の評価ケースを使って、チケットのトリアージ、返信案の作成、自動返信、翻訳などの精度を確認できます。

![4-6-nocosupport-agent-evaluations-bpemly.png](https://static-docs.nocobase.com/4-6-nocosupport-agent-evaluations-bpemly.png)

## ライセンスと利用費用

どちらも無料でセルフホストできますが、SLA、AI エージェント、権限のカスタマイズなどが必要になると、利用費用に違いが出ます。

### Chatwoot

Chatwoot は複数のライセンスを併用しています。`enterprise/` ディレクトリと別のライセンスが適用されるサードパーティ製コンポーネントを除き、コードには MIT ライセンスが適用されます。

Community Edition は無料で導入、改変できます。`enterprise/` ディレクトリのコードには企業向けの独自ライセンスが適用され、本番環境で使うには利用席数をカバーする有効なライセンスを購入する必要があります。

現在、セルフホスト版の Chatwoot には次の 3 プランがあります。


| 比較項目                     | Community Edition | Premium Support | Enterprise Edition |
| ---------------------------- | ----------------- | --------------- | ------------------ |
| 1 席あたりの月額             | 無料              | $19             | $99                |
| 10 席の月額平均              | $0                | $190            | $990               |
| マルチチャネル受信トレイ     | ✅                | ✅              | ✅                 |
| Captain AI                   | ❌                | ✅              | ✅                 |
| 音声通話                     | ❌                | ✅              | ✅                 |
| ブランディングのカスタマイズ | ❌                | ✅              | ✅                 |
| 担当者ごとの対応件数管理     | ❌                | ✅              | ✅                 |
| ロールと権限のカスタマイズ   | ❌                | ✅              | ✅                 |
| SAML SSO                     | ❌                | ❌              | ✅                 |
| SLA ポリシー                 | ❌                | ❌              | ✅                 |
| 監査ログ                     | ❌                | ❌              | ✅                 |

担当者が 10 人の場合、Captain AI を使えるプランの月額料金は 190 米ドルです。SLA ポリシー、SAML SSO、監査ログも必要なら、月額 990 米ドルになります。

セルフホスト環境で Captain AI を使うには、別途 AI モデルサービスの設定が必要で、モデルの利用料も発生します。

参考資料

- [Chatwoot セルフホスト版の料金](https://www.chatwoot.com/pricing/self-hosted-plans)
- [Chatwoot のオープンソースライセンス](https://github.com/chatwoot/chatwoot/blob/develop/LICENSE)
- [Chatwoot の企業向けライセンス](https://github.com/chatwoot/chatwoot/blob/develop/enterprise/LICENSE)

### NocoSupport

NocoSupport は [NocoBase License](https://github.com/nocobase/NocoSupport/blob/main/LICENSE.txt) を採用しています。コミュニティ版は Apache License 2.0 に追加条項を設けたもので、商用利用、ソースコードの改変、顧客向けアプリケーションの開発と納品が認められています。

コミュニティ版では、指定された NocoBase の表記とリンクを残す必要があります。AI アプリケーションやエージェントの開発プラットフォームを SaaS や PaaS として一般に提供する場合や、商用版と同一または実質的に類似する機能を持つ拡張機能を公開する場合には、別途制限があります。

NocoSupport では、チケット管理、複数チャネルとの接続、SLA、社内承認、AI エージェントなどを無料で利用できます。アプリ自体には担当者数に応じた課金がありません。

OpenAI のモデルや Claude、Gemini、DeepSeek、Qwen（通義千問）などを自社で選んで接続できます。Ollama 経由でローカルモデルを使うこともできます。

主な費用はサーバー、AI モデル、外部メッセージングサービス、システムの導入と保守にかかります。NocoBase の商用機能を追加する場合は、該当するライセンス費用も考慮する必要があります。

## 導入方法とカスタマイズ

### セルフホスト


| 比較項目         | Chatwoot                              | NocoSupport                                                     |
| ---------------- | ------------------------------------- | --------------------------------------------------------------- |
| 導入方法         | Linux、Docker、Kubernetes など        | Docker、ソースコードからの導入                                  |
| フロントエンド   | Vue.js                                | React                                                           |
| バックエンド     | Ruby on Rails                         | Node.js、Hono                                                   |
| データベース     | PostgreSQL                            | PostgreSQL、MySQL、SQLite                                       |
| 実行時の依存関係 | Ruby、Node.js、PostgreSQL、Redis など | ソースコードから実行する場合は Node.js 24 以上と pnpm 11 が必要 |
| 導入ドキュメント | Chatwoot デプロイガイド               | NocoSupport インストールガイド                                  |

どちらもセルフホストする場合は、システムの更新、データのバックアップ、セキュリティ対策、サーバーの増強を自社で行います。

### カスタム開発

Chatwoot では API、Webhook、外部アプリとの連携を使って、既存の CRM、EC プラットフォーム、その他の業務システムに接続できます。適用されるライセンスの範囲内でソースコードの改変も可能です。

NocoSupport は NocoBase をベースに開発されています。

**[NocoBase](https://www.nocobase.com/ja-JP/)**（現行バージョンは NocoBase 3）は、AI を活用した開発向けのオープンソースのアプリケーション基盤です。権限管理、ログイン認証、ワークフロー、ファイル管理、AI 連携など 30 を超える基本機能が用意されており、Claude Code や Codex などのコーディングツールを使って共通のアーキテクチャ上で業務システムを開発できます。

AI コーディングツールを使って、NocoSupport の既存機能を自社のサポート業務に合わせて拡張できます。例えば、次のような開発が可能です。

- チケット詳細画面に顧客の製品バージョン、契約情報、注文履歴を追加する。
- 顧客ランクや返金額に応じて承認フローを分ける。
- 既存の CRM、ERP、プロジェクト管理システムと連携する。

## Chatwoot と NocoSupport、どちらを選ぶべきか

Web サイトのライブチャット、WhatsApp、Facebook、Instagram などで購入前の相談や購入後の問い合わせに対応し、一つの受信トレイで管理したいチームには **Chatwoot** が向いています。基本的なマルチチャネル対応に必要な機能は無料の Community Edition でほぼ揃います。

法人顧客への技術サポートが中心で、契約サービスに応じた SLA 管理や社内承認が必要な場合や、開発チームと一緒に顧客の問題を継続して追う場合は、**NocoSupport** が向いています。

AI モデルを自社で選びたい企業や、Claude Code や Codex などでサポートシステムをさらにカスタマイズしたい企業にとっても、NocoSupport は有力な候補です。

NocoSupport は現在もベータ版です。[オンラインデモ](https://www.nocobase.com/ja-JP/solution-support/)で実際のチケット対応の流れを確認したり、[GitHub](https://github.com/nocobase/NocoSupport) からソースコードを取得して自社環境に導入し、テストしたりできます。

この記事が参考になりましたら、サポートシステムを検討中の同僚やご友人にもぜひご紹介ください。


**関連記事**

* [ServiceNow ITAM vs NocoITAM：IT 資産管理機能・AI・料金を比較](https://www.nocobase.com/ja-JP/blog/servicenow-itam-vs-nocoitam/)
* [Snipe-IT vs NocoITAM：IT 資産管理機能・AI・料金を比較](https://www.nocobase.com/ja-JP/blog/snipe-it-vs-nocoitam/)
* [InvGate vs NocoITAM：IT 資産管理機能・AI・料金を比較](https://www.nocobase.com/ja-JP/blog/invgate-vs-nocoitam/)
* [Coding Agent で開発した企業の社内システムを長期的に安全かつ適切に管理・保守する方法](https://www.nocobase.com/ja-JP/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：オープンソース AI CRM の比較](https://www.nocobase.com/ja-JP/blog/twenty-vs-nococrm/)
* [企業で AI を安全に活用するには？オープンソース・セルフホスト AI プラットフォーム 7 選](https://www.nocobase.com/ja-JP/blog/secure-ai-platforms-for-business/)
* [24 のオープンソース AI プラットフォーム：個人・チーム・企業向け](https://www.nocobase.com/ja-JP/blog/open-source-ai-platforms-individuals-teams/)
* [企業の AI 導入に使えるセルフホスト対応オープンソースプロジェクト 10 選](https://www.nocobase.com/ja-JP/blog/open-source-enterprise-ai-platforms-github/)
* [AI Coding からアプリケーションガバナンスへ：増え続ける社内アプリをどう管理するか](https://www.nocobase.com/ja-JP/blog/from-ai-coding-to-application-governance/)
* [NocoBase を活用して既存の企業システムに AI を導入する方法](https://www.nocobase.com/ja-JP/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
