## objdumpの使い方. ##

* 逆アセコードを見る

`objdump -M intel -S <binary>`

``` objdump
$objdump -M intel -S write4
~~~
0000000000400746 <main>:
  400746:	55                   	push   rbp
  400747:	48 89 e5             	mov    rbp,rsp
  40074a:	48 8b 05 0f 09 20 00 	mov    rax,QWORD PTR [rip+0x20090f]        # 601060 <__TMC_END__>
  400751:	b9 00 00 00 00       	mov    ecx,0x0
```

* バイナリの中に入っている == 文字列で場所を見たい時

`objdump -M intel -s <binary>`
``` objdump
objdump -d -j .rodata write4 
Contents of section .data:
 601050 00000000 00000000 00000000 00000000  ................
 601060 2f62696e 2f636174 20666c61 672e7478  /bin/cat flag.tx
 601070 74000000 00000000 0000               t.........      
Contents of section .comment:
 0000 4743433a 20285562 756e7475 20352e34  GCC: (Ubuntu 5.4
 0010 2e302d36 7562756e 7475317e 31362e30  .0-6ubuntu1~16.0
 0020 342e3429 20352e34 2e302032 30313630  4.4) 5.4.0 20160
 0030 36303900                             609. 
```
↓↓↓
``` gdb
gdb-peda$ x 601060
601060:	/bin/cat flag.txt
```

