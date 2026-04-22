# AutoReport — デプロイガイド

X (Twitter) と Discord の自動通報ツール。
- **バックエンド**: Cloudflare Workers (CORS プロキシ)
- **フロントエンド**: GitHub Pages

---

## 構成

```
autoreport/
├── worker/
│   ├── index.js        ← Cloudflare Worker スクリプト
│   └── wrangler.toml   ← Wrangler 設定ファイル
└── frontend/
    └── index.html      ← GitHub Pages フロントエンド
```

---

## STEP 1 — Cloudflare Worker をデプロイ

### 方法A: Cloudflare Dashboard（推奨・簡単）

1. https://dash.cloudflare.com にアクセスしてアカウント作成（無料）
2. 左メニュー → **Workers & Pages** → **Create**
3. **Create Worker** を選択
4. Worker に名前をつける（例: `autoreport`）
5. コードエディタに `worker/index.js` の内容を**すべてコピペ**
6. **Save and Deploy** をクリック
7. 表示された Worker URL をメモ
   - 例: `https://autoreport.your-name.workers.dev`

### 方法B: Wrangler CLI

```bash
npm install -g wrangler
wrangler login
cd worker/
npx wrangler deploy
```

### Worker のエンドポイント確認

デプロイ後、以下のURLにPOSTして動作確認:
```
POST https://autoreport.your-name.workers.dev/proxy/x/verify
Content-Type: application/json
{"token": "YOUR_TOKEN", "tokenType": "bearer"}
```

---

## STEP 2 — GitHub Pages をデプロイ

1. GitHub で新しいリポジトリを作成（例: `autoreport`）
2. `frontend/index.html` をリポジトリのルートに配置
3. **Settings** → **Pages** → Source: `Deploy from a branch`
4. Branch: `main` / `(root)` を選択して **Save**
5. 数分後に `https://YOUR-USERNAME.github.io/autoreport/` で公開

---

## STEP 3 — フロントエンドに Worker URL を設定

1. GitHub Pages のサイトを開く
2. 画面上部の **Worker URL** フィールドに Cloudflare Worker の URL を入力
   - 例: `https://autoreport.your-name.workers.dev`
3. 設定は自動でブラウザに保存されます

---

## 使い方

### X (Twitter) の通報

| トークン種別 | できること |
|---|---|
| Bearer Token | ツイート/ユーザー情報の取得のみ（通報APIはUser Context必須） |
| User Token (OAuth 2.0) | 通報APIを直接呼び出し可能（`users.report` スコープ必要） |

**User Access Token の取得:**
1. [X Developer Portal](https://developer.twitter.com/en/portal/dashboard) でアプリを作成
2. User authentication settings → OAuth 2.0 を有効化
3. Scopes: `tweet.read` `users.read` `users.report` を追加
4. PKCE フローで access_token を取得

### Discord の通報

| トークン種別 | できること |
|---|---|
| Bot Token | メッセージ/ユーザー情報の取得（通報APIはUser Token必須） |
| User Token | `POST /api/v10/report` を直接呼び出し可能 |

**通報の reason_id マッピング:**
| ID | 内容 |
|---|---|
| 0 | スパム |
| 1 | 嫌がらせ/いじめ |
| 2 | 未成年への不正コンテンツ |
| 3 | NSFWでないチャンネルへの不適切投稿 |
| 4 | 自傷・自殺関連 |
| 5 | 暴力的・不穏なコンテンツ |
| 6 | その他 |

---

## セキュリティ注意事項

- **トークンは絶対に他人と共有しないでください**
- Discord User Token はアカウントのフルアクセス権を持ちます
- Cloudflare Worker はトークンをログに記録しません（コードで確認可能）
- Worker URL は公開状態ですが、フロントエンドからのみ使用してください
- 必要に応じて Worker に IP 制限や認証を追加することを推奨します

---

## トラブルシューティング

| エラー | 原因 | 対処 |
|---|---|---|
| `Worker URLが設定されていません` | Worker URL 未入力 | 画面上部に Worker URL を入力 |
| `認証失敗 (401)` | Token が無効 | Token を再確認・再発行 |
| `通報失敗 (403)` | スコープ不足 | `users.report` スコープを確認 |
| `メッセージ取得失敗 (403)` | Bot がチャンネルにアクセス不可 | Bot をサーバーに招待 |
| `通報失敗 (400)` | リクエスト形式エラー | メッセージリンクを確認 |
| CORS エラー | Worker が起動していない | Cloudflare Dashboard で確認 |
