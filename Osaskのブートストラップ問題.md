## Osaskのブートストラップ問題に関して
  
ブートストラップ問題の概要は以下のリンクから  
[ブートストラップ問題](http://ja.wikipedia.org/wiki/%E3%83%96%E3%83%BC%E3%83%88%E3%82%B9%E3%83%88%E3%83%A9%E3%83%83%E3%83%97%E5%95%8F%E9%A1%8C)  
  
### Osaskツールの機能説明と依存関係  
  
- 資料  
[28GO​/ライブラリ](http://osask.net/w/549.html)  
[hideyosi​/g01アプリ一覧](http://osask.net/w/508.html)  
  
一応startup.askにより循環参照はされていないという認識、だが…  
  
- 重要なツール順  
- Osaskでは.g01が実行ファイル形式  
- golib00.g01のソースコードがどれかわからない  
    
| ツール名    | 機能                                      | 依存先                                |
|:-----------|:-----------------------------------------|:------------------------------------:|
| nask       | 独自アセンブラ(.nas -> .o)                 | go_lib, drv_osa, drv_stdc, g01libc0  |
| aska       | 独自アセンブラ(.ask -> .asm)               | なし(C++)                            |
| naskcnv0   | アセンブラの下請け(.asm -> .nas)            | 調査中                               | 
| gas2nask   | GNU Assemblerからnaskに変換                | 調査中                               |
| go_lib     | libc相当のライブラリ(システムやOSに依存しない) | なし                                 |
| golibc     | go_libと同じものと思われる(削除したい)        | 調査中                               |
| drv_osa    | ?                                         | なし                                 |
| drv_stdc   | ?                                         | なし                                 |
| drv_w32    | ?                                         | なし                                 |
| w32clibc   | Windowsのみに依存するライブラリ              | なし                                 |
| akusA      | askaの逆アセンブラを行う                     | 調査中                               |
| bim2g01    | .g01用リンカ                               | 調査中                               |   
| bim2hrb    | .hrb用リンカ                               | 調査中                               |
| obj2bim    | OSASK/.hrb/.g01共用リンカ                  | 調査中                               |
| bin2obj    | ファイルの.obj化(char配列化)		        | 調査中				|
| bin2ucc    | ファイルのCソース化(char配列化)		 | 調査中				| 
| cpy        | aska形式のcp相当コマンドか                   | 調査中				| 
| cpyc       | C言語で書き直されたcp相当コマンドか            | 調査中				| 
| doscmd     | DOSからmakeなどのコマンド実行                | 調査中                               |
| funcs      | 分割コンパイルのためにソースコードおいてる      | なし                                 |
| g01libc0   | ブートストラップ的コード                     | なし                                 |  
| g01libc1   | guigui01.hにあるソースの実装                | なし                                 | 
| gg00libc   | 「guigui00仕様」に依存するライブラリ          | 調査中                               |
| golib00    | 「golib00を.g01化したもの」とある、不明       | 調査中                               |
| hrblib0a   | はりぼてOSの将来機能用ソース・重要度低し       | 調査中                               |   
| imgtol     | ディスクイメージ操作用ツール                  | 調査中                               |   
| include    | 主にgolibのヘッダファイル                    | なし                                 |
| makefont   | フォント構築用のツール                       | 調査中                                |
| mtek2org   | tek圧縮の解除ツール                         | 調査中                                |
| omake      | ?                                         | 調査中                               |
| osalink1   | たぶんリンカー(ld相当)                      | 調査中                                |
| rjcg01     | .g01ファイルにrjcをかける                   | 調査中                                |
| sjisconv   | ソースからSJISコードを取り除く               | 調査中                                | 
| tekmin0    | mini-tek5生成ツール(前処理)                 | 調査中  				| 
| tekmin1    | mini-tek5生成ツール(後処理)		        | 調査中				| 
| z_tools    | ツール置き場、automake使っているのでいらない   | なし                                 |
