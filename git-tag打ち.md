# tagの打ち方

* タグ作成
<pre>
git tag -a 1.0.0 -m 'コメント'
</pre>

* タグ確認
<pre>
git tag
</pre>

* tagをpush
<pre>
git push --tags
</pre>

* タグを削除
<pre>
git tag -d [タグ名]
git push origin :refs/tags/[タグ名]
<pre>
