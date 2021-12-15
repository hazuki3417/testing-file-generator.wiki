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

TODO