# ttbroslab.com

GitHub Pages で公開するサイトです。

| ページ | URL |
| --- | --- |
| Happy Ice Cream プライバシーポリシー | https://ttbroslab.com/drops/privacy/ |
| Happy Ice Cream 利用規約 | https://ttbroslab.com/drops/terms/ |

## 公開の手順

1. このフォルダの中身を公開リポジトリ（例：ttbroslab/site）の main ブランチに置く
2. Settings → Pages → Build and deployment で「Deploy from a branch」、main / (root) を選ぶ
3. Custom domain に ttbroslab.com を入れる（CNAME ファイルと同じ値）
4. ドメインの DNS に GitHub Pages 用のレコードを追加する（値は GitHub Docs の「Managing a custom domain for your GitHub Pages site」を参照）
5. 反映後、Enforce HTTPS にチェックを入れる

## 文面を直すとき

drops/privacy/index.html と drops/terms/index.html を直して push するだけです。アプリの更新は要りません。直したら、ページ上部と末尾の「制定日」の近くに「改定日」を足してください。
