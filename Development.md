# 開発ガイド

## 開発環境のセットアップ

### 推奨ツール

| ツール | 用途 | 備考 |
|--------|------|------|
| IntelliJ IDEA | IDE | Kotlin公式サポート |
| Postman/Insomnia | API テスト | GraphQL対応 |
| Git | バージョン管理 | |
| Docker | コンテナ化 | オプション |

## プロジェクト構造

```
server/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── kotlin/
│   │   │   │   └── com/example/
│   │   │   │       ├── Application.kt        # エントリーポイント
│   │   │   │       ├── graphql/             # GraphQL層
│   │   │   │       │   ├── TodoQuery.kt     # クエリ実装
│   │   │   │       │   └── TodoMutation.kt  # ミューテーション実装
│   │   │   │       ├── model/               # データモデル
│   │   │   │       │   └── Todo.kt         # Todoエンティティ
│   │   │   │       └── service/            # ビジネスロジック
│   │   │   │           └── TodoService.kt  # サービス層
│   │   │   └── resources/
│   │   │       └── logback.xml            # ロギング設定
│   │   └── test/                          # テストコード
│   │       └── kotlin/
│   └── build.gradle.kts                   # ビルド設定
├── gradle/                                # Gradle設定
├── gradlew                               # Gradle Wrapper (Unix)
├── gradlew.bat                          # Gradle Wrapper (Windows)
└── settings.gradle.kts                  # プロジェクト設定
```

## 開発フロー

### 1. ブランチ戦略

```bash
# 機能開発
git checkout -b feature/add-user-authentication

# バグ修正
git checkout -b fix/todo-update-error

# リファクタリング
git checkout -b refactor/service-layer

# ドキュメント
git checkout -b docs/api-documentation
```

### 2. コミットメッセージ規約

```bash
# 形式: <type>(<scope>): <subject>

# 例:
git commit -m "feat(todo): add search functionality"
git commit -m "fix(mutation): handle null description in update"
git commit -m "docs(api): update GraphQL schema documentation"
git commit -m "refactor(service): extract validation logic"
git commit -m "test(query): add unit tests for todosByStatus"
```

**タイプ一覧:**
- `feat`: 新機能
- `fix`: バグ修正
- `docs`: ドキュメント
- `style`: コードスタイル変更
- `refactor`: リファクタリング
- `test`: テスト追加・修正
- `chore`: ビルドプロセスや補助ツールの変更

## 新機能の追加

### 例: タグ機能の追加

#### 1. データモデルの拡張

`model/Tag.kt`:
```kotlin
package com.example.model

data class Tag(
    val id: String,
    val name: String,
    val color: String? = null
)
```

`model/Todo.kt`を更新:
```kotlin
data class Todo(
    val id: String = UUID.randomUUID().toString(),
    val title: String,
    val description: String? = null,
    val completed: Boolean = false,
    val tags: List<Tag> = emptyList(),  // 追加
    val createdAt: String = LocalDateTime.now().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME),
    val updatedAt: String = LocalDateTime.now().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME)
)
```

#### 2. サービス層の更新

`service/TodoService.kt`:
```kotlin
fun addTagToTodo(todoId: String, tag: Tag): Todo? {
    val todo = todos[todoId] ?: return null
    val updatedTodo = todo.copy(
        tags = todo.tags + tag,
        updatedAt = LocalDateTime.now().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME)
    )
    todos[todoId] = updatedTodo
    return updatedTodo
}

fun removeTagFromTodo(todoId: String, tagId: String): Todo? {
    val todo = todos[todoId] ?: return null
    val updatedTodo = todo.copy(
        tags = todo.tags.filter { it.id != tagId },
        updatedAt = LocalDateTime.now().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME)
    )
    todos[todoId] = updatedTodo
    return updatedTodo
}
```

#### 3. GraphQL層の更新

`graphql/TodoMutation.kt`:
```kotlin
fun addTag(todoId: String, tagName: String, color: String? = null): Todo? {
    val tag = Tag(
        id = UUID.randomUUID().toString(),
        name = tagName,
        color = color
    )
    return todoService.addTagToTodo(todoId, tag)
}

fun removeTag(todoId: String, tagId: String): Todo? {
    return todoService.removeTagFromTodo(todoId, tagId)
}
```

## テスト戦略

### ユニットテスト

`test/kotlin/com/example/service/TodoServiceTest.kt`:
```kotlin
package com.example.service

import com.example.model.Todo
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import kotlin.test.assertEquals
import kotlin.test.assertNotNull
import kotlin.test.assertNull
import kotlin.test.assertTrue

class TodoServiceTest {
    
    private lateinit var todoService: TodoService
    
    @BeforeEach
    fun setUp() {
        todoService = TodoService()
    }
    
    @Test
    fun `should create todo with title and description`() {
        val todo = todoService.createTodo("Test Title", "Test Description")
        
        assertNotNull(todo)
        assertEquals("Test Title", todo.title)
        assertEquals("Test Description", todo.description)
        assertEquals(false, todo.completed)
    }
    
    @Test
    fun `should update todo fields`() {
        val created = todoService.createTodo("Original", "Description")
        val updated = todoService.updateTodo(
            created.id,
            title = "Updated Title",
            completed = true
        )
        
        assertNotNull(updated)
        assertEquals("Updated Title", updated.title)
        assertEquals(true, updated.completed)
        assertEquals("Description", updated.description)
    }
    
    @Test
    fun `should return null for non-existent todo`() {
        val result = todoService.getTodoById("non-existent-id")
        assertNull(result)
    }
    
    @Test
    fun `should filter todos by status`() {
        todoService.createTodo("Todo 1", completed = false)
        todoService.createTodo("Todo 2", completed = true)
        todoService.createTodo("Todo 3", completed = false)
        
        val incompleteTodos = todoService.getTodosByStatus(false)
        assertEquals(2, incompleteTodos.size)
        assertTrue(incompleteTodos.all { !it.completed })
    }
}
```

### 統合テスト

`test/kotlin/com/example/graphql/GraphQLIntegrationTest.kt`:
```kotlin
package com.example.graphql

import io.ktor.client.request.*
import io.ktor.client.statement.*
import io.ktor.http.*
import io.ktor.server.testing.*
import kotlinx.serialization.json.*
import org.junit.jupiter.api.Test
import kotlin.test.assertEquals
import kotlin.test.assertNotNull

class GraphQLIntegrationTest {
    
    @Test
    fun `should execute todos query`() = testApplication {
        val response = client.post("/graphql") {
            contentType(ContentType.Application.Json)
            setBody("""
                {
                    "query": "query { todos { id title completed } }"
                }
            """.trimIndent())
        }
        
        assertEquals(HttpStatusCode.OK, response.status)
        
        val json = Json.parseToJsonElement(response.bodyAsText()).jsonObject
        assertNotNull(json["data"])
    }
    
    @Test
    fun `should create todo via mutation`() = testApplication {
        val response = client.post("/graphql") {
            contentType(ContentType.Application.Json)
            setBody("""
                {
                    "query": "mutation { createTodo(title: \"Test\") { id title } }"
                }
            """.trimIndent())
        }
        
        assertEquals(HttpStatusCode.OK, response.status)
        
        val json = Json.parseToJsonElement(response.bodyAsText()).jsonObject
        val data = json["data"]?.jsonObject
        val createTodo = data?.get("createTodo")?.jsonObject
        
        assertNotNull(createTodo)
        assertEquals("Test", createTodo["title"]?.jsonPrimitive?.content)
    }
}
```

### テストの実行

```bash
# 全テストを実行
./gradlew test

# 特定のテストクラスを実行
./gradlew test --tests TodoServiceTest

# テストレポートを生成
./gradlew test jacocoTestReport

# カバレッジレポートの確認
open app/build/reports/jacoco/test/html/index.html
```

## デバッグ

### ロギングの活用

```kotlin
import org.slf4j.LoggerFactory

class TodoService {
    private val logger = LoggerFactory.getLogger(TodoService::class.java)
    
    fun createTodo(title: String, description: String?): Todo {
        logger.debug("Creating todo with title: $title")
        
        val todo = Todo(
            title = title,
            description = description
        )
        
        todos[todo.id] = todo
        logger.info("Created todo with id: ${todo.id}")
        
        return todo
    }
}
```

### リモートデバッグ

```bash
# デバッグモードで起動
./gradlew run --debug-jvm

# IntelliJ IDEAでリモートデバッグ設定
# Run → Edit Configurations → + → Remote JVM Debug
# Host: localhost
# Port: 5005
```

### GraphQL Playgroundでのデバッグ

1. Variables タブを使用した変数テスト:
```json
{
  "title": "Debug Test",
  "description": "Testing with variables"
}
```

2. Headers タブでカスタムヘッダー追加:
```json
{
  "X-Debug-Mode": "true"
}
```

## パフォーマンス最適化

### 1. クエリの最適化

```kotlin
// Before: N+1問題
fun todosWithUser(): List<TodoWithUser> {
    return todos.values.map { todo ->
        TodoWithUser(todo, userService.getUser(todo.userId))
    }
}

// After: バッチ取得
fun todosWithUser(): List<TodoWithUser> {
    val userIds = todos.values.map { it.userId }.distinct()
    val users = userService.getUsersByIds(userIds)
    
    return todos.values.map { todo ->
        TodoWithUser(todo, users[todo.userId])
    }
}
```

### 2. キャッシング

```kotlin
import com.github.benmanes.caffeine.cache.Caffeine
import java.util.concurrent.TimeUnit

class TodoService {
    private val cache = Caffeine.newBuilder()
        .maximumSize(1000)
        .expireAfterWrite(10, TimeUnit.MINUTES)
        .build<String, Todo>()
    
    fun getTodoById(id: String): Todo? {
        return cache.get(id) { key ->
            todos[key]
        }
    }
}
```

### 3. 非同期処理

```kotlin
import kotlinx.coroutines.*

class TodoService {
    suspend fun getAllTodosAsync(): List<Todo> = coroutineScope {
        todos.values.map { todo ->
            async {
                // 重い処理をシミュレート
                enrichTodoData(todo)
            }
        }.awaitAll()
    }
    
    private suspend fun enrichTodoData(todo: Todo): Todo {
        delay(100) // 外部API呼び出しなど
        return todo
    }
}
```

## コード品質

### Lintツールの設定

`build.gradle.kts`:
```kotlin
plugins {
    id("org.jlleitschuh.gradle.ktlint") version "11.6.1"
}

ktlint {
    version.set("1.0.1")
    debug.set(false)
    verbose.set(true)
    android.set(false)
    outputToConsole.set(true)
    outputColorName.set("RED")
    ignoreFailures.set(false)
}
```

実行:
```bash
# Lintチェック
./gradlew ktlintCheck

# 自動修正
./gradlew ktlintFormat
```

### 静的解析

`build.gradle.kts`:
```kotlin
plugins {
    id("io.gitlab.arturbosch.detekt") version "1.23.4"
}

detekt {
    buildUponDefaultConfig = true
    config.setFrom("$projectDir/detekt.yml")
}
```

## ドキュメント生成

### KDocの記述

```kotlin
/**
 * Todoアイテムを管理するサービスクラス
 *
 * @property todos Todoアイテムを格納するマップ
 */
class TodoService {
    
    /**
     * 新しいTodoアイテムを作成します
     *
     * @param title Todoのタイトル
     * @param description Todoの詳細説明（オプション）
     * @return 作成されたTodoアイテム
     * @throws IllegalArgumentException タイトルが空の場合
     */
    fun createTodo(title: String, description: String? = null): Todo {
        require(title.isNotBlank()) { "Title cannot be blank" }
        // 実装...
    }
}
```

### Dokkaでドキュメント生成

`build.gradle.kts`:
```kotlin
plugins {
    id("org.jetbrains.dokka") version "1.9.10"
}

tasks.dokkaHtml {
    outputDirectory.set(buildDir.resolve("dokka"))
}
```

実行:
```bash
./gradlew dokkaHtml
open app/build/dokka/index.html
```

## 継続的インテグレーション

### GitHub Actions設定

`.github/workflows/ci.yml`:
```yaml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    
    - name: Cache Gradle packages
      uses: actions/cache@v3
      with:
        path: |
          ~/.gradle/caches
          ~/.gradle/wrapper
        key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
        restore-keys: |
          ${{ runner.os }}-gradle-
    
    - name: Grant execute permission for gradlew
      run: chmod +x gradlew
      working-directory: ./server
    
    - name: Run tests
      run: ./gradlew test
      working-directory: ./server
    
    - name: Run lint
      run: ./gradlew ktlintCheck
      working-directory: ./server
    
    - name: Upload test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: test-results
        path: server/app/build/test-results/test/
```

## リリース準備

### 1. バージョニング

`build.gradle.kts`:
```kotlin
version = "1.0.0"

tasks.register("printVersion") {
    doLast {
        println("Version: $version")
    }
}
```

### 2. ビルド成果物の作成

```bash
# FatJARの作成
./gradlew shadowJar

# 実行
java -jar app/build/libs/app-1.0.0-all.jar
```

### 3. Dockerイメージの作成

```dockerfile
FROM openjdk:17-slim AS build
WORKDIR /app
COPY . .
RUN ./gradlew shadowJar

FROM openjdk:17-slim
WORKDIR /app
COPY --from=build /app/app/build/libs/*.jar app.jar
EXPOSE 8090
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## ベストプラクティス

### 1. エラーハンドリング

```kotlin
sealed class TodoError : Exception() {
    object NotFound : TodoError()
    data class ValidationError(val field: String, val message: String) : TodoError()
    data class SystemError(override val message: String) : TodoError()
}

fun updateTodo(id: String, title: String?): Result<Todo> {
    return try {
        val todo = todos[id] ?: return Result.failure(TodoError.NotFound)
        
        if (title != null && title.isBlank()) {
            return Result.failure(TodoError.ValidationError("title", "Title cannot be blank"))
        }
        
        // 更新処理...
        Result.success(updatedTodo)
    } catch (e: Exception) {
        Result.failure(TodoError.SystemError(e.message ?: "Unknown error"))
    }
}
```

### 2. 設定管理

`application.conf`:
```hocon
server {
  port = 8090
  port = ${?SERVER_PORT}
  host = "0.0.0.0"
  host = ${?SERVER_HOST}
}

database {
  url = "jdbc:postgresql://localhost/todos"
  url = ${?DATABASE_URL}
}
```

### 3. 依存性注入

```kotlin
import org.koin.core.context.startKoin
import org.koin.dsl.module

val appModule = module {
    single { TodoService() }
    single { TodoQuery(get()) }
    single { TodoMutation(get()) }
}

fun main() {
    startKoin {
        modules(appModule)
    }
    // アプリケーション起動...
}
```

## トラブルシューティング

### よくある問題と解決方法

1. **GraphQL スキーマエラー**
   - スキーマの再生成: `./gradlew generateSchema`
   - キャッシュクリア: `./gradlew clean`

2. **メモリリーク**
   - ヒープダンプ取得: `-XX:+HeapDumpOnOutOfMemoryError`
   - プロファイリング: VisualVM, YourKit

3. **パフォーマンス問題**
   - APMツール導入: New Relic, DataDog
   - メトリクス収集: Micrometer

## 参考資料

- [Kotlin公式ドキュメント](https://kotlinlang.org/docs/home.html)
- [GraphQL Kotlin](https://opensource.expediagroup.com/graphql-kotlin/docs/)
- [Ktor公式ガイド](https://ktor.io/docs/welcome.html)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)