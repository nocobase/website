### **🎉 新機能**

* **[通知：サイト内通知]** モバイルレイアウトに「メッセージ」タブを追加できるようになりました。未読件数の確認、既読状態によるチャネルの絞り込み、メッセージ詳細の表示に対応。 ([#11838](https://github.com/nocobase/nocobase/pull/11838?utm_source=chatgpt.com))
* **[認証：OIDC]** 管理者が OIDC 認証器ごとに「ログイン時にアカウントを選択」オプションを有効にできるように対応。

### **🚀 機能改善**

* **[アクション：レコードのインポート]** Excel インポート時にヘッダーの検証に失敗した場合、テンプレート内のヘッダー行番号と不足している列名を表示し、Excel テンプレートファイルの再ダウンロードを案内するように改善。 ([#11851](https://github.com/nocobase/nocobase/pull/11851?utm_source=chatgpt.com))
* **[アクション：レコードのインポート Pro]** Pro で Excel を同期インポートまたはバックグラウンドインポートする際、ヘッダーの検証に失敗した場合は、テンプレート内のヘッダー行番号と不足している列名を表示し、Excel テンプレートファイルの再ダウンロードを案内するように改善。

### **🐛 不具合修正**

* **[client]**

  * メニュー連動ルールでメニュー項目を非表示にした後、業務ページが設定ページに重なって表示されることがある問題を修正。 ([#11878](https://github.com/nocobase/nocobase/pull/11878?utm_source=chatgpt.com))
  * 1 行テキストや複数行テキストに二重波括弧が含まれている場合、読み取り専用フィールドの表示内容が編集フォームと一致しない問題を修正。 ([#11794](https://github.com/nocobase/nocobase/pull/11794?utm_source=chatgpt.com))
  * 認証ページ、ポップアップ内のサブテーブル、インポートやデータベースのエラーメッセージ、および一部のプラグイン設定について、簡体字中国語の翻訳を補充。 ([#11920](https://github.com/nocobase/nocobase/pull/11920?utm_source=chatgpt.com))
* **[client-v2]**

  * 独立設定センター内で、承認開始フォームがフィールド連動ルール設定パネルに重なって表示される問題を修正。 ([#11919](https://github.com/nocobase/nocobase/pull/11919?utm_source=chatgpt.com))
  * UI エディターを閉じた後も、詳細ブロック内の表示中のアクションボタンとフィールドの間隔が、編集時と同じになるように修正。 ([#11846](https://github.com/nocobase/nocobase/pull/11846?utm_source=chatgpt.com))
* **[ワークフロー：JavaScript ノード]** 複数のスクリプトパラメータが同じループオブジェクト内のネストされたフィールドを参照している場合、各パラメータのラベルに完全なフィールドパスを表示するように改善。 ([#11850](https://github.com/nocobase/nocobase/pull/11850?utm_source=chatgpt.com))
* **[権限制御]** ロールからユーザーを削除した際、そのユーザーのロール一覧とデフォルトロールがすぐに更新されるように修正。 ([#11921](https://github.com/nocobase/nocobase/pull/11921?utm_source=chatgpt.com))
