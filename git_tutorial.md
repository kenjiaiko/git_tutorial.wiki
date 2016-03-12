### Step1
* リモートリポジトリ：gitサーバ側にあるファイル一式
* ローカルリポジトリ：local（開発）環境にあるファイル一式

***

gitのバージョンを確認する
<pre>
$ git --version
git version 1.9.5 (Apple Git-50.3)
</pre>

***

ステータスを設定
<pre>
$ git config --global user.name "kenjiaiko"
$ git config --global user.email kenjiaiko@gmail.com
</pre>

***

リモートリポジトリをダウンロード（clone）
<pre>
$ git clone https://github.com/kenjiaiko/git_tutorial git_tutorial
</pre>
最後のディレクトリ名は省略可

***

リモートリポジトリへアップロード（push）
<pre>
$ git add README.md
$ git commit -m "first commit"
$ git push -u origin master
</pre>

***

リモートリポジトリの変更内容をローカルリポジトリに適用（update）
<pre>
$ git pull origin master
</pre>

### Step2
ブランチの使い方（開発モデル）
* 日本語訳：http://keijinsonyaban.blogspot.jp/2010/10/successful-git-branching-model.html
* 原文：http://nvie.com/posts/a-successful-git-branching-model/

***

新しいブランチを作成
<pre>
$ git branch test1
$ git branch
* master
  test1
</pre>
test1というブランチが作成された

***

ブランチを削除
<pre>
$ git branch -d test1
$ git branch
* master
</pre>
test1というブランチが削除された

***

作業ブランチの変更
<pre>
$ git checkout test1
Switched to branch 'test1'
$ git branch
  master
* test1
</pre>
作業ブランチがtest1に変更された

***

test1ブランチをアップロード（push）
<pre>
$ echo "change branch" > README.md 
$ git add README.md 
$ git commit -m "branch test"
$ git push -u origin test1
</pre>
リモートリポジトリにもtest1ブランチが作成される

***

リモートリポジトリにあるtest1ブランチを削除
<pre>
$ git push --delete origin test1
</pre>
リモートリポジトリにあるtest1ブランチが削除される

***