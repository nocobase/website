### **🚀 機能改善**

- **[コメント（非推奨）]** プラグインマネージャーでカスタム変数と旧バージョンのコメントを非推奨として扱い、該当するプラグインがすでに有効になっているアプリケーションにのみ表示するようにしました。 ([#12479](https://github.com/nocobase/nocobase/pull/12479?utm_source=chatgpt.com))
  参考ドキュメント：[NocoBase 2.2 リリースノート](https://www.nocobase.com/zh-CN/blog/2.2.0/?utm_source=chatgpt.com)

### **🐛 不具合修正**

* **[server]** Web API によるプラグインのインストールおよび更新機能を無効にしました。今後はコマンドラインからプラグインをインストールまたは更新してください。 ([#12489](https://github.com/nocobase/nocobase/pull/12489?utm_source=chatgpt.com))
  参考ドキュメント：[プラグインマネージャー API リファレンス](https://github.com/nocobase/nocobase/blob/170f96a81612114bbd02b0dc2f01579a1f0ae47d/packages/core/server/src/swagger/pm.ts?utm_source=chatgpt.com)
* **[ユーザー認証]**

  * クラシック版でログインした際、リダイレクト先のパスが無効な場合は、サイト内の代替ページに移動するようにしました。 ([#12560](https://github.com/nocobase/nocobase/pull/12560?utm_source=chatgpt.com))
  * パスワードによるログイン時に、アカウントまたはメールアドレスフィールドのデータ型が正しくない場合、パラメータの検証エラーを返すようにしました。 ([#12562](https://github.com/nocobase/nocobase/pull/12562?utm_source=chatgpt.com))
* **[ブロック：ガントチャート]** V2 のガントチャートブロックで、カスタム列幅を手動で入力できない問題を修正しました。 ([#12469](https://github.com/nocobase/nocobase/pull/12469?utm_source=chatgpt.com))
* **[ファイルマネージャー]** 組み込みストレージへのアップロード時には、ファイルの送信が必須になりました。また、ファイルテーブルの業務フィールドを編集またはコピーする際、フォームに含まれるファイルストレージ情報を無視するようにしました。 ([#12453](https://github.com/nocobase/nocobase/pull/12453?utm_source=chatgpt.com))
  参考ドキュメント：互換性に関する説明
* **[AIワーカー]** AI チャットボックスで複数のファイルを一つずつ追加してからメッセージを送信すると、「無効な添付ファイル」というエラーが表示される問題を修正しました。 ([#12504](https://github.com/nocobase/nocobase/pull/12504?utm_source=chatgpt.com))
* **[操作：カスタムリクエスト]** V2 のカスタムリクエストで、リクエストヘッダー、パラメータ、リクエストボディに指定した暗号化された環境変数が、空の値として解決される場合がある問題を修正しました。 ([#12470](https://github.com/nocobase/nocobase/pull/12470?utm_source=chatgpt.com))
* **[ワークフロー：承認]** 「データ保存前」モードでは、承認を開始する権限を持つユーザーであれば、業務テーブルのレコード作成権限がなくても、Todo センターから承認を開始したり、新しい下書きを作成したりできるようになりました。
  参考ドキュメント：[承認](https://github.com/nocobase/nocobase/blob/v2.2.64/docs/docs/cn/workflow/triggers/approval.md?utm_source=chatgpt.com)
