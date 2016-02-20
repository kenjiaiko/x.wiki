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
本当は、正確なパスワードを入力すると、正解を示すメッセージボックスが表示されるはずでした。

7回目以降は、環境をUbuntu 10.04.1 LTSにしてやっていますが、
最新版でも問題ないかと思います（ただ未確認ですけれど）。

10回目は致命的な誤植があります。修正画像を追加しているのでPDFではなくそっちを見てください。
またASLRのランダマイズ性能については、2016年現在ではすでに改善されており、問題なかったと記憶しています。

#### コメントなど
Windows（32bit）の場合はSEHという例外ハンドラを上書きし、StackGuardを回避する手法がありますが、
その対策としてSAFESEHオプション、SEHOPなどがあります。この辺りは少しずつですが、まだ進歩しているので
調べてみてください。

Anti-ROPとしては、
[The BlueHat Prize](https://www.microsoft.com/security/bluehatprize/)という
賞金20万ドルの大会で、いくつも対策案が考案されました。
* [kbouncer](http://www.cs.columbia.edu/~vpappas/papers/kbouncer.pdf)
* [ROP Guard](http://ifsec.blogspot.jp/2012/08/my-bluehat-prize-entry-ropguard-runtime.html)
* [Submission:/ROP](http://www.vdalabs.com/tools/DeMott_BlueHat_Submission.pdf)

Microsoftのセキュリティツールである[EMET](https://support.microsoft.com/en-us/kb/2458544)は、
この理論をベースにAnti-ROP機能を搭載しました。

ちなみに日本でも[FFRI](http://www.ffri.jp/)という会社が、
特開2010-257275「情報機器、プログラム及び不正なプログラムコードの実行防止方法」として
2010年に特許を取得しています。The BlueHat Prizeの2年前に、すでに製品化されていたのは驚きです。