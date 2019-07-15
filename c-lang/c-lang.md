### C言語について ###

## 覚えること ##
* **ポインタ型変数とは**  
メモリー上のアドレスを記憶する変数の型のこと  
以下の様に宣言する。 
``` c
int p      //int型
int* p     //int型へのポイント型
int *p
```
Usage:
``` c
int main(void)
{
    // int型へのポイント型変数
    int* p = NULL;
    // int型変数
    int i;
    i = 10;
    // iのアドレスを取り出してpに代入(&演算子を使ってiのアドレスを取り出している)
    p = &i;
    // pの値
    printf("p = %p\n",p);
    // iのアドレス
    printf("&i = %p\n",&i);
    return 0;
}
```
Result:
``` c
p = 0x7fff4670e844
&i = 0x7fff4670e844
```
