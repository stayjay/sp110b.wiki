## gcc
安裝參考了[https://blog.csdn.net/Layouwen/article/details/118540219](https://blog.csdn.net/Layouwen/article/details/118540219)
### 指令
假設我們寫好一個 C 程式，常程式碼儲存在 hello.c 這個檔案中
若要將 C 的原始碼編譯成執行檔，可以執行 gcc 並指定 C 語言的原始碼檔案
GCC 預設會執行編譯與連結，直接產生一個可以執行的程式，輸出至 a.out 這個檔案，完成編譯之後，即可執行這個程式
若要指定輸出的執行檔名稱，可以加上 -o 參數，並指定輸出的檔案名稱：
```
# 編譯 C 程式，指定輸出檔名
gcc -o hello hello.c

# 執行編譯好的程式
./hello
```
## gcc介紹
GNU編譯器套裝（英語：GNU Compiler Collection，縮寫為GCC），指一套程式語言編譯器，以GPL及LGPL授權條款所發行的自由軟體，也是GNU計劃的關鍵部分，也是GNU工具鏈的主要組成部份之一。GCC（特別是其中的C語言編譯器）也常被認為是跨平台編譯器的事實標準。1985年由理察·馬修·斯托曼開始發展，現在由自由軟體基金會負責維護工作。

原名為GNU C語言編譯器（GNU C Compiler），因為它原本只能處理C語言。GCC在釋出後很快地得到擴展，變得可處理C++。之後也變得可處理Fortran、Pascal、Objective-C、Java、Ada，Go與其他語言。

許多作業系統，包括許多類Unix系統，如Linux及BSD家族都採用GCC作為標準編譯器。

### 支援的處理器架構
GCC目前支援下列處理器架構（以4.1版為準）：

1. Alpha
1. ARM
1. Atmel AVR
1. Blackfin
1. H8/300
1. IA-32（x86）與x86-64
1. IA-64例如：Itanium
1. MorphoSys家族
1. Motorola 68000
1. Motorola 88000
1. MIPS與龍芯
1. PA-RISC
1. PDP-11
1. PowerPC
1. System/370，System/390
1. SuperH
1. HC12
1. SPARC
1. VAX
1. Renesas R8C／M16C／M32C家族

## gbd
$ gcc -g fact.c -o fact.o 多加了 -g
$ gdb fact.exe
r開始
break中斷點
n繼續
s退出

