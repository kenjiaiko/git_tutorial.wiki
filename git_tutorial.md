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
$ git clone https://github.com/kenjiaiko/git_tutorial
Cloning into 'git_tutorial'...
remote: Counting objects: 9, done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 9 (delta 0), reused 9 (delta 0), pack-reused 0
Unpacking objects: 100% (9/9), done.
Checking connectivity... done.
</pre>

***

ダウンロードしたローカルリポジトリをリモートリポジトリへアップロード（push）
<pre>
$ git add README.md
$ git commit -m "first commit"
[master (root-commit) f2068b0] first commit
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
</pre>