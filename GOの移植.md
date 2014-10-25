がんばってnask/askaを動くようにしたいが、ちょっと前のバージョンのソースコードを見たほうがよさそう  
  
### hideyosi​/OLD​/GOをLinuxに！
  
[hideyosi​/OLD​/GOをLinuxに！](http://osask.net/w/134.html)  
  
とりあえず[ここ](http://www2.hideyosi.com/~hideyosi/age/goset/goset-006.tgz)からLinux/UNIX系統で動くものが取得できるはず...  
差分を見てマージできるか？  
  
### GO Toolsとでも呼ぼうか  
```
go_0020相当
 gocc1 (cc1)
 gocpp0 (cpp0)
 gocc1plus (cc1plus)
 nask
 golib00
 naskcnv0
 gas2nask
 sjisconv

ASKA Ver1.0 β20
obj2bim3
osalink1
bim2bin3
txt2bin
```
  
### 20GO
  
20GOを以下に格納した(...この頃のほうがソースコードの構成管理がきちんとされている印象がある）    
[https://github.com/Hiroyuki-Nagata/osask/tree/goset006/20GO](https://github.com/Hiroyuki-Nagata/osask/tree/goset006/20GO)  
  
### GOのビルドについて
  
K氏のドキュメントを見ることができたので、気になる部分を抜粋  
  
- GO版とgcc版の切り替え  
```
・どうやって、実行バイナリを作るのか？

  makeに先立ち、include/rule.makを設定します。まずディレクトリgo_0020sの中で
setmode goとすれば、win32上のGOでmakeできる状態になります。またsetmode gccとす
れば、win32のAPIを直接呼び出すことはしないでANSI-Cの標準ライブラリだけを使うよ
うになります。
```
GOはGCCとして古いので、これを使ってビルドするのは避けたい  
  
- 最低限必要な関数  
```
< go_0019 → go_0020 >

  ソースレベルでの改訂をして、go版とgcc(stdc)版の違いを、include/rule.makだけに
しました。
  stdc版では、利用している関数を以前の12個から8個へとさらに減少させました。
    fopen, fclose, fread, fwrite, fseek, ftell, malloc, exit
もしくは、以下の6関数を作るだけでもいいです。
  GOLD_getsize(ファイルサイズ取得),
  GOLD_read(ファイルのバイナリモードリード -- 一括でファイル全体を読むだけ),
  GOLD_write_b(ファイルのバイナリモードライト -- 一括でファイル全体を書くだけ),
  GOLD_write_t(ファイルのテキストモードライト -- ファイルを書くときは一括、
                  コンソールへのメッセージ出力の場合は何度か呼ばれうる),
  GOLD_exit(exitとおなじ),
  malloc(mallocと同じ)
mallocについてはそれぞれのmain()の中で最初に1回呼んでいるだけですので、malloc関
数として作らなくても代替可能です。
```
  
ちょっとわからない