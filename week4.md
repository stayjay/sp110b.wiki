## Brainfuck

Brainfuck，是一種極小化的程式語言，它是由Urban Müller在1993年創造的。由於fuck在英語中是髒話，這種語言有時被稱為Brainf*ck或Brainf***，或被簡稱為BF。

Müller的目標是建立一種簡單的、可以用最小的編譯器來實現的、符合圖靈完全思想的程式語言。這種語言由八種運算子構成，為Amiga機器編寫的編譯器（第二版）只有240個位元組大小。[1]

就像它的名字所暗示的，Brainfuck程式很難讀懂。儘管如此，Brainfuck圖靈機一樣可以完成任何計算任務。雖然Brainfuck的計算方式如此與眾不同，但它確實能夠正確執行。

這種語言基於一個簡單的機器模型，除了指令，這個機器還包括：一個以位元組為單位、被初始化為零的陣列、一個指向該陣列的指標（初始時指向陣列的第一個位元組）、以及用於輸入輸出的兩個位元組流。

加法器 add(summand, addend, *sum)
```
>>[-]>[-]<<<        // clear cell #2 and #3
[->>+>+<<<]         // transfer cell #0 to #2 and #3
>
    >>[-<<<+>>>]<<  // transfer cell #3 to #0
    [->+>+<<]       // transfer cell #1 to #2 and #3
    >>[-<<+>>]<<    // transfer cell #3 to #1
<
```
乘法器 multiply(multiplicand, multiplier, *product)
```
>>[-]>[-]>[-]<<<<       // clear cell #2 and #3 and #4
[->                     // reduce cell #0 by 1
    [->+>+<<]           // add cell #1 to #2 and #3
    >>
        [-<<+>>]        // move cell #3 back to #1
        >+<             // increase cell #4 by 1, so that cell #4 will equal to original cell #0 value when the outer loop ends
    <<
<]
>>>>[-<<<<+>>>>]<<<<    // move cell #4 back to #0
```



參考資料

[https://zh.wikipedia.org/wiki/Brainfuck](https://zh.wikipedia.org/wiki/Brainfuck)