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
Cloning into 'git_tutorial'...
remote: Counting objects: 9, done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 9 (delta 0), reused 9 (delta 0), pack-reused 0
Unpacking objects: 100% (9/9), done.
Checking connectivity... done.
</pre>
最後のディレクトリ名は省略可

***

リモートリポジトリへアップロード（push）
<pre>
$ git add README.md
$ git commit -m "first commit"
[master (root-commit) f2068b0] first commit
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
$ git push -u origin master
Counting objects: 5, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 301 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/kenjiaiko/git_tutorial
   a495d69..198f00b  master -> master
Branch master set up to track remote branch master from origin.
</pre>

***

リモートリポジトリの変更内容をローカルリポジトリに適用（update）
<pre>
$ git pull origin master
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/kenjiaiko/git_tutorial
 * branch            master     -> FETCH_HEAD
   198f00b..8c79577  master     -> origin/master
Updating 198f00b..8c79577
Fast-forward
 README.md | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
</pre>