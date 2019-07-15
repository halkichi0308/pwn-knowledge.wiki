Welcome to the pwn-knowledge wiki!

## 検証環境 ##
[参考](https://docs.oracle.com/cd/E39368_01/E36387/html/ol_aslr_sec.html)
* アドレス空間配置のランダム化  
次の命令のメモリー・アドレスを予測すること難しくなり、バッファオーバーフロー攻撃の防御に役立つ。  
Linuxでは以下の様にする。  
```
sudo sysctl -w kernel.randomize_va_space=0

```
```
$echo <value> > /proc/sys/kernel/randomize_va_space

Examle:
$echo 0 > /proc/sys/kernel/
```
|値|意味|
:-|:-:
0|ASLRを無効化 
1|スタック、仮想動的共有オブジェクト(VDSO)ページ、共有メモリー領域の位置をランダム化。
2|1 + データ・セグメントの位置をランダム化。 デフォルトの設定。  



値を完全に変更するには、次のように設定を/etc/sysctl.confに追加します。
```
[/etc/sysctl.conf]
kernel.randomize_va_space = 0

$sysctl -p
```
以下のコマンドで確認できる。
```
$sysctl  kernel.randomize_va_space
kernel.randomize_va_space = 0
```

また、実行ファイルコンパイル時は、セキュリティオプションを外す。
``` bash
$ gcc bof.c -fno-stack-protector 
(canaryを無効)
```
RELROの無効化
``` bash
$ gcc fsb.c -z norelro
```

