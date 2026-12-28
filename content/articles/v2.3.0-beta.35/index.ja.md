### **🚀 機能改善**

- **[コメント（非推奨）]** プラグインマネージャーでカスタム変数と旧バージョンのコメントを非推奨として扱い、該当するプラグインがすでに有効になっているアプリケーションにのみ表示するようにしました。 ([#12479](https://github.com/nocobase/nocobase/pull/12479?utm_source=chatgpt.com))
  参考ドキュメント：[NocoBase 2.2 リリースノート](https://www.nocobase.com/zh-CN/blog/2.2.0/?utm_source=chatgpt.com)

### **🐛 不具合修正**

* **[undefined]**

  * ワークフロープラグインに組み込まれている Joi を 17.13.9 に、MCP サーバーに組み込まれている MCP SDK を 1.32.3 にアップグレードしました。 ([#12596](https://github.com/nocobase/nocobase/pull/12596?utm_source=chatgpt.com))
  * MCP サーバープラグインに組み込まれている `@hono/node-server` を 2.1.13 にアップグレードしました。このバージョンには、HTTP リクエスト処理に関するセキュリティ修正が含まれています。 ([#12603](https://github.com/nocobase/nocobase/pull/12603?utm_source=chatgpt.com))
* **[server]** Web API によるプラグインのインストールおよび更新機能を無効にしました。今後はコマンドラインからプラグインをインストールまたは更新してください。 ([#12489](https://github.com/nocobase/nocobase/pull/12489?utm_source=chatgpt.com))
  参考ドキュメント：[プラグインマネージャー API リファレンス](https://github.com/nocobase/nocobase/blob/170f96a81612114bbd02b0dc2f01579a1f0ae47d/packages/core/server/src/swagger/pm.ts?utm_source=chatgpt.com)
* **[client-v2]**

  * ページを更新すると、関連ブロックにフィルターフォームの数値やブール値によるフィルター条件が正しく適用されない問題を修正しました。 ([#12564](https://github.com/nocobase/nocobase/pull/12564?utm_source=chatgpt.com))
  * 高さが全高または固定値に設定されているテーブルブロックを初めて開いた際、データ行が重複して作成される問題を修正しました。 ([#12599](https://github.com/nocobase/nocobase/pull/12599?utm_source=chatgpt.com))
  * グローバル UI 設定を無効にした状態で、承認フォームの「サブテーブル（モーダル編集）」を設定すると、テーブルヘッダーに「フィールド」ボタンが表示されない問題を修正しました。 ([#12428](https://github.com/nocobase/nocobase/pull/12428?utm_source=chatgpt.com))
* **[cli]** CLI でプラグインやスキルを展開する際に tar 8 を使用するように変更し、ダウンロードした gzip 圧縮ファイルの完全性をチェックするようにしました。 ([#12598](https://github.com/nocobase/nocobase/pull/12598?utm_source=chatgpt.com))
* **[ライセンス設定]** ライセンス設定 API を使用してライセンスの検証やライセンスキーの送信を行うには、「ライセンス設定」権限が必要になりました。 ([#12611](https://github.com/nocobase/nocobase/pull/12611?utm_source=chatgpt.com))
* **[AIワーカー]**

  * ログインユーザーが AI ワークフロータスクにアクセスする際、現在のユーザーのアクセス範囲を検証するタスク操作のみを利用できるようにしました。これにより、汎用の作成・更新 API を通じて任意のユーザーとのリレーションが設定されることを防止します。 ([#12594](https://github.com/nocobase/nocobase/pull/12594?utm_source=chatgpt.com))
  * ログインユーザーが利用できる AI セッション操作を、現在のユーザーのアクセス範囲が検証される操作のみに制限しました。これにより、エクスポートなどの汎用操作を通じて他のユーザーのセッションデータが読み取られることを防止します。 ([#12615](https://github.com/nocobase/nocobase/pull/12615?utm_source=chatgpt.com))
  * AI チャットブロックでレポートをクリックしてもプレビューが開かない問題を修正しました。また、同じブロックで新しいレポートを生成しても、現在選択しているレポートが保持されるようにしました。さらに、ストリーミングメッセージによってチャートが繰り返し再描画される問題と、バージョン切り替え時に以前の HTML が一時的に表示される問題も修正しました。 ([#12451](https://github.com/nocobase/nocobase/pull/12451?utm_source=chatgpt.com))
  * AI チャットボックスで複数のファイルを一つずつ追加してからメッセージを送信すると、「無効な添付ファイル」というエラーが表示される問題を修正しました。 ([#12504](https://github.com/nocobase/nocobase/pull/12504?utm_source=chatgpt.com))
* **[権限制御]** `firstOrCreate` と `updateOrCreate` の動作を修正しました。`filterKeys` は既存レコードの検索にのみ使用され、ネストされたリレーションフィールドの権限チェックを回避できないようになりました。また、保存方式と API のいずれにおいても、リレーションフィールドや大容量フィールドを使用したレコードの存在判定はサポートされなくなりました。 ([#12600](https://github.com/nocobase/nocobase/pull/12600?utm_source=chatgpt.com))
* **[ブロック：ガントチャート]** V2 のガントチャートブロックで、カスタム列幅を手動で入力できない問題を修正しました。 ([#12469](https://github.com/nocobase/nocobase/pull/12469?utm_source=chatgpt.com))
* **[ユーザー認証]**

  * パスワードによるログイン時に、アカウントまたはメールアドレスフィールドのデータ型が正しくない場合、パラメータの検証エラーを返すようにしました。 ([#12562](https://github.com/nocobase/nocobase/pull/12562?utm_source=chatgpt.com))
  * クラシック版でログインした際、リダイレクト先のパスが無効な場合は、サイト内の代替ページに移動するようにしました。 ([#12560](https://github.com/nocobase/nocobase/pull/12560?utm_source=chatgpt.com))
* **[フロントエンドフローエンジン]**

  * レコードセレクターを含むモーダルをテンプレートとしてコピーした後、ページの更新やリンクからのアクセスによって、モーダルが開かなくなる場合がある問題を修正しました。 ([#12565](https://github.com/nocobase/nocobase/pull/12565?utm_source=chatgpt.com))
  * 更新されていない編集ウィンドウからフィールドやレイアウトの設定を保存すると、削除済みのブロックが再び表示され、フィールドが欠落する場合がある問題を修正しました。 ([#12413](https://github.com/nocobase/nocobase/pull/12413?utm_source=chatgpt.com))
* **[データソース：メインデータベース]** データテーブルやフィールドの設定を保存する前に、識別子などのパラメータ値を検証するようにしました。既存の API パラメータやカスタムオプションは引き続き利用できます。 ([#12566](https://github.com/nocobase/nocobase/pull/12566?utm_source=chatgpt.com))
* **[操作：カスタムリクエスト]** V2 のカスタムリクエストで、リクエストヘッダー、パラメータ、リクエストボディに指定した暗号化された環境変数が、空の値として解決される場合がある問題を修正しました。 ([#12470](https://github.com/nocobase/nocobase/pull/12470?utm_source=chatgpt.com))
* **[操作：レコードインポート]** Excel のインポート時にデータベースが特定の行を拒否した場合、エラーメッセージに誤った行番号ではなく、インポートに失敗した行の範囲が表示されるようにしました。 ([#12290](https://github.com/nocobase/nocobase/pull/12290?utm_source=chatgpt.com))
* **[ファイルマネージャー]** 組み込みストレージへのアップロード時には、ファイルの送信が必須になりました。また、ファイルテーブルの業務フィールドを編集またはコピーする際、フォームに含まれるファイルストレージ情報を無視するようにしました。 ([#12453](https://github.com/nocobase/nocobase/pull/12453?utm_source=chatgpt.com))
  参考ドキュメント：互換性に関する説明
* **[操作：レコードインポート Pro]**

  * 一部の XLSX ファイルで、ワークシートデータがワークブック設定より前に配置されている場合に、非同期インポートが失敗する問題を修正しました。
  * Excel の非同期インポートでエラーが発生した際、具体的な行を特定できない場合は、失敗したバッチの行番号範囲を表示するようにしました。また、後続バッチの開始行番号も修正しました。
* **[マルチスペース]** ロールのスペース管理権限を無効にしても、一部の管理操作が引き続き利用できてしまう問題を修正しました。
* **[バージョン管理]**

  * バージョン一覧と設定のアクセス権限を分離しました。バージョン管理権限を無効にすると、一覧と設定の両方にアクセスできなくなり、トップバーではショートカットのみが読み込まれます。
  * バージョンを作成する際のデフォルトショートカットを、Windows と Linux では Ctrl+Alt+V、macOS では ⌘⌥V に変更しました。以前のデフォルトのキーの組み合わせを除き、保存済みのカスタムショートカットはそのまま保持されます。
    参考ドキュメント：[バージョン管理](https://github.com/nocobase/nocobase/blob/1664e2a2183bffe8fedfb536a0507b674aefd554/docs/docs/cn/ops-management/version-control/index.md?utm_source=chatgpt.com)
* **[マイグレーション管理]** マイグレーション一覧、ルール、ログへのアクセスを、マイグレーション管理権限で一元的に制御するようにしました。
* **[ワークフロー：承認]**

  * 「データ保存前」モードでは、承認を開始する権限を持つユーザーであれば、業務テーブルのレコード作成権限がなくても、Todo センターから承認を開始したり、新しい下書きを作成したりできるようになりました。
    参考ドキュメント：[承認](https://github.com/nocobase/nocobase/blob/v2.2.64/docs/docs/cn/workflow/triggers/approval.md?utm_source=chatgpt.com)
  * Todo センターから承認を開始したり、新しい下書きを作成したりする際、対象データテーブルのレコード作成権限が必要になりました。承認が完了してからデータを保存するワークフローにも、同じ権限要件が適用されます。
    参考ドキュメント：[承認](https://github.com/nocobase/nocobase/blob/v2.2.63/docs/docs/cn/workflow/triggers/approval.md?utm_source=chatgpt.com)
* **[メール管理]** ログインユーザーが更新できる範囲を、自身のメールのうち更新が許可されているフィールドのみに制限しました。これにより、メールの更新操作を通じて他のユーザーのメールを変更したり、ユーザーとのリレーションを書き込んだりすることを防止します。
