### **🐛 不具合修正**

* **[client-v2]**

  * 設定センターの検索ショートカットを Ctrl+K（macOS では ⌘K）に変更しました。これにより、Ctrl+F（macOS では ⌘F）は引き続き現在のページ内のテキスト検索に使用できます。 ([#12420](https://github.com/nocobase/nocobase/pull/12420?utm_source=chatgpt.com))
    参考ドキュメント：[バージョン管理](https://github.com/nocobase/nocobase/blob/7602d14235295cc0d908c400bdbd0a8cf6e4c7c5/docs/docs/cn/ops-management/version-control/index.md?utm_source=chatgpt.com)
  * グローバル UI 設定を無効にした状態で、承認フォームの「サブテーブル（モーダル編集）」を設定すると、テーブルヘッダーに「フィールド」ボタンが表示されない問題を修正しました。 ([#12428](https://github.com/nocobase/nocobase/pull/12428?utm_source=chatgpt.com))
* **[操作：レコードインポート]** Excel のインポート時にデータベースが特定の行を拒否した場合、エラーメッセージに誤った行番号ではなく、インポートに失敗した行の範囲が表示されるようにしました。 ([#12290](https://github.com/nocobase/nocobase/pull/12290?utm_source=chatgpt.com))
* **[フロントエンドフローエンジン]** 更新されていない編集ウィンドウからフィールドやレイアウトの設定を保存すると、削除済みのブロックが再び表示されたり、フィールドが失われたりする場合がある問題を修正しました。 ([#12413](https://github.com/nocobase/nocobase/pull/12413?utm_source=chatgpt.com))
* **[操作：レコードインポート Pro]**

  * Excel の非同期インポートでエラーが発生した際、具体的な行を特定できない場合は、失敗したバッチの行番号範囲を表示するようにしました。また、後続バッチの開始行番号が正しく表示されるように修正しました。
  * 一部の XLSX ファイルで、ワークシートデータがワークブック設定より前に配置されている場合に、非同期インポートが失敗する問題を修正しました。
* **[バージョン管理]** バージョンを作成する際のデフォルトショートカットを、Windows と Linux では Ctrl+Alt+V、macOS では ⌘⌥V に変更しました。以前のデフォルトのキーの組み合わせを除き、保存済みのカスタムショートカットはそのまま保持されます。
