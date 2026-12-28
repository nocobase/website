自動返信、チケットのトリアージ、ナレッジベースの検索、返信案の作成などに AI を活用できるサポートシステムが増えています。ただし、日々のサポート業務で AI が担う役割は製品によって異なります。

**[Intercom](https://www.intercom.com/)** は、AI エージェントが自力で顧客の問題を解決することを重視しています。[Fin AI Agent](https://fin.ai/) にナレッジベース、業務フロー、外部ツールを設定すると、顧客への直接回答や業務データの照会に加え、一部の業務処理まで任せられます。

2026 年に Intercom は社名を Fin に変更しました。カスタマーサービスプラットフォームの名称は引き続き Intercom です。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---

**[NocoSupport](https://www.nocobase.com/ja-JP/solution-support/)** は NocoBase を基盤とするオープンソースの問い合わせチケット管理システムです。現在はベータ版で、主に B2B サポートチーム向けに設計されており、セルフホストに対応しています。

NocoSupport では、チケットを軸に顧客企業、契約サービス、SLA、開発タスクを管理します。AI エージェントはチケットのトリアージ、問題調査、返信案の作成を担当します。必要に応じて自動返信も有効にできます。

設計の違いを一言で表すと、Intercom は「**AI ファースト**」、NocoSupport は「**チケットファースト**」です。

実際の業務ではどのような違いが生まれるのでしょうか。自社に合うのはどちらでしょうか。

## AI エージェントにどこまで任せられるか

顧客が注文の配送先を変更したいとします。AI は手順を案内するだけでなく、注文状況を照会し、変更できるか判断して、実際に住所を書き換えるところまで対応できるでしょうか。

### Intercom で顧客の依頼を Fin に任せる

Fin の [Procedures](https://fin.ai/procedures) では、複数のステップからなる業務フローを設定できます。自然言語で処理ルールを記述し、条件分岐の設定、コードの埋め込み、外部データコネクタの呼び出しができます。必要に応じて、人による承認や担当者への引き継ぎも組み込めます。

![1-1-intercom-fin-procedure-branches](https://static-docs.nocobase.com/1-1-intercom-fin-procedure-branches-5s7kvk.png)

例えば、注文管理システムと接続したら、Fin に次の手順を設定できます。

1. 顧客の注文情報を取得する。
2. 現在の発送状況を確認する。
3. 配送先の変更条件を満たしているか判断する。
4. 注文管理システムを呼び出し、配送先を更新する。
5. 変更結果を顧客に伝える。

発送済みの場合や、依頼が設定したルールの範囲を超える場合は、担当者に引き継げます。

公開前には Simulations で複数回のやり取りを含む会話をまとめてシミュレーションし、さまざまな状況での処理結果を確認できます。手順を変更した後も、既存のテストケースを再実行できます。

![1-2-intercom-fin-simulations](https://static-docs.nocobase.com/1-2-intercom-fin-simulations-ozb8tz.png)

### NocoSupport で担当者の調査と問題解決を支援する

ソフトウェアの更新後に一部の機能が使えなくなったと連絡があれば、担当者は過去のチケットや製品ドキュメント、顧客が使っているバージョン、開発チームの対応履歴などを調べる必要があります。

NocoSupport の調査エージェントは、同じ企業の過去のチケット、他社での類似事例、ナレッジベース、関連タスク、アクセス権のある GitHub リポジトリを検索できます。調査結果と参照元は一つの社内メモにまとめます。

その情報をもとに、エージェントはチケットを要約し、次の対応を提案します。担当者が確認、修正できる返信案も作成できます。

![1-3-nocosupport-investigation-run](https://static-docs.nocobase.com/1-3-nocosupport-investigation-run-jguf1e.png)

自動化に適したよくある質問については、まず試験運用で返信の質を評価し、条件を満たしてから[自動返信](https://docs.nocobase.com/ja-JP/apps/support/auto-reply/)を有効にできます。

![1-4-nocosupport-trial-reply](https://static-docs.nocobase.com/1-4-nocosupport-trial-reply-58xyux.png)

自社の製品やサービス基準に合わせて、エージェントが使う Skills を編集できます。AI モデルの切り替えや Skills の変更後は、既存の[評価ケース](https://docs.nocobase.com/ja-JP/apps/support/evaluations/)でトリアージ、調査、返信などの精度を確認できます。

![1-5-nocosupport-agent-evaluations](https://static-docs.nocobase.com/1-5-nocosupport-agent-evaluations-wlqnpg.png)

### AI エージェントの機能比較


| 比較項目                 | Intercom（Fin）                                                      | NocoSupport                                                                          |
| ------------------------ | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| AI の主な役割            | 問い合わせの自動処理と設定済みの業務フローの実行                     | チケットのトリアージ、問題調査、返信案の作成、チーム連携の支援                       |
| 自動返信                 | 対応                                                                 | 試験運用を経て条件を満たすと利用可能                                                 |
| 問題調査                 | ナレッジベース、業務フロー、外部データコネクタから情報を取得         | 過去のチケット、ナレッジベース、関連タスク、アクセス権のある GitHub リポジトリを検索 |
| 外部システムでの業務処理 | Procedures とデータコネクタを使って実行可能                          | 内蔵エージェントは主にチケット対応を担当                                             |
| 人による対応             | 承認や有人対応への切り替えルールを設定可能                           | 担当者が返信案を確認。自動返信は別途設定                                             |
| AI のテスト              | Simulations で複数ターンの会話をシミュレーションし、回帰テストを実施 | Skills の評価セットと実行結果の比較                                                  |
| 音声サポート             | Fin Voice に対応                                                     | 現時点では未対応                                                                     |
| モデルの選択             | Fin の AI サービスを使用                                             | ローカルモデルを含め、独自に選択可能                                                 |

## 顧客企業とサービス契約をどう管理するか

B2B サポートでは、1 社に複数の連絡窓口があることも珍しくありません。契約するサービスのランクや期間、求められる応答時間も企業によって異なります。

例えば、ソフトウェア会社が次の 2 種類の技術サポートを提供しているとします。

- **標準サポート**：営業日に対応し、優先度の高いチケットには 4 時間以内に初回返信を行います。
- **プレミアムサポート**：週 7 日、24 時間対応し、優先度の高いチケットには 30 分以内に初回返信を行います。

**Intercom** の企業管理機能（Companies）では、サービスのランクや契約満了日などをカスタム属性に記録できます。Workflows と組み合わせて、対応する SLA（サービスレベル合意）ポリシーを設定できます。

![2-1-intercom-company-contacts](https://static-docs.nocobase.com/2-1-intercom-company-contacts-etq9hg.png)

例えば、プレミアムサポートを契約している顧客との会話には、30 分以内の初回返信を求める SLA ポリシーをワークフローで適用できます。

![2-2-intercom-workflow-sla](https://static-docs.nocobase.com/2-2-intercom-workflow-sla-ch2tm4.png)

Intercom で SLA 機能を使うには Expert プランの契約が必要です。

**NocoSupport** では顧客企業と連絡先、契約サービスを紐付けます。サービスカタログで各ランクの営業時間を設定し、チケットの優先度別に初回応答、次回応答、解決の期限を指定できます。

![2-3-nocosupport-service-sla](https://static-docs.nocobase.com/2-3-nocosupport-service-sla-bc2jys.png)

契約後は、顧客企業のレコードにサービス名、開始日、有効期限を直接登録できます。

![2-4-nocosupport-purchased-service](https://static-docs.nocobase.com/2-4-nocosupport-purchased-service-grkmhn.png)

チケット作成時に、有効な契約サービスとチケットの優先度に基づいて対応期限を計算します。有効な契約がない場合はデフォルトのサービスを適用します。

担当者は一覧で期限間近のチケットや期限を過ぎたチケットを把握し、詳細画面で [SLA](https://docs.nocobase.com/ja-JP/apps/support/services-and-sla/) の各指標の達成状況を確認できます。

![2-5-nocosupport-ticket-sla](https://static-docs.nocobase.com/2-5-nocosupport-ticket-sla-akl7wf.png)

## 開発チームとの連携や社内承認をどう進めるか

複数の顧客から同じ不具合が報告された場合、サポートチームは影響を受けた顧客を記録し、開発の進捗を追い、修正後に各社へ連絡する必要があります。

**Intercom** の [Tracker チケット](https://www.intercom.com/help/en/articles/8300295-when-to-use-tracker-tickets)を使うと、同じ問題に関する複数の会話やチケットをまとめて紐付けられます。

![3-1-intercom-tracker-reports](https://static-docs.nocobase.com/3-1-intercom-tracker-reports-9hgpps.png)

サポートチームは進捗を一元管理し、Messenger やメールで対象の顧客に最新情報を一斉送信できます。Jira や Linear などとの連携を通じて開発チームと協力することもできます。

![3-2-intercom-tracker-bulk-reply](https://static-docs.nocobase.com/3-2-intercom-tracker-bulk-reply-5wmm7l.png)

**NocoSupport** のトリアージエージェントは、過去 30 日間に同じ問題が報告されたチケットを特定できます。担当者が内容を確認したら、開発タスクを一つ作成し、複数の顧客チケットを紐付けられます。

![3-3-nocosupport-similar-tickets](https://static-docs.nocobase.com/3-3-nocosupport-similar-tickets-zj3scf.webp)

開発チームが GitHub、Linear、Jira、NocoBase Studio を使っていれば、既存の課題を紐付けたり、新しい課題を作成したりして進捗を追えます。

タスクが完了すると、関連する各チケットのタイムラインに完了が記録され、担当者に通知が届きます。

![3-4-nocosupport-linked-tickets](https://static-docs.nocobase.com/3-4-nocosupport-linked-tickets-5tywfw.png)

## どのような問い合わせチャネルに対応しているか

Intercom は Web サイトやアプリ内でのやり取りに豊富な機能を備え、メール、WhatsApp、Slack などにも対応しています。NocoSupport は B2B チームが日常的に顧客と使う共有グループチャット、メール、チケットポータルを重視しています。

![4-1-intercom-messenger-settings](https://static-docs.nocobase.com/4-1-intercom-messenger-settings-63n7r4.png)


| 比較項目                             | Intercom（Fin）                     | NocoSupport                                             |
| ------------------------------------ | ----------------------------------- | ------------------------------------------------------- |
| Web サイトとアプリ内のライブチャット | 対応                                | 現時点では内蔵ウィジェットなし                          |
| メール                               | 対応                                | 対応                                                    |
| WhatsApp                             | 対応                                | 対応                                                    |
| Slack、Slack Connect                 | 対応                                | 共有チャンネルとの連携に対応                            |
| Discord                              | 対応                                | 対応                                                    |
| Microsoft Teams                      | Fin を導入可能                      | チャンネル連携に対応                                    |
| 飛書                                 | 外部ツールで連携可能                | 標準対応                                                |
| WeChat                               | 外部アプリで接続可能                | WeCom（企業微信）経由の WeChat カスタマーサービスに対応 |
| 音声サポート                         | 対応                                | 現時点では未対応                                        |
| 導入形態                             | クラウド SaaS                       | セルフホスト                                            |
| ソースコードのカスタマイズ           | API、ワークフロー、アプリ連携で拡張 | ソースコードを公開し、カスタム開発に対応                |

NocoSupport では、Slack、Microsoft Teams、Discord、飛書などのグループやチャンネルを顧客企業に紐付けられます。

![4-2-nocosupport-group-bindings](https://static-docs.nocobase.com/4-2-nocosupport-group-bindings-ggvbe1.webp)

例えば、ソフトウェア会社が顧客企業ごとに専用の飛書グループを設けているとします。顧客がボットにメンションして問い合わせると、チケットが作成され、顧客の所属企業と有効な契約サービスが特定されます。担当者がチケットから送った返信も元のグループに届きます。

## 導入方法とカスタマイズ

**Intercom** は SaaS のため、サーバーを自社で構築、保守する必要がありません。カスタム属性、Workflows、API、アプリマーケットプレイスを使って既存のサポート業務を拡張できます。

**NocoSupport** はセルフホストに対応し、アプリケーション、データベース、実行環境を自社で管理できます。DeepSeek、OpenAI、Claude、Gemini、Qwen（通義千問）などから AI モデルを選択でき、自社で運用するモデルも接続できます。外部モデルを使う場合、データの処理範囲は実際の設定と提供元のデータポリシーによって異なります。

![5-1-nocosupport-agent-model](https://static-docs.nocobase.com/5-1-nocosupport-agent-model-zs820e.png)

NocoSupport の基盤である [NocoBase](https://www.nocobase.com/ja-JP/)（現行バージョンは NocoBase 3）は、AI を活用した開発向けのオープンソースのアプリケーション基盤です。権限管理、ログイン認証、ワークフロー、ファイル管理、AI 連携など 30 を超える基本機能を備えています。

Claude Code や Codex などの AI コーディングツールを使って、NocoSupport の既存機能をもとにカスタム開発を進められます。

例えば、チケット詳細画面に顧客の製品バージョン、購入済みモジュール、アップグレード履歴を追加したり、既存の CRM、ERP、開発管理システムと連携したりできます。

## Intercom と NocoSupport の利用費用を比較

Intercom の利用費用は主に、担当者のシート料金、Fin AI Agent の利用料、オプションの追加料金で構成されます。

![6-1-intercom-fin-outcomes](https://static-docs.nocobase.com/6-1-intercom-fin-outcomes-rl8ssl.png)

### Fin の料金体系

Fin は成果（Outcome）ごとに課金されます。1 件あたりの料金は、通常のデジタルチャネルでは **0.99 米ドル**、Fin Voice の音声対応では **1.99 米ドル**です。

次のような場合に、課金対象の成果としてカウントされることがあります。

- 顧客が Fin によって問題が解決したと確認した場合。
- Fin が回答し、初回回答から 48 時間以内に顧客が追加のサポートを求めなかった場合。
- Fin が設定済みの手順を完了し、手順どおりに担当者や別のワークフローに引き継いだ場合。

一つの会話で成果に対する課金は最大 1 回です。Fin が回答できずにそのまま担当者に引き継ぐ場合と、設定された手順を完了してから引き継ぐ場合では、課金ルールが異なります。

詳しくは [Fin 公式の成果課金ガイド](https://fin.ai/help/en/articles/13975800-fin-pricing-outcomes)をご覧ください。

### 10 人のサポートチームにかかる費用

担当者が 10 人いる企業が SLA を利用し、全員分の Copilot 無制限プランを契約するとします。通常のデジタルチャネルで Fin の課金対象となる成果は月 1,000 件とします。

公式の年払い料金をもとに計算した内訳は次のとおりです。


| 費用項目                                    | Intercom                        | NocoSupport                        |
| ------------------------------------------- | ------------------------------- | ---------------------------------- |
| 基本ソフトウェア料金                        | Expert、1 席あたり月額 $132     | アプリ自体は無料                   |
| AI による担当者支援                         | Copilot、1 席あたり月額 $29     | AI エージェント機能は無料          |
| 10 人分の月額固定ソフトウェア料金           | $1,610                          | $0                                 |
| Fin の課金対象となる成果が月 1,000 件の場合 | $990                            | 成果課金なし。モデル費用は別途発生 |
| 上記のソフトウェアと AI サービスの月額合計  | $2,600                          | モデルの実際の利用量による         |
| 上記のソフトウェアと AI サービスの年間合計  | $31,200                         | モデルの実際の利用量による         |
| サーバーとインフラ                          | SaaS 料金に基本の実行環境を含む | 自社負担                           |
| 導入と保守                                  | サービス提供元がインフラを保守  | 自社で対応                         |

NocoSupport は [NocoBase License](https://github.com/nocobase/NocoSupport/blob/main/LICENSE.txt) を採用しています。アプリ自体には担当者数や AI の処理成果に応じた課金はありません。主な費用はサーバー、AI モデルの呼び出しやローカル実行、外部サービス、システムの導入と保守にかかります。

## Intercom と NocoSupport、どちらを選ぶべきか

毎日同じような問い合わせが大量に届き、顧客への直接回答、注文の照会、設定済みの業務フローの実行を AI に任せたい場合は、**Intercom と Fin AI Agent** が候補になります。Web サイトやアプリ、音声で顧客とやり取りしたいチームにも向いています。

法人向けの技術サポートが中心で、契約サービスに応じて SLA を管理し、開発チームと共同で問題を解決する機会が多いなら、**NocoSupport** が候補になります。特に、自社での運用や AI モデルの選択、AI コーディングツールによる業務フローのカスタマイズを希望する場合に適しています。

NocoSupport は現在もベータ版です。[オンラインデモ](https://www.nocobase.com/ja-JP/solution-support/)でチケット対応の流れを確認したり、[GitHub](https://github.com/nocobase/NocoSupport) からソースコードを取得して自社環境に導入し、テストしたりできます。

この記事が参考になりましたら、サポートシステムを検討中の同僚やご友人にもぜひご紹介ください。


**関連記事**

* [Zendesk vs. NocoSupport：B2B カスタマーサポートにはどちらが適しているか](https://www.nocobase.com/ja-JP/blog/zendesk-vs-nocosupport/)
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
