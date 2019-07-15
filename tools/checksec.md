### checksec.sh ###

* checksecの使い方

``` bash
cd ~/Download/
$wget https://github.com/slimm609/checksec.sh/archive/1.6.tar.gz
$tar zxvf 1.6.tar.gz
$cp checksec.sh-1.6/checksec $HOME/bin/checksec.sh
```
<br>


* gdbの使い方

``` bash
$gdb -q
$file <file>
$checksec
```


