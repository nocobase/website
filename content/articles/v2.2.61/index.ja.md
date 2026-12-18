### **🐛 不具合修正**

* **[client]** フロントエンドフローエンジンに組み込まれている LiquidJS テンプレートエンジンを更新し、依存関係に存在する脆弱性 CVE-2026-45618 を修正しました。 ([#12147](https://github.com/nocobase/nocobase/pull/12147?utm_source=chatgpt.com))
* **[client-v2]** V2 のリンクボタン、イベントフローによるページ遷移、送信成功後の遷移、Iframe、カスタムリクエストの URL 設定で、暗号化された環境変数を選択できないようにしました。また、リンクボタン、イベントフローによる遷移、Iframe のクエリパラメータにも同じ制限を適用しました。 ([#12182](https://github.com/nocobase/nocobase/pull/12182?utm_source=chatgpt.com))
* **[AIワーカー]**

  * AI 会話の詳細は自分の会話のみ、ワークフロータスクの会話詳細は自分に割り当てられたタスクのもののみ閲覧できるようにしました。 ([#12128](https://github.com/nocobase/nocobase/pull/12128?utm_source=chatgpt.com))
  * AI ドキュメント検索エンジンと XML パーサーを更新し、TypeScript 5.1 との互換性を維持しながら、AI プラグインのサイズを削減しました。 ([#12185](https://github.com/nocobase/nocobase/pull/12185?utm_source=chatgpt.com))
* **[ファイルマネージャー]**

  * Tencent Cloud COS ストレージの SDK をバージョン 3.0.0 にアップグレードしました。**カスタムエンドポイントを使用する場合は、バケット専用ドメインを設定し、パススタイルアクセスを無効にしてください。** ([#12184](https://github.com/nocobase/nocobase/pull/12184?utm_source=chatgpt.com))
  * S3 ストレージで使用する AWS SDK を更新し、ストリーミングによるマルチパートアップロードが正常に完了し、ファイルサイズも正確に記録されるようにしました。 ([#12183](https://github.com/nocobase/nocobase/pull/12183?utm_source=chatgpt.com))
  * 一部のスキャン PDF をプレビューした際に、文字や画像の一部が表示されない問題を修正しました。 ([#12133](https://github.com/nocobase/nocobase/pull/12133?utm_source=chatgpt.com))
* **[API ドキュメント]** Swagger のドキュメント一覧とドキュメント内容の両方に、ロールの「API ドキュメント」機能権限によるアクセス制御を適用しました。 ([#12171](https://github.com/nocobase/nocobase/pull/12171?utm_source=chatgpt.com))
  参考ドキュメント：[API ドキュメント](https://docs.nocobase.com/cn/integration/api-doc/?utm_source=chatgpt.com)
* **[ファイルストレージ：S3 (Pro)]**

  * S3 Pro のストレージ設定で、アクセスキーを使用する方法と、AWS 認証情報を自動取得する方法を選べるようにしました。自動取得では IAM ロールにも対応しています。
  * S3 Pro で使用する AWS SDK を更新し、ストリーミングによるマルチパートアップロードが正常に完了し、ファイルサイズも正確に記録されるようにしました。
