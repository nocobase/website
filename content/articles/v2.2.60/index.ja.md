### **🚀 機能改善**

* **[ワークフロー]** デスクトップ版とモバイル版で「ワークフロー Todo」を開いた際、「自分の承認」メニューがある場合は、その「未処理」一覧をデフォルトで表示するようにしました。既存のメニューの並び順は変更されません。 ([#12104](https://github.com/nocobase/nocobase/pull/12104?utm_source=chatgpt.com))
* **[データソース管理]** ロールのデータテーブル操作権限を設定する際、データテーブルの識別子や名前で検索し、権限ポリシーで絞り込めるようにしました。 ([#12106](https://github.com/nocobase/nocobase/pull/12106?utm_source=chatgpt.com))
* **[ワークフロー：カスタム操作イベント]** 新 UI で、ワークフローごとのカスタム操作イベントについて、実行を許可するロールを個別に設定できるようにしました。 ([#12087](https://github.com/nocobase/nocobase/pull/12087?utm_source=chatgpt.com))

### **🐛 不具合修正**

* **[client-v2]**

  * アプリケーションスイッチャーが未設定の場合、UI 設定権限のないユーザーが V2 ページを開くと、403 エラーが発生する場合がある問題を修正しました。 ([#12113](https://github.com/nocobase/nocobase/pull/12113?utm_source=chatgpt.com))
  * ツリーテーブルのノードを手動で展開した後、同じ階層にある子行をドラッグ＆ドロップで並べ替えられない問題を修正しました。 ([#12094](https://github.com/nocobase/nocobase/pull/12094?utm_source=chatgpt.com))
* **[AIワーカー]** Anthropic 経由で Claude Opus 5.5 と Sonnet 5.5 を使用した際、試用実行や会話で HTTP 400 エラーが返される問題を修正しました。 ([#12108](https://github.com/nocobase/nocobase/pull/12108?utm_source=chatgpt.com))
* **[操作：カスタムリクエスト]** カスタムリクエストでは、相対パスを使用して現在のアプリケーションの API を呼び出す場合にのみ、現在のユーザーのセッショントークンを自動的に付与するようにしました。**絶対 URL で保護された API にアクセスする場合は、認証情報を明示的に設定してください。** ([#11997](https://github.com/nocobase/nocobase/pull/11997?utm_source=chatgpt.com))
* **[データソース管理]** v2 のロール権限一覧で、長いデータテーブル名や識別子が自動的に改行されるようにしました。 ([#12112](https://github.com/nocobase/nocobase/pull/12112?utm_source=chatgpt.com))
* **[フロントエンドフローエンジン]** UI 設定権限のないユーザーがカスタムリクエストを送信した際、現在のモーダルにあるレコード ID が失われる場合がある問題を修正しました。 ([#12109](https://github.com/nocobase/nocobase/pull/12109?utm_source=chatgpt.com))
