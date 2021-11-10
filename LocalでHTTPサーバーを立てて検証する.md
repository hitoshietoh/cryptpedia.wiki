一時的にhtmlを検証する用途で利用価値あり


特に最近のブラウザはlocalのjsを実行しないし、相対パスでのイメージを確認したり色々使える

URLは http://localhost:8000/ の例

Pythonでやる

```sh
[kota@Deathnote ~/Git/Tokyo2020]$
[kota@Deathnote ~/Git/Tokyo2020]$ python -m SimpleHTTPServer
Serving HTTP on 0.0.0.0 port 8000 ...
```

Python3の場合

```sh
$ python -m http.server
```

Rubyでやる

```sh
[kota@Deathnote ~/Git/Tokyo2020]$ ruby -rwebrick -e 'WEBrick::HTTPServer.new(:DocumentRoot => "./", :Port => 8000).start'
[2017-05-01 18:22:07] INFO  WEBrick 1.3.1
[2017-05-01 18:22:07] INFO  ruby 2.0.0 (2015-12-16) [universal.x86_64-darwin16]
[2017-05-01 18:22:07] INFO  WEBrick::HTTPServer#start: pid=18449 port=8000
```

VS Code 拡張機能 'Live Server'でやる  
参考サイト  
https://www.nxworld.net/services-resource/vscode-extension-live-server.html