# プロジェクト構成

## トップレベル

```
/
├── client/          # Vue.js ゲームクライアント
├── server/          # Bun WebSocket ゲームサーバー
├── item-images/     # アイテム画像生成・配信サービス
├── scripts/         # ローカル開発・デプロイ用スクリプト
├── docker/          # ローカルDynamoDBデータ永続化
├── docs/            # アーキテクチャ・セットアップドキュメント
├── docker-compose.yml
└── dev.env          # ローカル開発用環境変数（Cognitoデプロイ後に生成）
```

## クライアント (`client/src/`)

```
src/
├── components/      # Vueコンポーネント（ゲームオブジェクト・UI要素）
├── systems/         # ゲームロジックシステム（各システムは独立したクラス）
├── stores/          # Piniaストア（game.ts が唯一のストア）
├── views/           # ページレベルのVueコンポーネント（ルート対応）
├── utils/           # ユーティリティ関数（物理演算・アイテム・ワールド初期化）
├── composables/     # Vue Composables
├── assets/          # 画像・CSS
└── router/          # Vue Router設定
```

### クライアントのアーキテクチャパターン

- **単一Piniaストア** (`stores/game.ts`) — リアクティブな状態を保持し、各システムのメソッドを公開する
- **システムクラス** (`systems/`) — ゲームロジックをカプセル化したクラス。ストアのリアクティブ参照を受け取りコンストラクタで初期化される
- **イベント駆動** — システム間の通信は `SocketSystem` の `addEventListener` / `emitEvent` / `removeEventListener` を通じて行う。ワイルドカードパターン（例: `inventory-items:*`）をサポート
- **コンポーネント** — `<script setup lang="ts">` + Composition API を使用。`onMounted`/`onUnmounted` でイベントリスナーを登録・解除する

## サーバー (`server/`)

```
server/
├── handlers/        # WebSocketメッセージハンドラー（メッセージタイプごとに1ファイル）
│   └── __tests__/   # ハンドラーのユニットテスト
├── llm/             # AWS Bedrock連携（model.ts: 呼び出し、prompts.ts: プロンプト定義）
│   └── word-lists/  # アイテム生成用ランダムワードリスト
├── state/           # DynamoDB操作（item-store.ts, user-store.ts）
├── utils/           # メッセージフォーマット・パスワードユーティリティ
├── mocks/           # テスト用モックデータ
├── iac/             # CloudFormationテンプレート
├── server.ts        # エントリーポイント・WebSocketルーティング
├── types.ts         # WebSocketメッセージ型定義
└── config.ts        # 環境変数・AWS設定
```

### サーバーのアーキテクチャパターン

- **ハンドラーパターン** — `server.ts` の `switch` 文が受信メッセージタイプを対応するハンドラー関数にルーティング
- **ハンドラーシグネチャ** — `(state: ConnectionState, data: XxxMessage) => Promise<{ type: string; body?: any }>`
- **ConnectionState** — 各WebSocket接続の状態（`ws`, `userId`, `username`）を保持
- **LLMレスポンス形式** — プロンプトはYAMLを `<RESULT>` タグで囲んで返すよう指示。`js-yaml` でパース
- **IDマッピング最適化** — LLMに渡すアイテムIDはトークン節約のためa/b/c等の短縮IDに変換し、レスポンス後に元のUUIDに戻す

## アイテム画像サービス (`item-images/`)

```
item-images/
├── handlers/        # HTTPリクエストハンドラー
├── lib/             # 画像生成ロジック（item-image.ts）
├── state/           # MemoryDB/Redisクライアント・ベクターストア
├── scripts/         # バッチ画像生成スクリプト
└── iac/             # CloudFormationテンプレート
```

## 命名規則

- ファイル名: `kebab-case`（例: `pull-item.ts`, `socket-system.ts`）
- Vueコンポーネント: `PascalCase`（例: `GameItem.vue`, `Dispenser.vue`）
- クラス・型: `PascalCase`
- 変数・関数: `camelCase`
- WebSocketメッセージタイプ: `kebab-case` の文字列（例: `'pull-item'`, `'use-skill'`）
- インベントリID形式: `{userId}:main`、`{userId}:chest` 等
