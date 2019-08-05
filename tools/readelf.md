## readelf ##

* セクションの詳細&グローバル変数などの列挙
``` c
$readelf -sS <binary>
```
↓
``` readelf
$readelf -sS callme

There are 31 section headers, starting at offset 0x2c70:

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
  [ 0]                   NULL             0000000000000000  00000000
       0000000000000000  0000000000000000           0     0     0
  ~~~
  [12] .plt              PROGBITS         00000000004017e0  000017e0
       00000000000000b0  0000000000000010  AX       0     0     16
  [13] .plt.got          PROGBITS         0000000000401890  00001890
       0000000000000008  0000000000000000  AX       0     0     8
  [14] .text             PROGBITS         00000000004018a0  000018a0
       0000000000000292  0000000000000000  AX       0     0     16
```

``` readelf
    70: 00000000004018a0    42 FUNC    GLOBAL DEFAULT   14 _start
    71: 0000000000602078     0 NOTYPE  GLOBAL DEFAULT   26 __bss_start
    72: 0000000000401996   111 FUNC    GLOBAL DEFAULT   14 main
    73: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND setvbuf@@GLIBC_2.2.5
    74: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND callme_two
```