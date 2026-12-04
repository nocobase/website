### **🚀 機能改善**

- **[undefined]**

* v2 ドキュメントアシスタントで、前の会話内容を踏まえて追加の質問ができるようにしました。また、回答から参考ドキュメントを直接開けるようにしました。 ([#11833](https://github.com/nocobase/nocobase/pull/11833?utm_source=chatgpt.com))
* 該当なし。 ([#10611](https://github.com/nocobase/nocobase/pull/10611?utm_source=chatgpt.com))
* 各言語の添付ファイルフィールドに関するドキュメントで、このフィールドが廃止済みであることを統一して明記し、作成手順は旧版 UI を対象としていることを説明しました。 ([#11736](https://github.com/nocobase/nocobase/pull/11736?utm_source=chatgpt.com))
  参考ドキュメント：[添付ファイル](https://nocode.docs.nocobase.com/cn/data-sources/file-manager/field-attachment?utm_source=chatgpt.com)

### **🐛 不具合修正**

* **[client]**

  * クライアントの UI 文言 25 件をトルコ語に対応させ、日本語 UI で「Tag」と表示されていた箇所を「タグ」に修正しました。 ([#11800](https://github.com/nocobase/nocobase/pull/11800?utm_source=chatgpt.com))
  * クラシックページのデータセレクターで、ツリーテーブルのリレーション列に、設定後や再度開いた際も現在のノードのタイトルが正しく表示されるようにしました。 ([#11703](https://github.com/nocobase/nocobase/pull/11703?utm_source=chatgpt.com))
  * 旧版プラグインマネージャーで、ツールバーの「追加と更新」ボタンとプラグインカードの「更新」エントリを非表示にしました。 ([#11789](https://github.com/nocobase/nocobase/pull/11789?utm_source=chatgpt.com))
* **[undefined]** 日本語 UI のタグ表記を「タグ」に修正しました。 ([#11790](https://github.com/nocobase/nocobase/pull/11790?utm_source=chatgpt.com))
* **[client-v2]**

  * テーブルの JS フィールドメニューを通常のフィールドメニューと統一し、ツリーデータテーブルに組み込まれている子レコード用リレーションフィールドを非表示にしました。 ([#11730](https://github.com/nocobase/nocobase/pull/11730?utm_source=chatgpt.com))
  * 管理画面のホームページやネストされたメニューグループを開くと、最初に表示可能なページへ移動するようにしました。また、連動ルールで子ページが非表示になっても、サイドバーの親グループを展開できるようにしました。 ([#11746](https://github.com/nocobase/nocobase/pull/11746?utm_source=chatgpt.com))
* **[server]** WebSocket 接続で無効なメッセージを破棄した後も、後続の有効なメッセージを正常に受信できるようにしました。 ([#11714](https://github.com/nocobase/nocobase/pull/11714?utm_source=chatgpt.com))
* **[バックアップ管理]** バックアップ管理から PostgreSQL を復元する際、アプリケーション環境の `pg_dump` バージョンに互換性がない場合は、バックアップファイルの展開やデータの変更を開始する前に警告を表示し、処理を終了するようにしました。 ([#11727](https://github.com/nocobase/nocobase/pull/11727?utm_source=chatgpt.com))
* **[AIワーカー]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。 ([#11797](https://github.com/nocobase/nocobase/pull/11797?utm_source=chatgpt.com))
* **[操作：レコードインポート]** Excel インポートで、許可されたテーブル列とデータテーブルのデフォルト値に従ってレコードを書き込むようにしました。また、インポーターの `rowDefaultValues` パラメータを削除しました。 ([#11731](https://github.com/nocobase/nocobase/pull/11731?utm_source=chatgpt.com))
* **[ユーザー認証]** WeCom へのログインに成功した後、まれに「未認証」と表示され、ログインページへ戻される問題を修正しました。 ([#11617](https://github.com/nocobase/nocobase/pull/11617?utm_source=chatgpt.com))
* **[データテーブル：ツリー]** メニューや他のツリーノードを移動した後、ツリー内の別の項目が消えてしまう場合がある問題を修正しました。 ([#11732](https://github.com/nocobase/nocobase/pull/11732?utm_source=chatgpt.com))
* **[データ可視化]** チャートを日付のみの条件で絞り込んだ際、選択した日付のデータが正しく返されるようにしました。 ([#11430](https://github.com/nocobase/nocobase/pull/11430?utm_source=chatgpt.com))
* **[データソース：メインデータベース]** リレーション作成時に自動追加される UUID 外部キーが、任意のリレーションを指定しなかった場合は空のまま保持されるようにしました。 ([#11796](https://github.com/nocobase/nocobase/pull/11796?utm_source=chatgpt.com))
* **[操作：レコードインポート Pro]** Pro 版の Excel 同期インポートから `rowDefaultValues` パラメータを削除しました。自動モードでの小容量ファイルのインポートも対象です。
* **[AI: ナレッジベース]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[ワークフロー：サブフロー]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[マイグレーション管理]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[ファイルストレージ：S3 (Pro)]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[テンプレート印刷]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[認証：OIDC]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[履歴]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[データソース：外部 Oracle]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[ワークフロー：承認]**

  * プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
  * 新 UI で承認フォームを開いた際、既存の添付ファイルが表示されない場合がある問題を修正しました。
  * 「関連する承認」からタスクを処理する際、リレーションフィールドのクイック作成モーダルが承認処理フォームの手前に表示されるようにしました。
* **[監査ログ]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
* **[メール管理]** プラグインの翻訳を共通言語ファイルと統一し、更新済みの表現と現在も使用されている UI ラベルを維持しました。
