# Blog

[Hugo](https://gohugo.io) で生成した静的サイトを GitHub Pages で公開する。

## Getting Started

```sh
brew install hugo
hugo server -D -s blog
open http://localhost:1313
```

## テーマ

`blog/themes/etch` は [LukasJoswiak/etch](https://github.com/LukasJoswiak/etch) (`b304186`) をリポジトリに直接含めている (submodule ではない)。メニューは `blog/config.toml` の `[menu.main]` で管理する。

## Deploy

main への push で GitHub Actions (`.github/workflows/deploy.yml`) が `hugo` でビルドし、`blog/public` を GitHub Pages にデプロイする。
