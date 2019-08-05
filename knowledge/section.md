## セクションについて  ##
プログラムは複数のセクションから成る


#### 特に重要なセクション ####

セクション名|説明
:-:|:-
.text|機械語となる部分を格納。バイナリはここがメイン
.data|初期値を持つ変数を格納。
.bss|0で初期化される変数。ここに格納された値は全て0になる。
.rodata|定数(const)を格納する。ここは書き換えが起こらない
.plt|動的リンクされた関数。リンカにより生成される
.got.plt|動的リンクのアドレステーブル。ここの値をプログラム実行時にインタプリタが書き換える

上記より、`.data`セクションは`書き換わる事が前提` -> この辺はアドレスの書き換えが狙いやすい??  
逆に`.text`、`.rodata`のバイナリが書き変わることは考えにくい?

`.got`セクションはプログラムがキャッシュを作ることを目的に書き込み可能になっていることがある(`No RELRO`もしくは`Partial RELRO`の状態)GOT OVerwriteはこういった場合に成立する。

[pltはここを参照](https://tkmr.hatenablog.com/entry/2017/02/28/030528)  

`readelf -r got` や `objdump -d`で見れる



通常、PIC (位置独立コード) は共有ライブラリに利用されるが、Linux上でのGCC, Glibc および GNU Binutils を使うと、実行ファイルも位置独立にすることができます。  

___
## 実行ファイル内の情報を調べる ##
宣言された変数などは調べることが可能  
``` c
#include <stdio.h>

char *greeting;
int main(){
...
```
↓
``` sh
$readelf -s test|grep greeting
    54: 00002008     4 OBJECT  GLOBAL DEFAULT   23 greeting
```
`stringsで気になったwordをgrepしたら追加で情報が出るかも。`


* .data セクションの中身を調べる  

stringsで`cat flag.txt`の様な文字列を見つけたらここを参照すると文字列などがあるかも。  
system()に渡す引数の文字列などで利用できる。
```
$ objdump -M intel -s <file>
```

* セクションがW/R可能か調べる  
    FLAGSにWがついているセクションは書き込み可能

``` readelf
$ readelf -S <file>
Section Headers:
[Nr] Name              Type             Address           Offset
    Size              EntSize          Flags  Link  Info  Align
[ 0]                   NULL             0000000000000000  00000000
    0000000000000000  0000000000000000           0     0     0
[ 1] .interp           PROGBITS         0000000000400238  00000238
    000000000000001c  0000000000000000   A       0     0     1
[ 2] .note.ABI-tag     NOTE             0000000000400254  00000254
    0000000000000020  0000000000000000   A       0     0     4
[ 3] .note.gnu.build-i NOTE             0000000000400274  00000274
  ~~~
Key to Flags:
W (write), A (alloc), X (execute), M (merge), S (strings), l (large)
I (info), L (link order), G (group), T (TLS), E (exclude), x (unknown)
O (extra OS processing required) o (OS specific), p (processor specific)
```