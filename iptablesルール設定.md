# ルール設定

* iptablesルール追加
<pre>
# iptables -A INPUT -p tcp --dport 80 -j ACCEPT
# iptables -A INPUT -p tcp --sport 80 -j ACCEPT
# iptables-save > /etc/sysconfig/iptables
</pre>

* iptablesルール番号確認
<pre>
# iptables -L --line-numbers
</pre>

* iptablesルール削除
<pre>
# iptables -D チェイン ルール番号
</pre>

* 再起動後も有効になるように設定の保存
<pre>
# iptables-save > /etc/sysconfig/iptables
</pre>
