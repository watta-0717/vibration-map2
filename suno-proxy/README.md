# suno-proxy（Cloudflare Workers）

アプリ（index.html）から Suno を呼ぶときに、API キーをブラウザに置かないための中継です。
Cloudflare の無料プランで動きます。

## デプロイ

```bash
cd suno-proxy
npx wrangler login
npx wrangler secret put SUNO_API_KEY   # Suno API のキーを貼り付け
npx wrangler secret put APP_TOKEN      # 任意の合言葉（推奨。アプリの⚙にも同じ値を入れる）
npx wrangler deploy
```

`wrangler.toml` の `ALLOWED_ORIGINS` に、アプリを公開している URL（例 `https://xxxx.web.app`）を入れておくと、
他のサイトからこのプロキシを使われにくくなります。

デプロイ後に表示される `https://suno-proxy.<アカウント>.workers.dev` を、アプリの
「🎵 → ⚙ → プロキシURL」に入れて保存します。

## エンドポイント

| メソッド | パス | 中継先 |
|---|---|---|
| POST | `/generate` | `{SUNO_API_BASE}/api/v1/generate` |
| GET | `/status?taskId=...` | `{SUNO_API_BASE}/api/v1/generate/record-info` |
| POST | `/callback` | Suno からの完了通知を受けるだけ（アプリはポーリング） |

`SUNO_API_BASE` を変えれば、同じ形式の互換 API（kie.ai、api.box など）にも切り替えられます。
