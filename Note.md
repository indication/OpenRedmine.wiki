# Developper's note

## ja

- redmine APIキーをサーバーに送れば、通常のHTMLであってもデータを返してくれる
 - これがあんがい厄介でXmlPullParserでエラーとなる(&amp;とかが定義されていないからダメとか)
 - XmlPullParserエラーが解消されればActivityの取得が楽になる
 - WebViewでなんかやってみようか
- proxy接続
 - 悩ましい。DefaultHttpClientにひと手間加えてあげればいけそう。要望は少ないからあんまり気にしていない
