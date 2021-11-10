## Windowsの場合
`find . -type f -iname '*.pdf' -exec ./exiftool.exe -all:all= {} +`  
※実行するディレクトリにexiftool.exeが必要  
~~以下を参考に exiftool.exe を然るべきディレクトリに設置し、パスを通す~~  
[~~Windows10で環境変数Pathの編集方法~~](http://pineplanter.moo.jp/non-it-salaryman/2016/04/09/windows10-path/) 
 

## 詳細

Acrobatだけでは消えない

[exiftool](http://www.sno.phy.queensu.ca/~phil/exiftool/) をDownload


`exiftool -all:all` で全ての情報を取得

```sh
[kota@Deathnote ~]$ exiftool -all:all /Users/kota/Downloads/20170428_PressRelease.pdf
ExifTool Version Number         : 10.50
File Name                       : 20170428_PressRelease.pdf
Directory                       : /Users/kota/Downloads
File Size                       : 629 kB
File Modification Date/Time     : 2017:04:28 16:52:43+09:00
File Access Date/Time           : 2017:04:28 16:53:36+09:00
File Inode Change Date/Time     : 2017:04:28 16:52:43+09:00
File Permissions                : rw-r--r--
File Type                       : PDF
File Type Extension             : pdf
MIME Type                       : application/pdf
PDF Version                     : 1.5
Linearized                      : No
Create Date                     : 2017:04:28 11:41:56+09:00
Creator                         : PScript5.dll Version 5.2.2
Modify Date                     : 2017:04:28 15:40:14+09:00
Producer                        : Acrobat Distiller 15.0 (Windows)
Title                           :
XMP Toolkit                     : Adobe XMP Core 5.6-c015 84.159810, 2016/09/10-02:41:30
Producer                        : Acrobat Distiller 15.0 (Windows)
Creator Tool                    : PScript5.dll Version 5.2.2
Modify Date                     : 2017:04:28 15:40:14+09:00
Create Date                     : 2017:04:28 11:41:56+09:00
Metadata Date                   : 2017:04:28 15:40:14+09:00
Format                          : application/pdf
Title                           :
Creator                         :
Document ID                     : uuid:2d59217a-7996-4930-9c66-df69218e74b3
Instance ID                     : uuid:01b959ab-ae2a-41a1-b64f-235e284a8270
Page Count                      : 8
Warning                         : [Minor] Ignored duplicate Info dictionary
[kota@Deathnote ~]$
```

`exiftool -all:all=` で可能な限り削除する

```sh
[kota@Deathnote ~]$ exiftool -all:all= /Users/kota/Downloads/20170428_PressRelease.pdf
Warning: [minor] ExifTool PDF edits are reversible. Deleted tags may be recovered! - /Users/kota/Downloads/20170428_PressRelease.pdf
1 image files updated
```

再度情報を見て見る

```sh
[kota@Deathnote ~]$ exiftool -all:all /Users/kota/Downloads/20170428_PressRelease.pdf
ExifTool Version Number         : 10.50
File Name                       : 20170428_PressRelease.pdf
Directory                       : /Users/kota/Downloads
File Size                       : 629 kB
File Modification Date/Time     : 2017:04:28 16:54:00+09:00
File Access Date/Time           : 2017:04:28 16:54:00+09:00
File Inode Change Date/Time     : 2017:04:28 16:54:00+09:00
File Permissions                : rw-r--r--
File Type                       : PDF
File Type Extension             : pdf
MIME Type                       : application/pdf
PDF Version                     : 1.5
Linearized                      : No
Page Count                      : 8
Warning                         : [Minor] Ignored duplicate Info dictionary
```

綺麗さっぱり消える

自動的に実行するには、、

`find . -type f -iname '*.pdf' -exec exiftool -all:all= {} +` して削除、 `git commit -a` で上書きしたファイルだけcommitできる

### 参考URL
#### exif情報とは
https://ja.wikipedia.org/wiki/Exchangeable_image_file_format

#### exiftoolの使い方
https://kokufu.blogspot.jp/2010/12/exiftool.html
https://kokufu.blogspot.jp/2010/12/exiftool_04.html