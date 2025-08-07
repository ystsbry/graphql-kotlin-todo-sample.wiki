# GraphQL Kotlin Todo Sample

GraphQL Kotlin Todo Sampleは、KotlinとGraphQLを使用して構築されたTodoリスト管理アプリケーションのサンプル実装です。このプロジェクトは、モダンなWebアプリケーション開発におけるGraphQL APIの実装パターンを示すリファレンス実装として設計されています。

## 📋 プロジェクト概要

このプロジェクトは、シンプルながら実用的なTodoリストアプリケーションを通じて、以下の技術的な実装例を提供します：

- **GraphQL API**: Query/Mutationを使用したCRUD操作の実装
- **Kotlin Backend**: Ktorフレームワークを使用したサーバーサイド実装
- **型安全性**: Kotlinの型システムとGraphQLスキーマの統合
- **リアルタイム更新**: インメモリデータストアによる即座の状態反映

## 🏗️ アーキテクチャ

### システム構成

```
graphql-kotlin-todo-sample/
├── server/                 # バックエンドサーバー
│   ├── app/               # メインアプリケーション
│   │   ├── src/
│   │   │   ├── main/
│   │   │   │   ├── kotlin/
│   │   │   │   │   └── com/example/
│   │   │   │   │       ├── Application.kt      # エントリーポイント
│   │   │   │   │       ├── graphql/           # GraphQL層
│   │   │   │   │       │   ├── TodoQuery.kt   # クエリ定義
│   │   │   │   │       │   └── TodoMutation.kt # ミューテーション定義
│   │   │   │   │       ├── model/            # データモデル
│   │   │   │   │       │   └── Todo.kt       # Todoエンティティ
│   │   │   │   │       └── service/          # ビジネスロジック
│   │   │   │   │           └── TodoService.kt # Todoサービス
│   │   │   │   └── resources/
│   │   │   │       └── logback.xml           # ロギング設定
│   │   │   └── test/                          # テストコード
│   │   └── build.gradle.kts                   # ビルド設定
│   └── gradle/                                # Gradle設定
└── docs/                                      # ドキュメント
    └── wiki/                                  # Wikiドキュメント
```

### レイヤー構成

1. **プレゼンテーション層 (GraphQL)**
   - GraphQL スキーマの定義と公開
   - リクエスト/レスポンスの処理
   - GraphQL Playground UIの提供

2. **ビジネスロジック層 (Service)**
   - Todoアイテムの管理ロジック
   - データの検証と変換
   - ビジネスルールの実装

3. **データ層 (Model)**
   - データモデルの定義
   - インメモリストレージ（ConcurrentHashMap）

## 🚀 主要機能

### Todo管理機能

- **作成**: 新しいTodoアイテムの追加
- **読み取り**: 全件取得、ID検索、ステータスフィルタリング
- **更新**: タイトル、説明、完了状態の変更
- **削除**: Todoアイテムの削除
- **トグル**: 完了状態の切り替え

### API機能

- GraphQL エンドポイント (`/graphql`)
- GraphQL Playground UI (`/playground`)
- ヘルスチェックエンドポイント (`/`)
- CORS対応

## 🛠️ 技術スタック

### バックエンド

| 技術 | バージョン | 用途 |
|------|-----------|------|
| Kotlin | 1.9.22 | プログラミング言語 |
| Ktor | 2.3.8 | Webフレームワーク |
| GraphQL Kotlin | 7.0.2 | GraphQLスキーマ生成とサーバー実装 |
| Kotlinx Serialization | 1.6.2 | JSONシリアライゼーション |
| Kotlinx Coroutines | 1.8.0 | 非同期処理 |
| Logback | 1.4.14 | ロギング |

### ビルドツール

- Gradle 9.0.0
- Java 17 (toolchain)

## 📚 ドキュメント

- [セットアップガイド](Setup.md) - 環境構築と初期設定
- [API仕様書](API-Reference.md) - GraphQL APIの詳細仕様
- [開発ガイド](Development.md) - 開発フローとベストプラクティス
- [アーキテクチャ詳細](Architecture.md) - システム設計の詳細説明

## 🔧 クイックスタート

### 前提条件

- Java 17以上
- Gradle 9.0以上

### インストールと実行

```bash
# リポジトリのクローン
git clone https://github.com/ystsbry/graphql-kotlin-todo-sample.git
cd graphql-kotlin-todo-sample/server

# 依存関係のインストール
./gradlew build

# サーバーの起動
./gradlew run
```

サーバーは `http://localhost:8090` で起動します。

### 動作確認

GraphQL Playgroundにアクセス: `http://localhost:8090/playground`

サンプルクエリ:
```graphql
query GetAllTodos {
  todos {
    id
    title
    description
    completed
    createdAt
    updatedAt
  }
}
```

## 📝 ライセンス

このプロジェクトはサンプル実装として提供されています。

## 🤝 コントリビューション

改善提案やバグ報告は、GitHubのIssueまたはPull Requestでお願いします。

## 📧 お問い合わせ

プロジェクトに関する質問や提案がある場合は、GitHubのIssueをご利用ください。