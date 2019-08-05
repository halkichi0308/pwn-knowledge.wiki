### ltrace ###
``ltrace`` は共有ライブラリの関数呼び出しをトレースする Linux 用のツールです。システムコールをトレースするstrace と同様に、デバッグに大変役立ちます。

### strace ###
``strace`` システムコールをトレースする。

実行アドレスなどがわかる
``` bash
$strace -i ./bof2
[b7fd6d09] execve("./bof2", ["./bof2"],
[b7ff12c7] brk(NULL) 
....
```