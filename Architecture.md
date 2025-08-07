# アーキテクチャ詳細

## 概要

GraphQL Kotlin Todo Sampleは、クリーンアーキテクチャの原則に基づいて設計された、レイヤード・アーキテクチャを採用しています。各レイヤーは明確な責任を持ち、疎結合な設計により保守性と拡張性を確保しています。

## システムアーキテクチャ

### 全体構成図

```
┌─────────────────────────────────────────────────┐
│                   Client                        │
│            (GraphQL Playground / API)           │
└─────────────────────┬───────────────────────────┘
                      │ HTTP/GraphQL
                      │
┌─────────────────────▼───────────────────────────┐
│               Ktor Server                       │
│  ┌───────────────────────────────────────────┐  │
│  │          GraphQL Endpoint                 │  │
│  │         - CORS Configuration              │  │
│  │         - Content Negotiation             │  │
│  └─────────────────┬─────────────────────────┘  │
└────────────────────┼────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│            GraphQL Schema Layer                 │
│  ┌───────────────────────────────────────────┐  │
│  │   Query Operations    │  Mutation Ops     │  │
│  │   - todos()           │  - createTodo()   │  │
│  │   - todo(id)          │  - updateTodo()   │  │
│  │   - todosByStatus()   │  - deleteTodo()   │  │
│  │                       │  - toggleStatus() │  │
│  └─────────────────┬─────────────────────────┘  │
└────────────────────┼────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│            Business Logic Layer                 │
│  ┌───────────────────────────────────────────┐  │
│  │            TodoService                    │  │
│  │   - Data Validation                       │  │
│  │   - Business Rules                        │  │
│  │   - State Management                      │  │
│  └─────────────────┬─────────────────────────┘  │
└────────────────────┼────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│              Data Layer                         │
│  ┌───────────────────────────────────────────┐  │
│  │     In-Memory Storage                     │  │
│  │   (ConcurrentHashMap<String, Todo>)       │  │
│  └───────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

## レイヤー詳細

### 1. プレゼンテーション層 (Ktor Server + GraphQL)

#### 責任範囲
- HTTPリクエストの受信と処理
- GraphQLクエリの解析と実行
- レスポンスのフォーマットとシリアライゼーション
- CORSポリシーの管理
- GraphQL Playground UIの提供

#### 主要コンポーネント

**Application.kt**
```kotlin
// サーバー設定とルーティング
embeddedServer(Netty, port = 8090, host = "0.0.0.0") {
    install(ContentNegotiation) { ... }
    install(CORS) { ... }
    routing {
        get("/") { ... }
        post("/graphql") { ... }
        get("/playground") { ... }
    }
}
```

### 2. GraphQL スキーマ層

#### 責任範囲
- GraphQLスキーマの定義
- Query/Mutationオペレーションの実装
- 型安全なAPIインターフェースの提供

#### 主要コンポーネント

**TodoQuery.kt**
- `todos()`: 全Todoアイテムの取得
- `todo(id: String)`: 特定のTodoアイテムの取得
- `todosByStatus(completed: Boolean)`: ステータスによるフィルタリング

**TodoMutation.kt**
- `createTodo()`: 新規Todo作成
- `updateTodo()`: Todo更新
- `deleteTodo()`: Todo削除
- `toggleTodoStatus()`: 完了状態の切り替え

### 3. ビジネスロジック層

#### 責任範囲
- ビジネスルールの実装
- データの検証と変換
- トランザクション管理
- エラーハンドリング

#### 主要コンポーネント

**TodoService.kt**
```kotlin
class TodoService {
    private val todos = ConcurrentHashMap<String, Todo>()
    
    // CRUD操作の実装
    fun getAllTodos(): List<Todo>
    fun getTodoById(id: String): Todo?
    fun createTodo(title: String, description: String?): Todo
    fun updateTodo(id: String, ...): Todo?
    fun deleteTodo(id: String): Boolean
    fun toggleTodoStatus(id: String): Todo?
}
```

### 4. データモデル層

#### 責任範囲
- データ構造の定義
- エンティティの管理
- データ永続化（現在はインメモリ）

#### 主要コンポーネント

**Todo.kt**
```kotlin
data class Todo(
    val id: String,           // UUID
    val title: String,        // タイトル
    val description: String?, // 説明（オプション）
    val completed: Boolean,   // 完了状態
    val createdAt: String,    // 作成日時
    val updatedAt: String     // 更新日時
)
```

## データフロー

### 読み取り操作のフロー

```
1. Client → GraphQL Query
2. Ktor Server → Query解析
3. GraphQL Schema → TodoQuery実行
4. TodoService → データ取得
5. In-Memory Storage → Todoデータ返却
6. TodoService → データ変換
7. GraphQL Schema → レスポンス生成
8. Ktor Server → JSON変換
9. Client ← GraphQLレスポンス
```

### 書き込み操作のフロー

```
1. Client → GraphQL Mutation
2. Ktor Server → Mutation解析
3. GraphQL Schema → TodoMutation実行
4. TodoService → データ検証
5. TodoService → ビジネスルール適用
6. In-Memory Storage → データ更新
7. TodoService → 更新結果返却
8. GraphQL Schema → レスポンス生成
9. Ktor Server → JSON変換
10. Client ← GraphQLレスポンス
```

## 設計原則

### 1. 単一責任の原則 (SRP)
各クラスとモジュールは単一の責任を持ち、変更の理由は一つだけです。

### 2. 依存性逆転の原則 (DIP)
上位レイヤーは下位レイヤーに依存せず、抽象に依存します。

### 3. インターフェース分離の原則 (ISP)
GraphQL QueryとMutationは分離され、クライアントは必要な操作のみを使用します。

### 4. 開放閉鎖の原則 (OCP)
新しい機能の追加は既存コードの変更を最小限に抑えて実現できます。

## スケーラビリティ考慮事項

### 現在の制限

1. **インメモリストレージ**
   - サーバー再起動でデータが失われる
   - 単一インスタンスでのみ動作
   - メモリ容量による制限

2. **同期処理**
   - 現在は基本的に同期処理
   - 大量リクエスト時のパフォーマンス課題

### 将来の拡張性

1. **データベース統合**
   ```kotlin
   // 将来的な実装例
   interface TodoRepository {
       suspend fun findAll(): List<Todo>
       suspend fun findById(id: String): Todo?
       suspend fun save(todo: Todo): Todo
       suspend fun delete(id: String): Boolean
   }
   ```

2. **非同期処理の強化**
   - Kotlin Coroutinesの活用
   - リアクティブプログラミング

3. **キャッシング層の追加**
   - Redis等のキャッシュサーバー
   - インメモリキャッシュの最適化

4. **マイクロサービス化**
   - サービスの分割
   - メッセージキューの導入
   - イベントドリブンアーキテクチャ

## セキュリティ考慮事項

### 現在の実装

1. **CORS設定**
   - 全オリジンからのアクセスを許可（開発用）
   - 本番環境では制限が必要

2. **入力検証**
   - 基本的な型チェック
   - GraphQLによる自動検証

### 推奨される改善

1. **認証・認可**
   ```kotlin
   // JWT認証の例
   install(Authentication) {
       jwt("auth-jwt") {
           verifier(makeJWTVerifier())
           validate { credential ->
               // トークン検証ロジック
           }
       }
   }
   ```

2. **レート制限**
   - API呼び出し回数の制限
   - DDoS攻撃対策

3. **入力サニタイゼーション**
   - SQLインジェクション対策（DB使用時）
   - XSS対策

## パフォーマンス最適化

### 現在の最適化

1. **ConcurrentHashMap使用**
   - スレッドセーフな操作
   - 並行アクセスの効率化

2. **データのソート**
   - 作成日時による降順ソート
   - 効率的なデータ取得

### 推奨される最適化

1. **N+1問題の解決**
   - DataLoaderパターンの実装
   - バッチ処理の導入

2. **ページネーション**
   ```graphql
   type Query {
     todos(first: Int, after: String): TodoConnection!
   }
   
   type TodoConnection {
     edges: [TodoEdge!]!
     pageInfo: PageInfo!
   }
   ```

3. **フィールドレベルの最適化**
   - 遅延読み込み
   - 選択的フィールド取得

## テスト戦略

### ユニットテスト
- 各サービスメソッドの個別テスト
- モデルの検証ロジックテスト

### 統合テスト
- GraphQLエンドポイントのテスト
- データフロー全体のテスト

### パフォーマンステスト
- 負荷テスト
- 同時接続テスト

## まとめ

このアーキテクチャは、シンプルながら拡張可能な設計を実現しています。レイヤード・アーキテクチャにより、各コンポーネントの責任が明確に分離され、将来的な機能追加や変更が容易になっています。インメモリストレージから本格的なデータベースへの移行も、サービス層のインターフェースを維持することで、最小限の変更で実現可能です。