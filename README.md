# Qwenese変換

日本語の文章を、Qwen系AIが書いたような多言語混入文「Qwenese」に変換するジョークツールです。

- 日本語 → Qwenese：簡体字化（様→样、異常→异常）、韓国語化（その他→기타、案内→안내）、英語断片の混入を、文の後半ほど濃くなる実測パターンで再現
- Qwenese → 日本語（浄化）：混入した文章をきれいな日本語へ逆変換
- 混入プリセット（ほんのり／実測モード／思考オフ）、強さスライダー、言語別トグル、混入率・混入マップ表示、Xへの投稿ボタン付き
- 変換はすべてブラウザ内で完結し、入力文章はどこにも送信されません

## 公開先

https://qwenese.mct-official.com/

## デプロイ

GitHubリポジトリ（このリポジトリ）を Cloudflare Workers の静的アセットとして配信しています。

```
npx wrangler deploy
```

`wrangler.jsonc` の custom domain ルートで `qwenese.mct-official.com` に公開されます。
