[Hacker Japan](http://www.byakuya-shobo.co.jp/hj/)に許可をもらい、PDF一式を公開。

https://github.com/kenjiaiko/x/tree/master/hj

2010 9月号から、2012 7月号まで。
* 前半はWindows環境におけるReversing（リバースエンジニアリング）
* 後半はLinux環境におけるExploiting（脆弱性攻撃）

を扱っています。

#### 使用しているツール類
[IDA 5.0 Freeware](https://www.hex-rays.com/products/ida/support/download.shtml), [OllyDbg](http://www.ollydbg.de/), [Stirling](http://www.vector.co.jp/soft/win95/util/se079072.html), [immunity debugger](http://www.immunitysec.com/products/debugger/index.html), [WinDbg](https://msdn.microsoft.com/ja-jp/windows/hardware/gg463016.aspx), [Binary Editor BZ](http://www.forest.impress.co.jp/lib/stdy/program/progeditor/binaryeditbz.html), [Quick Be](https://www.google.co.jp/search?q=QuickBe), [NASM](http://www.nasm.us/), [MASM](http://www.masm32.com/), [ALINK](http://alink.sourceforge.net/)

主にWindows環境を対象とした前半（6回目まで）に必要なものですが、言及しているだけのものもあります。
IDA, OllyDbg, Stirling, NASM, ALINKがあれば問題ないと思います。

#### 誤植など
5-6回目でパスワードを解析しますが、Vista以降ではASLRがきいているため、
正確なパスワードを入力するとメモリアクセス違反でcrashします。完全に誤植（というかミス）ですね。
本当は、正確なパスワードを入力すると「正解！」というメッセージボックスが表示されるはずでした。

7回目以降は、Linuxに環境をうつして、Exploitに関する内容を扱っています。
主にセキュリティ機能としてのASLR、Exec-Shield（DEP）、StackGuard、
そして攻撃手法としてのReturn-into-libc、ROPといったものを学びます。
環境はUbuntu 10.04.1 LTSでやっていますが、最新版でも問題ないかと思います（未確認ですけれど）。
また、CTFの問題についても扱っています。

10回目は致命的な誤植があります。修正画像を追加しているのでPDFではなくそっちを見てください。
またASLRのランダマイズ性能については、2016年現在ではすでに改善されており、問題なかったと記憶しています。

#### コメントなど