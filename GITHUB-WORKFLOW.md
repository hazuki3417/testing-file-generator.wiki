# 概要

当プロジェクトのgit work flowについて記載したドキュメントです。

## 基本

git-flowをベースに運用を行います。git-flowの詳細については下記の記事を参照してください。

 - [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)
 - [Git-flowって何?](https://qiita.com/KosukeSone/items/514dd24828b485c69a05)

## ブランチ構成

git-flowのブランチ構成を元にフロントエンド、バックエンドの開発ブランチを追加。

```
main
└── develop
    └── feature-{project name}
        ├── feature-frontend
        │   ├── feature-{issue number}
        │   └── more...
        └── feature-backend
            ├── feature-{issue number}
            └── more...
```

### feature-frontend

フロントエンドの開発を行うブランチ。

### feature-backend

バックエンドの開発を行うブランチ。

## CI/CD

複数の処理から構成されるワークフローや、複数のci/cdで共通するワークフローがある。  
それらをci/cdの設定ファイルに重複して記述するのはメンテナンス性が損なわれるため、  
makeファイルを用いて共通する処理はmakeコマンドを用いて実行するようにci/cd環境を構築する。  

### パッケージ自動更新: web

イベントハンドラ:
```
 - 毎日12:00実行
```

ワークフロー:
```
 - アップデート確認
   - なし: 正常終了
   - あり: アップデート実行
     - アップデート実行
       - 失敗: 異常終了
       - 成功: テスト実施
         - テスト
           - 失敗: 異常終了
           - 成功: 自動マージ
```

TODO: 
```
 - none
```

NOTE:
```
 - none
```

### パッケージ自動更新: api

イベントハンドラ:
```
 - 毎日12:00実行
```

ワークフロー:
```
 - アップデート確認
   - なし: 正常終了
   - あり: アップデート実行
     - アップデート実行
       - 失敗: 異常終了
       - 成功: テスト実施
         - テスト
           - 失敗: 異常終了
           - 成功: 自動マージ
```

TODO: 
```
 - none
```

NOTE:
```
 - none
```

### 自動アップデート（仮）

イベントハンドラ:
```
 - 毎週13:00実行
```

ワークフロー:
```
 - フロントエンドテスト
   - 失敗: 異常終了
   - 成功: タグ設定
     - タグ設定
       - 失敗: 異常終了
       - 成功: コンテナレジストリにプッシュ
　　　　　　　　　　　　　　　　　　- コンテナレジストリにプッシュ
           - 失敗: 異常終了
           - 成功: 正常終了
 - バックエンドテスト
   - 失敗: 異常終了
   - 成功: テスト実施
     - タグ設定
       - 失敗: 異常終了
       - 成功: コンテナレジストリにプッシュ
　　　　　　　　　　　　　　　　　　- コンテナレジストリにプッシュ
           - 失敗: 異常終了
           - 成功: 正常終了
```

TODO: 
```
 - none
```

NOTE:
```
 - タグ設定とコンテナレジストリのpushどちらを先に実行するか検討する
 - サービスを公開している場合は、デプロイもci/cdとして構築する
 - imageビルドのワークフローと重複するかも
```

### PR作成: feature-xxx → feature-{frontend|backend}

イベントハンドラ:
```
 - feature-frontend または feature-backendに対してPRを作成したとき
```

ワークフロー:
```
 - リンターチェック
   - 失敗: マージブロック
   - 成功: テストを実行
     - テスト実行
       - 失敗: マージブロック
       - 成功: マージ許可
```

TODO: 
```
 - そのときにカバレッジの結果も出力できたら嬉しい
```

NOTE:
```
 - テスト範囲は実装されているテストすべて
```

### PR作成: feature-{frontend|backend} → feature-{develop}

イベントハンドラ:
```
 - feature-frontend または feature-backendからdevelopに対してPRを作成したとき
```

ワークフロー:
 - 
TODO: 
```
 - none
```

NOTE:
```
 - none
```

### ドキュメント生成・公開

イベントハンドラ:
```
 - 検討する
```

ワークフロー:
```
 - Goカバレッジ
   - テスト+カバレッジ出力
     - 失敗: 異常終了
     - 成功: s3にアップロード
       - 失敗: 異常終了
       - 成功: 正常終了

 - jsカバレッジ
   - テスト+カバレッジ出力
     - 失敗: 異常終了
     - 成功: s3にアップロード
       - 失敗: 異常終了
       - 成功: 正常終了

 - API仕様書
   - openapi validation
     - 失敗: 異常終了
     - 成功: ドキュメント生成
       - openapi generator
         - 失敗: 異常終了
         - 成功: s3アップロード
           - 失敗: 異常終了
           - 成功: 正常終了
```

TODO: 
```
 - none
```


NOTE:
```
 - productionの成果物をアップロードする想定
 - developの成果物はローカルで閲覧する想定なので手動で生成する
 - 各ワークフローは並列処理可能（依存していないため）
 - すべてが成功したら正常終了。1つでも失敗したら異常終了。
```

|ドキュメント|URI|物理ファイルパス|
|---|---|---|---|
|Goカバレッジ|https://s3domain/coverage/go|docs/coverage/go/index.html|
|jsカバレッジ|https://s3domain/coverage/js|-|
|API仕様書|https://s3domain/coverage/api-reference|docs/openapi/rapidoc/index.html<br>docs/openapi/dist/openapi/openapi.yaml|


### イメージビルド

イベントハンドラ:
```
 - 検討する
```

ワークフロー:
```
 - distribution image
   - openapi validation
     - 失敗: 異常終了
     - 成功: ドキュメント生成
       - openapi generator
         - 失敗: 異常終了
         - 成功: imageビルドを実行
           - imageビルド
             - 失敗: 異常終了
             - 成功: コンテナレジストリにpush
               - コンテナレジストリにpush
                 - 失敗: 異常終了
                 - 成功: 正常終了

 - web image
   - テスト
     - 失敗: 異常終了
     - 成功: webpackビルドを実行
　　　　　　　　　　　　　　- webpackビルド
         - 失敗: 異常終了
         - 成功: imageビルドを実行
           - imageビルド
             - 失敗: 異常終了
             - 成功: コンテナレジストリにpush
               - コンテナレジストリにpush
                 - 失敗: 異常終了
                 - 成功: 正常終了

 - api image
   - テスト
     - 失敗: 異常終了
     - 成功: goビルドを実行
　　　　　　　　　　　　　　- goビルド
         - 失敗: 異常終了
         - 成功: imageビルドを実行
           - imageビルド
             - 失敗: 異常終了
             - 成功: コンテナレジストリにpush
               - コンテナレジストリにpush
                 - 失敗: 異常終了
                 - 成功: 正常終了
```

TODO:
```
 - none
```

NOTE:
```
 - 配布用はAPI、Web、API仕様書サイトを梱包したimage
 - productionのimageを作成する想定
 - production以外のimageはローカルで使用する想定なので手動で生成する
 - 各ワークフローは並列処理可能（依存していないため）
 - すべてが成功したら正常終了。1つでも失敗したら異常終了。
 - distribution imageはweb, api, openapiのビルドが必要なため、ビルドまでは平行して処理する
   並行処理が完了したら、そのあとは単独処理として実行する

```

|image|名前|用途|
|---|---|---|
|distribution image|testing-file-generator|Web App、API、APIリファレンスを梱包した配布用image|
|web image|testing-file-generator-web|Web App image|
|api image|testing-file-generator-api|API image|
