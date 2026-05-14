# workers-gleam-template ✨

Gleam の Cloudflare Worker プロジェクトをすぐに始められる、必要なものをすべて含んだテンプレート。

## 🔋 はじめ方

このテンプレートは Cloudflare Workers の CLI ツールである Wrangler を使う。まだ使ったことがなければ、ドキュメントを読んで [Cloudflare アカウント](https://dash.cloudflare.com)と連携させておくといい。
ドキュメントは[こちら][wrangler-docs]。

[wrangler-docs]: https://developers.cloudflare.com/workers/tooling/wrangler/

Wrangler でプロジェクトを生成するには、次のコマンドを実行する:

```sh
npx wrangler generate my-gleam-project https://github.com/lpil/gleam-cloudflare-worker
```

このサンプルは OpenWeatherMap API を使っている。`.dev.vars` ファイルを作って API キーを設定し、Cloudflare にデプロイするなら Cloudflare Secrets にも登録しておく。

```sh
# ローカル開発用のシークレット
echo "OPEN_WEATHER_MAP_API_KEY=your api key goes here" >> .dev.vars

# Cloudflare 本番用のシークレット
npx wrangler secret put OPEN_WEATHER_MAP_API_KEY
```

## 📝 使い方

```sh
# ローカル開発サーバーを起動
npm run dev

# Cloudflare にデプロイ
npm run deploy
```
