# 技術スタック

## ランタイム・ビルドツール

- **Bun** — サーバー・スクリプトのランタイム兼パッケージマネージャー（全サービス共通）
- **Vite** — クライアントのビルドツール・開発サーバー
- **TypeScript** — 全コンポーネントで使用（クライアント: `~5.7.3`、サーバー: Bun組み込み型）
- **Docker / Podman** — ローカル開発環境のコンテナ化

## クライアント (`client/`)

| カテゴリ | ライブラリ |
|---|---|
| UIフレームワーク | Vue 3 (Composition API) |
| 状態管理 | Pinia |
| ルーティング | Vue Router 4 |
| テスト | Vitest + jsdom + @vue/test-utils |
| Lint | ESLint (eslint-plugin-vue + @vue/eslint-config-typescript) |
| フォーマット | Prettier (`semi: false`, `singleQuote: true`, `printWidth: 100`) |

## サーバー (`server/`)

| カテゴリ | ライブラリ |
|---|---|
| WebSocket | Bun組み込み + `ws` |
| DB | AWS DynamoDB (`@aws-sdk/lib-dynamodb`) |
| AI | AWS Bedrock (`@aws-sdk/client-bedrock-runtime`) |
| 認証 | Amazon Cognito (`@aws-sdk/client-cognito-identity-provider`) |
| YAML解析 | `js-yaml` |

使用AIモデル: Amazon Nova Pro、Anthropic Claude Sonnet 3.7 / 4、Titan Text Embeddings v2

## アイテム画像サービス (`item-images/`)

- Bun HTTPサーバー
- Amazon Nova Canvas（画像生成）
- Amazon Titan Text Embeddings v2（ベクター埋め込み）
- Amazon MemoryDB（ベクター類似度検索）
- S3 + CloudFront（画像配信）

## AWS インフラ

- CloudFormation (`.yml`) でIaCを管理（各サービスの `iac/` フォルダ）
- Cognito（認証）、DynamoDB（永続化）、S3（画像）、CloudFront（配信）、Fargate（コンテナ実行）

## よく使うコマンド

```bash
# ローカル開発（コンテナ）
podman compose build && podman compose up --watch --remove-orphans --timeout 0 --force-recreate

# DynamoDBテーブルの初期化（初回のみ）
podman exec server bun run /app/bootstrap-local-dynamodb.js

# Cognitoリソースのデプロイ（初回のみ）
./scripts/deploy-cognito.sh game-auth

# 依存関係チェック
./scripts/check-dependencies.sh

# クライアント（コンテナなし）
cd client && bun run dev

# サーバー（コンテナなし）
cd server && bun --watch server.ts

# クライアント: ビルド
cd client && bun run build

# クライアント: テスト（単発実行）
cd client && bun run test:unit --run

# サーバー: テスト
cd server && bun test

# クライアント: Lint
cd client && bun run lint

# クライアント: フォーマット
cd client && bun run format
```
