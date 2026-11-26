MY STOCK PWA（iPhone向け日用品在庫管理）

【ファイル】
- index.html：アプリ本体
- manifest.webmanifest：PWA設定
- sw.js：オフライン用サービスワーカー
- icons/：ホーム画面アイコン

【GitHub Pagesでの公開】
1. GitHubにログインし、New repositoryを選択。
2. Repository nameを my-stock とする。
3. Publicを選択し、Create repository。
4. Add file → Upload files を選択。
5. このZIPを展開し、中の index.html / manifest.webmanifest / sw.js / icons フォルダをアップロード（ZIP自体ではなく展開した中身）。
6. Commit changes。
7. Settings → Pages → Build and deployment → Deploy from a branch。
8. Branchを main、Folderを /(root) にして Save。
9. 数分後、Settings → Pages に表示されるURLをSafariで開く。
10. Safariの共有ボタン → ホーム画面に追加 → 追加。

【注意】
GitHub Freeでは公開リポジトリが必要です。ソースコードは公開されますが、在庫データは端末のブラウザ内に保存し、外部サーバーへ送信しません。バックアップを定期的に行ってください。
GitHub Pagesの公開URLは https://あなたのユーザー名.github.io/my-stock/ の形式です。
