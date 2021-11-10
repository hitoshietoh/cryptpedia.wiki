## 詳細

ブラウザキャッシュ？hosts？サーバーに本当にないの？ってなったらcURLでデバッグしてみましょう

そもそもブラウザ目視での検証はそもそも信頼できるものではないことを念頭におきましょう

[curl - Download](https://curl.haxx.se/download.html)


`curl http(s)://hostname.example.com` で標準出力にURLのGETレスポンスを出力します


```sh
[kota@Deathnote ~]$ curl www.insaneworks.co.jp
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>302 Found</title>
</head><body>
<h1>Found</h1>
<p>The document has moved <a href="https://www.insaneworks.co.jp/">here</a>.</p>
```

詳細を見たい時はvオプション

```
[kota@Deathnote ~]$ curl -v www.insaneworks.co.jp
* Rebuilt URL to: www.insaneworks.co.jp/
*   Trying 2001:470:fd99:1:64c3:beff:fe17:c8bc...
* TCP_NODELAY set
*   Trying 203.145.122.68...
* TCP_NODELAY set
* Connected to www.insaneworks.co.jp (2001:470:fd99:1:64c3:beff:fe17:c8bc) port 80 (#0)
> GET / HTTP/1.1
> Host: www.insaneworks.co.jp
> User-Agent: curl/7.58.0
> Accept: */*
>
< HTTP/1.1 302 Found
< Date: Mon, 05 Feb 2018 21:50:52 GMT
< Server: Apache
< X-XSS-Protection: 1; mode=block
< X-Frame-Options: SAMEORIGIN
< Referrer-Policy: no-referrer-when-downgrade
< X-Content-Type-Options: nosniff
< Content-Security-Policy: default-src https: blob: data: 'unsafe-inline' 'unsafe-eval'
< X-Hosted-By: INSANEWORKS,LLC
< Location: https://www.insaneworks.co.jp/
< Content-Length: 214
< Content-Type: text/html; charset=iso-8859-1
<
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>302 Found</title>
</head><body>
<h1>Found</h1>
<p>The document has moved <a href="https://www.insaneworks.co.jp/">here</a>.</p>
</body></html>
* Connection #0 to host www.insaneworks.co.jp left intact
```

`>` がサーバーへの送信、 `<` がサーバーからの返答を示します
`< HTTP/1.1 302 Found` はHTTPレスポンス302が帰ってきてることがわかります


hosts不要でリクエストする
`--resolve rewrite_host:port:target_host` を使います

```sh
[kota@Deathnote ~]$ curl -v --resolve 203.145.122.68:80:203.145.122.68 www.insaneworks.co.jp
* Added 203.145.122.68:80:203.145.122.68 to DNS cache
* Rebuilt URL to: www.insaneworks.co.jp/
*   Trying 2001:470:fd99:1:64c3:beff:fe17:c8bc...
* TCP_NODELAY set
*   Trying 203.145.122.68...
* TCP_NODELAY set
* Connected to www.insaneworks.co.jp (2001:470:fd99:1:64c3:beff:fe17:c8bc) port 80 (#0)
> GET / HTTP/1.1
> Host: www.insaneworks.co.jp
> User-Agent: curl/7.58.0
> Accept: */*
>
< HTTP/1.1 302 Found
< Date: Mon, 05 Feb 2018 21:53:05 GMT
< Server: Apache
< X-XSS-Protection: 1; mode=block
< X-Frame-Options: SAMEORIGIN
< Referrer-Policy: no-referrer-when-downgrade
< X-Content-Type-Options: nosniff
< Content-Security-Policy: default-src https: blob: data: 'unsafe-inline' 'unsafe-eval'
< X-Hosted-By: INSANEWORKS,LLC
< Location: https://www.insaneworks.co.jp/
< Content-Length: 214
< Content-Type: text/html; charset=iso-8859-1
<
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>302 Found</title>
</head><body>
<h1>Found</h1>
<p>The document has moved <a href="https://www.insaneworks.co.jp/">here</a>.</p>
</body></html>
* Connection #0 to host www.insaneworks.co.jp left intact
```

もっと複雑なcURLでのリクエストを検証する

cURLは超高性能なため、なかなかオプションを覚えられないことがあると思います

そういう時はWebKit系ブラウザのSafariやChromeのタイムラインインスペクタでcURLコマンドを生成しましょう

[[https://github.com/INSANEWORKS/Tokyo2020/wiki/images/get-curl-command.png]]


```sh
curl 'https://tokyo2020.org/jp/assets/upload/20171206-mascot-top.jpg' \
-XGET \
-H 'Referer: https://tokyo2020.org/jp/' \
-H 'Host: tokyo2020.org' \
-H 'Accept: image/png,image/svg+xml,image/*;q=0.8,*/*;q=0.5' \
-H 'Connection: keep-alive' \
-H 'Accept-Encoding: br, gzip, deflate' \
-H 'Accept-Language: ja-jp' \
-H 'DNT: 1' \
-H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_3) AppleWebKit/604.5.6 (KHTML, like Gecko) Version/11.0.3 Safari/604.5.6'
```