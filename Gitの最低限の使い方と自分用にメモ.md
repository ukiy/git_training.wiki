Gitの最低限の使い方と自分ようにメモ
==================================
プロジェクトでgitを使うことになり顔が真っ青になっている人へ最低限のgitの使い方をまとめてみた.  
ここに書いてある知らない用語が出てきた場合その都度調べてほしい.

目次
-------
* [初期設定](#init)
    * [リモートレポジトリにプッシュするまでのながれ](#flow)
    * [リモートの設定](#remote_setting)
    * [リモートレポジトリにプッシュする](#remote_push)
* [gitを使っての作業](#work)

初期設定<a name="init" >
---------
GitHubのrepogitory作成画面の通りにやればだいじょうぶです。

### リモートレポジトリにプッシュするまでのながれ<a name="flow" >

    cd to_you_project_directory
gitで管理したいレポジトリまで移動します。  

    git init
作業ディレクトリ以下をgitで管理します。  

    git add .
作業ディレクトリ以下の全てのファイルをインデックス(コミットできる状態)に追加します。

    git add hoge.txt
特定のファイルをインデックスに追加したい場合はこのようにできます。

    git add *.txt
ワイルドカードも使えます。

    git commit -m "ファイルを追加しました."
`git commit`でコミットします。*必ず-mオプションをつけてコメントしてください*  
これを指定しないと勝手にエディターが開いて編集画面になってしまいます。

#### リモートの設定<a name="remote_setting">
    git remote add origin URL(ex:git@github.com:ukiy/hoge.git)  
これはリモートレポジトリをURL(ex:git@github.com:ukiy/hoge.git)に**originという名前で**設定するという意味です。  
他にも名前はつけられますが習慣的に**origin**がよく使われます。

#### リモートレポジトリにプッシュする<a name="remote_push">
    git push origin master
このコマンドはローカルレポジトリにあるmasterブランチをoriginという名前で登録されているリモートレポジトリに　
push(アップロード)するという意味です。  
実はこのコマンドは省略系です.このことについては,
[今さら聞けないgit pushコマンド](http://shoma2da.hatenablog.com/entry/2014/03/08/234523)
にわかりやすく解説してくれています。

gitを使っての作業<a name="work">
-----------------

#### ブランチの作成
    git checkout -b hoge
このコマンドは現在のブランチを元にhogeブランチを作成しています。