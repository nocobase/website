### **🎉 新機能**

- **[client-v2]** モバイルページに「設定」ブロックを追加できるようになりました。ユーザーはページ内で利用可能なロールを切り替えたり、ログアウトしたりできます。 ([#11952](https://github.com/nocobase/nocobase/pull/11952?utm_source=chatgpt.com))

参考ドキュメント：[モバイルレイアウト](https://docs.nocobase.com/cn/interface-builder/ui-layout/mobile?utm_source=chatgpt.com)

### **🚀 機能改善**

- **[データテーブル：外部データへの接続（FDW）（非推奨）]** データテーブルプラグイン「外部データへの接続（FDW）」を非推奨とし、このプラグインをすでに有効化しているアプリケーションにのみ表示するように変更。 ([#11974](https://github.com/nocobase/nocobase/pull/11974?utm_source=chatgpt.com))

参考ドキュメント：[外部データへの接続（FDW）](https://docs-cn.nocobase.com/handbook/collection-fdw?utm_source=chatgpt.com)

### **🐛 不具合修正**

* **[ワークフロー]** 新しいモバイル版の下部ナビゲーションにワークフローの未処理タスクを追加できるように改善。未処理件数の表示に対応し、未処理の承認と完了済みの承認をそれぞれ確認できるように変更。 ([#11927](https://github.com/nocobase/nocobase/pull/11927?utm_source=chatgpt.com))
* **[データテーブル：SQL]** データテーブルの設定変更やフィールドの同期時に、保存済みの SQL 文が意図せず変更されることがある問題を修正。 ([#11976](https://github.com/nocobase/nocobase/pull/11976?utm_source=chatgpt.com))
* **[フロントエンドフローエンジン]** リレーションフィールドのドロップダウン選択で、読み込み済みのレコードがページ設定に保存されてしまう問題を修正。 ([#11923](https://github.com/nocobase/nocobase/pull/11923?utm_source=chatgpt.com))
* **[AI 従業員]** PostgreSQL 環境で AI プラグインを有効にする際、MCP クライアントの上書き復元に失敗する問題を修正。 ([#11928](https://github.com/nocobase/nocobase/pull/11928?utm_source=chatgpt.com))
* **[ワークフロー：承認]** 承認の詳細画面をモバイルプレビュー枠の実際の幅に合わせて表示するように改善。処理状態と承認の進捗を省略せずに確認できるように変更。
