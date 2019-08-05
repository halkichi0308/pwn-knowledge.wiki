
### ropgagdet ###
* ropgagdetの列挙
```
wget https://github.com/downloads/0vercl0k/rp/rp-lin-x86
```

``` sh
$ rp-lin-x64 --file=callme --unique --rop=3
0x00401aaf: add byte [rdi+0x5E], bl ; pop rdx ; ret  ;  (1 found)
0x00401ab0: pop rdi ; pop rsi ; pop rdx ; ret  ;  (1 found)
0x00401b23: pop rdi ; ret  ;  (1 found)
```

* `-f --file=<filepath>`  
    ファイルパスを指定
* `-r --rop=<length>`  
    gadgetの長さを指定
* `--unique`  
    同じ内容のgadgetは表示しない

