### 🐛 不具合修正

* **[client-v2]**

  * 高さが全高または固定値に設定されているテーブルブロックを初めて開いた際、データ行が重複して作成される問題を修正しました。 ([#12599](https://github.com/nocobase/nocobase/pull/12599?utm_source=chatgpt.com))
  * ページを更新すると、関連ブロックにフィルターフォームの数値やブール値によるフィルター条件が正しく適用されない問題を修正しました。 ([#12564](https://github.com/nocobase/nocobase/pull/12564?utm_source=chatgpt.com))
* **[cli]** CLI でプラグインやスキルを展開する際に tar 8 を使用するように変更し、ダウンロードした gzip 圧縮ファイルの完全性をチェックするようにしました。 ([#12598](https://github.com/nocobase/nocobase/pull/12598?utm_source=chatgpt.com))
* **[undefined]**

  * ワークフロープラグインに組み込まれている Joi を 17.13.9 に、MCP サーバーに組み込まれている MCP SDK を 1.32.3 にアップグレードしました。 ([#12596](https://github.com/nocobase/nocobase/pull/12596?utm_source=chatgpt.com))
  * MCP サーバープラグインに組み込まれている `@hono/node-server` を 2.1.13 にアップグレードしました。このバージョンには、HTTP リクエスト処理に関するセキュリティ修正が含まれています。 ([#12603](https://github.com/nocobase/nocobase/pull/12603?utm_source=chatgpt.com))
* **[AIワーカー]** ログインユーザーが AI ワークフロータスクにアクセスする際、現在のユーザーのアクセス範囲を検証するタスク操作のみを利用できるようにしました。これにより、汎用の作成・更新 API を通じて任意のユーザーとのリレーションが設定されることを防止します。 ([#12594](https://github.com/nocobase/nocobase/pull/12594?utm_source=chatgpt.com))
* **[フロントエンドフローエンジン]** レコードセレクターを含むモーダルをテンプレートとしてコピーした後、ページの更新やリンクからのアクセスによって、モーダルが開かなくなる場合がある問題を修正しました。 ([#12565](https://github.com/nocobase/nocobase/pull/12565?utm_source=chatgpt.com))
* **[データソース：メインデータベース]** データテーブルやフィールドの設定を保存する前に、識別子などのパラメータ値を検証するようにしました。既存の API パラメータやカスタムオプションは引き続き利用できます。 ([#12566](https://github.com/nocobase/nocobase/pull/12566?utm_source=chatgpt.com))
* **[権限制御]** `firstOrCreate` と `updateOrCreate` の動作を修正しました。`filterKeys` は既存レコードの検索にのみ使用され、ネストされたリレーションフィールドの権限チェックを回避できないようになりました。また、保存方式と API のいずれにおいても、リレーションフィールドや大容量フィールドを使用したレコードの存在判定はサポートされなくなりました。 ([#12600](https://github.com/nocobase/nocobase/pull/12600?utm_source=chatgpt.com))
* **[メール管理]** ログインユーザーが更新できる範囲を、自身のメールのうち更新が許可されているフィールドのみに制限しました。これにより、メールの更新操作を通じて他のユーザーのメールを変更したり、ユーザーとのリレーションを書き込んだりすることを防止します
