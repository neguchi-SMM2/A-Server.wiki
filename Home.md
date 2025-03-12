# A-serverの使い方

A-serverでは`request_type`と`room`と`username`と`data`を指定してデータのやり取りを行います。

## roomについて

`room`はデータを保存する場所を指します。</br>
`room`の名前は自由に設定できます。

## save

`save`は、サーバーにデータを保存します。
### サンプル
<pre><code>{
  "request_type": "save",
  "username": "neguchi",
  "data": "Hello, WebSocket!",
  "room": "test"
}
</code></pre>
サーバーの`test`という`room`にユーザーネーム`neguchi`で`Hello, WebSocket!`というデータを保存するコードです。

## get_all

`get_all`は、サーバーの`room`に保存してあるデータをすべて取得します。
### サンプル
<pre><code>
{
  "request_type": "get_all",
  "room": "test",
  "order": "asc",
  "limit": 10
}
</code></pre>
サーバーの`test`という`room`に保存されているデータを10個(`limit`) 昇順(`order`)で取得するコードです。<br>
`order`では、`asc`は**昇順**、`desc`は**降順**でデータを取得できます。

## get_nth

`get_nth`は、サーバーの`room`に保存してあるデータの`n`番目のデータを取得します。
### サンプル
<pre><code>
{
  "request_type": "get_nth",
  "room": "test",
  "data": "2"
}
</code></pre>
サーバーの`test`という`room`に保存されているデータの`2`番目を取得するコードです。

## get_user
`get_user`は、サーバーの`room`に保存してある特定のユーザーのデータを取得します。
### サンプル
<pre><code>
{
  "request_type": "get_user",
  "username": "neguchi",
  "room": "test"
}
</pre></code>
サーバーの`test`という`room`に保存されている`neguchi`のデータを取得するコードです。

## delete_all
`delete_all`は、サーバーの`room`に保存してあるデータをすべて削除します。
### サンプル
<pre><code>
{
  "request_type": "delete_all",
  "room": "test"
}
</pre></code>
サーバーの`test`という`room`に保存されているデータをすべて削除するコードです。

## delete_nth
`delete_nth`は、サーバーの`room`に保存してあるデータの`n`番目のデータを削除します。
### サンプル
<pre><code>
{
  "request_type": "delete_nth",
  "room": "test",
  "data": "2"
}
</pre></code>
サーバーの`test`という`room`に保存されているデータの`2`番目のデータを削除するコードです。

## delete_user
`delete_nth`は、サーバーの`room`に保存してある特定のユーザーのデータを削除します。
### サンプル
<pre><code>
{
  "request_type": "delete_user",
  "username": "neguchi",
  "room": "test"
}
</pre></code>
サーバーの`test`という`room`に保存されている`neguchi`のデータを削除するコードです。

## URL
<pre><code>wss://a1-server-6krp.onrender.com</pre></code>
スパムだけはやめてくださいお願いします何でもしますから。