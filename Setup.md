# セットアップガイド

## 必要な環境

### 最小要件

| 項目 | バージョン | 備考 |
|------|-----------|------|
| Java | 17以上 | OpenJDK推奨 |
| Gradle | 9.0以上 | Gradle Wrapperを使用可能 |
| メモリ | 512MB以上 | 推奨: 1GB以上 |
| ディスク容量 | 100MB以上 | 依存関係込み |

### 推奨環境

| 項目 | バージョン | 備考 |
|------|-----------|------|
| OS | Windows 10/11, macOS 12+, Ubuntu 20.04+ | |
| IDE | IntelliJ IDEA 2023.3+ | Community Edition可 |
| Git | 2.30以上 | バージョン管理用 |

## インストール手順

### 1. Java 17のインストール

#### Windows

1. [Adoptium](https://adoptium.net/)から OpenJDK 17をダウンロード
2. インストーラーを実行
3. 環境変数の確認:
```powershell
java -version
# 出力例: openjdk version "17.0.9" 2023-10-17
```

#### macOS

```bash
# Homebrewを使用
brew install openjdk@17

# 環境変数の設定
echo 'export PATH="/usr/local/opt/openjdk@17/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# 確認
java -version
```

#### Linux (Ubuntu/Debian)

```bash
# パッケージマネージャーを使用
sudo apt update
sudo apt install openjdk-17-jdk

# 確認
java -version
```

### 2. プロジェクトのクローン

```bash
# HTTPSを使用
git clone https://github.com/ystsbry/graphql-kotlin-todo-sample.git

# または SSHを使用
git clone git@github.com:ystsbry/graphql-kotlin-todo-sample.git

# プロジェクトディレクトリへ移動
cd graphql-kotlin-todo-sample/server
```

### 3. 依存関係のインストール

```bash
# Gradle Wrapperを使用（推奨）
./gradlew build

# Windowsの場合
gradlew.bat build
```

初回実行時は依存関係のダウンロードに時間がかかる場合があります（通常2-5分）。

## アプリケーションの起動

### 基本的な起動方法

```bash
# Gradle Wrapperを使用
./gradlew run

# Windowsの場合
gradlew.bat run
```

起動成功時の出力例:
```
> Task :app:run
[main] INFO ktor.application - Responding at http://0.0.0.0:8090
```

### 起動オプション

#### ポート番号の変更

`Application.kt`を編集:
```kotlin
embeddedServer(Netty, port = 8080, host = "0.0.0.0") {
    // ...
}
```

#### デバッグモードでの起動

```bash
./gradlew run --debug-jvm
```

デバッガーは5005ポートで待機します。

### 動作確認

#### 1. ヘルスチェック

```bash
curl http://localhost:8090/
# 出力: GraphQL Todo API is running! Access /graphql for the endpoint or /playground for GraphQL Playground
```

#### 2. GraphQL Playground

ブラウザで以下のURLにアクセス:
```
http://localhost:8090/playground
```

#### 3. サンプルクエリの実行

Playgroundで以下のクエリを実行:
```graphql
query {
  todos {
    id
    title
    completed
  }
}
```

## IDE設定

### IntelliJ IDEA

1. **プロジェクトのインポート**
   - File → Open
   - `graphql-kotlin-todo-sample/server`フォルダを選択
   - "Open as Project"を選択

2. **Gradleの設定**
   - File → Settings → Build, Execution, Deployment → Build Tools → Gradle
   - "Build and run using": Gradle
   - "Run tests using": Gradle
   - "Gradle JVM": Project SDK (17)

3. **実行設定の作成**
   - Run → Edit Configurations
   - "+" → Gradle
   - Name: "Run Server"
   - Gradle project: graphql-kotlin-todo-sample:server
   - Tasks: run

### Visual Studio Code

1. **拡張機能のインストール**
```bash
code --install-extension vscjava.vscode-java-pack
code --install-extension vscjava.vscode-gradle
code --install-extension fwcd.kotlin
code --install-extension graphql.vscode-graphql
```

2. **プロジェクトを開く**
```bash
code graphql-kotlin-todo-sample/server
```

3. **タスクの実行**
   - Terminal → Run Task → gradle → run

## トラブルシューティング

### よくある問題と解決方法

#### 1. Javaバージョンエラー

**エラー:**
```
A problem occurred evaluating project ':app'.
> Failed to apply plugin 'org.jetbrains.kotlin.jvm'.
   > Kotlin target version 17 is not supported.
```

**解決方法:**
```bash
# Javaバージョンを確認
java -version

# 正しいバージョンに切り替え (SDKMAN使用例)
sdk use java 17.0.9-tem
```

#### 2. ポート競合エラー

**エラー:**
```
java.net.BindException: Address already in use
```

**解決方法:**
```bash
# 使用中のポートを確認 (Linux/macOS)
lsof -i :8090

# 使用中のポートを確認 (Windows)
netstat -ano | findstr :8090

# プロセスを終了するか、ポート番号を変更
```

#### 3. Gradle依存関係エラー

**エラー:**
```
Could not resolve all dependencies for configuration ':app:compileClasspath'.
```

**解決方法:**
```bash
# キャッシュをクリア
./gradlew clean

# 依存関係を再ダウンロード
./gradlew build --refresh-dependencies

# Gradleキャッシュを完全にクリア
rm -rf ~/.gradle/caches/
```

#### 4. メモリ不足エラー

**エラー:**
```
java.lang.OutOfMemoryError: Java heap space
```

**解決方法:**

`gradle.properties`に追加:
```properties
org.gradle.jvmargs=-Xmx1024m -XX:MaxPermSize=256m
```

#### 5. 文字化け問題

**Windows環境での文字化け:**

`gradle.properties`に追加:
```properties
systemProp.file.encoding=UTF-8
```

### ログレベルの変更

`src/main/resources/logback.xml`を編集:

```xml
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <!-- DEBUGレベルに変更 -->
    <root level="DEBUG">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

## 環境変数

### 設定可能な環境変数

| 変数名 | デフォルト値 | 説明 |
|--------|------------|------|
| `SERVER_PORT` | 8090 | サーバーポート |
| `SERVER_HOST` | 0.0.0.0 | バインドアドレス |
| `LOG_LEVEL` | INFO | ログレベル |

### 環境変数の設定例

#### Linux/macOS
```bash
export SERVER_PORT=8080
export LOG_LEVEL=DEBUG
./gradlew run
```

#### Windows
```powershell
$env:SERVER_PORT = "8080"
$env:LOG_LEVEL = "DEBUG"
.\gradlew.bat run
```

## Dockerを使用したセットアップ（オプション）

### Dockerfileの作成

```dockerfile
FROM openjdk:17-slim

WORKDIR /app

COPY . .

RUN ./gradlew build

EXPOSE 8090

CMD ["./gradlew", "run"]
```

### Docker Composeの使用

`docker-compose.yml`:
```yaml
version: '3.8'

services:
  todo-api:
    build: ./server
    ports:
      - "8090:8090"
    environment:
      - SERVER_PORT=8090
      - LOG_LEVEL=INFO
```

実行:
```bash
docker-compose up
```

## CI/CD設定例

### GitHub Actions

`.github/workflows/build.yml`:
```yaml
name: Build and Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    
    - name: Grant execute permission for gradlew
      run: chmod +x gradlew
      working-directory: ./server
    
    - name: Build with Gradle
      run: ./gradlew build
      working-directory: ./server
    
    - name: Run tests
      run: ./gradlew test
      working-directory: ./server
```

## パフォーマンスチューニング

### JVMオプション

`gradle.properties`:
```properties
# メモリ設定
org.gradle.jvmargs=-Xmx2048m -Xms512m

# GC設定
org.gradle.jvmargs=-XX:+UseG1GC -XX:MaxGCPauseMillis=200

# コンパイル最適化
org.gradle.parallel=true
org.gradle.caching=true
```

### アプリケーション設定

起動時のJVMオプション:
```bash
./gradlew run -Dkotlinx.coroutines.debug=off -Dktor.deployment.autoreload=false
```

## 次のステップ

セットアップが完了したら、以下のドキュメントを参照してください：

1. [開発ガイド](Development.md) - 開発フローとベストプラクティス
2. [API リファレンス](API-Reference.md) - GraphQL APIの詳細仕様
3. [アーキテクチャ詳細](Architecture.md) - システム設計の理解

## サポート

問題が解決しない場合は、以下のリソースを参照してください：

- [GitHub Issues](https://github.com/ystsbry/graphql-kotlin-todo-sample/issues)
- [Kotlin公式ドキュメント](https://kotlinlang.org/docs/home.html)
- [GraphQL Kotlin公式ドキュメント](https://opensource.expediagroup.com/graphql-kotlin/docs/)
- [Ktor公式ドキュメント](https://ktor.io/docs/welcome.html)