---
name: phpunit-setup
description: |
   開発中のPHPプロジェクトにPHPUnitを導入する際の準備物・手順・注意点と、ソースコードからのテストケース設計・PHPUnit テストコード作成。実装コードの変更は扱わない。
   トリガー例: "PHPUnitを導入して", "PHPUnitの環境を作って", "テスト基盤をセットアップして", "テストケースを作って", "PHPUnit のテストを書いて"
---

# PHPUnit 導入

対象は導入作業と、テストケースの設計・テストコードの作成。アプリ側コードの修正は範囲外（テストで見つけた不具合は報告し、修正はユーザーの承認後）。
作業前に最新版を `composer show -a phpunit/phpunit` で再確認すること。

## 準備するもの

| 項目 | 要件 | 根拠 |
|---|---|---|
| PHP | アプリ側コードの要件に合わせる | `composer.json`と一致させる |
| PHP 拡張 | `dom`,`filter`,`json`,`libxml`,`mbstring`,`xmlwriter` | PHPUnitの`require`。HTTP経由のFeatureテストを行うなら`curl`も必要 |
| Composer | アプリ側コードの要件に合わせる | CIはバージョンとSHA256を固定して導入 |
| Docker / Podman | 任意 | `dev`ステージでコンテナ内テストを行う場合 |

## 手順

1. **依存追加**: `composer require --dev phpunit/phpunit:^{プロジェクトに推奨のバージョン}`。`composer.lock` もコミット対象。
2. **autoload-dev**: `composer.json` に `"autoload-dev": {"psr-4": {"Tests\\": "tests/"}}` を追加し `composer dump-autoload`。
3. **scripts**: `composer.json` に以下を追加。
   - `"lint": "php -l **/*.php"`
   - `"test": "phpunit"`
   - `"test:unit": "phpunit --testsuite Unit"`
   - `"test:feature": "phpunit --testsuite Feature"`
4. **phpunit.xml**（リポジトリ直下）:
   - `bootstrap="tests/bootstrap.php"`、`cacheDirectory=".phpunit.cache"`
   - `failOnWarning` `failOnNotice` `failOnDeprecation` を `true`
   - testsuite `Unit`（`tests/Unit`）と `Feature`（`tests/Feature`）
   - `<source><include><directory>app</directory></include></source>`
5. **tests/bootstrap.php**: 次の順で書く。
   1. `vendor/autoload.php` を読み込む
   2. テスト用認証環境変数を `putenv()` で固定する。定数にしておくと Feature テストのサーバー起動時にも渡せる
   3. エントリポイントになるファイルを読み込む
6. **除外設定**: `.gitignore`に`/.phpunit.cache/`、`.dockerignore`があれば`.phpunit.cache`と`.phpunit.result.cache`を追加。
7. **Docker**: `Dockerfile`の`dev`ステージで`composer install`。`docker-compose.yml`は`/app/vendor`を匿名ボリュームにしてホストの `vendor/`で上書きされないようにする。`prod`ステージは`vendor/`と `tests/`を含めない。
8. **CI**（`.github/workflows/phpunit.yml`）:
   - `container: php:${{ matrix.php-version }}-cli`、matrixは `composer.json`の下限から最新まで
   - `git`, `unzip`を`apt`で入れ、ComposerをバージョンとSHA256を固定して導入
   - `actions/checkout` / `actions/cache`はコミットSHAで固定
   - Composerキャッシュ → `composer install --no-interaction --no-progress --prefer-dist`→`vendor/bin/phpunit`
   - `permissions: contents: read`
9. **テストケース設計・テストコード作成**: 後述「テストケースの設計」「テストコードの作成」に従う。
10. **確認**:
   - `composer lint` が成功
   - `composer test` が成功
   - 追加した各テストについて、対象の振る舞いを一時的に壊すと失敗することを確かめる（確認後は必ず元に戻す）

## テストケースの設計

ソースコードを読んで振る舞いを洗い出し、1振る舞い=1テストケースにする。

1. **関数ごとに読む観点**:
   - 引数・戻り値の型と、取りうる値の範囲
   - 分岐（`if` / `??` / `match` / 正規表現）ごとの経路
   - 境界値（最小・最大・0・空文字・範囲外・型の上限）
   - 例外の送出条件
   - 副作用: `exit` `header()` `http_response_code()` `error_log()` `putenv()`/`getenv()`
   - 状態: `static` 変数、`global` / `$GLOBALS`、読み込み時に実行されるトップレベルのコード
   - セキュリティ: 認証の成功・失敗、未知ユーザー、パストラバーサル、タイミング差（REVIEW.md の OWASP ASVS 観点）
2. **ケース一覧を先に作る**: 「対象 / 条件 / 期待結果 / 種別（下表）」の表にまとめ、正常系・異常系・境界値の漏れを確認してからコードを書く。

| 対象の性質 | 種別 | 置き場所 | 書き方 |
|---|---|---|---|
| 純粋な関数 | Unit | `tests/Unit` | 直接呼ぶ。入力違いは `#[DataProvider]` |
| `static`キャッシュや`$GLOBALS`に依存 | Unit | `tests/Unit` | `#[RunInSeparateProcess]` + `#[PreserveGlobalState(false)]` |
| 例外を投げる | Unit | `tests/Unit` | `expectException()` を呼び出しより前に置く |
| `exit` / `header()` / ステータスコードを伴う経路（認証失敗、404） | Feature | `tests/Feature` | PHP組み込みサーバーを起動し HTTPで検証 |
| 読み込み時に実行されるコード | Unit / Feature | 両方 | `proc_open()`で子プロセスを起動し終了コードを見る、または環境変数を変えてサーバーを起動 |
| 本番イメージでの振る舞い | E2E | `tests/e2e/*.hurl` | PHPUnit の範囲外 |

## テストコードの作成

### 共通の規約

- `namespace Tests\Unit;` / `namespace Tests\Feature;`、`final class XxxTest extends TestCase`
- クラスに docblock を付け、対象ファイルと、別プロセス実行などの理由を書く（REVIEW.md の Readability）
- メソッド名は振る舞いを表す英語（`testReturnsNotFoundForUnknownRoute`）、戻り値型 `: void`
- 準備・実行・検証を空行で分ける
- 比較は厳密な `assertSame()`。JSON は `assertJsonStringEqualsJsonString()`
- DataProvider は `public static`、キー付き配列にし、`@return array<string, array{...}>` を付ける（PHPStan 用）
- メタデータは属性で書く。アノテーションは使わない

### 純粋な関数 + DataProvider

```php
/**
 * @return array<string, array{int, string}>
 */
public static function knownUserProvider(): array
{
   return [
      'first id' => [1, 'Chris'],
      'last id'  => [12, 'Tracey'],
   ];
}

#[DataProvider('knownUserProvider')]
public function testReturnsNameForKnownId(int $id, string $name): void
{
   $this->assertJsonStringEqualsJsonString(
      json_encode(['id' => $id, 'name' => $name]),
      getUserJson($id)
   );
}
```

### 例外

```php
#[DataProvider('invalidEnvProvider')]
public function testThrowsForInvalidEnv(array $hashes, array $env): void
{
   $this->expectException(RuntimeException::class);

   addEnvAccount($hashes, $env);
}
```

### static / グローバル状態に依存

```php
#[RunInSeparateProcess]
#[PreserveGlobalState(false)]
public function testTranslatesToJapanese(): void
{
   $GLOBALS['lang'] = 'ja';

   $this->assertSame('こんにちは！', __('hello!'));
}
```

### HTTP経由（Feature）

- `setUpBeforeClass()`で空きポートを探して`proc_open([PHP_BINARY, '-S', '127.0.0.1:' . $port, '-t', 'public'], ...)`で起動し、接続できるまで待つ。`tearDownAfterClass()`で `proc_terminate()` + `proc_close()` する。
- stdout / stderr の破棄先はOSで分ける（Windows は `NUL`、それ以外は `/dev/null`）。
- リクエストはcurlで送り、ステータス・ヘッダー・本文をすべて検証する。

```php
public function testRejectsRequestWithoutCredentials(): void
{
   $response = $this->get('/api/v1/users/7');

   $this->assertSame(401, $response['status']);
   $this->assertStringContainsString('WWW-Authenticate: Basic', $response['headers']);
   $this->assertSame('You must be logged in to view this page.', $response['body']);
}
```

- 環境変数を変えた別サーバーが必要なケースは、テスト内で起動し、`try` / `finally`で必ず停止する。

### 子プロセスの終了コード

```php
public function testCliExitsNonZeroForInvalidEnv(): void
{
   $env = array_merge(getenv(), ['HOVELAPI_AUTH_USER' => 'alice']);
   unset($env['HOVELAPI_AUTH_PASSWORD_HASH']);
   $null = PHP_OS_FAMILY === 'Windows' ? 'NUL' : '/dev/null';
   $command = [PHP_BINARY, dirname(__DIR__, 2) . '/app/framework/auth.php'];

   $process = proc_open($command, [1 => ['file', $null, 'w'], 2 => ['file', $null, 'w']], $pipes, null, $env);

   $this->assertSame(1, proc_close($process));
}
```

## 注意点

- **`exit`と終了コード**: PHPの`exit('文字列')`は終了コード0。bootstrap中に文字列付き`exit`が走ると、テスト0件のまま成功扱いになりCIがgreenになる。終了コードの確認を必ず行う。
- **厳格設定**: `failOnWarning`等を有効にしているため、Warning / Notice / Deprecation が1件でも出ると失敗する。導入時点で既存コードから出るものを確認しておく。
- **PHP バージョン整合**: `composer.lock`はローカルのPHPで解決される。CI matrixの最低バージョンでもinstallできることを確認する（`config.platform` 未設定のため）。
- **コンテナジョブのシェル**: `container:`指定のジョブでは`run`の既定シェルが`sh`。`mapfile`や`<<<`などbash構文を使うステップには`shell: bash`を付ける。

## 評価の観点

- セキュリティ: OWASP ASVSの観点を含めること。
- ユーザビリティ: Lighthouseの「アクセシビリティ（Accessibility）」および「ベストプラクティス（Best Practices）」の各カテゴリにおいて、スコア100を獲得していることを評価基準とする。
- 可読性: コードにphpDocumentor形式のドキュメントコメントが含まれているか、また必要な箇所に型ヒントが指定されているかを評価基準とする。
