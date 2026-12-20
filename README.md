# Qwenese逆翻訳

> **Qwenese Reverse Translator** — restores garbled "Qwenese" output (Japanese mixed with Simplified Chinese, Korean, and English fragments from Qwen-family models) back into clean Japanese. Runs entirely in your browser; your text is never sent anywhere. Live: https://qwenese.mct-official.com/

Qwen系AIが出力した「Qwenese」（日本語に簡体字・韓国語・英語が混ざった文章）を、きれいな日本語に戻す逆翻訳ツールです。

- 簡体字化した漢字語（业务→業務、异常→異常、资料→資料など）を辞書で逆引きして復元
- 韓国語化した単語（기타→その他、안내→案内）や英語断片（language→言語、mixぜて→混ぜて）も復元
- 直した箇所のハイライト表示、浄化率・浄化マップ、「検出した混入の一覧」（元の語→日本語）付き
- 変換はすべてブラウザ内で完結し、入力文章はどこにも送信されません

## 公開先

https://qwenese.mct-official.com/

## デプロイ

GitHubリポジトリ（このリポジトリ）を Cloudflare Workers の静的アセットとして配信しています。

```
npx wrangler deploy
```

`wrangler.jsonc` の custom domain ルートで `qwenese.mct-official.com` に公開されます。

## ライセンスと出典

逆変換辞書（`rev_dict.js`）は、[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)（Apache License 2.0）の埋め込みデータをもとに、[Qwenese Translator](https://qwenese.localllm.cloud/)（作者：[@Iamwonderingif](https://x.com/Iamwonderingif)）が公開した符号表データを利用して生成しました。モデル由来データのライセンスは同梱の `LICENSE`（Apache License 2.0）と `NOTICE` を参照してください。

本サイトは非公式の個人プロジェクトであり、Alibaba、Qwenチーム、Qwenese Translator の作者とは関係ありません。
