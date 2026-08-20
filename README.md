# タスクボード

React + Viteで作成したシンプルなタスク管理アプリ。

## 機能

- テキスト入力でタスクを追加
- チェックボックスで完了・未完了を切り替え
- タスクの削除
- 完了済みタスクはグレー表示

## 開発

```bash
npm install
npm run dev
```

## 公開（GitHub Pages）

`main` ブランチへのpushで GitHub Actions（[.github/workflows/deploy.yml](.github/workflows/deploy.yml)）が自動でビルド・デプロイします。

初回のみ、リポジトリの Settings → Pages → Build and deployment の Source を **GitHub Actions** に設定してください。

公開URL: https://caramel-mocha02.github.io/task-board2/
