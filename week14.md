Linux IPCLinux IPC

## 如何在 Linux 中不使用功能鍵在 TTY 之間切換

在 Linux 中的 TTY 之間切換
默認情況下，Linux 中有7 個 tty。它們被稱為 tty1、tty2 ...... tty7。1 到 6 個 tty 僅是命令行。第 7 個 tty 是 GUI（您的 X 桌面會話）。

您可以使用CTRL+ALT+Fn按鍵在不同的 TTY 之間切換。例如要切換到 tty1，我們輸入CTRL+ALT+F1.

這就是 tty1 在 Ubuntu 18.04 LTS 服務器中的樣子。

![失敗](https://ostechnix.com/wp-content/uploads/2018/08/tty1.png)

tty1 在 Ubuntu 中
tty1 在 Ubuntu 中
如果您的系統沒有 X 會話，只需鍵入Alt+Fnkey。你不需要使用CTRL.

在某些 Linux 版本中（例如，從 Ubuntu 17.10 開始），登錄屏幕現在使用虛擬控制台 1。

因此，您需要按CTRL+ALT+F3到來CTRL+ALT+F6訪問虛擬控制台。

要返回桌面環境，請在 Ubuntu 17.10 及更高版本上按CTRL+ALT+F2或。CTRL+ALT+F7

## 使用 screen 指令操控 unix/linux 終端機

建立一個新的視窗，並出現一個獨立的互動式 shell
Ctrl + a 後，再按下 c 鍵（create）

在不同的視窗之間切換，可以按下 Ctrl + a 後，再按下 n 鍵（next），這樣就會切換至下一個視窗
切換前一個視窗
Ctrl + a 後，再按下 n 鍵（next)

切換下一個視窗
Ctrl + a 後，再按下 p 鍵（previous）

[紀錄所有動作]

screen 除了提供獨立的工作環境之外，它還可以把使用者所有的動作記錄下來。
按下 Ctrl + a 後 (放開)，再按下 H 鍵（請注意這裡是大寫的 H，也就是要按著 Shift 鍵再按 h 鍵）

畫面下方會出現以下資訊：
Creating logfile “screenlog.0“

結束記錄功能
再按一次 Ctrl + a 與 H 鍵即可

## deno-prompt

basic usages
```html
import Prompt from "../mod.ts";

const answers = await Prompt.prompts([
  { type: "text", name: "name", message: "Please input your name: " },
  {
    type: "text",
    name: "sex",
    message: "Please input your sex(male or female): ",
    validate(result: string) {
      if (!["male", "female"].includes(result)) {
        throw new PromptError("input must be [male] or [female]");
      }
    },
  },
  { type: "number", name: "birthYear", min: 1900 },
  { type: "number", name: "age", min: 1, max: 100 },
  { type: "confirm", name: "agree", defaultValue: true },
]);

console.log(answers);
```
custom usages
```html 
import Prompt from "../mod.ts";

class CustomComponent {
  static async run<T extends PromptParams>(args: T) {
    // Your define code to do something.
  }
}

Prompt.registerComponent("custom", CustomComponent);
Usage.(You must put bellow code after define component)
import Prompt from "../mod.ts";

const answers = await Prompt.prompts([
  { type: "custom", name: "name", message: "Please input your name: " },
]);

console.log(answers);
```

## Event
Event 介面表示了一個在 DOM 物件上所發生的事件。

一個事件可以是由使用者的操作行為所產生（如：點擊滑鼠按鈕或敲打鍵盤），或是來自 API 因處理非同步任務所產生。事件也可以為程式所觸發，例如呼叫元素的 [HTMLElement.click()](https://developer.mozilla.org/zh-TW/docs/Web/API/HTMLElement/click) 方法，或是自行定義事件並使用 [EventTarget.dispatchEvent()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/dispatchEvent) 發送至特定的目標。

事件有多種不同的類型，部分事件是使用基於 Event 的子介面。Event 本身包含了所有事件共同的屬性及方法。

許多 DOM 元素可被設定接受（accept，或稱為 listen "監聽"）這些事件，並在發生時執行處理（process、handle）事件的程式碼。事件處理器（Event-handlers）通常會使用 EventTarget.addEventListener() 來被連結（connected，或稱為 attached "附加"）至各個 [HTML 元素](https://developer.mozilla.org/zh-TW/docs/Web/HTML/Element)（例如 <button>、<div>、<div>、<span> 等），且此方式一般也是用來取代舊的 HTML [事件處理器屬性（attributes）](https://developer.mozilla.org/zh-TW/docs/HTML/Global_attributes)。此外，在需要時也可以使用 [removeEventListener()](https://developer.mozilla.org/zh-TW/docs/Web/API/EventTarget/removeEventListener) 來中斷事件處理器與元素的連結。請留意一個元素可以擁有多個事件處理器（即使是處理同一種事件的不同處理器），特別是那些被切分開來彼此獨立且有不同目標的程式模組（舉例來說，廣告及統計模組可以同時監控網頁中的影片觀看資訊）。

## 

許多 Node.js 核心 API 都是圍繞慣用的異步事件驅動架構構建的，其中某些類型的對象（稱為“發射器”）發出命名事件，從而導致Function對象（“偵聽器”）被調用。

例如：一個[net.Server](https://nodejs.org/api/net.html#class-netserver)對象每次連接到它時都會發出一個事件；a[fs.ReadStream](https://nodejs.org/api/fs.html#class-fsreadstream)在文件打開時發出事件；只要有數據可供讀取，[流就會發出一個事件。](https://nodejs.org/api/stream.html)

所有發出事件的對像都是EventEmitter該類的實例。這些對象公開了一個eventEmitter.on()函數，該函數允許將一個或多個函數附加到對象發出的命名事件。通常，事件名稱是駝峰式字符串，但可以使用任何有效的 JavaScript 屬性鍵。

當EventEmitter對象發出一個事件時，所有附加到該特定事件的函數都會被同步調用。被調用的偵聽器返回的任何值都將被忽略並丟棄。

以下示例顯示了一個EventEmitter帶有單個偵聽器的簡單實例。該eventEmitter.on()方法用於註冊監聽器，該eventEmitter.emit()方法用於觸發事件。

```html
const EventEmitter = require('node:events');

class MyEmitter extends EventEmitter {}

const myEmitter = new MyEmitter();
myEmitter.on('event', () => {
  console.log('an event occurred!');
});
myEmitter.emit('event');
```

異步與同步[#](https://nodejs.org/api/events.html#asynchronous-vs-synchronous)
以註冊的EventEmitter順序同步調用所有偵聽器。這確保了事件的正確排序，並有助於避免競爭條件和邏輯錯誤。setImmediate()在適當的時候，監聽函數可以使用orprocess.nextTick()方法切換到異步操作模式：
```html
const myEmitter = new MyEmitter();
myEmitter.on('event', (a, b) => {
  setImmediate(() => {
    console.log('this happens asynchronously');
  });
});
myEmitter.emit('event', 'a', 'b');
```
只處理一次事件[#](https://nodejs.org/api/events.html#handling-events-only-once)
當使用該方法註冊偵聽器時，每次發出指定事件時eventEmitter.on()都會調用該偵聽器。
```html
const myEmitter = new MyEmitter();
let m = 0;
myEmitter.on('event', () => {
  console.log(++m);
});
myEmitter.emit('event');
// Prints: 1
myEmitter.emit('event');
// Prints: 2
```
使用該eventEmitter.once()方法，可以註冊一個最多為特定事件調用一次的偵聽器。一旦事件被發出，監聽器就會被註銷然後被調用。
```html
const myEmitter = new MyEmitter();
let m = 0;
myEmitter.once('event', () => {
  console.log(++m);
});
myEmitter.emit('event');
// Prints: 1
myEmitter.emit('event');
// Ignored
```
錯誤事件[#](https://nodejs.org/api/events.html#error-events)
當實例中發生錯誤時EventEmitter，典型的操作是'error'發出事件。這些在 Node.js 中被視為特殊情況。

如果 anEventEmitter沒有為事件註冊至少一個偵聽器 ，並且發出了一個事件，則會拋出錯誤，打印堆棧跟踪，並且 Node.js 進程退出。'error''error'
```html
const myEmitter = new MyEmitter();
myEmitter.emit('error', new Error('whoops!'));
// Throws and crashes Node.js
```
為了防止 Node.js 進程崩潰，[domain](https://nodejs.org/api/domain.html)可以使用該模塊。（但請注意，該node:domain模塊已棄用。）

作為最佳實踐，應始終為'error'事件添加偵聽器。
```html
const myEmitter = new MyEmitter();
myEmitter.on('error', (err) => {
  console.error('whoops! there was an error');
});
myEmitter.emit('error', new Error('whoops!'));
// Prints: whoops! there was an error
```
## mmap 

mmap () 在虛擬地址空間中創建一個新的映射
       調用過程。新映射的起始地址是
       在addr中指定。長度參數指定的長度
       映射（必須大於 0）。

       如果addr為 NULL，則內核選擇 (page-aligned)
       創建映射的地址；這是最便攜的
       創建新映射的方法。如果addr不為 NULL，則
       內核將其作為映射放置位置的提示；上
       Linux，內核將選擇一個附近的頁面邊界（但總是
       高於或等於指定的值
       /proc/sys/vm/mmap_min_addr）並嘗試創建映射
       那裡。如果那裡已經存在另一個映射，則內核選擇
       一個新地址，可能取決於也可能不取決於提示。這
       新映射的地址作為調用的結果返回。

       文件映射的內容（相對於匿名
       映射；請參閱下面的MAP_ANONYMOUS ），使用從文件（或其他對象）中的偏移量開始的長度
       字節進行初始化
       由文件描述符fd引用。  偏移量必須是倍數sysconf(_SC_PAGE_SIZE)
       返回的頁面大小。

       在mmap () 調用返回後，文件描述符fd可以
       立即關閉而不會使映射失效。
prot參數描述了所需
       的內存保護
       映射（並且不得與文件的打開模式衝突）。
       它是PROT_NONE或一個或多個

## epoll_create1(2) - Linux

epoll_create () 創建一個[epoll](https://linux.die.net/man/7/epoll) (7)實例。從 Linux 2.6.8 開始， size參數被忽略，但必須大於零；請參閱下面的註釋。
epoll_create () 返回一個引用新 epoll 實例的文件描述符。該文件描述符用於對 epoll接口的所有後續調用。當不再需要時，epoll_create () 返回的文件描述符應該使用[close](https://linux.die.net/man/2/close) (2)關閉。當所有引用 epoll 實例的文件描述符都已關閉時，內核會銷毀該實例並釋放相關資源以供重用。

epoll_create1()
如果flags為 0，則除了刪除過時的大小參數之外，epoll_create1 () 與epoll_create ()相同。可以在標誌中包含以下值以獲得不同的行為：
EPOLL_CLOEXEC
在新文件描述符上設置 close-on-exec ( FD_CLOEXEC ) 標誌。[請參閱open](https://linux.die.net/man/2/open) (2)中對O_CLOEXEC標誌的描述，了解這可能有用的原因。
返回值
成功時，這些系統調用會返回一個非負文件描述符。出錯時返回 -1，並設置 errno以指示錯誤。
錯誤
EINVAL
大小不是正數。
EINVAL
( epoll_create1 ())標誌中指定的值無效。
EMFILE
遇到了/proc/sys/fs/epoll/max_user_instances對每個用戶施加的 epoll 實例數限制。有關詳細信息，請參閱[epoll](https://linux.die.net/man/7/epoll) (7)。
文件
已達到打開文件總數的系統限制。
ENOMEM
沒有足夠的內存來創建內核對象。
版本
epoll_create () 在 2.6 版本中被添加到內核中。glibc 從 2.3.2 版開始提供庫支持。
epoll_create1 () 在 2.6.27 版本被添加到內核中。glibc 從 2.9 版開始提供庫支持。

符合
epoll_create () 是 Linux 特有的。

## Deno 有一個內置的基準測試運行器，可用於檢查 JavaScript 或 TypeScript 代碼的性能。

快速開始
首先，讓我們創建一個文件並使用該函數url_bench.ts註冊一個工作台 。Deno.bench()
```html
// url_bench.ts 
Deno . bench ( "URL 解析" ,  ( )  =>  {
  新 URL ( "https://deno.land" ) ; 
} ) ;
```
其次，使用deno bench子命令運行基準測試。
```html
deno bench --unstable url_bench.ts
cpu: Apple M1 Max
runtime: deno 1.21.0 (aarch64-apple-darwin)

file:///dev/deno/url_bench.ts
benchmark        time (avg)             (min … max)       p75       p99      p995
--------------------------------------------------- -----------------------------
URL parsing   17.29 µs/iter  (16.67 µs … 153.62 µs)  17.25 µs  18.92 µs  22.25 µs
```
### 參考資料

[https://ithelp.ithome.com.tw/articles/10191930](https://ithelp.ithome.com.tw/articles/10191930)

[https://deno.land/x/prompt@v1.0.0](https://deno.land/x/prompt@v1.0.0)

[https://developer.mozilla.org/zh-TW/docs/Web/API/Event](https://developer.mozilla.org/zh-TW/docs/Web/API/Event)

[https://nodejs.org/api/events.html](https://nodejs.org/api/events.html)

[https://man7.org/linux/man-pages/man2/mmap.2.html](https://man7.org/linux/man-pages/man2/mmap.2.html)

[https://linux.die.net/man/2/epoll_create1](https://linux.die.net/man/2/epoll_create1)

[https://linux.die.net/man/2/epoll_create1](https://linux.die.net/man/2/epoll_create1)