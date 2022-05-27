## 作業系統

作業系統（英語：Operating System，縮寫：OS）是一組主管並控制[電腦](https://zh.wikipedia.org/wiki/%E7%94%B5%E5%AD%90%E8%AE%A1%E7%AE%97%E6%9C%BA)操作、運用和執行[硬體](https://zh.wikipedia.org/wiki/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%A1%AC%E4%BB%B6)、[軟體](https://zh.wikipedia.org/wiki/%E8%BD%AF%E4%BB%B6)[資源](https://zh.wikipedia.org/wiki/%E8%B3%87%E6%BA%90_(%E8%A8%88%E7%AE%97%E6%A9%9F%E7%A7%91%E5%AD%B8))和提供公共[服務](https://zh.wikipedia.org/wiki/%E5%AE%88%E6%8A%A4%E8%BF%9B%E7%A8%8B)來組織使用者互動的相互關聯的[系統軟體](https://zh.wikipedia.org/wiki/%E7%B3%BB%E7%BB%9F%E8%BD%AF%E4%BB%B6)[程式](https://zh.wikipedia.org/wiki/%E7%A8%8B%E5%BA%8F)，同時也是電腦系統的核心與基石。作業系統需要處理如管理與組態[記憶體](https://zh.wikipedia.org/wiki/%E5%86%85%E5%AD%98)、決定系統資源供需的優先次序、控制輸入與輸出裝置、操作[網路](https://zh.wikipedia.org/wiki/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C)與管理[檔案系統](https://zh.wikipedia.org/wiki/%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F)等基本事務。作業系統也提供一個讓使用者與系統互動的操作介面。

作業系統的型態非常多樣，不同機器安裝的作業系統可從簡單到複雜，可從[行動電話](https://zh.wikipedia.org/wiki/%E7%A7%BB%E5%8A%A8%E7%94%B5%E8%AF%9D)的[嵌入式系統](https://zh.wikipedia.org/wiki/%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%BB%9F)到[超級電腦](https://zh.wikipedia.org/wiki/%E8%B6%85%E7%BA%A7%E8%AE%A1%E7%AE%97%E6%9C%BA)的[大型作業系統](https://zh.wikipedia.org/wiki/%E8%B6%85%E7%BA%A7%E8%AE%A1%E7%AE%97%E6%9C%BA#.E6.93.8D.E4.BD.9C.E7.B3.BB.E7.BB.9F)。許多作業系統製造者對它涵蓋範疇的定義也不盡一致，例如有些作業系統整合了[圖形化使用者介面](https://zh.wikipedia.org/wiki/%E5%9B%BE%E5%BD%A2%E7%94%A8%E6%88%B7%E7%95%8C%E9%9D%A2)，而有些僅使用[命令列介面](https://zh.wikipedia.org/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E7%95%8C%E9%9D%A2)，將圖形化使用者介面視為一種非必要的應用程式。

![失敗](https://github.com/stayjay/sp110b/blob/master/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-25%20220437.png)

![失敗](https://github.com/stayjay/sp110b/blob/master/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-26%20105013.png)

![失敗](https://github.com/stayjay/sp110b/blob/master/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20085014.png)

## 以 C# 體驗死結 (Deadlock)
在作業系統的課程當中我們會學到『死結』這個問題，當程式 1 抓住資源 A，卻又在等程式 2 釋放資源 B，而程式 2 則抓住資源 B ，卻又在等程式 1 釋放資源 A 的時候，就會進入死結狀態。這就像兩台很長的火車，互相卡住對方一般，下圖顯示了死結情況的示意圖。

![失敗](https://kinmen6.com/root/%E9%99%B3%E9%8D%BE%E8%AA%A0/%E6%9B%B8%E7%B1%8D/C%EF%BC%83%E7%A8%8B%E5%BC%8F%E8%A8%AD%E8%A8%88/Deadlock.jpg)

在程式設計中我們真的會遇到死結嗎？如果真的有死結，能否寫一個會造成死結的程式呢？

這並不難，只要用執行緒 (Thread) 與鎖定 (lock) 機制，我們很容易就可以造出會導致死結的程式，以下是我們用 C# 撰寫的一段死結程式，請參考。

```
using System;
using System.Threading;
using System.Text;

class ThreadTest
{
    static String A = "A";
    static String B = "B";

    public static void Main(String[] args)
    {
        Thread thread1 = new Thread(AB);
        Thread thread2 = new Thread(BA);
        thread1.Start();
        thread2.Start();
        thread1.Join();
        thread2.Join();
    }

    public static void AB()
    {
        lock (A)
        {
            Console.WriteLine("AB.lock(A)");
            Thread.Sleep(1000);
            lock (B)
            {
                Console.WriteLine("AB.lock(B)");
            }
        }
    }

    public static void BA()
    {
        lock (B)
        {
            Console.WriteLine("BA.lock(B)");
            Thread.Sleep(1000);
            lock (A)
            {
                Console.WriteLine("BA.lock(A)");
            }
        }
    }
}
```
## 生產者消費者問題
生產者消費者問題（英語：Producer-consumer problem），也稱有限緩衝問題（Bounded-buffer problem），是一個[多進程](https://zh.wikipedia.org/wiki/%E5%A4%9A%E8%BF%9B%E7%A8%8B)[同步](https://zh.wikipedia.org/wiki/%E5%90%8C%E6%AD%A5)問題的經典案例。該問題描述了共享固定大小[緩衝區](https://zh.wikipedia.org/wiki/%E7%BC%93%E5%86%B2%E5%8C%BA)的兩個進程——即所謂的「生產者」和「消費者」——在實際運行時會發生的問題。生產者的主要作用是生成一定量的數據放到緩衝區中，然後重複此過程。與此同時，消費者也在緩衝區消耗這些數據。該問題的關鍵就是要保證生產者不會在緩衝區滿時加入數據，消費者也不會在緩衝區中空時消耗數據。

要解決該問題，就必須讓生產者在緩衝區滿時休眠（要麼乾脆就放棄數據），等到下次消費者消耗緩衝區中的數據的時候，生產者才能被喚醒，開始往緩衝區添加數據。同樣，也可以讓消費者在緩衝區空時進入休眠，等到生產者往緩衝區添加數據之後，再喚醒消費者。通常採用[進程間通信](https://zh.wikipedia.org/wiki/%E8%BF%9B%E7%A8%8B%E9%97%B4%E9%80%9A%E4%BF%A1)的方法解決該問題，常用的方法有[信號燈法](https://zh.wikipedia.org/wiki/%E4%BF%A1%E5%8F%B7%E9%87%8F)[[1]](https://zh.wikipedia.org/zh-tw/%E7%94%9F%E4%BA%A7%E8%80%85%E6%B6%88%E8%B4%B9%E8%80%85%E9%97%AE%E9%A2%98#cite_note-1)等。如果解決方法不夠完善，則容易出現死鎖的情況。出現死鎖時，兩個執行緒都會陷入休眠，等待對方喚醒自己。該問題也能被推廣到多個生產者和消費者的情形。

## 記憶體分配策略

1. First Fit (最先符合法):從串列開頭開始尋找, 然後將所找到的 第一個足夠大的區塊分配給該程式。

2. Next-Fit (下一個符合法):使用環狀串列的結構, 每次都從上一 次搜尋停止的點開始搜尋, 然後將所找到的第一個足夠大的區塊分 配給該程式。

3. Best-Fit (最佳符合法):從頭到尾搜尋整個串列一遍, 然後將大 小最接近的可用區塊分配給該程式。

4. Worst-Fit (最差符合法) : 則是將大小最大的區塊分配給程式, 以 便留下較大的剩餘區塊給其他程式。

## Linux 與Windows 的檔案系統

現代的檔案系統通常具有資料夾, 因此可以容納樹狀的 結構, 甚至是非循環性的格狀結構。

MS. Windows 是一個採用樹狀結構的檔案系統, 兩個 資料夾當中不可以共用子資料夾,

但是您可以利用捷徑 (Shortcut) (或稱符號連結,Symbolic Link) 的概念, 連 結其他資料夾中的檔案或子資料夾

UNIX/Linux 是格狀的檔案系統, 您可以利用硬式連結 (Hard Link) 讓兩個資料夾共用一個檔案 (或子資料夾), 形成格狀結構。

### 參考資料

[https://github.com/remzi-arpacidusseau/ostep-translations/tree/master/chinese](https://github.com/remzi-arpacidusseau/ostep-translations/tree/master/chinese)

[https://zh.wikipedia.org/zh-tw/%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F](https://zh.wikipedia.org/zh-tw/%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F)

[https://zh.wikipedia.org/zh-tw/%E7%94%9F%E4%BA%A7%E8%80%85%E6%B6%88%E8%B4%B9%E8%80%85%E9%97%AE%E9%A2%98](https://zh.wikipedia.org/zh-tw/%E7%94%9F%E4%BA%A7%E8%80%85%E6%B6%88%E8%B4%B9%E8%80%85%E9%97%AE%E9%A2%98)

[https://kinmen6.com/root/%E9%99%B3%E9%8D%BE%E8%AA%A0/%E6%9B%B8%E7%B1%8D/C%EF%BC%83%E7%A8%8B%E5%BC%8F%E8%A8%AD%E8%A8%88/thread.md](https://kinmen6.com/root/%E9%99%B3%E9%8D%BE%E8%AA%A0/%E6%9B%B8%E7%B1%8D/C%EF%BC%83%E7%A8%8B%E5%BC%8F%E8%A8%AD%E8%A8%88/thread.mdhttps://kinmen6.com/root/%E9%99%B3%E9%8D%BE%E8%AA%A0/%E6%9B%B8%E7%B1%8D/C%EF%BC%83%E7%A8%8B%E5%BC%8F%E8%A8%AD%E8%A8%88/thread.md)

[https://www.slideshare.net/ccckmit/10-73472927](https://www.slideshare.net/ccckmit/10-73472927)