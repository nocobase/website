### **🚀 機能改善**

- **[ワークフロー]** ワークフローの実行履歴の読み込み速度を改善しました。`executions(key, id)` に複合インデックスを追加し、`executions:list` で取得するフィールドを JSON 以外のスカラーフィールドに限定しました。また、キャンバスの実行履歴から不要な `appends[]=workflow` を削除し、実行レコード切り替え用ドロップダウンでの `COUNT` クエリを省略しました。 ([#12232](https://github.com/nocobase/nocobase/pull/12232?utm_source=chatgpt.com))

### **🐛 不具合修正**

* **[client-v2]** グローバル UI 設定が無効になっている場合に、承認フォームのサブテーブルのモーダル内でブロックを設定できない問題を修正しました。 ([#12233](https://github.com/nocobase/nocobase/pull/12233?utm_source=chatgpt.com))
* **[cache]** Redis キャッシュで接続が過剰に作成される問題と、Redis のキャッシュ接続が切断された際にアプリケーションがクラッシュする場合がある問題を修正しました。 ([#12260](https://github.com/nocobase/nocobase/pull/12260?utm_source=chatgpt.com))
* **[カスタム変数]** 集計変数の作成・選択機能を、メニューとページタブのバッジエディターからのみ利用できるようにしました。**その他の場所ですでに保存されている集計変数の参照は、引き続き正常に使用できます。** ([#12174](https://github.com/nocobase/nocobase/pull/12174?utm_source=chatgpt.com))
* **[データテーブル：SQL]** SQL テーブルのプレビュー時と保存時にチェックする制限対象キーワードを拡充しました。フィールド名、テキスト、コメントに制限対象のキーワードが含まれる場合もブロックされるようにしました。 ([#12190](https://github.com/nocobase/nocobase/pull/12190?utm_source=chatgpt.com))
* **[部門]** 部門管理でユーザーを検索して選択した後、部門情報やメンバー数が正しく表示されない問題を修正しました。 ([#12264](https://github.com/nocobase/nocobase/pull/12264?utm_source=chatgpt.com))
