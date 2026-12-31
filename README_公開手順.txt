# BODY MAKE 2027（GitHub Pages版）

## 公開手順
1. GitHubにログインし、New repositoryで `bodymake2027` というリポジトリを作成。
2. Repository visibilityは **Public**、README追加は任意。Create repository。
3. このZIPを解凍し、中のファイル（`index.html`、`manifest.webmanifest`、`sw.js`、アイコン2枚）をリポジトリ直下へアップロードしてCommit changes。
4. リポジトリの Settings → Pages → Build and deployment で Source を **Deploy from a branch** にする。
5. Branchを `main`、Folderを `/(root)` にして Save。
6. 数分待ち、Settings → Pagesに表示されるURLをiPhoneのSafariで開く。
7. Safariの共有ボタン →「ホーム画面に追加」→「Webアプリとして開く」が表示されたら有効にして追加。

## データとプライバシー
- GitHub Pagesで公開されるのはアプリのプログラムです。リポジトリはPublicにする必要がありますが、体重・食事・写真の記録データはGitHubへ送信されず、利用端末のブラウザ内に保存されます。
- 端末変更・ブラウザデータ消去に備え、アプリの「分析」→「書き出す」で定期バックアップしてください。
- 旧プロトタイプの記録がある場合は、旧アプリ側でJSONを書き出し、新しいアプリの「分析」→「読み込む」で取り込めます。同じブラウザの保存領域が自動で共有されるわけではありません。
- このアプリは医療機器ではありません。運動は体調に合わせて行ってください。
