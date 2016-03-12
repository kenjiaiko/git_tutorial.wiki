### Step1
* リモートリポジトリ：gitサーバ側にあるファイル一式
* ローカルリポジトリ：local（開発）環境にあるファイル一式

***

gitのバージョンを確認する
<pre>
$ **git --version**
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