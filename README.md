# レンタルキッチンTR LP

レンタルキッチンチラシをもとにした、GitHub Pages配信用の静的LPです。

## 公開方法

1. GitHubリポジトリの `Settings` を開く
2. `Pages` を開く
3. `Build and deployment` の `Source` を `GitHub Actions` にする
4. `main` にpushすると `.github/workflows/deploy-pages.yml` が `site/` を公開する

## ローカル確認

`site/index.html` をブラウザで開くと確認できます。ビルド手順はありません。
