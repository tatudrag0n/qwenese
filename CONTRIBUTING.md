# Contributing to Qwenese逆翻訳

Qwenese（日本語に簡体字・韓国語・英語が混ざったQwen系AIの出力）を
きれいな日本語に戻す、ブラウザ完結の逆翻訳ツールです。
入力文章はどこにも送信されません。

## 変換ミスの報告（いちばん助かります）

Issueに次を書いてください:

- 入力したQwenese文（そのまま）
- 変換結果
- 本来あるべき日本語

辞書（`rev_dict.js`）の誤変換・未変換は、この3点があれば直せます。

## 開発

静的サイトです。`index.html` をブラウザで開けば動きます。
デプロイは Cloudflare Workers（`npx wrangler deploy`）。

## ライセンスと出典

逆変換辞書は Qwen4-35B-A3B（Apache License 2.0）の埋め込みデータを
もとに、Qwenese Translator（@Iamwonderingif）の符号表データを利用して
生成しています。詳細は `LICENSE` と `NOTICE` を参照してください。
