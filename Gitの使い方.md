Gitの使い方をまとめる．
#初期設定
```
$ git config --global user.name "kmatsumiya"
$ git config --global user.email "kmatsumiya@asl.cs.ritsumei.ac.jp"
```
#ローカルリポジトリの作成
gitで管理したいディレクトリで以下のコマンドを実行する．
.gitっていうファイルが作成される
```
$ git init
```
もうすでに共有リポジトリがあって，それをコピーするなら
```
$ git clone ~~~~.git
```
#ファイルの登録
addでインデックスに登録，commitでインデックスをリポジトリに登録
インデックス->リポジトリ
addでディレクトリを指定した場合は一括でインデックスに入る
```
$ git add aiueo.c
$ git commit
```
#ファイルの削除
```
$ git rm aiueo.c
$ git -am "aiueo.cファイル削除したよ"
```
commitの`-a`はaddを同時にやるって意味．`-m`はコメント． 
ディレクトリ毎消したいって時は，`-r`をつけて
```
$ git rm -r aiueo
$ git commit
```
#最新のリポジトリに戻す
ファイルを編集してたけどやっぱり戻したいときは以下のコマンドを使う
```
$ git reset --hard HEAD
```
# originとmasterについて
originはリモートリポジトリの名前（エイリアス）．masterはブランチの名前