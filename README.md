# backlog Postman Collection について

プロジェクト管理のクラウドサービス [backlog](https://backlog.com/ja/) のAPIへ手軽にアクセスできるように作成した [Postman Collection](https://www.postman.com/collection/) ファイルです。

API 開発・検証のためのコラボレーションツール [Postman](https://www.postman.com/) にインポートして利用できます。

英語版と日本語版があり、好きな方をインポートして使ってください。

[Backlog API Reference](https://developer.nulab.com/ja/docs/backlog/) を元に作成しています。

# 使い方

## Collection ファイルのインポート

この Github リポジトリからJSONファイルをダウンロードして、Postmanにインポートするだけです。

![import](https://cdatajbuilds.s3-ap-northeast-1.amazonaws.com/CDataBlog/backlog/collectionimport.gif)

## 認証設定

Collection には予めAPI Keyを使った認証が設定されています。backlog の「個人設定 → API」から API Key を発行し、コレクションの **Variables** タブで次の変数を設定してください。

| 変数 | 設定する値 |
| --- | --- |
| `BackLogUrl` | スペースの URL（例：`https://xxxx.backlog.com`） |
| `ApiKey` | 発行した API Key |

API Key はコレクションの Authorization 設定で全リクエストのクエリに自動で付与されます。

![authentication](https://cdatajbuilds.s3-ap-northeast-1.amazonaws.com/CDataBlog/backlog/authentication.gif)

## よく使う ID をまとめて設定

次の ID もコレクション変数になっています。一度設定すれば、URL のパス変数（`:projectIdOrKey` など）に自動で入ります。

| 変数 | 内容 |
| --- | --- |
| `projectIdOrKey` | プロジェクトのID または プロジェクトキー |
| `issueIdOrKey` | 課題のID または 課題キー（例：`PROJ-1`） |
| `userId` | ユーザーのID |
| `wikiId` / `documentId` | WikiページのID / ドキュメントのID |
| `repoIdOrName` | GitリポジトリのID または リポジトリ名 |
| `teamId` | チームのID |

## フォルダ構成

リクエストは API の種類ごとにフォルダ分けしています。

スペース / ユーザー / チーム / プロジェクト / プロジェクト設定 / 共有ファイル / Webhook / 課題 / Wiki / ドキュメント / スター / お知らせ / Git・プルリクエスト / ウォッチ / 非推奨（グループ・状態一覧）

## データの取得

GET系のエンドポイントはデータを取得することができます。「プロジェクト一覧の取得」や「課題一覧の取得」はそのまま実行して試すことができます。

また、Paramsには backlog APIで利用できるすべてのクエリパラメータが登録されています。任意のパラメータは初期状態で無効になっているので、使いたいものだけ有効化して値を設定すれば、簡単にフィルターなどが実施できます。

DescriptionにはAPI Referenceから引用したパラメータの説明文も入っているので、どんな値を設定すればいいかもわかりやすいかなと思います。

![getlist](https://cdatajbuilds.s3-ap-northeast-1.amazonaws.com/CDataBlog/backlog/getlist.gif)

## データの追加・更新・削除

データの登録・更新・削除も実施できます。以下はプロジェクトの操作例です。

Bodyタブに予め登録できるパラメータの一覧が表示されています。必須パラメータは有効、任意パラメータは無効の状態になっているので、必須パラメータに値を入力し、使いたい任意パラメータを有効化してリクエストしてみてください。VALUE欄には予めその値の型も指定されていますし、Descriptionで必須項目かどうかも確認できます。

![cud](https://cdatajbuilds.s3-ap-northeast-1.amazonaws.com/CDataBlog/backlog/cud.gif)

## 添付ファイルの送信

ほとんどの操作は上記手順で実施できますが、例外として「添付ファイルの送信」機能があります。

これはBodyのValue欄からファイルを選択して実行します。

![sendattach](https://cdatajbuilds.s3-ap-northeast-1.amazonaws.com/CDataBlog/backlog/attach.gif)

## コードから実行

また、プログラムから実行したい場合にもPostmanは便利です。Codeスニペットの機能を使って、各プログラミング言語での簡単な実行コードを入手できます。

以下はVisual Studio から C# で backlog の APIを実行してみたものです。

![code](https://cdatajbuilds.s3-ap-northeast-1.amazonaws.com/CDataBlog/backlog/code.gif)

# 更新履歴

## 2026-12 最新 API 対応

[Backlog API](https://developer.nulab.com/ja/docs/backlog/) の最新仕様（Nulab 公式クライアント [backlog-js](https://github.com/nulab/backlog-js) の実装と照合）に合わせて更新しました。エンドポイント数は 150 → 165 です。

### 追加したエンドポイント

| カテゴリ | エンドポイント |
| --- | --- |
| ドキュメント | 一覧 / ツリー / 情報 / コメント一覧 / 添付ファイルのダウンロード・追加 / 追加 / 情報の更新 / 本文の更新 / 削除 |
| 関連課題 | 一覧の取得 / 追加 / 削除 |
| スター | スターの削除 |
| その他 | レート制限情報の取得 |

※ ドキュメントの更新系 API は、更新 API が有効なスペースでのみ利用できます。関連課題 API は公式リファレンス未掲載のため、backlog-js の実装に準拠しています。

### 追加したパラメータ

- プロジェクトの追加・更新：`grandchildIssueEnabled`（孫課題）
- 課題一覧・課題数の取得：`hasDueDate`、`parentChild` の新しい値（5〜10）
- 課題一覧・課題情報の取得：`expand[]`
- スペースのお知らせの更新：`content`
- カスタム属性の追加・更新：数値・日付・リスト属性用のパラメータ（初期状態は無効）

### 使いやすさの改善

- リクエストを API の種類ごとにフォルダ分け
- 任意パラメータを初期状態で無効化（そのまま実行しても仮の値が送られない）
- よく使う ID（`projectIdOrKey`、`issueIdOrKey` など）をコレクション変数化
- 各リクエストに重複していた `apiKey` クエリを削除し、コレクションの認証設定に一本化
- コレクションの説明欄にクイックスタートを追加

### 不具合修正

- コレクションの認証設定の種類が `apiKey` と誤っていて認識されていなかった問題を修正（正しくは `apikey`）

- 2022年の更新で失われていた POST / PATCH の Body と `Content-Type` ヘッダーを復元
- 日本語版・英語版のクエリパラメータ名に `(複数指定可)` / `(Multiple)` が混入し、API に正しく渡らなかった問題を修正（例：`projectId[]`）
- 英語版で必須パラメータが欠けていた・キー名に ` (required)` が混入していたリクエストを修正
- URL やメソッドに混入していた空白・改行を除去
- パス変数（`:issueIdOrKey` など）に説明を追加
- 接続先 URL の初期値を `https://YOUR_SPACE.backlog.com` に変更

# その他

## 未対応トピック

- Example レスポンス：要望があれば、検討したいと思います。
- OAuth 認証の設定：API Keyを優先しました。

## 問い合わせについて

この Github の Issue もしくは各SNSアカウントまで。

## 関連記事

- [backlog API のための Postman Collection を公開してみました](https://www.cdatablog.jp/entry/backlogpostmancollection)

- [プロジェクト管理ツール backlog の API の使い方](https://www.cdatablog.jp/entry/backlogapi)

## 作者

[CData Software Japan 合同会社](https://www.cdata.com/jp/) Lead Engineer 杉本 和也

SNS Account : [Facebook](https://www.facebook.com/sugimomoto) / [Twitter](https://twitter.com/sugimomoto) / [Linkedin](https://www.linkedin.com/in/sugimotok/) / [Instagram](http://instagram.com/sugimomoto/) / [GitHub](https://github.com/sugimomoto)
