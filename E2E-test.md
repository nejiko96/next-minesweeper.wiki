1.  インストール

    - パッケージ追加

      ```bash
      yarn add --dev cypress
      ```

    - `package.json`編集
      ```diff
      "scripts": {
        "dev": "next dev",
        "build": "next build",
        "start": "next start",
        "lint": "next lint",
      +  "cy:open": "cypress open"
      +  "cy:run": "cypress run"
      },
      ```

1.  E2Eテストの初期設定

    - cypress の画面を起動

      ```bash
      yarn cy:open
      ```

    - 「E2E Testing」>「Continue」>「Chrome」>「Start E2E Testing in Chrome」

    - この後は何もせず 「Close」 + cypressの画面も閉じる

    - 生成された設定ファイルをコミット

    - ベースURLを`cypress.config.ts`に設定して
      テストコードでは相対パスでURLを指定する
      ```diff
      export default defineConfig({
        e2e: {
          setupNodeEvents(on, config) {
            // implement node event listeners here
          },
      +    baseUrl: 'http://localhost:3000',
        },
      })
      ```

1.  テストの追加・実行

    - [cypress/e2e/cat.cy.js](https://github.com/nejiko96/next-minesweeper/blob/main/cypress/e2e/cat.cy.js)

    - 先ほどの「Start E2E Testing in Chrome」で開いたブラウザ上で
      テストが実行できるようになっている

1.  テスト結果を動画に保存

    - `cypress.config.ts`に動画保存の設定を追加

      ```diff
      export default defineConfig({
        e2e: {
          setupNodeEvents(on, config) {
            // implement node event listeners here
          },
          baseUrl: 'http://localhost:3000',
      +    video: true,
      +    videoCompression: true,
        },
      })
      ```

    - cypress のテストをコマンドから実行

      ```bash
      yarn cy:run
      ```

    - テスト結果の動画が`/cypress/videos`配下に保存される

1.  CIでテスト実行

    - Next.jsアプリにCypress+GitHub ActionsなCIを追加する  
      https://qiita.com/eyuta/items/341294c4b8d058fb9024

    - [.github/workflows/e2e.yml](https://github.com/nejiko96/next-minesweeper/blob/main/.github/workflows/e2e.yml) を追加
