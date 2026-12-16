InvGate と NocoITAM は、いずれも IT 資産管理（ITAM）システムです。IT チームのデバイス管理、ソフトウェアライセンス管理、調達コスト管理を支援しますが、それぞれ重視する領域が異なります。

InvGate Asset Management は商用の IT 資産管理製品です。ネットワーク上のデバイスの自動検出やソフトウェアライセンスのコンプライアンス管理を得意とし、InvGate のサービスデスク製品と組み合わせて利用することもできます。

NocoITAM は、NocoBase をベースに構築された、セルフホスト可能なオープンソースの IT 資産管理システムです。AI エージェントを標準搭載しているほか、既存の NocoITAM をベースに、Claude Code や Codex などのコーディングエージェントを活用して、自社の IT 資産管理業務に合わせてシステムを変更・拡張できます。

---

💬 こんにちは！NocoBase ブログをお読みいただきありがとうございます。NocoBase は企業向けアプリケーション開発のためのオープンソースプラットフォームで、業務システムの構築と継続的な改善に AI を参加させることができます。ぜひ [GitHub](https://github.com/nocobase/nocobase) もご覧ください。

---

## InvGate

**InvGate には、InvGate Asset Management と InvGate Service Management の 2 つの製品があります。** それぞれ個別に契約し、料金を支払う必要があります。本記事では主に Asset Management を比較しますが、NocoITAM に標準搭載されている承認や入退社対応の機能は InvGate では Service Management が提供するため、これらについても取り上げます。Asset Management は資産検出、ハードウェア・ソフトウェアのインベントリ管理、ライセンスコンプライアンス、契約・サプライヤー管理、CMDB（構成管理データベース。IT コンポーネントとその依存関係を記録するもの）を担当します。Service Management はサービスデスク製品であり、チケット、サービスカタログ、承認、自動化ワークフローを管理します。

![1-1-invgate-asset-profile-wvctdb.jpg](https://static-docs.nocobase.com/1-1-invgate-asset-profile-wvctdb.jpg)

- 公式サイト：[https://invgate.com/](https://invgate.com/)
- 料金：[https://invgate.com/pricing](https://invgate.com/pricing)
- 導入形態：クラウド SaaS、オンプレミス（Enterprise プランのみ）

## NocoITAM

**NocoITAM は NocoBase をベースに構築されたオープンソースの IT 資産管理システムで、現在はベータ版です。Apache License 2.0 を採用しています。**

NocoBase は AI による開発を想定したオープンソースのアプリケーション基盤です。現行世代は NocoBase 3 で、従来の AI 搭載ノーコード開発プラットフォームである NocoBase 2 も引き続きメンテナンスされています。企業は NocoITAM の既存機能を活用しながら、Claude Code や Codex などのコーディングツールを使って、自社の資産管理要件に合わせたカスタマイズ開発を行えます。

NocoITAM はデバイス、付属品、消耗品、部品、ソフトウェアライセンスを一元管理し、調達、入荷・入庫、割り当て、貸し出し、修理、棚卸し、廃棄までのライフサイクル全体をカバーします。

システムには 3 つの AI Agent が搭載されています。対話型の資産管理アシスタントと、バックグラウンドで動作する承認アシスタント、MDM 差異対応 Agent です。企業は利用する AI モデルを自由に選択でき、自社でホストしたモデルにも接続できます。

![2-1-nocoitam-to-dos-v9tqvo.png](https://static-docs.nocobase.com/2-1-nocoitam-to-dos-v9tqvo.png)

- 公式サイト：[https://www.nocobase.com/solution-itam/](https://www.nocobase.com/solution-itam/)
- GitHub：[https://github.com/nocobase/NocoITAM](https://github.com/nocobase/NocoITAM)
- 製品ドキュメント：[NocoITAM ドキュメント](https://docs.nocobase.com/zh-CN/apps/itam/)
- 導入形態：オープンソース、セルフホスト

以下では、資産検出と資産台帳、調達と承認、MDM 連携、入退社対応、AI 機能、料金と導入形態の 6 つの観点から両製品を比較します。

## 資産検出と資産台帳

**InvGate の中核となる機能は自動検出です。** Windows、macOS、Linux、Android にインストールできる情報収集エージェントを提供するほか、SNMP、WMI、SSH などを利用したエージェントレスのネットワークスキャンにも対応しています。AWS や Azure のクラウドリソース、Apple Business Manager のデバイスも検出できます。さらに、ソフトウェアインベントリ、ソフトウェア名の正規化、利用状況の集計、ライセンスコンプライアンスレポート、契約・サプライヤー管理、減価償却の試算、保証期限の通知、CMDB の可視化といった機能を提供します。多数のデバイスが各地に分散し、ネットワーク上に何が存在するのかを正確に把握する必要がある組織にとって、これが InvGate の大きな強みです。

![3-1-invgate-discovery-results-mlvhm9.jpg](https://static-docs.nocobase.com/3-1-invgate-discovery-results-mlvhm9.jpg)

**NocoITAM はネットワークスキャンを行いません。** デバイス情報は手動登録、CSV インポート、調達品の入荷・入庫、Microsoft Intune や Jamf Pro との同期によって取得します。資産台帳では、個別に管理するデバイス、数量で管理する付属品・消耗品・部品、ソフトウェアライセンスを扱います。

- デバイスには所有形態（自社所有、リース、借用、従業員の私物）、保証、減価償却方法、帳簿価額を記録します。システムは毎月、減価償却額を自動で再計算します。
- ソフトウェアライセンスは永続ライセンスとサブスクリプションに分かれます。ライセンス枠を従業員またはデバイス単位で割り当てられ、契約枠の超過やサブスクリプションの未割り当て枠が多すぎないかを確認できます。
- 修理、棚卸し、廃棄はそれぞれ独立した伝票で管理し、各記録の履歴をすべて保持します。

![3-2-nocoitam-disposals-zokbzt.png](https://static-docs.nocobase.com/3-2-nocoitam-disposals-zokbzt.png)

両製品とも資産のライフサイクル全体を管理できます。主な違いは、資産情報の取得方法と、その後の管理方法です。InvGate はネットワーク上のデバイスを自動検出し、ソフトウェアの利用状況やライセンスコンプライアンスと合わせて管理します。一方、NocoITAM は資産台帳を基盤として、調達、在庫、従業員への割り当て、デバイス情報の照合などの業務フローを関連付けます。

## 調達と承認

**InvGate** の発注書機能は、Asset Management の Pro プランと Enterprise プランに含まれています。InvGate のブログによると、発注書は下書き、承認済み、発注済み、一部入荷済み、入荷済み、クローズなどのステータスを経て処理され、明細ごとに資産レコードを作成できます。サービスカタログから調達申請を行い、多段階承認、並列承認、条件付き承認などのフローを設定したい場合は、InvGate Service Management を別途契約できます。

![4-1-invgate-purchase-order-l6lnnn.png](https://static-docs.nocobase.com/4-1-invgate-purchase-order-l6lnnn.png)

**NocoITAM** は調達と承認を同じシステムで管理します。発注書を提出すると承認フローに入り、承認後に発注を行います。入荷時には明細ごとに入庫し、デバイスには資産番号が自動で付与されます。発注書が承認申請されると、**承認アシスタント**が承認者に代わって次の項目を確認します。

- 同じモデルや同じカテゴリに、すぐに割り当てられる在庫デバイスや遊休デバイスがあるか。
- そのモデルの過去の調達単価はいくらか。
- 過去の類似申請がどのように承認されたか。
- 申請理由が十分に記載されているか。

確認後、承認アシスタントは対応案を提示し、承認コメントの下書きを作成します。例えば、ある部門がパソコン 5 台の購入を申請し、条件に合う同一モデルのデバイスが在庫に 3 台ある場合、既存在庫を優先的に利用し、残りの 2 台だけを購入するよう提案できます。

![4-2-nocoitam-approval-inbox-2tex7m.png](https://static-docs.nocobase.com/4-2-nocoitam-approval-inbox-2tex7m.png)

承認者はこれらの情報をもとに申請を承認するかどうかを判断し、在庫状況を把握していないことによる重複購入を減らせます。

## MDM 連携

**InvGate** は Microsoft Intune、Jamf、SOTI MobiControl、SCCM などのデバイス管理プラットフォームに加え、Entra ID、Okta、Google Workspace などの ID 管理プラットフォームとの連携に対応しています。料金ページによると、これらの連携はすべてのプランで利用できます。同期したデータは資産インベントリと CMDB に取り込まれ、自動検出の結果と合わせて利用されます。

![5-1-invgate-discovery-sources-intune-hn0ua1.jpg](https://static-docs.nocobase.com/5-1-invgate-discovery-sources-intune-hn0ua1.jpg)

**NocoITAM** は現在、Microsoft Intune と Jamf Pro に対応しています。毎晩データを同期し、シリアル番号をもとに資産台帳と照合します。同期後、**MDM 差異対応 Agent** は検出された差異を対応計画にまとめ、適切な担当者へ割り当てます。

- 利用者が資産台帳と一致しない場合は、デバイス担当者に割り当て、MDM の情報に従って更新します。
- MDM に存在するものの資産台帳に登録されていないデバイスは、資産管理者に登録を依頼します。
- 長期間オンラインになっておらず、返却済みかどうか判断できないデバイスは「手動対応が必要」とし、その理由を記載します。

担当者は受信トレイで各差異への対応案と理由を確認し、実行する操作を選択して、確認後に一括処理できます。追加確認が必要な項目や MDM プラットフォーム側で操作する必要がある項目は別途一覧化され、該当する担当者に引き継がれます。

![5-2-nocoitam-mdm-review-s9cmeg.png](https://static-docs.nocobase.com/5-2-nocoitam-mdm-review-s9cmeg.png)

InvGate はより多くのデバイス管理プラットフォームと連携できます。一方、NocoITAM は照合結果を具体的な対応案にまとめ、担当者へ割り当てるところまで支援します。

## 入社・退社時の対応

**InvGate の入退社ワークフローテンプレートは Service Management が提供しており、別途契約が必要です。** 入社時は、マネージャーがフォームに入力し、人事部門の承認を経て Azure AD、Google Workspace、Okta などでアカウントを作成します。その後、IT 部門がデバイスを準備し、Asset Management で新入社員とデバイスを関連付けます。退社時は、退職面談、入退館権限の取り消し、各種アカウントの無効化、IT マネージャーによるデバイス返却の確認、資産状態の記録などを行います。部門を横断した連携と、アカウントの自動発行・無効化がこの仕組みの強みです。

![6-1-invgate-offboarding-workflow-wi377x.png](https://static-docs.nocobase.com/6-1-invgate-offboarding-workflow-wi377x.png)

**NocoITAM** の入退社対応は資産管理を中心としています。管理者は部門と職種ごとに**入社時の支給設定**を定義し、新入社員に支給するデバイス、付属品、ソフトウェアライセンス枠を指定します。

新入社員の部門、職種、入社日を登録すると、システムは支給設定に基づき、準備すべきデバイス、付属品、ソフトウェアライセンス枠を一覧表示します。新入社員の勤務地と一致し、保証期間がより長く残っている在庫デバイスを優先的に提案します。

![6-2-nocoitam-devices-7p0o1w.png](https://static-docs.nocobase.com/6-2-nocoitam-devices-7p0o1w.png)

在庫が不足している場合は、入社日までに入荷予定の発注書や、他の従業員の退社時に返却される予定のデバイスも確認します。それでも不足する場合は、不足数と発注期限を表示し、IT 担当者が調達計画を立てやすくします。

![6-3-nocoitam-purchase-order-detail-21l2bj.png](https://static-docs.nocobase.com/6-3-nocoitam-purchase-order-detail-21l2bj.png)

従業員が退社する際には、その従業員に割り当てられているデバイス、付属品、ライセンス枠、および担当している棚卸しなどの記録を一覧表示し、すべて完了するまで返却と引き継ぎの進捗を個別に管理します。

## AI 機能

**InvGate Asset Management** の AI 機能は、主に資産情報の検索、情報の補完、リスクの検出に利用されます。

- **スマート検索：** 自然言語で資産データを検索できます。
- **スマートレコメンデーション：** 更新が必要なハードウェア、未割り当てのライセンス、担当者のいない高額資産、保証期限が近い資産など、優先的に対応すべき項目を提示します。
- **Atlas：** デバイスの製造終了日やサポート終了日を補完します。管理者はフィールドごとに、自動入力、確認待ち、機能の無効化を設定できます。
- **MCP 連携：** Claude や Copilot などの外部 AI アシスタントから資産情報を検索できます。現在は読み取り専用です。

![7-1-invgate-dashboard-smart-search-cj3d5o.jpg](https://static-docs.nocobase.com/7-1-invgate-dashboard-smart-search-cj3d5o.jpg)

また、InvGate Service Management は仮想サービスアシスタント、チケットの分類、インテリジェントな振り分けなど、サービスデスク向けの AI 機能も提供しています。利用には別途契約が必要です。

**NocoITAM** には、異なる資産管理業務を担当する 3 つの AI Agent が搭載されています。


| AI Agent             | 動作方式         | 主な役割                                                                                 |
| -------------------- | ---------------- | ---------------------------------------------------------------------------------------- |
| 資産管理アシスタント | 対話型           | 資産情報を検索し、操作を提案する。ユーザーの確認後に実行する                             |
| 承認アシスタント     | 承認申請後に起動 | 在庫、遊休デバイス、過去の価格、類似申請を確認し、承認コメントの下書きを作成する         |
| MDM 差異対応 Agent   | 完全同期後に起動 | デバイス管理プラットフォームと資産台帳の差異を分析し、対応案を作成して担当者へ割り当てる |

![7-2-nocoitam-ai-agents-chat-i23wkz.png](https://static-docs.nocobase.com/7-2-nocoitam-ai-agents-chat-i23wkz.png)

これら 3 つの Agent に加えて、NocoITAM は一部の業務画面にも AI 機能を提供しています。例えば、サプライヤーの見積書や納品書を貼り付けると、AI が情報を抽出して発注書フォームに入力し、ユーザーが内容を確認して提出できます。

![7-3-nocoitam-purchase-capture-9wgeqx.png](https://static-docs.nocobase.com/7-3-nocoitam-purchase-capture-9wgeqx.png)

管理者は**業務ガイダンス**を通じて、自社の予算基準、デバイス構成基準、交換サイクルなどを設定できます。Agent は業務を処理する際にこれらを参照します。

企業は AI モデルとサービスプロバイダーを自由に選択でき、ローカル環境にデプロイしたモデルにも接続できます。実際のデータ送信範囲は、使用するモデル、外部サービス、関連設定によって異なります。

## 料金と導入形態


| 項目             | InvGate Asset Management                                                                                                                                      | NocoITAM                                                                |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| ライセンス形態   | 商用サブスクリプション、年払い                                                                                                                                | オープンソース、Apache License 2.0                                      |
| 課金単位         | IP デバイス単位。IP デバイス 1 台につき非 IP デバイス 2 台分の利用枠を含む                                                                                    | デバイス数やユーザー数による課金なし                                    |
| ソフトウェア料金 | Starter：年間 1,499 米ドル（IP デバイス 500 台を含む）、Pro：IP デバイス 1 台あたり年間 5 米ドル（年間 2,500 米ドルから）、Enterprise：年間 12,000 米ドルから | 無料                                                                    |
| サービスデスク   | Service Management の別途契約が必要。サービスデスクの担当者席数に応じた課金で、年間 1,499 米ドルから                                                          | 独立したサービスデスクシステムは含まない                                |
| 導入形態         | クラウド SaaS、オンプレミス（Enterprise のみ）                                                                                                                | セルフホスト                                                            |
| その他の費用     | 導入形態や利用するサービスによって異なる                                                                                                                      | サーバー、導入・保守、AI モデル利用料、必要に応じたカスタマイズ開発費用 |
| 試用方法         | 30 日間の無料トライアル                                                                                                                                       | オンラインデモまたは自社環境への導入。現在はベータ版                    |

InvGate のソフトウェアライセンス管理、サプライヤー管理、発注書などの機能は、Pro 以上のプランでのみ利用できます。NocoITAM は無料で導入・利用できますが、サーバー、日常的な保守、AI モデルに関する費用は企業自身が負担する必要があります。

## どちらを選ぶべきか

**多数の IT 資産を自動検出し、一元管理する必要がある場合は、InvGate を優先的に検討できます。**

多くのデバイスが各地に分散し、ソフトウェアライセンスのコンプライアンスを一元管理する必要がある企業に対して、InvGate は幅広い資産検出・管理機能を提供します。サービスデスクを通じたチケット対応、サービス申請、部門横断の入退社フローも必要な場合は、InvGate Service Management と組み合わせて利用できます。

**資産の利用率、調達コスト、業務フローの柔軟性を重視する場合は、NocoITAM を検討できます。**

例えば、新規調達前に既存在庫や遊休デバイスを優先的に活用したい場合、Intune や Jamf と資産台帳の差異を定期的に確認したい場合、新入社員が頻繁に入社するため、デバイスやソフトウェアライセンスを事前に準備したい場合などです。

NocoITAM はセルフホストに対応しており、企業は AI モデルを自由に選択できます。また、NocoBase を基盤として、Claude Code や Codex などのコーディングツールで独自の資産管理フローを開発できます。現在はベータ版のため、実際の業務要件とチームの導入・保守能力を踏まえて評価することをおすすめします。

具体的な操作フローは [NocoITAM オンラインデモ](https://solutions-cn.nocobase.com/itam/)で確認できます。また、[製品ドキュメント](https://docs.nocobase.com/zh-CN/apps/itam/)を参照し、自社環境に導入して評価することもできます。

この記事が役に立ったら、IT 資産管理システムの選定を進めている同僚や友人にもぜひ共有してください。

**関連記事**

* [Coding Agent で開発した企業の社内システムを長期的に安全かつ適切に管理・保守する方法 ](https://www.nocobase.com/ja-JP/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：オープンソース AI CRM の比較](https://www.nocobase.com/ja-JP/blog/twenty-vs-nococrm/)
* [企業で AI を安全に活用するには？オープンソース・セルフホスト AI プラットフォーム 7 選](https://www.nocobase.com/ja-JP/blog/secure-ai-platforms-for-business/)
* [24 のオープンソース AI プラットフォーム：個人・チーム・企業向け](https://www.nocobase.com/ja-JP/blog/open-source-ai-platforms-individuals-teams/)
* [企業の AI 導入に使えるセルフホスト対応オープンソースプロジェクト 10 選](https://www.nocobase.com/ja-JP/blog/open-source-enterprise-ai-platforms-github/)
* [AI Coding からアプリケーションガバナンスへ：増え続ける社内アプリをどう管理するか](https://www.nocobase.com/ja-JP/blog/from-ai-coding-to-application-governance/)
* [NocoBase を活用して既存の企業システムに AI を導入する方法](https://www.nocobase.com/ja-JP/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [AI と NocoBase で実際の業務システムを構築する方法：レンタカー管理システムの事例](https://www.nocobase.com/ja-JP/blog/build-car-rental-management-system-with-ai-and-nocobase/)
* [企業向けオープンソース AI Agent プラットフォーム 10 選：自動化から社内アプリまで](https://www.nocobase.com/ja-JP/blog/open-source-ai-agent-platforms-for-business/)
* [AI と NocoBase で本番運用できるチケット管理システムを構築する方法](https://www.nocobase.com/ja-JP/blog/build-production-ready-ticketing-system-with-ai/)
