### 概要

* Travisによるビルド状況( for Linux / OS X )  
[![Build Status](https://travis-ci.org/Hiroyuki-Nagata/osask.svg?branch=master)](https://travis-ci.org/Hiroyuki-Nagata/osask)  
  
* AppVeyorによるビルド状況 ( for Windows )  
[![Build Status](https://ci.appveyor.com/api/projects/status/github/Hiroyuki-Nagata/osask?branch=master&svg=true)](https://ci.appveyor.com/project/Hiroyuki-Nagata/osask)
  
* Travis  
[https://travis-ci.org/Hiroyuki-Nagata/osask](https://travis-ci.org/Hiroyuki-Nagata/osask)

* Osaskのライセンスに関して  
[Osaskのライセンス周りの話](https://github.com/Hiroyuki-Nagata/osask/wiki/Osask%E3%81%AE%E3%83%A9%E3%82%A4%E3%82%BB%E3%83%B3%E3%82%B9%E5%91%A8%E3%82%8A%E3%81%AE%E8%A9%B1)
  
* Osaskのセルフホスティングとブートストラップについて  
[Osaskのブートストラップ問題](https://github.com/Hiroyuki-Nagata/osask/wiki/Osask%E3%81%AE%E3%83%96%E3%83%BC%E3%83%88%E3%82%B9%E3%83%88%E3%83%A9%E3%83%83%E3%83%97%E5%95%8F%E9%A1%8C)  
  
* Osask開発環境の移植関連  
[GOの移植](https://github.com/Hiroyuki-Nagata/osask/wiki/GO%E3%81%AE%E7%A7%BB%E6%A4%8D)  
[GO Toolsのビルド](https://github.com/Hiroyuki-Nagata/osask/wiki/GO-Tools%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89)
  
### ほかの独自OS参考  

[BayOS](http://haribote.org/index.php?bayside)  
はりぼてOS を参考に C++ で完全に書き直した OS です。  
aska, nask, naskcnvが動作したあとは、BayOSのような  
C++で書かれたOSに改造したいところである。  
  
[TorilOS ](http://www5a.biglobe.ne.jp/~torilon/torilos/#spec)  
はりぼてOSを参考に作られたCUIベースのOS  
- アプリのバイナリ形式がelf(スタティックリンクバイナリのみ）
- 開発は川合さんツール(naskや川合さんカスタムgcc）でなくLinux付属のgasとgcc  
  
[minix](https://github.com/minix3/minix)
タンネンバウム教授のOS、こちらは規模もそこまで大きくなく参考にしやすそう
  
[AmigaOS](http://ja.wikipedia.org/wiki/AmigaOS)  
昔のOS、マルチタスク性に優れていたらしい、これはオープンソース実装はない  
  
[AROS Research Operating System](http://ja.wikipedia.org/wiki/AROS_Research_Operating_System)  
AmigaOSのクローン実装、面白そう  