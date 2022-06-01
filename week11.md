
```html
ssh 帳號 
密碼
cd sp
git pull origin msater
cd 09-posix/
cd 02-thresd/
gcc georgeMary.c -lpthread
ls
./a.out
```
![失敗](https://github.com/stayjay/sp110b/blob/master/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-31%20132732.png)

## wsl密碼忘記

設定 WSL 開發環境
發行項
2022/04/07
4 位參與者


設定 WSL 開發環境的最佳做法逐步指南。 瞭解如何執行 命令來安裝使用 Ubuntu 的預設 Bash 殼層，也可以設定為安裝其他 Linux 發行版本、使用基本 WSL 命令、設定Visual Studio Code或Visual Studio、Git、Windows認證管理員、MongoDB、Postgres 或 MySQL 等資料庫、設定 GPU 加速、執行 GUI 應用程式等。

開始使用
Windows 子系統 Linux 版隨附Windows作業系統，但您必須啟用它並安裝 Linux 發行版本，才能開始使用。

若要使用簡化的 --install 命令，您必須執行最新組建 Windows (Build 20262+) 。 若要檢查您的版本及組建號碼，請選取 [Windows 標誌鍵 + R]、輸入 winver，然後選取 [確定]。 您可以使用[[設定] 功能表](ms-settings:windowsupdate)或[Windows Update小幫手](https://www.microsoft.com/software-download/)進行更新。

如果您想要安裝 Ubuntu 以外的 Linux 發行版本，或想要手動完成這些步驟，請參閱 [WSL 安裝頁面](https://docs.microsoft.com/zh-tw/windows/wsl/install) 以取得詳細資料。

開啟 PowerShell (或Windows命令提示字元) ，然後輸入：

PowerShell

複製
wsl --install
--install 命令會執行下列動作：

啟用選用的 WSL 和虛擬機器平台元件
下載並安裝最新的 Linux 核心
將 WSL 2 設定為預設值
可能需要下載並安裝 Ubuntu Linux 發行版本 (重新開機)
您必須在此安裝程式期間重新開機電腦。

PowerShell command line running wsl --install

如果您遇到任何問題，請查看 [疑難排解安裝](https://docs.microsoft.com/zh-tw/windows/wsl/troubleshooting) 文章。

設定 Linux 使用者名稱和密碼
使用 WSL 安裝 Linux 發行版本的程式完成後，預設會使用) [開始] 功能表 開啟 Ubuntu (Ubuntu 散發套件。 系統會要求您為 Linux 發行版本建立使用者名稱和密碼。

此使用者名稱和密碼是每個各自 Linux 發行版本專屬，不會影響您的 Windows 使用者名稱。

一旦您建立使用者名稱和密碼，帳戶就會是您散發套件的預設使用者，而且會在啟動時自動登入。

此帳戶將會被視為 Linux 系統管理員，並且能夠執行 sudo (超級使用者執行) 系統管理命令。

在 WSL 上執行的每個 Linux 發行版本都有自己的 Linux 使用者帳戶和密碼。 每當您新增散發套件、重新安裝或重設時，都必須設定 Linux 使用者帳戶。

介紹
數據競爭是並發系統中最常見和最難調試的錯誤類型之一。當兩個 goroutine 同時訪問同一個變量並且至少其中一個訪問是寫入時，就會發生數據競爭。有關詳細信息，請參閱[Go 內存模型](https://go.dev/ref/mem/)。

以下是可能導致崩潰和內存損壞的數據競爭示例：
```html
func main() {
	c := make(chan bool)
	m := make(map[string]string)
	go func() {
		m["1"] = "a" // First conflicting access.
		c <- true
	}()
	m["2"] = "b" // Second conflicting access.
	<-c
	for k, v := range m {
		fmt.Println(k, v)
	}
}
```
用法
為了幫助診斷此類錯誤，Go 包含一個內置的數據競爭檢測器。要使用它，請將-race標誌添加到 go 命令中：

```html
$ go test -race mypkg    // to test the package
$ go run -race mysrc.go  // to run the source file
$ go build -race mycmd   // to build the command
$ go install -race mypkg // to install the package
```
## 號誌
號誌（英語：semaphore）又稱為旗號，是一個同步物件，用於保持在0至指定最大值之間的一個計數值。當執行緒完成一次對該semaphore物件的等待（wait）時，該計數值減一；當執行緒完成一次對semaphore物件的釋放（release）時，計數值加一。當計數值為0，則執行緒等待該semaphore物件不再能成功直至該semaphore物件變成signaled狀態。semaphore物件的計數值大於0，為signaled狀態；計數值等於0，為nonsignaled狀態。


號誌的概念是由[荷蘭](https://zh.wikipedia.org/wiki/%E8%8D%B7%E5%85%B0)電腦科學家[艾茲赫爾·戴克斯特拉](https://zh.wikipedia.org/wiki/%E8%89%BE%E5%85%B9%E8%B5%AB%E5%B0%94%C2%B7%E6%88%B4%E5%85%8B%E6%96%AF%E7%89%B9%E6%8B%89)（Edsger W. Dijkstra）發明的[[1]](https://zh.wikipedia.org/zh-tw/%E4%BF%A1%E5%8F%B7%E9%87%8F#cite_note-1)，廣泛的應用於不同的[作業系統](https://zh.wikipedia.org/wiki/%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F)中。在系統中，給予每一個[行程](https://zh.wikipedia.org/wiki/%E8%A1%8C%E7%A8%8B)一個號誌，代表每個行程目前的狀態，未得到控制權的行程會在特定地方被強迫停下來，等待可以繼續進行的訊號到來。如果號誌是一個任意的整數，通常被稱為計數號誌（Counting semaphore），或一般號誌（general semaphore）；如果號誌只有二進位的0或1，稱為二進位號誌（binary semaphore）。

多工處理（英語：Computer multitasking）是指[電腦](https://zh.wikipedia.org/wiki/%E8%AE%A1%E7%AE%97%E6%9C%BA)同時執行多個[程式](https://zh.wikipedia.org/wiki/%E7%A8%8B%E5%BA%8F)的能力。多工的一般方法是執行第一個程式的一段代碼，儲存工作環境；再執行第二個程式的一段代碼，儲存環境；……恢復第一個程式的工作環境，執行第一個程式的下一段代碼……現代的多工，每個程式的時間分配相對平均。

## 多道程式
電腦的早期，多工被稱作多道程式（multiprogramming）。多道程式是令[CPU](https://zh.wikipedia.org/wiki/CPU)一次讀取多個程式放入[記憶體](https://zh.wikipedia.org/wiki/%E5%86%85%E5%AD%98)，先執行第一個程式直到它出現了IO操作。因為IO操作慢，CPU需要等待。為了提高CPU利用率，此時執行第二個程式。即，第n+1個程式得以執行的條件是第n個程式進行IO操作或已經執行完畢。這種方式每個程式的時間分配是不均等的，很可能第一個程式執行了幾個小時而不出現IO操作，故第二個程式沒有執行。

在當初，這種情況是令人接受的。人們一次指定執行多個程式，過幾個小時或一天後來看執行結果或拿走列印出來的檔案。人們不需要即時獲得每個程式的執行情況，只關心執行結果。

## 殭屍進程

在[類UNIX系統](https://zh.wikipedia.org/wiki/%E7%B1%BBUNIX%E7%B3%BB%E7%BB%9F)中，殭屍進程是指完成執行（通過[exit](https://zh.wikipedia.org/w/index.php?title=Exit_(Unix)&action=edit&redlink=1)[系統調用](https://zh.wikipedia.org/wiki/%E7%B3%BB%E7%BB%9F%E8%B0%83%E7%94%A8)，或運行時發生[致命錯誤](https://zh.wikipedia.org/wiki/%E8%87%B4%E5%91%BD%E9%94%99%E8%AF%AF)或收到終止[信號](https://zh.wikipedia.org/wiki/%E4%BF%A1%E5%8F%B7_(%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%A7%91%E5%AD%A6))所致），但在作業系統的進程表中仍然存在其[進程控制塊](https://zh.wikipedia.org/wiki/%E8%BF%9B%E7%A8%8B%E6%8E%A7%E5%88%B6%E5%9D%97)，處於"[終止狀態](https://zh.wikipedia.org/w/index.php?title=%E7%BB%88%E6%AD%A2%E7%8A%B6%E6%80%81&action=edit&redlink=1)"的進程。這發生於[子進程](https://zh.wikipedia.org/wiki/%E5%AD%90%E8%BF%9B%E7%A8%8B)需要保留表項以允許其[父進程](https://zh.wikipedia.org/wiki/%E7%88%B6%E8%BF%9B%E7%A8%8B)讀取子進程的[退出狀態](https://zh.wikipedia.org/wiki/%E9%80%80%E5%87%BA%E7%8A%B6%E6%80%81)：一旦退出態通過[wait](https://zh.wikipedia.org/wiki/Wait_(Unix))[系統調用](https://zh.wikipedia.org/wiki/%E7%B3%BB%E7%BB%9F%E8%B0%83%E7%94%A8)讀取，殭屍進程條目就從進程表中刪除，稱之為"回收"（reaped）。正常情況下，進程直接被其父進程wait並由系統回收。進程長時間保持殭屍狀態一般是錯誤的並導致[資源泄漏](https://zh.wikipedia.org/wiki/%E8%B5%84%E6%BA%90%E6%B3%84%E6%BC%8F)。

英文術語zombie process源自[喪屍](https://zh.wikipedia.org/wiki/%E5%96%AA%E5%B1%8D)——不死之人，隱喻子進程已死但仍然沒有被回收。與正常進程不同，[kill](https://zh.wikipedia.org/wiki/Kill_(%E5%91%BD%E4%BB%A4))命令對殭屍進程無效。[孤兒進程](https://zh.wikipedia.org/wiki/%E5%AD%A4%E5%84%BF%E8%BF%9B%E7%A8%8B)不同於殭屍進程，其父進程已經死掉，但孤兒進程仍能正常執行，但並不會變為殭屍進程，因為被[init](https://zh.wikipedia.org/wiki/Init)（進程ID號為1）收養並wait其退出。

子進程死後，系統會發送[SIGCHLD信號](https://zh.wikipedia.org/wiki/Signal.h)給父進程，父進程對其默認處理是忽略。如果想響應這個消息，父進程通常在信號事件處理程序中，使用wait系統調用來響應子進程的終止。

殭屍進程被回收後，其進程號與在進程表中的表項都可以被系統重用。但如果父進程沒有調用wait，殭屍進程將保留進程表中的表項，導致了[資源泄漏](https://zh.wikipedia.org/wiki/%E8%B5%84%E6%BA%90%E6%B3%84%E6%BC%8F)。某些情況下這反倒是期望的：父進程創建了另外一個子進程，並希望具有不同的進程號。如果父進程通過設置事件處理函數為SIG_IGN顯式忽略SIGCHLD信號，而不是隱式默認忽略該信號，或者具有SA_NOCLDWAIT標誌，所有子進程的退出狀態信息將被拋棄並且直接被系統回收。

UNIX命令[ps](https://zh.wikipedia.org/wiki/Ps_(Unix))列出的進程的狀態（"STAT"）欄標示為 "Z"則為殭屍進程。[[1]](https://zh.wikipedia.org/zh-tw/%E5%83%B5%E5%B0%B8%E8%BF%9B%E7%A8%8B#cite_note-1)

收割殭屍進程的方法是通過kill命令手工向其父進程發送SIGCHLD信號。如果其父進程仍然拒絕收割殭屍進程，則終止父進程，使得init進程收養殭屍進程。init進程周期執行wait系統調用收割其收養的所有殭屍進程。

為避免產生殭屍進程，實際應用中一般採取的方式是：

將父進程中對SIGCHLD信號的處理函數設為SIG_IGN（忽略信號）；
fork兩次並殺死一級子進程，令二級子進程成為孤兒進程而被init所「收養」、清理[[2]](https://zh.wikipedia.org/zh-tw/%E5%83%B5%E5%B0%B8%E8%BF%9B%E7%A8%8B#cite_note-2)。

## fork炸彈

fork炸彈（英語：fork bomb），在[電腦](https://zh.wikipedia.org/wiki/%E9%9B%BB%E5%AD%90%E8%A8%88%E7%AE%97%E6%A9%9F)領域中是一種利用[系統調用](https://zh.wikipedia.org/wiki/%E7%B3%BB%E7%BB%9F%E8%B0%83%E7%94%A8)[fork](https://zh.wikipedia.org/wiki/Fork_(%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F))（或其他等效的方式）進行的[阻斷服務攻擊](https://zh.wikipedia.org/wiki/%E9%98%BB%E6%96%B7%E6%9C%8D%E5%8B%99%E6%94%BB%E6%93%8A)[[1]](https://zh.wikipedia.org/zh-tw/Fork%E7%82%B8%E5%BC%B9#cite_note-1)。與[病毒](https://zh.wikipedia.org/wiki/%E7%97%85%E6%AF%92)與[蠕蟲](https://zh.wikipedia.org/wiki/%E8%A0%95%E8%9F%B2%E7%97%85%E6%AF%92)不同的是，fork炸彈沒有傳染性，而且fork炸彈會使有[行程](https://zh.wikipedia.org/wiki/%E8%BF%9B%E7%A8%8B)/[程式](https://zh.wikipedia.org/wiki/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%A8%8B%E5%BA%8F)限制的[系統](https://zh.wikipedia.org/wiki/%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F)無法開起新工作階段，對於不限制行程數的系統則使之停止回應[[2]](https://zh.wikipedia.org/zh-tw/Fork%E7%82%B8%E5%BC%B9#cite_note-2)。以fork炸彈為代表的自我複製程式有時亦被稱為[wabbit](https://zh.wikipedia.org/wiki/Wabbit)。

fork炸彈以極快的速度建立大量行程（行程數呈以2為[底數](https://zh.wikipedia.org/wiki/%E5%BA%95%E6%95%B0_(%E5%AF%B9%E6%95%B0))的[指數](https://zh.wikipedia.org/wiki/%E5%86%AA%E9%81%8B%E7%AE%97)增長趨勢），並以此消耗系統分配予行程的可用空間使[行程表](https://zh.wikipedia.org/wiki/%E8%A1%8C%E7%A8%8B%E6%8E%A7%E5%88%B6%E8%A1%A8)飽和，而系統在行程表飽和後就無法執行新程式，除非行程表中的某一行程終止；但由於fork炸彈程式所建立的所有實例都會不斷探測空缺的行程槽並嘗試取用以建立新行程，因而即使在某行程終止後也基本不可能執行新行程。fork炸彈生成的子程式在消耗行程表空間的同時也會占用[CPU](https://zh.wikipedia.org/wiki/CPU)和[記憶體](https://zh.wikipedia.org/wiki/%E5%86%85%E5%AD%98)，從而導致系統與現有行程執行速度放緩，回應時間也會隨之大幅增加，以致於無法正常完成任務，從而使系統的正常運作受到嚴重影響[[3]](https://zh.wikipedia.org/zh-tw/Fork%E7%82%B8%E5%BC%B9#cite_note-3)。

除了惡意觸發fork炸彈破壞的情況外，[軟體開發](https://zh.wikipedia.org/wiki/%E8%BD%AF%E4%BB%B6%E5%BC%80%E5%8F%91)中有時也會不慎在程式中嵌入fork炸彈，如在用於監聽[網路通訊端](https://zh.wikipedia.org/wiki/%E7%BD%91%E7%BB%9C%E5%A5%97%E6%8E%A5%E5%AD%97)並列使[客戶端-伺服器結構](https://zh.wikipedia.org/wiki/%E4%B8%BB%E5%BE%9E%E5%BC%8F%E6%9E%B6%E6%A7%8B)系統中伺服器端職責的[應用程式](https://zh.wikipedia.org/wiki/%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F)中可能需要無限地進行[迴圈](https://zh.wikipedia.org/wiki/%E5%BE%AA%E7%8E%AF_(%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BC%96%E7%A8%8B))（loop）與衍生（fork）操作（類似下節範例程式所示），而在這種情況下[原始碼](https://zh.wikipedia.org/wiki/%E6%BA%90%E4%BB%A3%E7%A0%81)內的細微錯誤就可能在測試中「引爆」fork炸彈。

[從 RISC-V 處理器到 UNIX 作業系統](https://github.com/riscv2os/riscv2os/wiki)

### 參考資料

[https://go.dev/doc/articles/race_detector](https://go.dev/doc/articles/race_detector)

[https://docs.microsoft.com/zh-tw/windows/wsl/setup/environment](https://docs.microsoft.com/zh-tw/windows/wsl/setup/environment)

[https://zh.wikipedia.org/zh-tw/%E4%BF%A1%E5%8F%B7%E9%87%8F](https://zh.wikipedia.org/zh-tw/%E4%BF%A1%E5%8F%B7%E9%87%8F)

[https://zh.wikipedia.org/zh-tw/%E5%A4%9A%E4%BB%BB%E5%8A%A1%E5%A4%84%E7%90%86](https://zh.wikipedia.org/zh-tw/%E5%A4%9A%E4%BB%BB%E5%8A%A1%E5%A4%84%E7%90%86)

[https://zh.wikipedia.org/zh-tw/%E5%83%B5%E5%B0%B8%E8%BF%9B%E7%A8%8B](https://zh.wikipedia.org/zh-tw/%E5%83%B5%E5%B0%B8%E8%BF%9B%E7%A8%8B)

[https://zh.wikipedia.org/zh-tw/Fork%E7%82%B8%E5%BC%B9](https://zh.wikipedia.org/zh-tw/Fork%E7%82%B8%E5%BC%B9)