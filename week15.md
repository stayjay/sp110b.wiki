方法 3: 直接使用 kinmen6.com 上的環境 ssh [guest@kinmen6.com](mailto:guest@kinmen6.com) 密碼 kinmen6110b

riscv

### RISC-V 處理器的架構
RISC-V 處理器內含 32 個整數暫存器 (x0-x31)，若掛上浮點運算單元，則會再多出 32 個浮點暫存器 (f0-f31)。
![失敗](https://github.com/riscv2os/riscv2os/wiki/img/registers.png)


這些暫存器通常有個比較好記的別名 (ABI Name)，例如 x0 的別名為 Zero，因為該暫存器為唯讀，而且數值永遠都是 0。 x1 又稱 ra (return address) ，因為用來儲存返回位址。x2 又稱 sp (stack pointer) ，是堆疊暫存器。

另外有些暫存器的別名是一整群的，例如 t1-t6 (temporaries) 都是臨時變數暫存器。 a0-a7 為參數暫存器 (arguments)，s0-s11 則是 Saved Registers。

還有一個重要暫存器沒有被列入上表，那就是 PC (Program Counter) ， RISC-V 的 PC 不屬於 x0-x31 ，而是一個獨立的暫存器，一般指令無法存取，想要讀取 PC 得用 auipc 這樣的特殊指令。

除了這些基本暫存器之外，RISC-V 還定義一群控制暫存器 CSR (Control Status Registers)，以下是已經固定下來的 CSR 

### RISC-V 指令集
商用的處理器通常定義了很多指令，處理器的設計公司 (像是 Intel, ARM) 會根據需要持續的擴充指令集。

RISC-V 的指令集可區分為很多群，最基礎的是 RV32I 整數指令集，若要納入整數乘除法，可加入 RV32M 指令集。因此若我們用 RV32IM 代表 32 位元含乘除法的指令集 (RV32IM = RV32I + RV32M)，以下是較常見的 RISC-V 指令集。

RV32I：基础整数指令集 (固定不變了)
RV32M：乘法和除法
RV32F：單精度浮点操作（和 RV32D:雙精度浮點操作）
RV32A：原子操作
RV32C：可选的压缩扩展 (對應 32 位元的 RV32G)
RV32B：基本擴展。
RV32V：向量扩展（SIMD）指令
RV64G：RISC-V 的 64 位地址版本。
RV32I 是必備的指令集，其指令與格式如下所式：

![失敗](https://github.com/riscv2os/riscv2os/wiki/img/rv32i1.png)

### RISC-V 指令格式
RISC-V 的指令格式共有六種，如下圖所示：

![失敗](https://github.com/riscv2os/riscv2os/wiki/img/riscv_format32_2.png)

### 壓縮指令集

為了讓 RISC-V 處理器具有商業競爭力，所以指令集支援了壓縮模式 RV32C，其中很多指令都可以被壓縮表達為 16 位元模式，只要最低的兩個位元 aa 不是 11，哪麼就是壓縮的 16 位元指令。

![失敗](https://github.com/riscv2os/riscv2os/wiki/img/riscv_format.png)

### 浮點指令集
浮點指令分為單精度 float (32 位元浮點數) 與雙精度 double (64 位元浮點數) 指令。

以下是單精度浮點指令 RV32F 的格式表。

![失敗](https://github.com/riscv2os/riscv2os/wiki/img/rv32f.png)

### 64 位元指令集
對於 64 位元的架構，其基本指令和 32 位元相同，指令也仍然是 32 位元的架構，但是暫存器卻是 64 位元的。

例如 64 位元的 sub 指令是將兩個 64 位元的暫存器相減(但在 32 位元的處理器中，sub 則是將兩個 32 位元的暫存器相減)。

但是為了仍然可以存取 32 位元的資料，64 位元指令即必須做一些擴充，例如加入 Word 的觀念代表 32 位元的內容。

![失敗](https://github.com/riscv2os/riscv2os/wiki/img/rv64isa.png)

### 假指令
由於 RISC-V 的指令集相當精簡，因此其他處理器上具備的指令，在 RISC-V 不見得有對應的指令。

不過我們可以透過某些技巧，創造出對應的《假指令》，讓 RISC-V 的組合語言裡也能寫出這些指令。

![失敗](https://github.com/riscv2os/riscv2os/wiki/img/pseudo1.png)

結語
RISC-V 處理器是開放原始碼的精簡指令集架構，以下是其規格手冊中的一段話，說明了為何要設計這個處理器架構的原因。

* 28.1 “Why Develop a new ISA?” Rationale from Berkeley Group
* Commercial ISAs are proprietary
* Commercial ISAs are only popular in certain market domains
* Commercial ISAs come and go
* Popular commercial ISAs are complex
* Commercial ISAs alone are not enough to bring up applications
* Popular commercial ISAs were not designed for extensibility
* A modified commercial ISA is a new ISA

參考資料

[https://github.com/riscv2os/riscv2os/wiki/riscvOverview#%E7%B5%90%E8%AA%9E](https://github.com/riscv2os/riscv2os/wiki/riscvOverview#%E7%B5%90%E8%AA%9E)

