### **🎉 新機能**

- **[client-v2]** モバイルページに「設定」ブロックを追加できるようにしました。ユーザーはページ内で利用可能なロールを切り替えたり、ログアウトしたりできます。 ([#11952](https://github.com/nocobase/nocobase/pull/11952?utm_source=chatgpt.com))
  参考ドキュメント：[モバイルレイアウト](https://docs.nocobase.com/cn/interface-builder/ui-layout/mobile?utm_source=chatgpt.com)

### **🚀 機能改善**

* **[undefined]**

  * 英語ドキュメントの NocoBase のアップグレード、SQL データテーブルの設定、ブロック間でのレコードの絞り込みに関する説明を改善しました。 ([#12067](https://github.com/nocobase/nocobase/pull/12067?utm_source=chatgpt.com))
    参考ドキュメント：[フィルターフォーム](https://nocode.docs.nocobase.com/cn/interface-builder/blocks/filter-blocks/form?utm_source=chatgpt.com) · [SQL データテーブル](https://nocode.docs.nocobase.com/cn/data-sources/collection-sql/?utm_source=chatgpt.com)
  * fork から作成された PR では、クライアントドキュメントのデプロイ処理をスキップするようにし、必要なシークレットがないことによるエラーを防止しました。 ([#10497](https://github.com/nocobase/nocobase/pull/10497?utm_source=chatgpt.com))
  * Feishu / Lark プラグインの紹介文に、ドイツ語、スペイン語、フランス語、インドネシア語、日本語、ポルトガル語、ベトナム語のバージョンを追加しました。 ([#12059](https://github.com/nocobase/nocobase/pull/12059?utm_source=chatgpt.com))
    参考ドキュメント：[Feishu / Lark](https://github.com/nocobase/nocobase/blob/develop/docs/docs/cn/plugins/@nocobase/plugin-feishu/index.md?utm_source=chatgpt.com)
  * v2 ドキュメントアシスタントのローカル起動手順を更新しました。 ([#11837](https://github.com/nocobase/nocobase/pull/11837?utm_source=chatgpt.com))
* **[client]** クライアントにペルシア語を追加し、クライアントと複数のプラグインでヨーロッパポルトガル語に対応しました。また、繁体字中国語、韓国語、日本語、フランス語の UI ラベルやメッセージを追加・改善しました。 ([#12062](https://github.com/nocobase/nocobase/pull/12062?utm_source=chatgpt.com))
  参考ドキュメント：[Locale index](https://github.com/nocobase/nocobase/blob/374755fbe2f190cee41a0f5fc2bf47c28b7510f4/locales/README.md?utm_source=chatgpt.com)
* **[AIワーカー]** 日本語 UI の AI 会話、ワークフロー、フォーム、設定画面で英語へのフォールバックを減らし、操作に関する案内をより分かりやすくしました。 ([#12060](https://github.com/nocobase/nocobase/pull/12060?utm_source=chatgpt.com))
* **[データテーブル：外部データへの接続（FDW）（非推奨）]** データテーブルプラグイン「外部データへの接続（FDW）」を非推奨としました。今後は、このプラグインがすでに有効になっているアプリケーションにのみ表示されます。 ([#11974](https://github.com/nocobase/nocobase/pull/11974?utm_source=chatgpt.com))
  参考ドキュメント：[外部データへの接続（FDW）](https://docs-cn.nocobase.com/handbook/collection-fdw?utm_source=chatgpt.com)
* **[AI: ナレッジベース]**

  * ナレッジベースの設定に日本語の説明を追加しました。また、マルチスペースでメンバーを削除しても、現在のスペースにのみ影響することを日本語の案内で明確にしました。
  * 商用プラグインの設定項目や案内メッセージにヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
* **[ワークフロー：Webhook トリガー]** ワークフローの Webhook 機能にヨーロッパポルトガル語の翻訳を追加しました。
* **[ワークフロー：サブフロー]** サブフロー機能にヨーロッパポルトガル語の翻訳を追加しました。
* **[マイグレーション管理]**

  * 日本語 UI に、移行環境のチェック、バックアップに関する警告、不足しているプラグインについての案内を追加しました。
  * マイグレーション管理にヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
* **[ファイルストレージ：S3 (Pro)]** S3 ストレージの設定画面にヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
* **[テンプレート印刷]** テンプレート印刷にヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
* **[認証：OIDC]** OIDC ログインにヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
* **[履歴]**

  * レコード履歴の設定項目と、行ごとに表示されるスナップショット同期の警告に日本語の翻訳を追加しました。
  * レコード履歴にヨーロッパポルトガル語の翻訳を追加しました。
* **[ワークフロー：承認]**

  * ワークフローの承認機能にヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
  * 承認フォーム、タスクカード、UI 移行に関する案内に日本語の説明を追加しました。
* **[データソース：外部 Oracle]** Oracle データソースにヨーロッパポルトガル語の翻訳を追加しました。
* **[監査ログ]** 監査ログにヨーロッパポルトガル語の翻訳を追加しました。
* **[メール管理]**

  * メール管理にヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
  * 日本語 UI の送信元メールアドレス、エイリアスの利用可否、メール同期の進行状況に関する案内を改善しました。
* **[アプリケーションスーパーバイザー]** 複数アプリケーションの管理、データベースのオプション、ログイン設定に関する日本語の案内を追加しました。
* **[認証：OAuth2]** OAuth2 のログイン、ログアウト、リダイレクト設定に日本語のラベルと説明を追加しました。
* **[WeCom]** WeCom ログインにヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
* **[DingTalk]**

  * DingTalk のログイン設定や通知カードのオプションに日本語のラベルと説明を追加しました。
  * DingTalk ログインにヨーロッパポルトガル語の翻訳を追加しました。
* **[認証：LDAP]** LDAP ログインにヨーロッパポルトガル語の翻訳を追加し、韓国語の翻訳も補完しました。
* **[Feishu / Lark]** Feishu / Lark のログイン、コールバック設定、メッセージオプションに日本語の翻訳を追加しました。

### **🐛 不具合修正**

* **[acl]**

  * レコード作成権限ですべての入力可能フィールドのチェックを外しても、フィールド値を書き込めてしまう問題を修正しました。また、「すべての権限」でのフィールド権限のマージ結果も修正しました。 ([#12041](https://github.com/nocobase/nocobase/pull/12041?utm_source=chatgpt.com))
    参考ドキュメント：[ロールの和集合](https://docs.nocobase.com/cn/users-permissions/acl/union?utm_source=chatgpt.com)
  * あるテーブルではグローバル権限を継承し、別のテーブルでは個別の権限を設定しているロールで、「すべての権限」に切り替えると一部の操作が表示されなくなる問題を修正しました。 ([#12005](https://github.com/nocobase/nocobase/pull/12005?utm_source=chatgpt.com))
    参考ドキュメント：[ロールの和集合](https://docs.nocobase.com/cn/users-permissions/acl/union?utm_source=chatgpt.com)
* **[client]** iframe の支払い権限に関する案内を修正し、ブラウザのポリシーによって現在のドキュメントで Payment Request API の使用が禁止されている場合、SecurityError が発生することを明確にしました。 ([#12065](https://github.com/nocobase/nocobase/pull/12065?utm_source=chatgpt.com))
* **[データソース：メインデータベース]** 継承テーブルのレコードを表示・編集する際に、無関係なデータテーブルを選択できてしまう問題を修正しました。対象テーブルの指定は省略できますが、指定する場合は有効なテーブル名が必要です。空値や互いに矛盾するテーブル名は拒否されるようにしました。 ([#12044](https://github.com/nocobase/nocobase/pull/12044?utm_source=chatgpt.com))
* **[ブロック：コメント]** 韓国語 UI で Actions ラベルを「작업」に統一しました。AI 設定画面の操作列も対象です。 ([#12064](https://github.com/nocobase/nocobase/pull/12064?utm_source=chatgpt.com))
* **[ファイルマネージャー]** Alibaba Cloud OSS のバケットで V4 署名が必須となっている場合に、ファイルのアップロードや署名付きダウンロードが失敗する問題を修正しました。 ([#12040](https://github.com/nocobase/nocobase/pull/12040?utm_source=chatgpt.com))
  参考ドキュメント：[OSS V4 署名へのアップグレードガイド](https://help.aliyun.com/zh/oss/developer-reference/guidelines-for-upgrading-v1-signatures-to-v4-signatures/?utm_source=chatgpt.com)
* **[データソース管理]** データソース一覧で、メインデータソースのデフォルト名が現在の表示言語に合わせて表示されるようにしました。 ([#12003](https://github.com/nocobase/nocobase/pull/12003?utm_source=chatgpt.com))
* **[カレンダー]** ワークフローのサンプル、監査ログにおけるアプリケーション再起動操作の名称、API ドキュメントの UI Schema 並び順インデックスの例を修正しました。 ([#12068](https://github.com/nocobase/nocobase/pull/12068?utm_source=chatgpt.com))
  参考ドキュメント：[ワークフローノード開発](https://nocode.docs.nocobase.com/cn/workflow/development/node?utm_source=chatgpt.com) · [監査ログ](https://nocode.docs.nocobase.com/cn/security/audit-logger/?utm_source=chatgpt.com)
* **[AIワーカー]** AI プラグインを有効にする際、PostgreSQL 上で MCP クライアントの上書き復元に失敗する問題を修正しました。 ([#11928](https://github.com/nocobase/nocobase/pull/11928?utm_source=chatgpt.com))
* **[ワークフロー]** 新版モバイルレイアウトの下部ナビゲーションにワークフローの Todo を追加できるようにしました。未処理件数の表示や、未処理・完了済みの承認の切り替え表示にも対応しました。 ([#11927](https://github.com/nocobase/nocobase/pull/11927?utm_source=chatgpt.com))
* **[UI テンプレート]** ブロックテンプレートとモーダルテンプレートの一覧で、2 ページ目以降を表示できない問題を修正しました。 ([#12000](https://github.com/nocobase/nocobase/pull/12000?utm_source=chatgpt.com))
* **[データテーブル：SQL]** データテーブルの設定を変更したり、フィールドを同期したりすると、保存済みの SQL 文が意図せず書き換わる場合がある問題を修正しました。 ([#11976](https://github.com/nocobase/nocobase/pull/11976?utm_source=chatgpt.com))
* **[ユーザー]** レコードの作成者や最終更新者が誤って表示される場合がある問題を修正しました。また、自動化ワークフローで指定したユーザーが保持されるようにしました。 ([#11978](https://github.com/nocobase/nocobase/pull/11978?utm_source=chatgpt.com))
* **[フロントエンドフローエンジン]** リレーションフィールドのドロップダウンで読み込まれたレコードが、ページ設定に保存されてしまう問題を修正しました。 ([#11923](https://github.com/nocobase/nocobase/pull/11923?utm_source=chatgpt.com))
* **[Office ファイルプレビュー]** V2 の添付ファイルプレビューで、「新しいウィンドウで開く」をクリックすると、現在の Office ドキュメントを別ウィンドウで表示できるようにしました。 ([#12001](https://github.com/nocobase/nocobase/pull/12001?utm_source=chatgpt.com))
* **[データテーブルフィールド：暗号化]** レコードを更新した際、暗号化フィールドの値が変更されていなくても、そのフィールドを監視するワークフローが実行されてしまう問題を修正しました。
* **[非推奨、使用しないでください！]** マルチアプリケーションとバージョン管理の韓国語 UI で、Actions を「작업」と表示するようにしました。
* **[ワークフロー：承認]**

  * 承認詳細がモバイルプレビューフレームの実際の幅に合わせて表示され、処理状態や承認の進行状況をすべて確認できるようにしました。
  * 承認ノードを保存すると、承認の転送や承認者の追加で設定した対象者の範囲がクリアされてしまう問題を修正しました。
  * 申請者の人数が多い場合に、承認ワークフローを削除する処理のパフォーマンスを改善しました。
* **[メール管理]** メール管理の韓国語 UI で、Actions を「작업」と表示するようにしました。
