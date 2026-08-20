# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## Git運用ルール

- コードに変更を加えるたびに、コミットを作成し GitHub にプッシュすること。
- 変更のまとまりごとに簡潔なコミットメッセージを付けてコミットする。
- プッシュ前に `git status` / `git diff` で差分を確認し、意図しないファイルが含まれていないかチェックする。
- 認証情報や秘密鍵などを含むファイルは絶対にコミットしない。

## デプロイ先

https://github.com/Caramel-Mocha02/task-board2

`main` ブランチへのpushで GitHub Actions（[.github/workflows/deploy.yml](.github/workflows/deploy.yml)）が自動でGitHub Pagesにデプロイする。公開URL: https://caramel-mocha02.github.io/task-board2/

## 技術スタック

- React 19 + Vite（`@vitejs/plugin-react`）
- プレーンCSS（CSS変数によるライト/ダークテーマ対応、UIライブラリは未使用）
- 状態管理はReact標準の `useState` / `useEffect` のみ（外部ライブラリなし）
- データ永続化は `localStorage`（キー: `task-board:tasks`）
- Lint: oxlint（`npm run lint`）
- TypeScriptは未導入（`.jsx` / `.js`）

## コンポーネントの命名規約

- コンポーネントファイルは `PascalCase.jsx`（例: `App.jsx`）。コンポーネント名とファイル名を一致させる。
- 対応するスタイルは同名の `PascalCase.css` として同じディレクトリに配置する（例: `App.jsx` ↔ `App.css`）。
- イベントハンドラ・関数はcamelCaseで「動詞+対象」の形にする（例: `addTask`, `toggleTask`, `deleteTask`, `loadTasks`）。
- CSSクラス名はkebab-caseとし、BEM風に状態を修飾クラスで表す（例: `.task-item`, `.task-item.completed`, `.delete-button`）。
- アクセシビリティのため、操作要素には日本語の `aria-label` を付与する。
