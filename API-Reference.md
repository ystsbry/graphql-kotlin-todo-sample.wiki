# GraphQL API リファレンス

## エンドポイント

### Base URL
```
http://localhost:8090
```

### 利用可能なエンドポイント

| エンドポイント | メソッド | 説明 |
|--------------|---------|------|
| `/` | GET | ヘルスチェック・ステータス確認 |
| `/graphql` | POST | GraphQL APIエンドポイント |
| `/playground` | GET | GraphQL Playground UI |

## GraphQL スキーマ

### Types

#### Todo

Todoアイテムを表現する基本型です。

```graphql
type Todo {
  id: String!          # ユニークID (UUID)
  title: String!       # タイトル
  description: String  # 詳細説明（オプション）
  completed: Boolean!  # 完了状態
  createdAt: String!   # 作成日時 (ISO 8601形式)
  updatedAt: String!   # 更新日時 (ISO 8601形式)
}
```

## Queries

### todos

全てのTodoアイテムを取得します。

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

**レスポンス例:**
```json
{
  "data": {
    "todos": [
      {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "title": "Learn GraphQL",
        "description": "Study GraphQL basics and best practices",
        "completed": false,
        "createdAt": "2024-01-15T10:30:00",
        "updatedAt": "2024-01-15T10:30:00"
      },
      {
        "id": "223e4567-e89b-12d3-a456-426614174001",
        "title": "Build Todo API",
        "description": "Create a GraphQL API for Todo management",
        "completed": true,
        "createdAt": "2024-01-14T09:15:00",
        "updatedAt": "2024-01-15T14:20:00"
      }
    ]
  }
}
```

### todo

指定されたIDのTodoアイテムを取得します。

```graphql
query GetTodoById($id: String!) {
  todo(id: $id) {
    id
    title
    description
    completed
    createdAt
    updatedAt
  }
}
```

**Variables:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000"
}
```

**レスポンス例:**
```json
{
  "data": {
    "todo": {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "title": "Learn GraphQL",
      "description": "Study GraphQL basics and best practices",
      "completed": false,
      "createdAt": "2024-01-15T10:30:00",
      "updatedAt": "2024-01-15T10:30:00"
    }
  }
}
```

**エラーレスポンス例（IDが存在しない場合）:**
```json
{
  "data": {
    "todo": null
  }
}
```

### todosByStatus

完了状態でフィルタリングされたTodoアイテムを取得します。

```graphql
query GetTodosByStatus($completed: Boolean!) {
  todosByStatus(completed: $completed) {
    id
    title
    description
    completed
    createdAt
    updatedAt
  }
}
```

**Variables:**
```json
{
  "completed": false
}
```

**レスポンス例:**
```json
{
  "data": {
    "todosByStatus": [
      {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "title": "Learn GraphQL",
        "description": "Study GraphQL basics and best practices",
        "completed": false,
        "createdAt": "2024-01-15T10:30:00",
        "updatedAt": "2024-01-15T10:30:00"
      },
      {
        "id": "323e4567-e89b-12d3-a456-426614174002",
        "title": "Write tests",
        "description": "Add unit and integration tests",
        "completed": false,
        "createdAt": "2024-01-16T11:00:00",
        "updatedAt": "2024-01-16T11:00:00"
      }
    ]
  }
}
```

## Mutations

### createTodo

新しいTodoアイテムを作成します。

```graphql
mutation CreateTodo($title: String!, $description: String) {
  createTodo(title: $title, description: $description) {
    id
    title
    description
    completed
    createdAt
    updatedAt
  }
}
```

**Variables:**
```json
{
  "title": "新しいタスク",
  "description": "タスクの詳細説明"
}
```

**レスポンス例:**
```json
{
  "data": {
    "createTodo": {
      "id": "423e4567-e89b-12d3-a456-426614174003",
      "title": "新しいタスク",
      "description": "タスクの詳細説明",
      "completed": false,
      "createdAt": "2024-01-17T15:30:00",
      "updatedAt": "2024-01-17T15:30:00"
    }
  }
}
```

### updateTodo

既存のTodoアイテムを更新します。

```graphql
mutation UpdateTodo(
  $id: String!,
  $title: String,
  $description: String,
  $completed: Boolean
) {
  updateTodo(
    id: $id,
    title: $title,
    description: $description,
    completed: $completed
  ) {
    id
    title
    description
    completed
    createdAt
    updatedAt
  }
}
```

**Variables:**
```json
{
  "id": "423e4567-e89b-12d3-a456-426614174003",
  "title": "更新されたタスク",
  "completed": true
}
```

**レスポンス例:**
```json
{
  "data": {
    "updateTodo": {
      "id": "423e4567-e89b-12d3-a456-426614174003",
      "title": "更新されたタスク",
      "description": "タスクの詳細説明",
      "completed": true,
      "createdAt": "2024-01-17T15:30:00",
      "updatedAt": "2024-01-17T16:45:00"
    }
  }
}
```

**エラーレスポンス例（IDが存在しない場合）:**
```json
{
  "data": {
    "updateTodo": null
  }
}
```

### deleteTodo

指定されたIDのTodoアイテムを削除します。

```graphql
mutation DeleteTodo($id: String!) {
  deleteTodo(id: $id)
}
```

**Variables:**
```json
{
  "id": "423e4567-e89b-12d3-a456-426614174003"
}
```

**成功レスポンス例:**
```json
{
  "data": {
    "deleteTodo": true
  }
}
```

**失敗レスポンス例（IDが存在しない場合）:**
```json
{
  "data": {
    "deleteTodo": false
  }
}
```

### toggleTodoStatus

指定されたIDのTodoアイテムの完了状態を切り替えます。

```graphql
mutation ToggleTodoStatus($id: String!) {
  toggleTodoStatus(id: $id) {
    id
    title
    completed
    updatedAt
  }
}
```

**Variables:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000"
}
```

**レスポンス例:**
```json
{
  "data": {
    "toggleTodoStatus": {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "title": "Learn GraphQL",
      "completed": true,
      "updatedAt": "2024-01-17T17:00:00"
    }
  }
}
```

## エラーハンドリング

### GraphQLエラー形式

GraphQLエラーは以下の形式で返されます：

```json
{
  "data": null,
  "errors": [
    {
      "message": "エラーメッセージ",
      "locations": [
        {
          "line": 2,
          "column": 3
        }
      ],
      "path": ["フィールド名"]
    }
  ]
}
```

### 一般的なエラーケース

#### 1. 必須フィールドの欠落

```json
{
  "errors": [
    {
      "message": "Variable 'title' of required type 'String!' was not provided.",
      "locations": [{"line": 2, "column": 3}]
    }
  ]
}
```

#### 2. 無効なフィールド名

```json
{
  "errors": [
    {
      "message": "Cannot query field 'invalidField' on type 'Todo'.",
      "locations": [{"line": 3, "column": 5}]
    }
  ]
}
```

#### 3. 型の不一致

```json
{
  "errors": [
    {
      "message": "Variable 'completed' of type 'String' used in position expecting type 'Boolean'.",
      "locations": [{"line": 2, "column": 3}]
    }
  ]
}
```

## HTTPヘッダー

### リクエストヘッダー

```http
POST /graphql HTTP/1.1
Host: localhost:8090
Content-Type: application/json
Accept: application/json
```

### レスポンスヘッダー

```http
HTTP/1.1 200 OK
Content-Type: application/json
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

## CORS設定

現在の実装では、開発環境向けに全オリジンからのアクセスを許可しています：

- **許可されたオリジン**: すべて (`*`)
- **許可されたメソッド**: GET, POST, OPTIONS
- **許可されたヘッダー**: Content-Type, Authorization

**注意**: 本番環境では、セキュリティのため特定のオリジンのみを許可するよう設定を変更してください。

## 使用例

### cURLでのリクエスト例

```bash
# 全Todoを取得
curl -X POST http://localhost:8090/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query { todos { id title completed } }"
  }'

# 新しいTodoを作成
curl -X POST http://localhost:8090/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation CreateTodo($title: String!) { createTodo(title: $title) { id title } }",
    "variables": {
      "title": "New Task"
    }
  }'
```

### JavaScriptでのリクエスト例

```javascript
// Fetch APIを使用
const query = `
  query GetAllTodos {
    todos {
      id
      title
      completed
    }
  }
`;

fetch('http://localhost:8090/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ query }),
})
  .then(response => response.json())
  .then(data => console.log(data));

// Mutationの例
const mutation = `
  mutation CreateTodo($title: String!, $description: String) {
    createTodo(title: $title, description: $description) {
      id
      title
      description
    }
  }
`;

const variables = {
  title: "新しいタスク",
  description: "タスクの説明"
};

fetch('http://localhost:8090/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ query: mutation, variables }),
})
  .then(response => response.json())
  .then(data => console.log(data));
```

## レート制限

現在の実装では、レート制限は設定されていません。本番環境では、以下のような制限の実装を推奨します：

- リクエスト数/分: 60
- リクエスト数/時: 1000
- 最大クエリ深度: 10
- 最大クエリ複雑度: 1000

## ベストプラクティス

### 1. 必要なフィールドのみを取得

```graphql
# Good - 必要なフィールドのみ
query {
  todos {
    id
    title
    completed
  }
}

# Bad - 不要なフィールドも取得
query {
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

### 2. 変数を使用した動的クエリ

```graphql
# Good - 変数を使用
mutation CreateTodo($title: String!) {
  createTodo(title: $title) {
    id
  }
}

# Bad - ハードコード
mutation {
  createTodo(title: "ハードコードされたタイトル") {
    id
  }
}
```

### 3. エラーハンドリング

常にエラーレスポンスをチェックし、適切に処理してください：

```javascript
fetch('/graphql', { /* ... */ })
  .then(response => response.json())
  .then(data => {
    if (data.errors) {
      // エラー処理
      console.error('GraphQL errors:', data.errors);
    } else {
      // 正常処理
      console.log('Data:', data.data);
    }
  });
```

## 今後の拡張予定

- サブスクリプション機能の追加
- ページネーションのサポート
- フィルタリングと検索機能の強化
- 認証・認可機能の実装
- ファイルアップロード機能