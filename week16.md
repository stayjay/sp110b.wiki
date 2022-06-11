mini-riscv-os

3.2.1 Machine Timer Registers (mtime and mtimecmp)

平台提供了一個實時計數器，暴露為內存映射機器模式實寫寄存器 mtime。 mtime 必須以恆定頻率遞增，

並且平台必須提供一種機制來確定 mtime 滴答的周期。 如果計數溢出，mtime 寄存器將迴繞。

mtime 寄存器在所有 RV32 和 RV64 系統上具有 64 位精度。 平台提供 64 位內存映射機器模式定時器比較寄存器 (mtimecmp)。

每當 mtime 包含一個大於或等於 mtimecmp 的值時，機器定時器中斷就會掛起，將這些值視為無符號整數。

直到 mtimecmp 變得大於 mtime（通常是寫入 mtimecmp 的結果）之前，都會發布中斷。 只有當中斷被使能並且 mie 寄存器中的 MTIE 位被設置時才會產生中斷。

## 作業系統 [os.c]

- https://github.com/ccc-c/mini-riscv-os/blob/master/05-Preemptive/os.c

作業系統 os.c 一開始會呼叫 `user_init()` ，讓使用者建立 task (在本範例中會在 [user.c] 裏建立 user_task0 與 user_task1。

```cpp
#include "os.h"

void user_task0(void)
{
	lib_puts("Task0: Created!\n");
	while (1) {
		lib_puts("Task0: Running...\n");
		lib_delay(1000);
	}
}

void user_task1(void)
{
	lib_puts("Task1: Created!\n");
	while (1) {
		lib_puts("Task1: Running...\n");
		lib_delay(1000);
	}
}

void user_init() {
	task_create(&user_task0);
	task_create(&user_task1);
}
```

然後作業系統會在 `os_start()` 裏透過 `timer_init()` 函數設定時間中斷，接著就是進入 `os_main()` 的主迴圈裏，該迴圈採用 Round-Robin 的大輪迴排班方法，每次切換就選下一個 task 來執行 (若已到最後一個 task ，接下來就是第 0 個 task)。

```cpp

#include "os.h"

void os_kernel() {
	task_os();
}

void os_start() {
	lib_puts("OS start\n");
	user_init();
	timer_init(); // start timer interrupt ...
}

int os_main(void)
{
	os_start();

	int current_task = 0;
	while (1) {
		lib_puts("OS: Activate next task\n");
		task_go(current_task);
		lib_puts("OS: Back to OS\n");
		current_task = (current_task + 1) % taskTop; // Round Robin Scheduling
		lib_puts("\n");
	}
	return 0;
}
```

在 05-Preemptive 的中斷機制中，我們修改了中斷向量表:

```c=
.globl trap_vector
# the trap vector base address must always be aligned on a 4-byte boundary
.align 4
trap_vector:
	# save context(registers).
	csrrw	t6, mscratch, t6	# swap t6 and mscratch
        reg_save t6
	csrw	mscratch, t6
	# call the C trap handler in trap.c
	csrr	a0, mepc
	csrr	a1, mcause
	call	trap_handler

	# trap_handler will return the return address via a0.
	csrw	mepc, a0

	# load context(registers).
	csrr	t6, mscratch
	reg_load t6
	mret
```

當中斷發生時，中斷向量表 `trap_vector()` 會呼叫 `trap_handler()` :

```c=
reg_t trap_handler(reg_t epc, reg_t cause)
{
  reg_t return_pc = epc;
  reg_t cause_code = cause & 0xfff;

  if (cause & 0x80000000)
  {
    /* Asynchronous trap - interrupt */
    switch (cause_code)
    {
    case 3:
      lib_puts("software interruption!\n");
      break;
    case 7:
      lib_puts("timer interruption!\n");
      // disable machine-mode timer interrupts.
      w_mie(~((~r_mie()) | (1 << 7)));
      timer_handler();
      return_pc = (reg_t)&os_kernel;
      // enable machine-mode timer interrupts.
      w_mie(r_mie() | MIE_MTIE);
      break;
    case 11:
      lib_puts("external interruption!\n");
      break;
    default:
      lib_puts("unknown async exception!\n");
      break;
    }
  }
  else
  {
    /* Synchronous trap - exception */
    lib_puts("Sync exceptions!\n");
    while (1)
    {
      /* code */
    }
  }
  return return_pc;
}
```

跳到 `trap_handler()` 之後，它會針對不同類型的中斷呼叫不同的 handler ，所以我們可以將它視為一個中斷的派發任務中繼站:

```
                         +----------------+
                         | soft_handler() |
                 +-------+----------------+
                 |
+----------------+-------+-----------------+
| trap_handler() |       | timer_handler() |
+----------------+       +-----------------+
                 |
                 +-------+-----------------+
                         | exter_handler() |
                         +-----------------+
```

`trap_handler` 可以根據不同的中斷類型，將中斷處理交給不同的 handler ，這樣子做就可以大大的提高作業系統的擴充性。

```cpp
#include "timer.h"

// a scratch area per CPU for machine-mode timer interrupts.
reg_t timer_scratch[NCPU][5];

#define interval 20000000 // cycles; about 2 second in qemu.

void timer_init()
{
  // each CPU has a separate source of timer interrupts.
  int id = r_mhartid();

  // ask the CLINT for a timer interrupt.
  // int interval = 1000000; // cycles; about 1/10th second in qemu.

  *(reg_t *)CLINT_MTIMECMP(id) = *(reg_t *)CLINT_MTIME + interval;

  // prepare information in scratch[] for timervec.
  // scratch[0..2] : space for timervec to save registers.
  // scratch[3] : address of CLINT MTIMECMP register.
  // scratch[4] : desired interval (in cycles) between timer interrupts.
  reg_t *scratch = &timer_scratch[id][0];
  scratch[3] = CLINT_MTIMECMP(id);
  scratch[4] = interval;
  w_mscratch((reg_t)scratch);

  // enable machine-mode timer interrupts.
  w_mie(r_mie() | MIE_MTIE);
}

static int timer_count = 0;

void timer_handler()
{
  lib_printf("timer_handler: %d\n", ++timer_count);
  int id = r_mhartid();
  *(reg_t *)CLINT_MTIMECMP(id) = *(reg_t *)CLINT_MTIME + interval;
}

```

看到 [timer.c] 裏的 `timer_handler()`，它會將 `MTIMECMP` 做 reset 的動作。

```c=
/* In trap_handler() */
// ...
case 7:
      lib_puts("timer interruption!\n");
      // disable machine-mode timer interrupts.
      w_mie(~((~r_mie()) | (1 << 7)));
      timer_handler();
      return_pc = (reg_t)&os_kernel;
      // enable machine-mode timer interrupts.
      w_mie(r_mie() | MIE_MTIE);
      break;
// ...
```

- 為了避免 Timer Interrupt 出現中断嵌套的情況，在處理中斷之前， `trap_handler()` 會將 timer interrupt 關閉，等到處理完成後再打開。
- `timer_handler()` 執行完畢後， `trap_handler()` 會將 mepc 指向 `os_kernel()` ，做到任務切換的功能。
  換言之，如果中斷不屬於 Timer Interrupt ， Program counter 則會跳回進入中斷前的狀態，這個步驟定義在 `trap_vector()` 中:

```assembly=
csrr	a0, mepc # a0 => arg1 (return_pc) of trap_handler()
```

> **補充**
> 在 RISC-V 中，函式的參數會被優先存進 a0 - a7 暫存器，如果不夠用，才會存入 Stack 。
> 其中， a0 與 a1 暫存器還有作為函式返回值的作用。

## xv6: 在 RISCV 上從頭設計 C+UNIX 之路

xv6 修改自 UNIX 第六版 (UNIXv6)，UNIXv6 在作業系統的發展史上具有重要的地位，因為當初 Ken Thompson 與 Dennis Richie 兩人，合力創造出 UNIX+C 這兩個重要的技術之後，一路將 UNIX 從 v1 改到 v6，這時候的 UNIXv6 核心程式碼也才總共八千多行，非常短小精簡。

問題是，當時 UNIX 的執行環境是 PDP-11 電腦，現在已經沒人用了！

後來，各大廠商 (包含 AT&T/昇陽/....) 都把 UNIXv6 拿去修改，於是 UNIX 核心程式碼就一路從一萬，十萬，百萬行直線上升，成為了後來的中大型主機市場的主力作業系統。

1990年，Linus Torvalds 為了在 IBM PC 上使用 UNIX，於是乾脆從 MINIX 這個仿照 UNIX 理念的微核心系統修改過來，最後創造出了 Linux 作業系統。

Linux 基本上承襲了 UNIX ，成為現代最重要的作業系統，但是程式碼已超過千萬行，實在不適合在《作業系統設計課程》上要求同學重新設計一次。

MIT 原本很多年沒開作業系統課程 (我想是因為不知該怎麼教)，2002 年再度開設作業系統課程時，決定從 John Lions 對 UNIXv6 進行大量註解的原始碼開始研讀，然後在 x86 處理器的 IBM PC 上創造了一個稱為 JOS 的小型系統，讓學生透過作業的方式擴充，逐步開始學習作業系統設計。

### xv6，一個簡單的類Unix教學操作系統
xv6的最新版本在： [xv6](http://pdos.csail.mit.edu/6.828/xv6)
介紹
Xv6是2006年夏天為麻省理工學院操作系統課程[6.828：操作系統工程](http://pdos.csail.mit.edu/6.828)開發的教學操作系統。我們希望 xv6 也能在其他課程中發揮作用。此頁面收集資源以幫助在其他課程中使用 xv6，包括對源代碼本身的評論。
歷史和背景
多年來，麻省理工學院沒有操作系統課程。2002 年秋天，創建了一個教授操作系統工程的課程。在課程講座中，全班使用 John Lions 的著名評論通過[第六版 Unix（又名 V6）學習。](https://pdos.csail.mit.edu/6.828/2012/xv6.html#v6)在實驗室作業中，學生們為 Intel x86 編寫了大部分外內核操作系統，最終命名為 Jos。讓學生接觸多個系統——V6 和 Jos——有助於培養對操作系統設計範圍的認識。

V6 從一開始就提出了教學挑戰。學生們懷疑在過時的硬件（PDP-11）上運行用過時的編程語言（pre-K&R C）編寫的過時的 30 歲操作系統的相關性。學生們還努力同時學習兩種不同架構（PDP-11 和 Intel x86）的底層細節。到 2006 年夏天，我們決定用新的操作系統 xv6 替換 V6，該操作系統以 V6 為模型，但用 ANSI C 編寫並在多處理器 Intel x86 機器上運行。Xv6 對 x86 的使用使其比 V6 更貼近學生的體驗，並且圍繞單一架構統一了課程。添加多處理器支持需要使用鎖和線程直接處理並發（而不是使用單處理器的特殊情況解決方案，例如啟用/禁用中斷）並有助於相關性。最後，編寫一個新系統使我們能夠編寫 V6 中較粗糙部分的更簡潔版本，例如調度程序和文件系統。6.828 在 2006 年秋天用 xv6 代替了 V6。

Xv6 源代碼和文本
最新的 xv6 源代碼可通過
git clone git://github.com/mit-pdos/xv6-public.git
我們還將資源作為印刷小冊子分發，其中帶有行號，可以讓每個人在講座期間聚在一起。該手冊以[xv6-rev7.pdf 的形式](https://pdos.csail.mit.edu/6.828/2012/xv6/xv6-rev7.pdf)提供。要獲取與這本小冊子對應的版本，請運行
git checkout -b xv6-rev7 xv6-rev7
xv6 源代碼在傳統的[MIT 許可下獲得許可](http://www.opensource.org/licenses/mit-license.php)；請參閱源代碼分發中的 LICENSE 文件。為了幫助學生通讀 xv6 並了解操作系統的主要思想，我們還分發了最新 xv6 的[教科書/評論](https://pdos.csail.mit.edu/6.828/2012/xv6/book-rev7.pdf)。本書中的行號參考上述源手冊。

xv6 使用 GNU C 編譯器進行編譯，針對 x86 使用 ELF 二進製文件。在 BSD 和 Linux 系統上，您可以使用本機編譯器；在不使用 ELF 二進製文件的 OS X 上，您必須使用交叉編譯器。Xv6 確實在真實硬件上啟動，但通常我們使用 QEMU 模擬器運行它。GCC 交叉編譯器和 QEMU 都可以在[6.828 工具頁面](https://pdos.csail.mit.edu/6.828/2012/tools.html)上找到。



### 參考網址

[https://github.com/ccc-c/mini-riscv-os/blob/master/05-Preemptive/os.c](https://github.com/ccc-c/mini-riscv-os/blob/master/05-Preemptive/os.c)

[https://github.com/riscv/riscv-isa-manual/releases/download/Priv-v1.12/riscv-privileged-20211203.pdf](https://github.com/riscv/riscv-isa-manual/releases/download/Priv-v1.12/riscv-privileged-20211203.pdf)

[https://pdos.csail.mit.edu/6.828/2012/xv6.html](https://pdos.csail.mit.edu/6.828/2012/xv6.html)