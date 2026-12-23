### **🐛 不具合修正**

* **[client]** クラシック版でアクセス可能な子項目がない設定グループを非表示にしました。また、最初のメニュー項目がグループの場合に、設定のホームページが空白になることがある問題を修正しました。 ([#12376](https://github.com/nocobase/nocobase/pull/12376?utm_source=chatgpt.com))
* **[権限制御]**

  * クラシック版と V2 で、システム機能権限グループのチェック状態が、子項目に実際に付与されている権限と一致しない問題を修正しました。 ([#12387](https://github.com/nocobase/nocobase/pull/12387?utm_source=chatgpt.com))
  * アップグレード時に、廃止されたモバイルクライアント（`/mobile`）の古いロール権限設定を削除するようにしました。現在のモバイル版で使用している権限はそのまま保持されます。 ([#12349](https://github.com/nocobase/nocobase/pull/12349?utm_source=chatgpt.com))
  * クラシック版のロール権限テーブルで、プラグインが無効になっている場合やプラグイン管理の権限が選択されていない場合に、全選択の状態が正しく表示されない問題を修正しました。また、ロールの編集画面に戻って操作を続けると、以前の操作によって最新のシステム権限設定が上書きされる場合がある問題も修正しました。 ([#12342](https://github.com/nocobase/nocobase/pull/12342?utm_source=chatgpt.com))
  * 「プラグイン設定を許可」を無効にしたロールでアップグレードした後、「データソース」を再度有効にしてもアクセス権限が復元されない問題を修正しました。 ([#12366](https://github.com/nocobase/nocobase/pull/12366?utm_source=chatgpt.com))
  * ロールで参照テンプレートの管理権限を無効にしても、参照テンプレートを変更できてしまう問題を修正しました。 ([#12356](https://github.com/nocobase/nocobase/pull/12356?utm_source=chatgpt.com))
  * クラシック版と V2 で、子項目の権限を個別に有効・無効にした際、システム機能権限グループのチェック状態が子項目と一致しなくなる問題を修正しました。 ([#12377](https://github.com/nocobase/nocobase/pull/12377?utm_source=chatgpt.com))
  * バックアップ一覧と設定に、それぞれ独立して権限を付与できない問題を修正しました。また、バックアップ管理を無効にすると、一覧と設定の両方にアクセスできなくなるようにしました。 ([#12340](https://github.com/nocobase/nocobase/pull/12340?utm_source=chatgpt.com))
  * プラグイン設定の権限をすべて選択・選択解除した際、プラグインのインストール、有効化、無効化に関する権限まで変更されてしまう問題を修正しました。 ([#12371](https://github.com/nocobase/nocobase/pull/12371?utm_source=chatgpt.com))
  * 旧版モバイルメニューが利用できない状態で、クラシック版からすべてのシステム機能権限を解除しても、V2 モバイル版にアクセス権限が残ってしまう場合がある問題を修正しました。 ([#12353](https://github.com/nocobase/nocobase/pull/12353?utm_source=chatgpt.com))
  * クラシック版と V2 で、データソース設定権限が正しく適用されない問題を修正しました。「プラグイン設定を許可」を再度有効にしても、一部のロールがデータソース設定にアクセスできない問題も解消しました。 ([#12322](https://github.com/nocobase/nocobase/pull/12322?utm_source=chatgpt.com))
  * クラシック版と V2 の「UI テンプレート」権限を一つに統一しました。アップグレード時には旧バージョンの親項目の設定に基づいて管理権限が保持され、クラシック版の参照テンプレートや継承テンプレートを含む、すべてのテンプレートタイプに適用されます。 ([#12357](https://github.com/nocobase/nocobase/pull/12357?utm_source=chatgpt.com))
  * あるレイアウトのルート権限を変更すると、他のレイアウトに付与されている権限まで影響を受ける問題を修正しました。 ([#12304](https://github.com/nocobase/nocobase/pull/12304?utm_source=chatgpt.com))
  * マイグレーション管理の各タブが同じ権限を共有している場合に、クラシック版で権限設定のスイッチが重複して表示される問題を修正しました。 ([#12358](https://github.com/nocobase/nocobase/pull/12358?utm_source=chatgpt.com))
  * クラシック版と V2 を切り替えて権限を設定した後、翻訳テストツールの設定ページの表示状態が、実際の権限付与状態と一致しなくなる問題を修正しました。 ([#12339](https://github.com/nocobase/nocobase/pull/12339?utm_source=chatgpt.com))
  * クラシック版と V2 のルート管理権限が一致しない問題を修正しました。デスクトップ版とモバイル版のルート管理タブでは、共通の「ルート」スイッチを使用するようにしました。 ([#12341](https://github.com/nocobase/nocobase/pull/12341?utm_source=chatgpt.com))
  * V2 の権限設定テーブルに「AIワーカー」の子項目が表示されない問題を修正し、クラシック版と V2 で AIワーカーの管理権限を統一しました。 ([#12323](https://github.com/nocobase/nocobase/pull/12323?utm_source=chatgpt.com))
  * クラシック版と V2 で、「認証コード」の権限オプションを一つに統一しました。アップグレード時には廃止された権限識別子を自動的に削除し、既存の認証器管理権限はそのまま保持されます。 ([#12352](https://github.com/nocobase/nocobase/pull/12352?utm_source=chatgpt.com))
  * 地図管理の権限を無効にしても、設定への入口が表示されてしまう問題を修正しました。 ([#12316](https://github.com/nocobase/nocobase/pull/12316?utm_source=chatgpt.com))
  * クラシック版と V2 で、変数とシークレットの設定権限が一致しない問題を修正しました。 ([#12321](https://github.com/nocobase/nocobase/pull/12321?utm_source=chatgpt.com))
  * API キーの権限を再度有効にしても設定ページが非表示のままになる問題と、古い権限レコードが一括での権限解除に影響する問題を修正しました。 ([#12315](https://github.com/nocobase/nocobase/pull/12315?utm_source=chatgpt.com))
  * ログ設定の権限を無効にしても、ログにアクセスできてしまう問題を修正しました。 ([#12320](https://github.com/nocobase/nocobase/pull/12320?utm_source=chatgpt.com))
  * システム権限を変更する際、同じロールに設定されている他の権限や設定が上書きされる場合がある問題を修正しました。 ([#12305](https://github.com/nocobase/nocobase/pull/12305?utm_source=chatgpt.com))
  * ローカライズ管理の権限を無効にしても、設定への入口が表示されてしまう問題を修正しました。 ([#12318](https://github.com/nocobase/nocobase/pull/12318?utm_source=chatgpt.com))
  * V2 で子項目の権限を解除した後、親項目が誤って未選択と表示され、親項目をクリックすると解除済みの権限が再び付与されてしまう問題を修正しました。 ([#12333](https://github.com/nocobase/nocobase/pull/12333?utm_source=chatgpt.com))
  * ストレージ管理の権限を無効にしても、ファイルマネージャーへの入口が表示されてしまう問題を修正しました。 ([#12317](https://github.com/nocobase/nocobase/pull/12317?utm_source=chatgpt.com))
  * 公開フォームの一覧と設定詳細で、権限の表示状態が一致しない問題を修正しました。 ([#12319](https://github.com/nocobase/nocobase/pull/12319?utm_source=chatgpt.com))
* **[AIワーカー]**

  * 廃止された AI データソース設定を削除しました。また、クラシック版と V2 を切り替えた際に、ロール権限のチェック状態が一致しなくなる問題を修正しました。 ([#12355](https://github.com/nocobase/nocobase/pull/12355?utm_source=chatgpt.com))
    参考ドキュメント：[Built-in tables](https://github.com/nocobase/nocobase/blob/fix/acl-retire-ai-datasource-permission/docs/docs/cn/ops-management/migration-manager/built-in-tables.md?utm_source=chatgpt.com)
  * クラシック版または V2 で AI 設定の権限を解除しても、ユーザーが引き続き AI 設定を閲覧・変更できてしまう問題を修正しました。 ([#12335](https://github.com/nocobase/nocobase/pull/12335?utm_source=chatgpt.com))
* **[ブロック：iframe]** Iframe の HTML エディターで「変数とシークレット」グループを非表示にしました。レコードフィールドなど、その他のサポート対象の変数は引き続き挿入できます。 ([#12282](https://github.com/nocobase/nocobase/pull/12282?utm_source=chatgpt.com))
* **[マルチスペース]** ロールのスペース管理権限を無効にしても、一部の管理操作を実行できてしまう問題を修正しました。
* **[バージョン管理]** バージョン一覧と設定の権限を分離しました。バージョン管理を無効にすると、一覧と設定の両方にアクセスできなくなり、トップバーではショートカットのみが読み込まれるようにしました。
* **[マイグレーション管理]** マイグレーションの一覧、ルール、ログを、共通のマイグレーション管理権限で制御するようにしました。
