___
## gdb (gdb-peda)コマンド ##
* まずはgdb起動
```sh
$gdb
```
* 実行ファイルを読み込み
``` sh
gdb-peda$ file runme
```
</br>

* ブレークポイントを指す
``` sh
gdb-peda$ b main
Breakpoint 1 at 0x80484ea
```
</br>

* レジスタのアドレス表示  
``` c
print/x $rax
```  

こういう書き方も可能  
``` c
gdb-peda$ x $ebp-0x10
0xbffff438:	0x00616161
＃ebpレジスタから0x10減じたアドレスの値を表示
```
</br>

* 任意のメモリアドレスに値を格納する。  
``` c
set {<type>}<address> = <value>
例:
gdb-peda$ set {int}0xbffff438 = 0x00414141
#結果
gdb-peda$ x 0xbffff438
0xbffff438:	0x00414141
```
</br>

* ステップオーバー/ステップイン  

ステップオーバー: サブルーチンの中はデバッグしない
```
gdb$ ni
```
</br>

ステップイン: サブルーチンの中にも入ってデバッグする  
```
gdb$ si
```
</br>

* 値の調べ方
```
gdb-peda$ x $ebp
0xbffff428:	0xbffff438
```
</br>

こういう書き方も可能
```
(ebpレジスタから-0xc分のアドレス位置から 10Byte分の値を表示)
gdb-peda$ x/10x $ebp-0xc
0xbffff41c:	0x00000000	0x00000001	0x00000000	0xbffff438
0xbffff42c:	0x004005fa	0xb7fe79b0	0xbffff450	0x00000000
0xbffff43c:	0xb7df4e81	0xb7fb4000
```
</br>

* 型の調べ方  
``` bash
gdb-peda$ whatis 0xbffff438
type = unsigned int
gdb-peda$ ptype 0xbffff438
type = unsigned int
```
</br>

* 型について
``` sh
short        2バイトのデータ型(-32768 ~ 32767)
unsigned short  -の符号を持たないshort型
unsigned int -の符号を持たないint型(0 ~ 4294967295)
long         8バイト
unsigned long int -の符号を持たないlong型
```
</br>

* ファイル内で宣言されているグローバル変数のアドレスを調べる
``` bash
gdb-peda$ p &secret
$1 = (<data variable, no debug info> *) 0x402008 <secret>
```
mainとかでも調べることが可能

* アドレスの中身を調べる
``` bash
gdb-peda$ x/s 0x8048841
0x8048841:	"/bin/cat flag.txt"
```
`x/<フォーマット> <アドレス|&変数>`  
`x/s`は文字列として表示


* checksecもできる
```
gdb-peda$ checksec
```
</br>

* 実行を停止する
```
gdb-peda$ kill
```
</br>

### goで書かれたファイルを見る場合 ###

``.gdbinit``に以下の行を追加する。
```
add-auto-load-safe-path /usr/local/go/src/runtime/runtime-gdb.py
```
</br>

 * ここを参照してもOk  
https://github.com/halkichi0308/gdb-tutorial
___