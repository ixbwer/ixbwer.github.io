从低端的 8 位单片机，到 Cortex-M 0、M 33，再到手机 Cortex-A、PC 的 Intel/AMD CPU，原子性的实现机制可以归纳为 **5 大类**。

随着 CPU 架构越来越复杂，硬件需要处理的竞争范围也从单核中断扩展到多核、总线、Cache 一致性等多个层面。

# 一、不同等级 CPU 的原子性实现方式

| CPU 类型 | 典型芯片 | 原子性实现机制 | 主要依赖硬件 |
|---|---|---|---|
| 8 位 MCU | 8051、AVR | 单指令操作、关闭中断 | 中断控制器 |
| 16 位 MCU | MSP 430 | 自然宽度访问、关闭中断 | CPU、中断控制器 |
| Cortex-M 0 | STM 32 F 0 | 对齐读写、关闭中断 | PRIMASK |
| Cortex-M 0+ 单核 | STM 32 G 0 | 对齐读写、关闭中断 | PRIMASK |
| Cortex-M 0+ 双核 | RP 2040 | 硬件自旋锁 | SIO |
| Cortex-M 3 | STM 32 F 1 | LDREX / STREX | 独占监视器 |
| Cortex-M 4 | STM 32 F 4 | LDREX / STREX | 独占监视器 |
| Cortex-M 7 | STM 32 H 7 | 独占访问、硬件信号量等 | 独占监视器、HSEM（部分型号） |
| Cortex-M 33 双核 | RP 2350 | LDREX / STREX 系列 | 本地及全局独占监视器 |
| RISC-V（支持 A 扩展） | Hazard 3 等 | LR/SC、AMO | 独占监视器、原子操作单元 |
| Cortex-A（ARMv 8-A） | 手机、嵌入式 Linux SoC | LDXR / STXR | 独占监视器、Cache 一致性系统 |
| Cortex-A（支持 LSE） | 新型手机、服务器 SoC | LDADD、CAS、SWP | 原子操作单元、一致性互连 |
| x 86-64 | Intel、AMD | LOCK ADD、LOCK CMPXCHG | Cache 一致性协议、必要时总线锁 |

这里按典型实现分类，具体能力还取决于芯片厂商的总线设计、内存属性和架构扩展。

---

# 二、第一类：通过关闭中断保证原子性

**典型 CPU：8051、AVR、Cortex-M 0、Cortex-M 0+ 单核**

## 2.1 为什么需要关闭中断

假设执行以下 C 语言代码。

```c
count++;
```

实际可能生成三条汇编指令。

```asm
LDR  R0, [R1]    ; 从内存读取count
ADDS R0, #1      ; 寄存器中的数据加1
STR  R0, [R1]    ; 将结果写回内存
```

虽然 C 语言中只有一行代码，但是 CPU 实际上需要完成三个步骤。

| 步骤 | 操作 | 硬件位置 |
|---|---|---|
| 1 | Read，读取 | SRAM → CPU 寄存器 |
| 2 | Modify，修改 | CPU 内部 ALU |
| 3 | Write，写回 | CPU 寄存器 → SRAM |

这种操作称为 Read-Modify-Write（RMW），即读改写操作。

如果主程序和中断同时操作这个变量，就可能产生竞争。

## 2.2 不关闭中断

假设初始值为：

```c
count = 100;
```

主程序和中断程序分别执行一次 `count++`。

| 时刻 | 主程序 | 中断程序 | count |
|---|---|---|---:|
| T 1 | 读取 100 | | 100 |
| T 2 | 加一得到 101 | | 100 |
| T 3 | 被中断 | 读取 100 | 100 |
| T 4 | | 加一得到 101 | 100 |
| T 5 | | 写回 101 | 101 |
| T 6 | 写回 101 | | 101 |

期望结果：

```c
count = 102;
```

实际可能得到：

```c
count = 101;
```

最终少加了一次，出现了数据更新丢失的问题。

## 2.3 关闭中断

以 Cortex-M 0 为例，可以通过 CMSIS 提供的接口实现临界区保护。

```c
uint32_t save = __get_PRIMASK();

__disable_irq();

count++;

__set_PRIMASK(save);
```

对应 Cortex-M 汇编逻辑如下。

```asm
MRS   R2, PRIMASK    ; 保存原来的中断状态
CPSID i              ; 关闭可屏蔽中断

LDR   R0, [R1]
ADDS  R0, #1
STR   R0, [R1]

MSR   PRIMASK, R2    ; 恢复原来的中断状态
```

执行流程如下。

```mermaid
flowchart TD
    A["保存 PRIMASK"] --> B["关闭可屏蔽中断"]
    B --> C["LDR 读取 count"]
    C --> D["ADD 数据加一"]
    D --> E["STR 写回 count"]
    E --> F["恢复 PRIMASK"]
    F --> G["允许正常响应中断"]

    style B fill:#fee2e2,color:#111
    style C fill:#dbeafe,color:#111
    style D fill:#fef3c7,color:#111
    style E fill:#dcfce7,color:#111
    style F fill:#fee2e2,color:#111
```

原理是让可能发生竞争的中断程序暂时无法执行。

## 2.4 关闭中断的能力范围

| 特性 | 是否支持 |
|---|---|
| 防止本核普通中断抢占 | ✅ |
| 防止其他 CPU 修改变量 | ❌ |
| 防止 DMA 修改变量 | ❌ |
| 防止 NMI 抢占 | ❌ |
| 影响中断实时性 | ✅ |
| 需要额外的硬件锁 | ❌ |

这是单核 MCU 中最常见的临界区实现方式。

## 2.5 自然对齐访问的原子性

对于 Cortex-M 0/M 0+，满足架构要求的单次自然对齐访问具有单拷贝原子性。

| 数据类型 | 访问地址要求 | 单次访问是否具备原子性 |
|---|---|---|
| uint 8_t | 任意有效地址 | ✅ |
| uint 16_t | 2 字节对齐 | ✅ |
| uint 32_t | 4 字节对齐 | ✅ |
| uint 64_t | 8 字节对齐 | ❌ 不保证 |
| count++ | 涉及读改写 | ❌ 不保证 |
| count |= 0 x 01 | 涉及读改写 | ❌ 不保证 |

例如：

```c
uint32_t count;

count = 100;
```

如果生成一条自然对齐的 STR 指令，通常可以保证单次写入不会被拆分成多个可观察的部分。

但是：

```c
count++;
```

涉及多条指令，需要额外的原子性保护。

需要注意，硬件单次访问的原子性不能直接替代 C/C++ 语言层面的并发同步要求。

---

# 三、第二类：通过专用硬件锁保证原子性

**典型芯片：RP 2040、部分双核 STM 32 H 7**

当 CPU 数量增加到两个时，关闭当前 CPU 的中断已经无法保证跨核互斥。

因此芯片厂商可以提供独立的硬件互斥模块。

| 芯片 | 硬件模块 | 作用 |
|---|---|---|
| RP 2040 | SIO Hardware Spinlock | 双核硬件自旋锁 |
| STM 32 H 745/H 747 | HSEM | 硬件信号量 |

## 3.1 硬件结构

```mermaid
flowchart TD
    A["CPU0"] --> C["硬件锁仲裁单元"]
    B["CPU1"] --> C
    C --> D{"锁是否空闲"}
    D -->|是| E["原子占用锁"]
    D -->|否| F["获取失败"]
    E --> G["访问共享 SRAM"]
    G --> H["释放锁"]
    F --> C

    style C fill:#fef3c7,color:#111
    style E fill:#dcfce7,color:#111
    style F fill:#fee2e2,color:#111
```

以 RP 2040 为例，读取 SIO 自旋锁寄存器时，硬件自动完成检查和占用操作。

两个 CPU 同时申请同一把空闲锁时，只有一个能够成功。

## 3.2 RP 2040 硬件自旋锁寄存器

RP 2040 的 SIO 模块提供了 32 个硬件自旋锁。

| 寄存器 | 地址 | 锁编号 |
|---|---|---:|
| SPINLOCK 0 | 0 xD 0000100 | 0 |
| SPINLOCK 1 | 0 xD 0000104 | 1 |
| SPINLOCK 2 | 0 xD 0000108 | 2 |
| ... | ... | ... |
| SPINLOCK 9 | 0 xD 0000124 | 9 |
| ... | ... | ... |
| SPINLOCK 31 | 0 xD 000017 C | 31 |

这些寄存器具有特殊的硬件读写行为。

| CPU 操作 | 当前锁状态 | 返回结果 | 操作后的锁状态 |
| ------ | ----- | ---- | ------- |
| 读取寄存器  | 空闲    | 非零   | 成功占用    |
| 读取寄存器  | 已占用   | 0    | 保持占用    |
| 写入任意值  | 已占用   | —    | 释放锁     |

硬件将检查锁状态和占用锁合并成一个不可分割的操作。

## 3.3 两个 CPU 同时申请硬件锁

假设 CPU 0 和 CPU 1 同时执行 `count++`。

| 时刻 | CPU 0 | CPU 1 | 锁状态 | count |
|---|---|---|---|---:|
| T 1 | 申请锁 | 申请锁 | 空闲 | 100 |
| T 2 | 🟢 获得锁 | 🔴 获取失败 | CPU 0 占用 | 100 |
| T 3 | 读取 count | 等待 | CPU 0 占用 | 100 |
| T 4 | count + 1 | 等待 | CPU 0 占用 | 100 |
| T 5 | 写回 count | 等待 | CPU 0 占用 | 101 |
| T 6 | 释放锁 | | 空闲 | 101 |
| T 7 | | 🟢 获得锁 | CPU 1 占用 | 101 |
| T 8 | | 读取并加一 | CPU 1 占用 | 101 |
| T 9 | | 写回 count | CPU 1 占用 | 102 |
| T 10 | | 释放锁 | 空闲 | 102 |

最终结果为：

```c
count = 102;
```

所有访问共享变量的执行者都必须遵守相同的锁协议。

## 3.4 Pico SDK 实际源码

Pico SDK 中使用硬件自旋锁实现部分 C 语言原子操作。

源码：

- [pico_atomic/atomic.c](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/pico_atomic/atomic.c#L14-L20)
- [原子读改写操作实现](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/pico_atomic/atomic.c#L166-L191)
- [spin_lock.h](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync_spin_lock/include/hardware/sync/spin_lock.h#L258-L335)

简化后的原子加法实现如下。

```c
uint32_t save = atomic_lock(ptr);

uint32_t old = *ptr;

*ptr = old + 1;

atomic_unlock(ptr, save);
```

继续展开内部实现：

```c
// 保存并关闭当前CPU的中断
uint32_t save = save_and_disable_interrupts();

// 获取硬件自旋锁
while (!*lock)
{
    tight_loop_contents();
}

// 获取屏障
__dmb();

// 访问共享数据
uint32_t old = *ptr;
*ptr = old + 1;

// 释放屏障
__dmb();

// 释放硬件锁
*lock = 0;

// 恢复当前CPU的中断状态
restore_interrupts_from_disabled(save);
```

## 3.5 各个硬件机制的作用

| 机制 | 作用 |
|---|---|
| PRIMASK | 防止当前 CPU 被可屏蔽中断抢占 |
| SIO 硬件自旋锁 | 保证两个 CPU 不会同时进入临界区 |
| DMB | 保证锁内外的内存访问顺序 |
| SRAM | 存放实际共享数据 |

**原子性的基础由专用硬件锁提供，软件通过加锁和解锁保护共享资源。**

---

# 四、第三类：通过独占访问监视器保证原子性

**典型 CPU：Cortex-M 3、M 4、M 7、M 33、Cortex-A**

从 Cortex-M 3 开始，ARM Cortex-M 系列中的部分内核提供了独占访问指令。

## 4.1 独占访问指令

| 指令 | 英文 | 作用 |
|---|---|---|
| LDR | Load Register | 普通读取 |
| STR | Store Register | 普通写入 |
| LDREX | Load Register Exclusive | 独占读取，建立独占访问标记 |
| STREX | Store Register Exclusive | 尝试独占写入 |
| CLREX | Clear Exclusive | 清除本核独占访问标记 |

使用独占访问指令实现原子加一。

```asm
retry:
    LDREX R0, [R1]
    ADDS  R0, #1
    STREX R2, R0, [R1]
    CMP   R2, #0
    BNE   retry
```

其中 STREX 比普通 STR 多了一个返回结果寄存器。

| R 2 返回值 | 写入结果 | SRAM 是否更新 |
|---|---|---|
| 0 | 🟢 成功 | 是 |
| 1 | 🔴 失败 | 否 |

这里假设访问的是正确配置且支持独占访问的内存区域。

## 4.2 硬件结构

独占访问机制涉及两种监视器。

| 硬件模块 | 英文 | 所在位置 | 作用 |
|---|---|---|---|
| 本地独占监视器 | Local Exclusive Monitor | CPU 内核内部 | 记录本核独占访问状态 |
| 全局独占监视器 | Global Exclusive Monitor | SoC 总线或一致性系统 | 检测多个处理单元之间的访问冲突 |

```mermaid
flowchart TD
    A["CPU0"] --> B["Local Monitor 0"]
    C["CPU1"] --> D["Local Monitor 1"]
    B --> E["Global Exclusive Monitor"]
    D --> E
    F["DMA"] --> E
    E --> G["共享 SRAM"]

    style B fill:#dbeafe,color:#111
    style D fill:#dbeafe,color:#111
    style E fill:#fef3c7,color:#111
    style G fill:#dcfce7,color:#111
```

两个 CPU 可以同时读取数据，写入时由硬件判断是否发生竞争。

## 4.3 两个 CPU 同时执行原子加法

假设共享变量：

```c
uint32_t count = 100;
```

存储地址为：

```c
0x20000000
```

CPU 0 和 CPU 1 分别执行：

```asm
retry:
    LDREX R0, [R1]      ; 独占读取：读取内存数据，同时由硬件独占监视器建立访问标记，其他 CPU 仍然可以访问该地址。
    ADDS  R0, #1        ; 加1
    STREX R2, R0, [R1]  ; 独占写入：检查独占标记是否有效。如果有效，则向R1指向的地址写入R0的数据并返回 0到R2；如果失效，则取消写入并返回 1到R2。
    CMP   R2, #0        ; 判断是否成功
    BNE   retry         ; 失败则重新执行
```

完整的逻辑执行时序如下。

| 时刻 | CPU 0 | CPU 1 | CPU 0 全局标记 | CPU 1 全局标记 | SRAM |
|---|---|---|---|---|---:|
| T 0 | | | ⚪ | ⚪ | 100 |
| T 1 | LDREX → 100 | | 🟢 | ⚪ | 100 |
| T 2 | | LDREX → 100 | 🟢 | 🟢 | 100 |
| T 3 | ADD → 101 | ADD → 101 | 🟢 | 🟢 | 100 |
| T 4 | STREX 成功 | | ⚪ | 🔴 | 101 |
| T 5 | | STREX 失败 | ⚪ | ⚪ | 101 |
| T 6 | | BNE retry | ⚪ | ⚪ | 101 |
| T 7 | | LDREX → 101 | ⚪ | 🟢 | 101 |
| T 8 | | ADD → 102 | ⚪ | 🟢 | 101 |
| T 9 | | STREX 成功 | ⚪ | ⚪ | 102 |

最终结果：

```c
count = 102;
```

以上时序按照逻辑执行顺序表示，不代表每条指令实际占用一个时钟周期。

## 4.4 独占写入的硬件判断过程

```mermaid
flowchart TD
    A["执行 LDREX"] --> B["读取共享数据"]
    B --> C["建立独占访问标记"]
    C --> D["CPU 内部执行计算"]
    D --> E["执行 STREX"]
    E --> F{"独占访问标记是否仍然有效"}
    F -->|有效| G["允许写入 SRAM"]
    F -->|失效| H["取消写入 SRAM"]
    G --> I["返回 0"]
    H --> J["返回 1"]
    J --> A
    I --> K["原子操作完成"]

    style C fill:#dbeafe,color:#111
    style F fill:#fef3c7,color:#111
    style G fill:#dcfce7,color:#111
    style H fill:#fee2e2,color:#111
    style K fill:#dcfce7,color:#111
```

CPU 0 和 CPU 1 在执行 LDREX 后，可以同时拥有有效的独占访问标记。

当其中一个 CPU 成功修改对应内存区域时，另一个 CPU 的全局独占访问标记会失效。

失效的 CPU 执行 STREX 时，由硬件取消写入，并要求软件重新尝试。

整个过程无需一直锁住系统总线。

## 4.5 独占监控粒度

以 RP 2350 为例，其全局独占监控粒度为 16 字节。

假设 SRAM 中存在以下变量。

| 地址 | 变量 | 大小 | 所属监控区域 |
|---|---|---:|---|
| 0 x 20000000 | A | 4 Byte | 区域 0 |
| 0 x 20000004 | B | 4 Byte | 区域 0 |
| 0 x 20000008 | C | 4 Byte | 区域 0 |
| 0 x 2000000 C | D | 4 Byte | 区域 0 |
| 0 x 20000010 | E | 4 Byte | 区域 1 |

如果 CPU 0 正在对 A 执行独占访问，CPU 1 的操作可能产生以下影响。

| CPU 0 操作 | CPU 1 操作 | CPU 0 随后的 STREX |
|---|---|---|
| LDREX A | LDR A | 🟢 可以成功 |
| LDREX A | LDREX A | 🟢 可以成功 |
| LDREX A | STR A | 🔴 失败 |
| LDREX A | STR B | 🔴 失败 |
| LDREX A | STR C | 🔴 失败 |
| LDREX A | STR D | 🔴 失败 |
| LDREX A | STR E | 🟢 可以成功 |
| LDREX A | 将 A 写回相同的值 | 🔴 失败 |

以上假设没有其他干扰。

因此，两个 CPU 即使操作不同变量，只要变量位于同一个独占监控区域，也可能导致独占写入失败。

这种情况可能增加重试次数，影响性能。

不同 CPU 和 SoC 的独占监控粒度可能不同。

## 4.6 发生中断时的处理

对于 Cortex-M 33，异常发生时会清除本核的独占访问标记。

| 时刻 | 主程序 | 中断程序 | 本地独占标记 |
|---|---|---|---|
| T 1 | LDREX | | 🟢 有效 |
| T 2 | ADD | | 🟢 有效 |
| T 3 | 被中断 | 进入中断 | 🔴 清除 |
| T 4 | | 执行 ISR | ⚪ 无效 |
| T 5 | | 中断返回 | ⚪ 无效 |
| T 6 | STREX 失败 | | ⚪ 无效 |
| T 7 | 重新执行 LDREX | | 🟢 有效 |

即使中断服务函数没有修改这个变量，STREX 也可能失败。

因此必须检查 STREX 的返回值，并设计重试机制。

## 4.7 Pico SDK 实际源码

RP 2350 Cortex-M 33 的软件自旋锁使用独占访问机制实现。

源码：

[Pico SDK spin_lock.h 第112～131行](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync_spin_lock/include/hardware/sync/spin_lock.h#L112-L131)

简化后的汇编逻辑如下。

```asm
1:
    LDAEXB R1, [R2]
    MOVS   R0, #1
    CMP    R1, #0
    BNE    1b

    STREXB R1, R0, [R2]
    CMP    R1, #0
    BNE    1b

    DMB
```

这里有两次失败判断。

| 指令 | 判断内容 | 失败原因 |
|---|---|---|
| 第一次 CMP + BNE | 锁变量是否为 0 | 其他 CPU 已经占用锁 |
| 第二次 CMP + BNE | STREXB 是否成功 | 抢锁过程中发生竞争或独占标记失效 |

LDAEXB 是带 Acquire 语义的字节独占读取指令。

## 4.8 与硬件自旋锁的区别

| 对比项目 | SIO 硬件自旋锁 | LDREX/STREX |
|---|---|---|
| 竞争检测时机 | 获取锁时 | 尝试独占写入时 |
| 是否需要专用锁寄存器 | 需要 | 不需要 |
| 能否直接操作共享变量 | 需要锁保护 | 可以 |
| 两个 CPU 能否同时读到锁空闲 | 否 | 可以 |
| 冲突处理 | 等待获取锁 | 重试读改写 |
| 原子性来源 | 硬件锁仲裁 | 独占访问监视器 |

跨核使用 LDREX/STREX 还要求共享内存系统支持对应的全局独占访问机制。

---

# 五、第四类：通过专用原子读改写指令保证原子性

**典型 CPU：支持 LSE 的 ARMv 8.1-A 及后续处理器、支持相应扩展的 RISC-V**

传统 LDREX/STREX 需要软件编写循环进行重试。

更高级的指令集直接提供原子读改写指令。

## 5.1 ARM LSE 原子指令

LSE 全称 Large System Extensions。

| 指令 | 作用 |
|---|---|
| LDADD | 原子加法 |
| LDCLR | 原子清除指定 bit |
| LDSET | 原子设置指定 bit |
| LDEOR | 原子异或 |
| CAS | 原子比较交换 |
| SWP | 原子交换 |

例如实现原子加一。

### 传统 ARMv 8-A

```asm
retry:
    LDXR  W0, [X1]
    ADD   W0, W0, #1
    STXR  W2, W0, [X1]
    CBNZ  W2, retry
```

### 支持 LSE 后

```asm
MOV   W0, #1
LDADD W0, W2, [X1]
```

其中 LDADD 一条指令就表达了完整的原子读改写操作。

| 对比项目 | LDXR/STXR | LDADD |
|---|---|---|
| 是否需要显式读取 | 需要 | 指令内部处理 |
| 是否需要显式计算 | 需要 | 指令内部处理 |
| 是否需要检查写入结果 | 需要 | 不需要 |
| 是否需要软件重试循环 | 需要 | 不需要 |
| 竞争处理 | 软件重试 | 硬件处理 |

## 5.2 RISC-V 原子指令

RISC-V 的 A 扩展提供了 LR/SC 和 AMO 两类原子访问机制。

| RISC-V 指令 | ARM 对应机制 | 功能 |
|---|---|---|
| LR. W | LDREX | 保留读取 |
| SC. W | STREX | 条件写入 |
| AMOADD. W | LDADD | 原子加法 |
| AMOSWAP. W | SWP | 原子交换 |
| AMOOR. W | LDSET | 原子按位或 |
| AMOXOR. W | LDEOR | 原子异或 |

例如：

```asm
li       t0, 1
amoadd.w t1, t0, (a0)
```

## 5.3 硬件如何处理原子读改写

```mermaid
flowchart TD
    A["CPU0 请求原子加一"] --> C["原子操作处理逻辑"]
    B["CPU1 请求原子加一"] --> C
    C --> D["确定冲突操作的执行顺序"]
    D --> E["第一次原子更新 100 → 101"]
    E --> F["第二次原子更新 101 → 102"]
    F --> G["最终结果 102"]

    style C fill:#fef3c7,color:#111
    style G fill:#dcfce7,color:#111
```

假设 CPU 0 和 CPU 1 同时执行原子加法。

| 时刻 | CPU 0 | CPU 1 | 共享变量 |
|---|---|---|---:|
| T 1 | 请求原子加一 | 请求原子加一 | 100 |
| T 2 | 硬件处理第一次更新 | 等待或内部重试 | 101 |
| T 3 | 操作完成 | 硬件处理第二次更新 | 102 |
| T 4 | | 操作完成 | 102 |

具体实现可能在 CPU 内核、Cache 控制器或一致性互连中完成。

还有一个值得注意的细节，RP 2350 的 Hazard 3 内核虽然提供 AMO 指令，但其内部仍然通过独占读写和硬件自动重试实现。

因此：

**一条原子指令并不意味着硬件内部只执行一个操作或者只需要一个时钟周期。**

---

# 六、第五类：通过 Cache 一致性机制配合原子指令保证原子性

**典型 CPU：Intel、AMD、高性能 Cortex-A、服务器 CPU**

到了高性能多核 CPU，硬件结构更加复杂。

每个 CPU 都可能有自己的私有 Cache。

## 6.1 多核 CPU Cache 结构

```mermaid
flowchart TD
    A["CPU0"] --> B["L1 / L2 Cache"]
    C["CPU1"] --> D["L1 / L2 Cache"]
    E["CPU2"] --> F["L1 / L2 Cache"]
    G["CPU3"] --> H["L1 / L2 Cache"]

    B --> I["Cache 一致性互连"]
    D --> I
    F --> I
    H --> I

    I --> J["共享末级 Cache"]
    J --> K["DRAM"]

    style I fill:#fef3c7,color:#111
    style J fill:#dcfce7,color:#111
```

此时，同一个内存地址的数据可能同时存在于多个 CPU 的 Cache 中。

假设：

```c
count = 100;
```

| 存储位置 | 数据 |
|---|---:|
| CPU 0 Cache | 100 |
| CPU 1 Cache | 100 |
| CPU 2 Cache | 100 |
| DRAM | 100 |

如何保证多个 CPU 同时执行原子加法时不会发生覆盖？

这里就涉及 Cache 一致性协议。

## 6.2 MESI 一致性协议

MESI 是一种经典的 Cache 一致性协议。

| 状态 | 英文 | 含义 |
|---|---|---|
| M | Modified | 已修改，本核持有最新数据 |
| E | Exclusive | 独占且未修改 |
| S | Shared | 多个 Cache 共享 |
| I | Invalid | 当前 Cache 行无效 |

现代处理器还可能使用 MESIF、MOESI 等扩展协议。

### 各状态的访问权限

| 状态 | 本核可读 | 本核可直接写 | 其他核可持有有效副本 | 数据与下级内存一致 |
|---|---|---|---|---|
| M | ✅ | ✅ | ❌ | 不保证 |
| E | ✅ | ✅ | ❌ | ✅ |
| S | ✅ | ❌ | ✅ | ✅ |
| I | ❌ | ❌ | 可能 | — |

这里按照经典 MESI 协议进行简化描述。

## 6.3 x 86 的 LOCK 指令

```asm
LOCK ADD DWORD PTR [RAX], 1
```

假设 CPU 0 和 CPU 1 都执行这条指令。

以一种典型的 Cache 一致性实现为例：

| 时刻 | CPU 0 Cache | CPU 1 Cache | 操作 |
|---|---|---|---|
| T 1 | 100（S） | 100（S） | 两个 CPU 共享数据 |
| T 2 | 100（M） | 无效（I） | CPU 0 获得写权限 |
| T 3 | 101（M） | 无效（I） | CPU 0 完成原子加一 |
| T 4 | 无效（I） | 101（M） | CPU 1 获得最新数据及写权限 |
| T 5 | 无效（I） | 102（M） | CPU 1 完成原子加一 |

最终结果为 102。

```mermaid
flowchart TD
    A["CPU0 和 CPU1 共享 Cache Line"]
    A --> B["CPU0 请求独占写权限"]
    B --> C["CPU1 Cache Line 失效"]
    C --> D["CPU0 原子更新 100 → 101"]
    D --> E["CPU1 请求独占写权限"]
    E --> F["CPU1 获得最新数据 101"]
    F --> G["CPU0 Cache Line 失效"]
    G --> H["CPU1 原子更新 101 → 102"]

    style B fill:#dbeafe,color:#111
    style C fill:#fee2e2,color:#111
    style D fill:#dcfce7,color:#111
    style E fill:#dbeafe,color:#111
    style G fill:#fee2e2,color:#111
    style H fill:#dcfce7,color:#111
```

对于正常可缓存且位于同一 Cache Line 内的操作，现代 x 86 通常通过 Cache 一致性机制完成锁定操作，无需锁住整条外部总线。

特殊的不可缓存或跨 Cache Line 操作可能涉及总线锁等其他处理。

## 6.4 Cache 一致性是否能够直接保证原子性

Cache 一致性协议本身不能保证普通 `count++` 的原子性。

| 操作 | Cache 一致性 | 读改写原子性 |
|---|---|---|
| 普通 ADD [addr], 1 | ✅ | ❌ |
| LOCK ADD [addr], 1 | ✅ | ✅ |
| LOCK CMPXCHG | ✅ | ✅ |

即使两个 CPU 的 Cache 完全一致，普通读改写操作仍然可能出现以下情况。

| 时刻 | CPU 0 | CPU 1 | 共享数据 |
|---|---|---|---:|
| T 1 | 读取 100 | | 100 |
| T 2 | | 读取 100 | 100 |
| T 3 | 加一得到 101 | | 100 |
| T 4 | | 加一得到 101 | 100 |
| T 5 | 写回 101 | | 101 |
| T 6 | | 写回 101 | 101 |

一致性协议负责协调各个 Cache 对数据的访问和修改权限，原子指令进一步保证整个读改写过程不可被其他冲突操作插入。

## 6.5 总线锁与 Cache 锁对比

| 对比项目 | 总线锁 Bus Lock | Cache 协调的原子操作 |
|---|---|---|
| 控制范围 | 更大范围的总线访问 | 相关 Cache Line |
| 对其他 CPU 的影响 | 较大 | 通常较小 |
| 对无关地址访问的影响 | 可能产生阻塞 | 通常可继续执行 |
| 执行效率 | 相对较低 | 相对较高 |
| 典型应用 | 特殊的不可缓存访问 | 正常可缓存内存的原子操作 |

---

# 七、从低端到高端的实现机制总结

## 7.1 原子性实现方式对比

| 对比项目 | 关闭中断 | 硬件自旋锁 | 独占访问 | 原子指令 | 原子指令 + Cache 一致性 |
|---|---|---|---|---|---|
| 典型平台 | M 0 | RP 2040 | M 3/M 4/M 33 | ARM LSE、RISC-V | Intel、AMD、Cortex-A |
| 核心机制 | 禁止抢占 | 硬件互斥 | 检测写入冲突 | 原子读改写 | 协调缓存权限及原子更新 |
| 支持跨核原子性 | ❌ | ✅ | 取决于系统支持 | ✅ | ✅ |
| 软件是否需要重试 | 否 | 通常需要 | 通常需要 | 原子加法通常不需要 | 原子加法通常不需要 |
| 是否需要专用锁寄存器 | 否 | 是 | 否 | 否 | 否 |
| 是否影响中断响应 | 是 | 取决于实现 | 一般不需要关中断 | 一般不需要关中断 | 一般不需要关中断 |

## 7.2 原子性实现机制分类图

```mermaid
flowchart TD
    A["CPU 原子性实现机制"]

    A --> B["禁止抢占"]
    A --> C["硬件互斥"]
    A --> D["独占访问"]
    A --> E["原子读改写指令"]

    B --> B1["PRIMASK / 关闭中断"]
    B1 --> B2["8051 / AVR / Cortex-M0"]

    C --> C1["SIO / HSEM"]
    C1 --> C2["RP2040 / 双核 STM32H7"]

    D --> D1["LDREX / STREX"]
    D1 --> D2["Cortex-M3 / M4 / M33"]

    E --> E1["ARM LSE / RISC-V AMO"]
    E --> E2["x86 LOCK"]

    E1 --> F["多核 Cache 一致性系统"]
    E2 --> F

    style A fill:#dbeafe,color:#111
    style B fill:#fee2e2,color:#111
    style C fill:#fef3c7,color:#111
    style D fill:#dcfce7,color:#111
    style E fill:#ede9fe,color:#111
    style F fill:#cffafe,color:#111
```

上述机制可以组合使用。例如，多核 Cortex-A 可以同时具备独占访问指令、专用原子指令和 Cache 一致性系统。

## 7.3 ARM Cortex-M 系列能力对比

| ARM 内核 | PRIMASK | BASEPRI | LDREX/STREX | DMB | DSB | ISB |
|---|---|---|---|---|---|---|
| Cortex-M 0 | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Cortex-M 0+ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Cortex-M 3 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cortex-M 4 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cortex-M 7 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cortex-M 23 | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Cortex-M 33 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

需要注意，CPU 内核支持 LDREX/STREX 并不意味着芯片所有内存区域都支持跨核独占访问。

还需要确认以下条件。

- 芯片是否实现全局独占监视器。
- 目标内存区域是否支持独占访问。
- 目标内存的共享属性是否配置正确。
- Cache 是否具有硬件一致性。
- DMA 是否参与独占访问监控。

---

# 八、原子性和 DMB、DSB、ISB 的关系

结合流水线和内存屏障，可以将 CPU 的同步问题归纳成以下几类。

| 要解决的问题 | 专业术语 | 对应硬件机制 |
|---|---|---|
| 防止读改写过程中发生竞争 | 原子性 Atomicity | SIO、LDREX/STREX、AMO、LOCK |
| 保证多个内存访问的先后关系 | 有序性 Ordering | DMB、Acquire、Release |
| 保证之前的内存访问完成 | 完成性 Completion | DSB |
| 保证多个 Cache 中的数据协调一致 | 缓存一致性 Coherency | MESI、MOESI 等 |
| 保证后续指令使用更新后的执行环境 | 指令同步 Instruction Synchronization | ISB |

## 8.1 各种机制能力对比

| 硬件机制 | 保证读改写原子性 | 保证数据访问顺序 | 等待之前访问完成 | 刷新指令流水线 |
|---|---|---|---|---|
| NOP | ❌ | ❌ | ❌ | ❌ |
| volatile | ❌ | ❌ | ❌ | ❌ |
| DMB | ❌ | ✅ | 不保证后续所有指令都等待 | ❌ |
| DSB | ❌ | ✅ | ✅ | ❌ |
| ISB | ❌ | ❌ | ❌ | ✅ |
| PRIMASK | 仅针对本核可屏蔽中断 | ❌ | ❌ | ❌ |
| SIO 硬件锁 | 保证抢锁原子性 | 需配合屏障 | ❌ | ❌ |
| LDREX/STREX | 成功的独占访问序列可以 | 需按需求配合屏障 | ❌ | ❌ |
| Acquire/Release 原子操作 | ✅ | ✅，具有方向性 | 不等同于 DSB | ❌ |

## 8.2 为什么加了 DMB 仍然不能保证原子性

例如：

```c
__DMB();

count++;

__DMB();
```

可能生成以下汇编。

```asm
DMB

LDR  R0, [R1]
ADDS R0, #1
STR  R0, [R1]

DMB
```

两个 CPU 仍然可能同时执行中间的三条指令。

| 时刻 | CPU 0 | CPU 1 | SRAM |
|---|---|---|---:|
| T 1 | DMB | DMB | 100 |
| T 2 | LDR → 100 | LDR → 100 | 100 |
| T 3 | ADD → 101 | ADD → 101 | 100 |
| T 4 | STR → 101 | | 101 |
| T 5 | | STR → 101 | 101 |
| T 6 | DMB | DMB | 101 |

即使将 DMB 替换成 DSB，也不能解决这个问题。

在 C/C++ 语言层面，未同步地并发修改普通共享变量还可能构成数据竞争，导致未定义行为。

**内存屏障负责内存访问的排序和同步，原子操作负责解决竞争过程中不可分割的更新问题。**

## 8.3 为什么硬件锁还需要配合 DMB

典型自旋锁实现如下。

```c
获取硬件锁();

__DMB();

修改共享数据();

__DMB();

释放硬件锁();
```

| 步骤 | 作用 |
|---|---|
| 获取硬件锁 | 防止多个 CPU 同时进入临界区 |
| 第一个 DMB | 保证获取锁之后的访问顺序 |
| 修改共享数据 | 执行受保护操作 |
| 第二个 DMB | 保证共享数据更新排在释放锁之前 |
| 释放硬件锁 | 允许其他 CPU 进入临界区 |

完整执行过程如下。

```mermaid
flowchart TD
    A["CPU0 获取硬件锁"] --> B["DMB 获取屏障"]
    B --> C["CPU0 修改共享数据"]
    C --> D["DMB 释放屏障"]
    D --> E["CPU0 释放硬件锁"]
    E --> F["CPU1 获取硬件锁"]
    F --> G["DMB 获取屏障"]
    G --> H["CPU1 读取共享数据"]

    style A fill:#dbeafe,color:#111
    style B fill:#fef3c7,color:#111
    style C fill:#dcfce7,color:#111
    style D fill:#fef3c7,color:#111
    style E fill:#dbeafe,color:#111
    style F fill:#dbeafe,color:#111
    style G fill:#fef3c7,color:#111
    style H fill:#dcfce7,color:#111
```

如果使用的 SDK 锁接口已经提供 Acquire/Release 语义，应用层通常无需重复添加 DMB。

---

# 九、实际编码时如何实现跨平台原子操作

推荐使用 C 11 提供的标准原子操作。

## 9.1 原子计数器

```c
#include <stdint.h>
#include <stdatomic.h>

_Atomic uint32_t count = 0;

void count_add(void)
{
    atomic_fetch_add_explicit(
        &count,
        1,
        memory_order_relaxed
    );
}
```

当这个计数器仅用于独立计数时，memory_order_relaxed 就可以满足原子性要求。

## 9.2 原子操作的内存顺序

| 内存顺序 | 原子性 | 内存顺序要求 | 典型应用 |
|---|---|---|---|
| memory_order_relaxed | ✅ | 不额外约束其他内存访问 | 独立计数器 |
| memory_order_acquire | ✅ | 约束后续访问 | 获取锁、接收通知 |
| memory_order_release | ✅ | 约束之前访问 | 释放锁、发布数据 |
| memory_order_acq_rel | ✅ | 同时具有获取和释放语义 | 原子读改写 |
| memory_order_seq_cst | ✅ | 提供更强的全局顺序约束 | 通用原子同步 |

## 9.3 CPU 之间传递数据

假设 CPU 0 负责生成数据，CPU 1 负责读取数据。

```c
#include <stdint.h>
#include <stdatomic.h>

uint32_t data = 0;

atomic_bool ready = false;
```

CPU 0：

```c
void CPU0_Task(void)
{
    data = 100;

    atomic_store_explicit(
        &ready,
        true,
        memory_order_release
    );
}
```

CPU 1：

```c
void CPU1_Task(void)
{
    if (atomic_load_explicit(
            &ready,
            memory_order_acquire))
    {
        uint32_t result = data;

        process_data(result);
    }
}
```

以上示例假设数据只发布一次，并且发布后 CPU 0 不再修改 data。

执行过程如下。

```mermaid
flowchart TD
    A["CPU0 写入 data = 100"]
    A --> B["Release Store"]
    B --> C["ready = true"]
    C --> D["CPU1 Acquire Load"]
    D --> E{"ready 是否为 true"}
    E -->|否| D
    E -->|是| F["CPU1 读取 data = 100"]

    style A fill:#dbeafe,color:#111
    style B fill:#fef3c7,color:#111
    style D fill:#fef3c7,color:#111
    style F fill:#dcfce7,color:#111
```

## 9.4 同一份代码在不同 CPU 上的实现

同一份 C 11 原子加法代码，在不同平台上，编译器和运行库可能生成完全不同的实现。

```c
atomic_fetch_add_explicit(
    &count,
    1,
    memory_order_relaxed
);
```

| 编译目标 | 可能的底层实现 |
|---|---|
| 8 位 AVR | 关闭中断或运行库临界区 |
| 单核 Cortex-M 0 | 运行库临界区 |
| RP 2040 + Pico SDK | SIO 硬件自旋锁 |
| Cortex-M 3/M 4 | LDREX + STREX |
| Cortex-M 33 | LDREX + STREX 等 |
| ARMv 8-A | LDXR + STXR |
| ARMv 8.1-A + LSE | LDADD |
| RISC-V + A | AMOADD. W |
| x 86-64 | LOCK ADD |

具体生成结果取决于编译器、目标架构、数据宽度、优化等级和运行库。

对于不具备原生原子指令的平台，编译器可能调用外部运行库完成操作。

还可以使用 `atomic_is_lock_free()` 判断特定原子对象是否采用无锁实现。

```c
#include <stdint.h>
#include <stdatomic.h>
#include <stdbool.h>

_Atomic uint32_t count = 0;

bool is_lock_free(void)
{
    return atomic_is_lock_free(&count);
}
```

需要注意，原子操作不一定采用无锁实现。对于中断服务函数等对实时性和可重入性有要求的上下文，应确认目标平台运行库的具体实现。

---

# 十、实际开发中的编码建议

| 编码场景 | 推荐处理方式 |
|---|---|
| 单核普通变量操作 | 普通读写 |
| 单核主程序与中断共享计数器 | 临界区或适用的原子操作 |
| 双核共享计数器 | 原子加法或跨核锁 |
| 双核共享结构体 | 自旋锁、互斥锁或专用同步协议 |
| 双核共享环形缓冲区 | Acquire/Release 或锁 |
| CPU 写入数据后通知另一个 CPU | Release/Acquire |
| CPU 写入数据后启动 DMA | 必要的内存屏障及 Cache 维护 |
| DMA 完成后 CPU 读取数据 | 检查完成状态及必要的 Cache 维护 |
| 修改中断向量表 | 按架构要求使用 DMB 或 DSB |
| 修改 SRAM 中即将执行的机器码 | DSB + ISB，必要时进行 Cache 维护 |
| 修改 MPU 配置 | 按架构要求进行 DSB + ISB |
| 多核共享非一致性 Cache 数据 | Cache 清理、失效及同步协议 |
| 多变量必须作为整体更新 | 使用临界区或锁保护 |

## 10.1 常见错误认识

| 错误认识 | 正确理解 |
|---|---|
| 一行 C 代码就是原子操作 | 一行 C 代码可能生成多条汇编指令 |
| 一条汇编指令一定是原子操作 | 需要查看指令集架构的原子性定义 |
| volatile 可以保证原子性 | volatile 不能保证读改写原子性 |
| DMB 可以保证原子性 | DMB 主要保证内存访问顺序 |
| DSB 可以解决所有并发问题 | DSB 不能解决读改写竞争 |
| 关闭中断可以解决双核竞争 | 关闭中断只影响当前 CPU 的可屏蔽中断 |
| Cache 一致性可以保证 count++ 安全 | 仍然需要原子读改写或互斥保护 |
| LDREX 会锁住内存地址 | 其他 CPU 仍然可以访问该地址 |
| STREX 一定能够成功 | 独占标记失效时需要重新尝试 |
| 原子指令一定只执行一个时钟周期 | 硬件内部可能包含多个周期及重试过程 |
| 原子操作一定是无锁的 | 编译器可能通过运行库和硬件锁实现 |

---

# 十一、总结

可以用五句话理解不同 CPU 的原子性实现思路。

| 实现方式 | 核心思想 |
|---|---|
| 单核 MCU | 暂时禁止竞争者执行 |
| 硬件自旋锁 | 先争夺操作共享资源的资格 |
| 独占访问监视器 | 允许并发读取，发生写入冲突时重新尝试 |
| 专用原子指令 | 由硬件负责完成不可分割的读改写 |
| 高性能多核 CPU | 通过原子指令和 Cache 一致性系统协同完成跨核原子更新 |

## 11.1 最需要区分的几个概念

| 概念                               | 解决的问题                 | 典型实现                 |
| -------------------------------- | --------------------- | -------------------- |
| 原子性 Atomicity                    | 操作能否作为一个整体完成          | LDREX/STREX、AMO、LOCK |
| 互斥性 Mutual Exclusion             | 是否允许多个执行者同时进入临界区      | Spinlock、Mutex       |
| 有序性 Ordering                     | 内存访问是否按照规定顺序被观察到      | DMB、Acquire/Release  |
| 完成性 Completion                   | 之前的内存访问是否已经完成         | DSB                  |
| 缓存一致性 Coherency                  | 多个 Cache 对同一数据的访问是否协调 | MESI、MOESI           |
| 指令同步 Instruction Synchronization | 后续指令是否使用更新后的执行环境      | ISB                  |

**无论 CPU 高端还是低端，原子性的最终目标都是一样的，让其他参与者观察到的操作效果，等价于该操作在某一个瞬间完整地发生。**

---

# 十二、参考资料

## 12.1 ARM 官方资料

1. [ARMv6-M Architecture Reference Manual](https://documentation-service.arm.com/static/5f8feef5f86e16515cdbf7e4)
2. [Cortex-M0+ Devices Generic User Guide](https://documentation-service.arm.com/static/5f04abc8dbdee951c1cdc9f7)
3. [Cortex-M33 Devices Generic User Guide](https://documentation-service.arm.com/static/641b2ec1de84571cc27f3ca3)
4. [Cortex-M33 Processor Technical Reference Manual](https://documentation-service.arm.com/static/66be1ce8882fec713ef49954)
5. [ARM AN321 - Programming Guide to Memory Barrier Instructions](https://documentation-service.arm.com/static/5efefb97dbdee951c1cd5aaf)
6. [ARM LSE Atomic Instructions and GCC](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/making-the-most-of-the-arm-architecture-in-gcc-10)

## 12.2 Raspberry Pi 官方资料

1. [RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)
   - 第 2.3.1.3 节 Hardware Spinlocks
2. [RP2350 Datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)
   - 第 2.1.6 节 Global Exclusive Monitor
   - 第 2.1.6.1 节 Implementation-defined monitor behaviour
   - 第 2.1.6.2 节 Regions without exclusives support

## 12.3 Pico SDK 开源代码

以下链接使用 Pico SDK 2.1.1 版本。

| 源码文件 | 主要内容 |
|---|---|
| [spin_lock.h](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync_spin_lock/include/hardware/sync/spin_lock.h) | 硬件及软件自旋锁实现 |
| [sync.h](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync/include/hardware/sync.h) | DMB、DSB、ISB、PRIMASK |
| [atomic.c](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/pico_atomic/atomic.c) | C 语言原子操作底层实现 |
| [irq.c](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_irq/irq.c) | 中断向量表及自旋锁应用 |
| [sio.h](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2040/hardware_regs/include/hardware/regs/sio.h) | RP 2040 SIO 寄存器定义 |

## 12.4 其他参考资料

1. [GCC Atomic Builtins](https://gcc.gnu.org/onlinedocs/gcc/_005f_005fatomic-Builtins.html)
2. [GCC Atomic Memory Access](https://gcc.gnu.org/onlinedocs/gcc/Atomic-Memory-Access.html)
3. [C11 Memory Order](https://en.cppreference.com/w/c/atomic/memory_order)
4. [Intel 64 and IA-32 Architectures Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
5. [RISC-V Instruction Set Manual](https://docs.riscv.org/reference/isa/)