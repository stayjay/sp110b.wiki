### 堆棧類比
回到基礎。堆棧類比有時會用一堆盤子向計算的新學生展示。

您將一個盤子推到堆棧上並從堆棧中彈出一個盤子。

堆棧的頂部是下一個盤子在推時的位置，以及在彈出時從哪裡取一個盤子。

![失敗](https://eli.thegreenplace.net/images/2011/02/plates.png)

### 硬件堆棧

在計算機中，堆棧通常是經過特殊處理的內存區域。

在抽象的意義上，類比適用 - 通過將數據放在堆棧頂部來推送數據，並通過從堆棧頂部取出數據來彈出數據。

### x86 中的堆棧

這就是混亂的根源。英特爾的 x86 架構將其堆棧“低頭”放置。它從某個地址開始並向下增長到較低的地址。這是它的外觀：

![失敗](https://eli.thegreenplace.net/images/2011/02/stack1.png)

所以當我們在 x86 上說“棧頂”時，實際上是指棧所佔用的內存區域中的最低地址。

這對某些人來說可能是不自然的[2]。但是，只要我們牢牢記住上面顯示的圖表，我們就可以了。

### 使用堆棧指針推送和彈出數據

x86 架構保留了一個特殊的寄存器用於使用堆棧 - ESP（擴展堆棧指針）。ESP，根據定義，總是指向棧頂：

![失敗](https://eli.thegreenplace.net/images/2011/02/stack2.png)

在此圖中，地址0x9080ABCC是堆棧的頂部。位於其中的單詞是一些“foo”，ESP 包含地址0x9080ABCC - 換句話說，指向它。

要將新數據壓入堆棧，我們使用push指令[3]。push所做的是首先將esp減4，然後將其操作數存儲在esp指向的位置。所以這：

```
push eax
```
實際上等價於這個：
```
sub esp, 4 
mov [esp], eax
```
以上圖為起點，假設eax持有古老的值0xDEADBEEF，在push之後堆棧將如下所示：

![失敗](https://eli.thegreenplace.net/images/2011/02/stack3.png)

類似地，pop指令從棧頂取出一個值並將其放入其操作數，然後增加棧指針。換句話說，這：
```
mov eax, [esp]
add esp, 4
```

因此，再次以上一張圖（在push之後）為起點，pop eax將執行以下操作：

![失敗](https://eli.thegreenplace.net/images/2011/02/stack4.png)

並且值0xDEADBEEF將被寫入eax。請注意，0xDEADBEEF也保留在地址0x9080ABC8，因為我們還沒有做任何事情來覆蓋它。

### 堆棧幀和調用約定
查看從 C 生成的彙編代碼時，您會發現很多有趣的模式。也許最容易識別的模式是使用堆棧將參數傳遞給函數的方式，以及在堆棧上分配局部變量的方式[4]。
```html
int foobar(int a, int b, int c)
{
    int xx = a + 2;
    int yy = b + 3;
    int zz = c + 4;
    int sum = xx + yy + zz;

    return xx * yy * zz + sum;
}

int main()
{
    return foobar(77, 88, 99);
}
```


參考資料

[https://eli.thegreenplace.net/2011/02/04/where-the-top-of-the-stack-is-on-x86/](https://eli.thegreenplace.net/2011/02/04/where-the-top-of-the-stack-is-on-x86/)