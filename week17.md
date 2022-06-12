## xv6: 理解檔案表 -- 從 cat.c 的 write() 指令開始追蹤
xv6 作業系統雖然 kernel 只有八千行，但是要理解其運作原理，需要一些背景知識。

為了串起這些背景知識，我們從一個 cat.c 的檔案顯示範例開始講起，並追蹤其運作原理。

透過這個案例，您將會理解 xv6 作業系統的《檔案系統 / 系統呼叫 / 中斷 / 鎖》 等機制。

現在就讓我們從 cat.c 開始出發。

## cat 指令

在安裝好 RISC-V 工具鏈之後，您可以用 make qemu 開始執行 xv6。
```html
user@DESKTOP-96FRN6B MINGW64 /d/pmedia/陳鍾誠/課程/系統程式/10-riscv/04-xv6os/xv6
$ make qemu
gcc -Werror -Wall -I. -o mkfs/mkfs mkfs/mkfs.c
mkfs/mkfs fs.img README user/_cat user/_echo user/_forktest user/_grep user/_init user/_kill user/_ln user/_ls user/_mkdir user/_rm user/_sh user/_stressfs user/_usertests user/_grind user/_wc user/_zombie
nmeta 46 (boot, super, log blocks 30 inode blocks 13, bitmap blocks 1) blocks 954 total 1000
balloc: first 593 blocks have been allocated
balloc: write bitmap block at sector 45
qemu-system-riscv64 -machine virt -bios none -kernel kernel/kernel -m 256M -smp 3 -nographic -drive file=fs.img,if=none,format=raw,id=x0 -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0  

xv6 kernel is booting

hart 2 starting
hart 1 starting
init: starting sh

$ ls
.              1 1 1024
..             1 1 1024
README         2 2 2102
cat            2 3 23960
echo           2 4 22792
forktest       2 5 13128
grep           2 6 27280
init           2 7 23928
kill           2 8 22760
ln             2 9 22752
ls             2 10 26168
mkdir          2 11 22888
rm             2 12 22872
sh             2 13 41824
stressfs       2 14 23792
usertests      2 15 151208
grind          2 16 38024
wc             2 17 25056
zombie         2 18 22288
console        3 19 0
```

## xv6: 核心 kernel -- 從 entry.S 開始追蹤
核心啟動
xv6 作業系統的核心，啟動點位於 entry.S
```html
kernel/entry.S

	# qemu -kernel loads the kernel at 0x80000000
        # and causes each CPU to jump there.
        # kernel.ld causes the following code to
        # be placed at 0x80000000.
.section .text
_entry: # 進入點被設定在 0x80000000
	# set up a stack for C.
        # stack0 is declared in start.c,
        # with a 4096-byte stack per CPU.
        # sp = stack0 + (hartid * 4096)
        la sp, stack0    # 設定推疊
        li a0, 1024*4    # 每個核心堆疊大小為 1024 bytes
	csrr a1, mhartid # 取得核心代號 hartid
        addi a1, a1, 1   # a1 = 核心代號+1
        mul a0, a0, a1   # a0 = 4096*a1 
        add sp, sp, a0   # sp = stack0 + (hartid*4096)
	# jump to start() in start.c
        call start       # 呼叫 C 語言的 start 函數
spin:
        j spin           # 這裡不應該被執行，若有就卡住當機
```
v6 是個 multi-tasking 的多工系統，控制權交給行程之後，有兩種方式可以取回來

該行程透過系統呼叫主動交還控制權。
硬體引發外部中斷，於是交還控制權給作業系統。
時間片段用盡，透過時間中斷強制取回控制權。
這三種情況的處理，最後都集中到 usertrap() 這個函數中：

kernel/trap.c

//
// handle an interrupt, exception, or system call from user space.
// called from trampoline.S
//
void
usertrap(void) // 使用者中斷 (自陷 trap)
{
  int which_dev = 0;

  if((r_sstatus() & SSTATUS_SPP) != 0) // 是否來自 user mode ?
    panic("usertrap: not from user mode");

  // send interrupts and exceptions to kerneltrap(),
  // since we're now in the kernel.
  w_stvec((uint64)kernelvec); // 設定中斷向量為 kernelvec ，這樣才能從 usermode 跳回 kernel mode.

  struct proc *p = myproc(); // 取得目前 process
  
  // save user program counter.
  p->trapframe->epc = r_sepc(); // 儲存程式計數器 sepc
  
  if(r_scause() == 8){ // 如果是系統呼叫
    // system call

    if(p->killed) // 如果行程已經被殺死，則呼叫 exit(-1) 離開
      exit(-1);

    // sepc points to the ecall instruction,
    // but we want to return to the next instruction.
    p->trapframe->epc += 4; // 得儲存 ecall 的下一個指令

    // an interrupt will change sstatus &c registers,
    // so don't enable until done with those registers.
    intr_on(); // 允許裝置中斷

    syscall(); // 執行系統呼叫
  } else if((which_dev = devintr()) != 0){ // 如果是裝置中斷，呼叫 devintr() 處理之。
    // ok
  } else { // 否則為錯誤，設定 p->killed 並結束本行程
    printf("usertrap(): unexpected scause %p pid=%d\n", r_scause(), p->pid);
    printf("            sepc=%p stval=%p\n", r_sepc(), r_stval());
    p->killed = 1;
  }

  if(p->killed)
    exit(-1);

  // give up the CPU if this is a timer interrupt.
  if(which_dev == 2) // 如果是時間中斷，禮讓給其他 process
    yield();

  usertrapret(); // 從 usertrap 返回
}
## usertrap 的第 1 種可能 -- 系統呼叫

對於第 1 種方式的系統呼叫，像是 fork() / exit() ... 等情況，會呼叫對應的 sys_fork() / sys_exit() 等系統函數。

這些系統函數被存在 syscalls[] 這個表格中，於是 usertrap 的 syscall() 指令會呼叫進去，執行對應的 sys_fork() / sys_exit() 等函數。
```html
kernel/syscall.c

static uint64 (*syscalls[])(void) = {
[SYS_fork]    sys_fork,
[SYS_exit]    sys_exit,
[SYS_wait]    sys_wait,
[SYS_pipe]    sys_pipe,
[SYS_read]    sys_read,
[SYS_kill]    sys_kill,
[SYS_exec]    sys_exec,
[SYS_fstat]   sys_fstat,
[SYS_chdir]   sys_chdir,
[SYS_dup]     sys_dup,
[SYS_getpid]  sys_getpid,
[SYS_sbrk]    sys_sbrk,
[SYS_sleep]   sys_sleep,
[SYS_uptime]  sys_uptime,
[SYS_open]    sys_open,
[SYS_write]   sys_write,
[SYS_mknod]   sys_mknod,
[SYS_unlink]  sys_unlink,
[SYS_link]    sys_link,
[SYS_mkdir]   sys_mkdir,
[SYS_close]   sys_close,
};

void
syscall(void) // 系統呼叫
{
  int num;
  struct proc *p = myproc();

  num = p->trapframe->a7; // a7 中放了系統呼叫代號
  if(num > 0 && num < NELEM(syscalls) && syscalls[num]) { // 系統呼叫代號正確
    p->trapframe->a0 = syscalls[num](); // 呼叫該系統呼叫 
  } else { // 系統呼叫代號錯誤
    printf("%d %s: unknown sys call %d\n",
            p->pid, p->name, num);
    p->trapframe->a0 = -1;
  }
}
這些系統呼叫是由 usys.pl 程式產生出來的組合語言：

kernel/usys.pl

#!/usr/bin/perl -w

# Generate usys.S, the stubs for syscalls.

print "# generated by usys.pl - do not edit\n";

print "#include \"kernel/syscall.h\"\n";

sub entry {
    my $name = shift;
    print ".global $name\n";
    print "${name}:\n";
    print " li a7, SYS_${name}\n";
    print " ecall\n";
    print " ret\n";
}
	
entry("fork");
entry("exit");
...
kernel/usys.pl 執行後會產生的 kernel/usys.S 如下：

# generated by usys.pl - do not edit
#include "kernel/syscall.h"
.global fork
fork:
 li a7, SYS_fork
 ecall
 ret
.global exit
exit:
 li a7, SYS_exit
 ecall
 ret
# ...
所以當我們呼叫 fork / exit /.... 等系統呼叫時，會將其編號放入 a7 暫存器中，然後執行 ecall 指令。

ecall 指令會導致軟體中斷 Software Interrupt (trap) 的發生，軟體中斷時會跳到 trampoline.S 的 uservec 組合語言程式：

uservec:# 進入使用者中斷    
	#
        # trap.c sets stvec to point here, so
        # traps from user space start here,
        # in supervisor mode, but with a
        # user page table.
        #
        # sscratch points to where the process's p->trapframe is
        # mapped into user space, at TRAPFRAME.
        #
        # ------------ 以下是儲存 user process 暫存器的程式段落 ------------------
	# swap a0 and sscratch    # 原本 sscratch = p->trapframe, 現在兩者交換 swap(sscratch, a0)
        # so that a0 is TRAPFRAME # 所以現在 a0 = p->trapframe
        csrrw a0, sscratch, a0 

        # save the user registers in TRAPFRAME # 儲存所有 user process 的暫存器到 p->trapframe
        sd ra, 40(a0)
        sd sp, 48(a0)
        sd gp, 56(a0)
        sd tp, 64(a0)
        sd t0, 72(a0) # 連臨時暫存器 t0-t6, 參數暫存器 a0-a7 都必須存起來
        sd t1, 80(a0)
        sd t2, 88(a0)
        sd s0, 96(a0)
        sd s1, 104(a0)
        sd a1, 120(a0)
        sd a2, 128(a0)
        sd a3, 136(a0)
        sd a4, 144(a0)
        sd a5, 152(a0)
        sd a6, 160(a0)
        sd a7, 168(a0)
        sd s2, 176(a0)
        sd s3, 184(a0)
        sd s4, 192(a0)
        sd s5, 200(a0)
        sd s6, 208(a0)
        sd s7, 216(a0)
        sd s8, 224(a0)
        sd s9, 232(a0)
        sd s10, 240(a0)
        sd s11, 248(a0)
        sd t3, 256(a0)
        sd t4, 264(a0)
        sd t5, 272(a0)
        sd t6, 280(a0)

	# save the user a0 in p->trapframe->a0
        csrr t0, sscratch # sscratch 就是剛剛和 a0 交換的，所以就是 p->trapframe
        sd t0, 112(a0)    # 將 p->trapframe 存入 112(p->trapframe)
        # ------- 以下是恢復核心暫存器的處理程式 --------------------
        # restore kernel stack pointer from p->trapframe->kernel_sp
        ld sp, 8(a0)      # 恢復堆疊

        # make tp hold the current hartid, from p->trapframe->kernel_hartid
        ld tp, 32(a0)     # tp = kernel.hartid

        # load the address of usertrap(), p->trapframe->kernel_trap
        ld t0, 16(a0)     # t0 = usertrap

        # restore kernel page table from p->trapframe->kernel_satp
        ld t1, 0(a0)
        csrw satp, t1     # 恢復核心的分頁表
        sfence.vma zero, zero # 清除 TLB 讓緩存失效

        # a0 is no longer valid, since the kernel page
        # table does not specially map p->tf.

        # jump to usertrap(), which does not return
        jr t0             # 跳到 usertrap()
```
由於 uservec 最後呼叫了 jr t0 (t0 是 usertrap)，於是就會跳到 kernel/trap.c 中的 usertrap 函數去。

以上過程就是透過 fork/exit/... 等系統呼叫進入 usertrap 的流程。

## usertrap 的第 2 種可能 -- 裝置中斷

對於第 2 種情況的裝置中斷，usertrap() 會呼叫 devintr() 去處理。

由於 xv6 目前支援的裝置主要是 UART (console, 鍵盤+螢幕) 和 VIRTIO 磁碟，因此 devintr() 中目前只處理這兩種裝置的中斷。
```html
// check if it's an external interrupt or software interrupt,
// and handle it.
// returns 2 if timer interrupt,
// 1 if other device,
// 0 if not recognized.
int
devintr() // 裝置中斷
{
  uint64 scause = r_scause();

  if((scause & 0x8000000000000000L) &&
     (scause & 0xff) == 9){ // 1. 硬體外部中斷
    // this is a supervisor external interrupt, via PLIC.

    // irq indicates which device interrupted.
    int irq = plic_claim();

    if(irq == UART0_IRQ){ // UART 中斷
      uartintr();
    } else if(irq == VIRTIO0_IRQ){ // 磁碟中斷
      virtio_disk_intr();
    } else if(irq){
      printf("unexpected interrupt irq=%d\n", irq);
    }

    // the PLIC allows each device to raise at most one
    // interrupt at a time; tell the PLIC the device is
    // now allowed to interrupt again.
    if(irq)
      plic_complete(irq); // 可以允許再次中斷了。

    return 1;
  } else if(scause == 0x8000000000000001L){ // 2. 時間中斷
    // software interrupt from a machine-mode timer interrupt,
    // forwarded by timervec in kernelvec.S.

    if(cpuid() == 0){
      clockintr();
    }
    
    // acknowledge the software interrupt by clearing
    // the SSIP bit in sip.
    w_sip(r_sip() & ~2); // 註：sip 是 software interrupt-pending

    return 2;
  } else {
    return 0;
  }
}
```
## usertrap 的第 3 種可能 -- 時間中斷

對於第 3 種情況的時間中斷，也會跳入 kerneltrap() 進而呼叫 devintr()，因此 devintr() 中也有時間中斷的 clockintr() 處理程式。
```html
void
clockintr() // 時間中斷
{
  acquire(&tickslock);
  ticks++;
  wakeup(&ticks); // 喚醒等待時間中斷的行程
  release(&tickslock);
}
clockintr() 會呼叫 wakeup(&ticks) 以喚醒那些執行過久被換出的行程，讓他們能再次回到 RUNNABLE 狀態，這樣才有機會再次被排程系統執行。

// Wake up all processes sleeping on chan.
// Must be called without any p->lock.
void
wakeup(void *chan)
{
  struct proc *p;

  for(p = proc; p < &proc[NPROC]; p++) {
    if(p != myproc()){
      acquire(&p->lock);
      if(p->state == SLEEPING && p->chan == chan) {
        p->state = RUNNABLE;
      }
      release(&p->lock);
    }
  }
}
```
而對於那個被時間中斷的行程而言，usertrap() 會呼叫 yield() 讓出控制權
```html
kernel/proc.c

// Give up the CPU for one scheduling round.
void
yield(void)
{
  struct proc *p = myproc();
  acquire(&p->lock);
  p->state = RUNNABLE;
  sched();
  release(&p->lock);
}
yield() 會呼叫 sched() ，進而透過 swtch(&p->context, &mycpu()->context) 交還控制權給核心。

// Switch to scheduler.  Must hold only p->lock
// and have changed proc->state. Saves and restores
// intena because intena is a property of this
// kernel thread, not this CPU. It should
// be proc->intena and proc->noff, but that would
// break in the few places where a lock is held but
// there's no process.
void
sched(void)
{
  int intena;
  struct proc *p = myproc();

  if(!holding(&p->lock))
    panic("sched p->lock");
  if(mycpu()->noff != 1)
    panic("sched locks");
  if(p->state == RUNNING)
    panic("sched running");
  if(intr_get())
    panic("sched interruptible");

  intena = mycpu()->intena;
  swtch(&p->context, &mycpu()->context);
  mycpu()->intena = intena;
}
```
問題是， &mycpu()->context 到底是指誰？他正在做什麼事呢？

答案就是 scheduler()

  scheduler(); // 進入排程系統 (無窮迴圈)
也就是
```html
kernel/proc.c

// Per-CPU process scheduler. // 每個 CPU 都有自己的排程器
// Each CPU calls scheduler() after setting itself up.
// Scheduler never returns.  It loops, doing:
//  - choose a process to run.
//  - swtch to start running that process.
//  - eventually that process transfers control
//    via swtch back to the scheduler.
void
scheduler(void)
{
  struct proc *p;
  struct cpu *c = mycpu(); // 取得本核心的處理器資訊
  
  c->proc = 0;
  for(;;){
    // Avoid deadlock by ensuring that devices can interrupt.
    intr_on();
    // 當回到本排程器時，挑選下一個 RUNNABLE 的行程來執行。
    for(p = proc; p < &proc[NPROC]; p++) {
      acquire(&p->lock);
      if(p->state == RUNNABLE) {
        // Switch to chosen process.  It is the process's job
        // to release its lock and then reacquire it
        // before jumping back to us.
        p->state = RUNNING;
        c->proc = p;
        swtch(&c->context, &p->context); // 切換給該行程執行。

        // Process is done running for now.
        // It should have changed its p->state before coming back.
        c->proc = 0;
      }
      release(&p->lock);
    }
  }
}
```
現在，我們已經說明完了《軟體、硬體，時間等三種中斷》的處理方式。

[https://github.com/riscv2os/riscv2os/wiki/xv6CatRead](https://github.com/riscv2os/riscv2os/wiki/xv6CatRead)

[https://github.com/riscv2os/riscv2os/wiki/xv6Kernel](https://github.com/riscv2os/riscv2os/wiki/xv6Kernel)

[https://github.com/riscv2os/riscv2os/wiki/xv6CatWrite](https://github.com/riscv2os/riscv2os/wiki/xv6CatWrite)

[https://github.com/riscv2os/riscv2os/wiki/xv6](https://github.com/riscv2os/riscv2os/wiki/xv6)
