#### 作業始める前
`git pull`: **main(master)ブランチ**でリモートの状況を反映する<br>

作業するブランチをすでに作っていたら<br>
- `git checkout ブランチname`: ブランチnameに移動する．<br>

作っていなかったら<br>
- `git checkout -b ブランチname`: 新しいブランチnameブランチを作ってそのブランチに移動する<br>

#### 乱用する4種類
`git status`: 今の状況を確認できる．(addしたくないファイルがあったらここで対処する．こまめにやるのが好ましい）<br>
`git add ファイル名`: addする<br>
`git commit -m "コミットメッセージ"`: コミットする<br>
`git push`: プッシュする<br>

#### その他
`git fetch`: リモートリポジトリの最新の履歴の取得<br>
`git merge origin/master`: 今いるブランチにorigin/masterを取り込む．<br>

#### 参考資料
[安藤さんの説明資料](https://docs.google.com/presentation/d/1a_07ft63EIN1syIdJ2kgfFWIIVDG1VB4H8x_vaSTsY8/edit#slide=id.p)<br>
[サル先生のGit入門](https://backlog.com/ja/git-tutorial/reference/)