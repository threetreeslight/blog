# Blog

[Hugo](https://gohugo.io) で生成した静的サイトを GitHub Pages で公開する。

## Getting Started

```sh
brew install hugo
hugo server -D -s blog
open http://localhost:1313
```

## テーマ

`blog/themes/hemingway2` はリポジトリに直接含めている (submodule ではない)。元リポジトリ (gitlab.com/beli3ver/hemingway2) は取得できなくなったため、GitHub の mirror (heffjos/hemingway2) の `c66fd32` を取り込み、最新の Hugo 向けにテンプレートを修正した。

## Deploy

main への push で GitHub Actions (`.github/workflows/deploy.yml`) が `hugo` でビルドし、`blog/public` を GitHub Pages にデプロイする。
