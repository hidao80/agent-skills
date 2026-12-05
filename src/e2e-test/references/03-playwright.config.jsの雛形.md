# playwright.config.jsの雛形

```js
const { defineConfig } = require('@playwright/test');

// URLの末尾に"/"を補う。相対パスで開くときサブフォルダが消えないようにするため
const raw = process.env.APP_BASE_URL;
const baseURL = raw ? raw.replace(/\/+$/, '') + '/' : raw;

module.exports = defineConfig({
  testDir: '.',
  testMatch: /.*\.spec\.js/,
  workers: 1,  // 同じDBを触るため、1ケースずつ順番に実行
  fullyParallel: false,
  retries: 0,
  timeout: 60 * 1000,
  expect: { timeout: 10 * 1000 },
  reporter: [['list'], ['html', { open: 'never' }]],
  use: {
    baseURL: baseURL,
    actionTimeout: 20 * 1000,  // サーバーが止まっているときに1分でタイムアウトする
    navigationTimeout: 20 * 1000,
    ignoreHTTPSErrors: process.env.APP_IGNORE_HTTPS_ERRORS === '1',
    locale: '{例:ja-JP}',
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure',
  },
  projects: [
    // 端末ごとに、画面サイズとタッチの有無を分ける
    { name: 'pc',     use: { viewport: { width: 1440, height: 900 }, hasTouch: false } },
    { name: 'tablet', use: { viewport: { width: 1280, height: 800 }, hasTouch: true } },
  ],
});
```

**ルール:**

- 相対パスで開くこと。（`page.goto('logi/xxx/list')`。先頭に `/` を付けない
- 画面の種類ごとに`device`を分けると、`--device=pc`のように端末を切り替えられる。`tablet`は、タッチ操作の確認用
