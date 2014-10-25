## Osaskのブートストラップ問題に関して
  
ブートストラップ問題の概要は以下のリンクから  
[ブートストラップ問題](http://ja.wikipedia.org/wiki/%E3%83%96%E3%83%BC%E3%83%88%E3%82%B9%E3%83%88%E3%83%A9%E3%83%83%E3%83%97%E5%95%8F%E9%A1%8C)  
  
### Osaskツールの機能説明と依存関係  
  
- 資料  
[28GO​/ライブラリ](http://osask.net/w/549.html)  
[hideyosi​/g01アプリ一覧](http://osask.net/w/508.html)  
  
一応startup.askにより循環参照はされていないという認識、だが…  
  
| ツール名    | 機能                           | 依存先                     |
|:-----------|:------------------------------|:-------------------------:|
| nask       | 独自アセンブラ(.nas -> .o)      | go_lib, drv_osa, drv_stdc |
| aska       | 独自アセンブラ(.ask -> .asm)    | なし(C++)                  |
| naskcnv0   | アセンブラの下請け(.asm -> .nas) | 調査中                     | 
| go_lib     | libc相当のライブラリ             | なし                       |
| drv_osa    | ?                              | なし                       |
| drv_stdc   | ?                              | なし                       |
| drv_w32    | ?                              | なし                       |
| akusA      | askaの逆アセンブラを行う          | 調査中                     |

