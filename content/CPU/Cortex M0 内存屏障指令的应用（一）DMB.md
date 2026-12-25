---
number headings: first-level 1, max 4, contents ^toc, start-at 1, _.1.1
---

| 屏障            | 你应该向 CPU 提出的要求          |
| ------------- | ----------------------- |
| **DMB**       | 先访问前面的数据，再访问后面的数据。      |
| **DSB**       | 等前面的数据访问完成，再执行后面的指令。    |
| **ISB**       | 丢弃之前预取的后续指令，按照当前环境重新取指。 |
| **DSB + ISB** | 先确保之前的数据访问完成，再重新取指。     |

**Data Synchronization Barrier (DSB)**

The DSB instruction ensures all explicit data transfers before the DSB are complete before any instruction after the DSB is executed. In Cortex-M processors, it can be used to:
- ensure effects of an access to SCS take place before the next operation
- ensure memory is updated before the next operation, for example, SVC, WFI, WFE.

In an application using CMSIS, you can use `__DSB()` function to insert the DSB instruction.

**Instruction Synchronization Barrier (ISB)**

The ISB instruction flushes the pipeline in Cortex-M processors and ensures effects of all context altering operations prior to the ISB are recognized by subsequent operations. It should be used after the CONTROL register is updated.

In an application using CMSIS, you can use the `__ISB()` function to insert the ISB instruction.

[ARM Cortex-M Programming Guide to Memory Barrier Instructions（AN321）](https://documentation-service.arm.com/static/5efefb97dbdee951c1cd5aaf)


# 从 Cortex-M 到 Linux，读懂 Arm 数据内存屏障 DMB 的 11 个应用场景

两个 CPU 同时更新一个计数器，每次自增后都执行 `__DMB()`，仍然可能丢计数。反过来，即使系统里只有一个 CPU，在把发送描述符交给 DMA 之前，也可能需要一条 DMB。

判断的关键是**谁在观察哪两次访问，以及它们必须按什么顺序发生**。例如，DMA 一旦看到描述符的所有权发生变化，就应该能读到新的缓冲区地址和长度。

DMB（Data Memory Barrier，数据内存屏障）约束屏障前后显式数据访问的先后顺序，不会把几条指令合成一次原子操作，也不会主动把脏缓存行写回 SRAM。[Arm 对 DMB 的定义](https://documentation-service.arm.com/static/61efd6602dd99944d051417b?token=#page=221)

每节先列出对应版本的源码和关键行，再解释 DMB 两侧的访问。摘录省略了无关分支、注释和部分宏续行符。跨文件的代码块用注释标明出处，宏定义与调用点分开阅读。

Linux 示例统一按 **Linux v6.6、32 位 Armv7-A、启用 CONFIG_SMP** 展开。[`dmb(option)` 的定义](https://github.com/torvalds/linux/blob/v6.6/arch/arm/include/asm/barrier.h#L18-L21) 把参数写入指令。下文的 `ish` 表示内部共享域，`ishst` 只约束该域内的写操作，`osh` 表示外部共享域。Cortex-M 示例按各自的 SDK 和编译目标说明。

| 应用场景 | DMB 在哪里 | 要保证的顺序 |
| --- | --- | --- |
| [运行时更新中断向量表](#1%20运行时更新中断向量表) | Pico SDK · irq.c:57 | 写向量表 → 解锁 |
| [多核复用跨核调用描述符](#2%20多核复用跨核调用描述符) | Linux · smp.c:323 → dmb ishst | 置忙 → 填写回调参数 |
| [向调试器发布 RTT 控制块](#3%20向调试器发布%20RTT%20控制块) | SEGGER RTT · 第 306、310 行 | 填好控制块 → 写识别串 → 后续访问 |
| [双核共同更新计数器](#4%20双核共同更新计数器) | Pico SDK · sync.h:177、193 | 获锁 → 读改写 → 解锁 |
| [跨核发布一次采样结果](#5%20跨核发布一次采样结果) | Linux · barrier.h:77 → dmb ish | 先写数据再发布，先读标志再取数 |
| [单生产者与单消费者共享环形缓冲区](#6%20单生产者与单消费者共享环形缓冲区) | SEGGER RTT · 第 370 行 | 写入字节 → 推进写索引 |
| [双核使用硬件自旋锁保护多个字段](#7%20双核使用硬件自旋锁保护多个字段) | Pico SDK · spin_lock.h:268、288 | 获锁后和解锁前各一道屏障 |
| [以太网 DMA 接管发送描述符](#8%20以太网%20DMA%20接管发送描述符) | STM32F4 HAL · 第 3163 行 | 写地址和长度 → 交出所有权 |
| [CPU 更新以太网 DMA 接收队列尾指针](#9%20CPU%20更新以太网%20DMA%20接收队列尾指针) | STM32H7 HAL · 第 1212 行 | 更新一批描述符 → 写尾指针寄存器 |
| [CPU 读取 DMA 写回的接收描述符](#10%20CPU%20读取%20DMA%20写回的接收描述符) | Linux · macb_main.c:1599 → dmb osh | 确认接收完成 → 读取控制字段 |
| [单核切换 MPU 内存保护配置](#11%20单核切换%20MPU%20内存保护配置) | CMSIS · mpu_armv7.h:206 | 旧配置下的访问 → 改写 MPU |

## 1 运行时更新中断向量表

**源码**　[Pico SDK 2.1.1 · irq.c 第 54–59 行](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_irq/irq.c#L54-L59) · [sync.h 第 132–138 行](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync/include/hardware/sync.h#L132-L138)

```c
static void set_raw_irq_handler_and_unlock(uint num, irq_handler_t handler, uint32_t save) {
    // update vtable (vtable_handler may be same or updated depending on cases, but we do it anyway for compactness)
    get_vtable()[VTABLE_FIRST_IRQ + num] = handler;
    __dmb();
    spin_unlock(spin_lock_instance(PICO_SPINLOCK_ID_IRQ), save);
}
```

### 为什么写完表项才解锁

在 RP2040 的 RAM 向量表路径中，`set_raw_irq_handler_and_unlock()` 第 56 行写入新的中断处理函数地址，第 57 行执行 `__dmb()`，第 58 行才进入解锁流程。Arm 分支在 `sync.h` 第 136 行发出 `dmb`。这样，另一个核通过同一把锁接手时，对应的表项更新排在释放锁之前。

其中 spin_lock 是通过 rp 2040 内部的 SIO 自旋锁实现的。SIO 保证抢锁的原子性，DMB 保证内存访问的有序性，两者配合实现可靠的跨核临界区。

### 对照：多个核只读同一张表

以只读查找表为例，两个核同时读 `table[0]`，都会得到 10。

```c
static const uint32_t table[] = {10, 20, 30, 40};
```

Linux v6.6 把 256 个 CRC16 余数预先写进[只读表 `crc16_table`](https://github.com/torvalds/linux/blob/v6.6/lib/crc16.c#L10-L44)。每个核调用 [`crc16_byte()`](https://github.com/torvalds/linux/blob/v6.6/include/linux/crc16.h#L18-L25) 时，用当前 CRC 和输入字节计算下标，直接读取表项。各次计算共享表，累积值由调用者各自保存，所以查表路径无需配对的读写屏障。

容易忽略的是“初始化已完成”这个前提。如果表由 CPU0 在运行时生成，CPU1 要等它填完才能查表，那么**第一次把表交给 CPU1** 需要同步。交接完成后，每次查表都可以直接读。

## 2 多核复用跨核调用描述符

**源码**　[Linux v6.6 · csd_lock()](https://github.com/torvalds/linux/blob/v6.6/kernel/smp.c#L313-L324) · [调用处和参数写入](https://github.com/torvalds/linux/blob/v6.6/kernel/smp.c#L794-L813) · [SMP 宏](https://github.com/torvalds/linux/blob/v6.6/include/asm-generic/barrier.h#L96-L109) · [Arm 屏障定义](https://github.com/torvalds/linux/blob/v6.6/arch/arm/include/asm/barrier.h#L77-L79)

```c
/* arch/arm/include/asm/barrier.h */
#define __smp_wmb() dmb(ishst)

/* kernel/smp.c · csd_lock() */
csd_lock_wait(csd);
csd->node.u_flags |= CSD_FLAG_LOCK;
smp_wmb();

/* 调用者 */
csd_lock(csd);
/* … */
csd->func = func;
csd->info = info;
```

### 为什么屏障在置忙之后

Linux 为每个目标 CPU 取出一份调用描述符。第 316 行先把描述符标为占用，才能重新填写它。第 323 行的 `smp_wmb()` 在这里经 `__smp_wmb()` 展开为 `dmb ishst`，约束标志写入与调用者第 805、806 行对 `func`、`info` 的写入顺序。

如果先覆盖回调参数再标忙，观察者就可能看到已经变化的字段，却仍认为描述符空闲。这道屏障只管两组写入的顺序。真正把请求放入目标 CPU 队列的是后面的 `llist_add()`。

### 对照：各核只访问自己的工作区

CPU0 负责温度采集，CPU1 负责电压采集。两个数组都放在 SRAM 中，每个数组只由对应的核访问。

```c
static uint16_t temperature[64];  // CPU0 独占
static uint16_t voltage[64];      // CPU1 独占
```

两个核可以同时写入各自的数组。CPU0 的第 10 次写入发生在 CPU1 的第 10 次写入之前还是之后，都不影响结果。

Linux v6.6 的 zram 用 [`alloc_percpu()` 为每个 CPU 分配压缩流](https://github.com/torvalds/linux/blob/v6.6/drivers/block/zram/zcomp.c#L176-L185)。压缩时，[`zcomp_stream_get()`](https://github.com/torvalds/linux/blob/v6.6/drivers/block/zram/zcomp.c#L106-L115) 通过 `this_cpu_ptr()` 取得当前 CPU 的那一份。

在非 PREEMPT_RT 配置下，[`local_lock` 的实现](https://github.com/torvalds/linux/blob/v6.6/include/linux/local_lock_internal.h#L65-L87) 用禁止抢占来保护本核访问。这里没有把工作区交给其他 CPU 的步骤，无需为两个核的压缩操作安排先后顺序。

如果 CPU0 要把温度和电压打包上报，它就需要知道 CPU1 是否已经填完电压数组，并确保自己读取期间 CPU1 不会覆盖它。同步应该放在缓冲区交接处，无需给每个采样点加屏障。

## 3 向调试器发布 RTT 控制块

**源码**　[SEGGER RTT · _DoInit()](https://github.com/SEGGERMicro/RTT/blob/9106eaa39babe53e00994d7828c1afb29390cdc1/RTT/SEGGER_RTT.c#L281-L311) · [GCC / Clang 的 Armv7E-M 分支](https://github.com/SEGGERMicro/RTT/blob/9106eaa39babe53e00994d7828c1afb29390cdc1/RTT/SEGGER_RTT.h#L114-L125) · [空宏分支](https://github.com/SEGGERMicro/RTT/blob/9106eaa39babe53e00994d7828c1afb29390cdc1/RTT/SEGGER_RTT.h#L223-L233)

```c
p->aDown[0].Flags = SEGGER_RTT_MODE_DEFAULT;
/* … */
RTT__DMB();
for (i = 0; i < sizeof(_aInitStr) - 1; ++i) {
  p->acID[i] = _aInitStr[sizeof(_aInitStr) - 2 - i];
}
RTT__DMB();
```

### 两道屏障各约束哪一侧

J-Link 通过识别串定位 RTT 控制块。假如探针已经认出了控制块，里面的缓冲区地址和长度却还没有准备好，接下来就可能访问错误的地址。

第 306 行把缓冲区地址、大小、读写偏移等字段的初始化排在写 `acID` 之前。第 310 行把识别串的写入排在后续数据访问之前。两条屏障都不能让整个字符串一次性原子写入。

这里看的是 Cortex-M4/M7 的 GCC/Clang 分支，头文件第 125 行将 `RTT__DMB()` 定义为内联汇编 `dmb`。没有启用该宏的目标可能在第 231 行得到空实现，不能按函数名推断所有内核都会执行 DMB。

### 对照：只关心一个状态值

CPU0 设置指示灯模式，CPU1 每次刷新时读取模式。允许跳过中间状态，也不需要通过这个值判断其他数据是否就绪。

```c
#include <stdatomic.h>

static atomic_uint led_mode = 0;

void set_mode(unsigned mode)
{
    atomic_store_explicit(&led_mode, mode, memory_order_relaxed);
}

unsigned get_mode(void)
{
    return atomic_load_explicit(&led_mode, memory_order_relaxed);
}
```

用 Arm GCC 10.3.1 加 `-mcpu=cortex-m0plus -mthumb -O2 -std=c11 -S` 编译上面两个函数，写端用 `STR`，读端用 `LDR`，都没有 DMB。LED 模式本身就是所需的全部信息，RTT 识别串还承诺其他字段已经就绪。

Linux v6.6 的网卡 LED 驱动把闪烁间隔放在 `interval` 中。[`interval_store()` 用 `atomic_set()` 更新间隔](https://github.com/torvalds/linux/blob/v6.6/drivers/leds/trigger/ledtrig-netdev.c#L381-L405)，[闪烁任务用 `atomic_read()` 取得这个值](https://github.com/torvalds/linux/blob/v6.6/drivers/leds/trigger/ledtrig-netdev.c#L524-L535)，直接作为亮灭时长。读取间隔并不意味着另一组参数已经准备好。

这段代码还会先调用 `cancel_delayed_work_sync()` 等待原有任务结束。单个数值的原子访问和定时任务的启停是两个问题，后者仍需单独同步。

## 4 双核共同更新计数器

**源码**　[Pico SDK 2.1.1 · 原子加法宏](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/pico_atomic/atomic.c#L169-L189) · [原子锁](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/pico_atomic/atomic.c#L14-L20) · [硬件锁分支](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync_spin_lock/include/hardware/sync/spin_lock.h#L258-L291) · [两个 fence](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync/include/hardware/sync.h#L173-L195) · [Arm 指令](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync/include/hardware/sync.h#L132-L138)

```c
/* sync.h · __mem_fence_acquire() */
__dmb();

/* atomic.c · ATOMIC_RMW 宏体中的两行 */
type tmp = *(volatile type *)ptr;
*(volatile type *)ptr = tmp op val;

/* sync.h · __mem_fence_release() */
__dmb();
```

### 为什么 relaxed 加法的底层也会遇到 DMB

上面按执行顺序摘录了三个位置，省略了宏续行符。对 RP2040 的 32 位加法，`type` 是 `uint`，`op` 是 `+`。第 171 行的 `atomic_lock()` 成功获锁后，`sync.h` 第 177 行执行第一条 DMB，然后才读取计数器。第 174 行的 `atomic_unlock()` 在写回计数器之后、释放锁之前，经第 193 行执行第二条 DMB。

两道屏障把计数器的访问限制在获锁和解锁之间。防止两个核同时读到旧值的是硬件锁。这也解释了为什么单在自增后插入一条屏障没有用。

### 为什么两个核都加了 DMB 仍然会丢计数

假设计数器是普通的 `uint32_t`，初值为 0。两个核都执行下面的错误写法。

```c
count++;
__DMB();
```

把自增拆成读、加、写三步，就能看出问题。下表只演示一种可能的指令交错。

| 时刻 | CPU0 | CPU1 | SRAM 中的 count |
| --- | --- | --- | ---: |
| T1 | 读到 0 | | 0 |
| T2 | | 读到 0 | 0 |
| T3 | 算出 1 | 算出 1 | 0 |
| T4 | 写回 1 | | 1 |
| T5 | | 写回 1 | 1 |
| T6 | 执行 DMB | 执行 DMB | 1 |

两次写入都成功了，第二次写回的却仍是 1。哪怕把屏障移到读和写之间，也无法阻止另一个核在这段时间里读到旧值。

在 C 语言层面，两个执行线程未同步地读写同一个普通对象还会构成数据竞争，行为未定义。表格只是解释丢计数的原因，不能用它推断程序只可能得到 1 或 2。[C11 草案 N1570，§5.1.2.4](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf#page=38)

### 用一次原子操作完成自增

如果只统计样本总数，不靠这个计数器通知其他核去读样本，用一次原子加法就够了。

```c
#include <stdatomic.h>

static atomic_uint count = 0;

void on_sample(void)
{
    atomic_fetch_add_explicit(&count, 1u, memory_order_relaxed);
}
```

这里的 `relaxed` 放宽了对**其他内存访问**的排序要求，整次加法仍然是原子的。把一次原子加法拆成一次原子读和一次原子写，仍然可能丢计数。[GCC 原子操作与内存序](https://gcc.gnu.org/onlinedocs/gcc/_005f_005fatomic-Builtins.html)

### 如何从 C11 调用追到上面的锁

用 Arm GCC 10.3.1 编译上面的 `on_sample()`，目标为 `cortex-m0plus`，选项为 `-std=c11 -O2 -mthumb -S`。生成的汇编中有这样一行调用。

```asm
bl  __atomic_fetch_add_4
```

在链接 Pico SDK 2.1.1 的 GNU 实现时，这个调用对应 [pico_atomic 的 4 字节分支](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/pico_atomic/atomic.c#L102-L110)。这里的 `relaxed` 只说明调用者不要求对其他数据排序。Pico SDK 为了保证整次加法的原子性，可以在内部使用带屏障的锁。

## 5 跨核发布一次采样结果

**源码**　[Linux v6.6 · keysetup.c](https://github.com/torvalds/linux/blob/v6.6/fs/crypto/keysetup.c#L302-L328) · [通用读写顺序](https://github.com/torvalds/linux/blob/v6.6/include/asm-generic/barrier.h#L138-L154) · [SMP 宏入口](https://github.com/torvalds/linux/blob/v6.6/include/asm-generic/barrier.h#L157-L178) · [Arm 宏](https://github.com/torvalds/linux/blob/v6.6/arch/arm/include/asm/barrier.h#L77-L79) · [dmb 指令](https://github.com/torvalds/linux/blob/v6.6/arch/arm/include/asm/barrier.h#L18-L21)

```c
/* arch/arm/include/asm/barrier.h */
#define __smp_mb() dmb(ish)

/* fs/crypto/keysetup.c · 写端，第 316 行 */
smp_store_release(&mk->mk_ino_hash_key_initialized, true);

/* 同一函数的读端，第 303 行 */
if (!smp_load_acquire(&mk->mk_ino_hash_key_initialized)) {
    /* … */
}
```

### 在宏展开后定位两条 DMB

在启用 SMP 的这个版本中，`smp_store_release()` 和 `smp_load_acquire()` 分别调用 `__smp_store_release()` 和 `__smp_load_acquire()`。两者都使用 `__smp_mb()`，后者由 Arm 的 `barrier.h` 第 77 行定义为 `dmb(ish)`。区别在于它排在标志访问的哪一侧。

Linux 这个例子发布的是初始化好的哈希密钥。把密钥理解为 `data`，把 `mk_ino_hash_key_initialized` 理解为 `ready`，就能看清采样结果交接需要的两个顺序。下面按发布先后列出，源码入口先检查标志，所以读端行号较小。

| 路径 | 通用 barrier.h | Armv7-A SMP 上的顺序 |
| --- | --- | --- |
| 发布端 | 第 142 行 `__smp_mb()`，第 143 行 `WRITE_ONCE` | 写密钥 → **DMB ISH** → 置位标志 |
| 接收端 | 第 150 行 `READ_ONCE`，第 152 行 `__smp_mb()` | 读标志 → **DMB ISH** → 标志为真时使用密钥 |

初始化路径还会加互斥锁并再次检查标志，避免多个线程同时初始化。标志为真时，后续读者可以跳过加锁。若只保证标志本身的原子性，读者仍可能看到标志已置位，却读到旧数据。

### 如何保证先写样本再发通知

CPU0 负责写 `data`，CPU1 只在 `ready` 置位后读它。此时 `ready` 代表一个承诺：**读到 1 的核可以使用此前写好的数据。**

如果用 DMB 表达这个协议，两端的屏障位置刚好相反。

```text
CPU0（发布）                    CPU1（接收）

写 data = 100
DMB
写 ready = 1  ───────────────→  读到 ready == 1
                               DMB
                               读 data，得到 100
```

写端要先写数据，再发通知。读端要先检查通知，再读数据。箭头表示 CPU1 读到了 CPU0 发布的那个值。DMB 本身既不发送通知，也不会等待另一个核。

### 用 C11 表达一次性发布

上图描述硬件需要满足的顺序。实际写 C 时，可以把同步关系放在 `ready` 上。下面的例子只发布一次，CPU0 发布后不再改写 `data`。

```c
#include <stdatomic.h>
#include <stdbool.h>

static int data;
static atomic_int ready = 0;

// CPU0 只发布一次
void publish(void)
{
    data = 100;
    atomic_store_explicit(&ready, 1, memory_order_release);
}

// CPU1 仅在返回 true 时使用 *out
bool try_read(int *out)
{
    if (!atomic_load_explicit(&ready, memory_order_acquire))
        return false;

    *out = data;
    return true;
}
```

当 acquire 读到了 release 写入的 1，CPU0 此前对 `data` 的写入就先于 CPU1 随后的读取。这里 `data` 可以是普通的 `int`。如果把 `ready` 的两次操作都改成 `relaxed`，只能保证标志自身的原子性，两个核对 `data` 的访问就失去了这层同步。[C11 草案 N1570，§7.17.3](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)

### 对比 M0+、M4 和 M33 的汇编

把上一段代码保存为 `publish.c`。以下结果来自 GNU Arm Embedded Toolchain 10.3-2021.10（GCC 10.3.1），只查看编译器输出，不涉及板上测量。

```sh
arm-none-eabi-gcc -std=c11 -O2 -mthumb -mcpu=cortex-m0plus -S publish.c -o publish.s
```

下面摘出 Cortex-M0+ 的关键指令，省略函数尾部的结果写入和返回路径。这里 `[r3]` 是 `data`，`[r3, #4]` 是 `ready`。

```asm
; publish
movs  r2, #100
ldr   r3, .L3
str   r2, [r3]       ; data = 100
subs  r2, r2, #99    ; r2 = 1
dmb   ish
str   r2, [r3, #4]   ; ready = 1

; try_read
ldr   r3, .L8
ldr   r2, [r3, #4]   ; 读取 ready
dmb   ish
cmp   r2, #0
beq   .L7            ; 未就绪，返回 false
ldr   r3, [r3]       ; 读取 data
```

注意读端的屏障在比较指令之前。即使这次读到 0，编译器也会执行它。上面的时序图只画了成功读取样本的那条路径。

只改 `-mcpu`，同一份源码会得到不同的指令序列。

| 编译目标 | 发布端 | 接收端 |
| --- | --- | --- |
| `cortex-m0plus`、`cortex-m4` | `STR data → DMB → STR ready` | `LDR ready → DMB → 判断 → LDR data` |
| `cortex-m33` | `STR data → STL ready` | `LDA ready → 判断 → LDR data` |

M33 的 `STL` 和 `LDA` 已经带有 release 和 acquire 语义。所以，即使在 M33 的汇编里找不到单独的 `DMB`，这段代码仍然满足相同的同步要求。

## 6 单生产者与单消费者共享环形缓冲区

**源码**　[SEGGER RTT · _WriteBlocking()](https://github.com/SEGGERMicro/RTT/blob/9106eaa39babe53e00994d7828c1afb29390cdc1/RTT/SEGGER_RTT.c#L350-L372) · [RTT__DMB 的 Armv7E-M 定义](https://github.com/SEGGERMicro/RTT/blob/9106eaa39babe53e00994d7828c1afb29390cdc1/RTT/SEGGER_RTT.h#L114-L125)

```c
SEGGER_RTT_MEMCPY((void*)pDst, pBuffer, NumBytesToWrite);
/* … */
WrOff += NumBytesToWrite;
/* … */
if (WrOff == pRing->SizeOfBuffer) {
  WrOff = 0u;
}
RTT__DMB();
pRing->WrOff = WrOff;
```

### 局部偏移和共享偏移有什么区别

这里取 `_WriteBlocking()` 的 C 实现和 `memcpy` 分支。第 361 行复制数据，之后调整局部变量 `WrOff`。直到第 371 行写入共享字段 `pRing->WrOff`，调试器才知道有新数据可读。

第 370 行的 DMB 放在这两次内存写入之间，防止读端先看到新索引，随后却读到上一轮的字节。它只展示生产者如何提交数据。要分析槽位何时可以重用，还得看反方向。

### 生产者何时可以发布新样本

假设 CPU0 向环形缓冲区写入采样值，CPU1 从中取出样本。写索引 `head` 表示生产者下一次写入的位置，读索引 `tail` 表示消费者下一次读取的位置。两个索引都是原子变量。

生产者写完槽位，再用 release 更新写索引 `head`。消费者用 acquire 读到新的 `head` 后，才能读这个槽位。

### 消费者何时可以归还槽位

当写索引绕回数组开头，生产者可能再次使用第一个槽位。这时还需要确认上一轮读取已经结束。消费者读完槽位，再用 release 更新读索引 `tail`。生产者用 acquire 确认槽位已经空闲，才能覆盖它。

如果只同步写索引，消费者可能还在读上一个样本，生产者就已经开始写下一个了。这里假设只有一个生产者和一个消费者，多生产者不能直接照搬这套索引协议。[Linux 内核文档中的环形缓冲区示例](https://docs.kernel.org/6.2/core-api/circular-buffers.html)

### 沿着 AF_XDP 发送环追踪两次交接

以用户程序向 Linux 内核提交发送描述符为例。用户态的 libxdp 是生产者，内核是消费者。源码里的 `producer` 和 `consumer` 分别对应上面的 `head` 和 `tail`。

1. **提交描述符。** [libxdp v1.4.3 的 `xsk_ring_prod__submit()`](https://github.com/xdp-project/xdp-tools/blob/v1.4.3/headers/xdp/xsk.h#L135-L141) 用 release 更新 `producer`。[Linux v6.6 的 `__xskq_cons_peek()`](https://github.com/torvalds/linux/blob/v6.6/net/xdp/xsk_queue.h#L281-L285) 用 acquire 读取这个索引。
2. **归还槽位。** [内核的 `__xskq_cons_release()`](https://github.com/torvalds/linux/blob/v6.6/net/xdp/xsk_queue.h#L276-L279) 用 release 更新 `consumer`。用户态如果发现本地记录的可用空间不够，就在 [`xsk_prod_nb_free()`](https://github.com/xdp-project/xdp-tools/blob/v1.4.3/headers/xdp/xsk.h#L92-L110) 中用 acquire 重新读取 `consumer`，确认可以复用多少个描述符槽位。

## 7 双核使用硬件自旋锁保护多个字段

**源码**　[Pico SDK 2.1.1 · spin_lock.h](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync_spin_lock/include/hardware/sync/spin_lock.h#L258-L291) · [sync.h 的 fence 实现](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync/include/hardware/sync.h#L173-L195) · [__dmb 的内联汇编](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync/include/hardware/sync.h#L132-L138)

```c
/* spin_lock.h · 获取硬件锁 */
while (__builtin_expect(!*lock, 0)) {
    tight_loop_contents();
}
__mem_fence_acquire();

/* spin_lock.h · 释放硬件锁 */
__mem_fence_release();
*lock = 0;

/* sync.h · 两个 fence 调用的 __dmb() 的 Arm 分支 */
pico_default_asm_volatile ("dmb" : : : "memory");
```

### 为什么一条在循环外，另一条在写零前

这里的 `lock` 指向 RP2040 的硬件自旋锁寄存器。读取它会尝试获取锁，成功时返回非零值。向它写入 0 则释放锁。如果让 `lock` 指向普通 SRAM 变量，就失去了硬件提供的互斥保证。

第 268 行的 `__mem_fence_acquire()` 在循环成功退出后才执行。它约束获锁与第一次读取受保护数据的顺序，等待锁的每次失败尝试都无需执行这条 DMB。第 288 行的 `__mem_fence_release()` 要赶在第 289 行写零之前执行，否则下一个核拿到锁时，前一个核对多个字段的更新可能还没有全部可见。

两个函数分别从 `sync.h` 第 177、193 行调用 `__dmb()`，最终执行第 136 行的内联汇编。上面最后一行展示的是函数定义里的实现，不能把它当成解锁后的第三条屏障。

### 如何同时更新计数器和最新样本

假设 CPU0 和 CPU1 都会记录样本，读取方要求 `count` 和 `last_sample` 来自同一次更新。仅保证计数器自增的原子性还不够。两个核需要用同一把已分配的锁保护这两个字段，读取时也要持锁。

```c
// count 和 last_sample 是受同一把锁保护的普通变量
uint32_t save = spin_lock_blocking(lock);
count++;
last_sample = sample;
spin_unlock(lock, save);
```

### 两个核如何交接临界区

| 顺序 | CPU0 | CPU1 |
| --- | --- | --- |
| 1 | 获得硬件锁，执行 DMB | 等待锁 |
| 2 | 更新计数器和最新样本 | 等待锁 |
| 3 | 执行 DMB，释放硬件锁 | 随后获得硬件锁 |
| 4 | | 执行 DMB，读取两个字段 |
| 5 | | 执行 DMB，释放硬件锁 |

应用层使用 [spin_lock_blocking() 和 spin_unlock()](https://github.com/raspberrypi/pico-sdk/blob/2.1.1/src/rp2_common/hardware_sync_spin_lock/include/hardware/sync/spin_lock.h#L293-L335) 时，通常不需要再补一遍屏障。

## 8 以太网 DMA 接管发送描述符

**源码**　[STM32F4 HAL v1.8.3 · ETH_Prepare_Tx_Descriptors()](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/v1.8.3/Src/stm32f4xx_hal_eth.c#L3154-L3165) · [CMSIS 5.9.0 · GCC 指令实现](https://github.com/ARM-software/CMSIS_5/blob/5.9.0/CMSIS/Core/Include/cmsis_gcc.h#L275-L283)

```c
WRITE_REG(dmatxdesc->DESC2, (uint32_t)txbuffer->buffer);
MODIFY_REG(dmatxdesc->DESC1, ETH_DMATXDESC_TBS1, txbuffer->len);
bd_count += 1U;

__DMB();
SET_BIT(dmatxdesc->DESC0, ETH_DMATXDESC_OWN);
```

### 为什么 DMB 紧挨着 OWN 位

第 3155 行把发送地址写入 `DESC2`，第 3158 行把长度写入 `DESC1`。第 3163 行调用 `__DMB()`，第 3165 行才在 `DESC0` 中设置 `OWN`。DMA 看的是共享描述符，紧挨屏障的 `bd_count` 只是软件计数。

如果把 DMB 放在最后一行之后，地址、长度、所有权就全在屏障同一侧，它无法再约束这三次写入之间的顺序。

### 描述符里的新旧字段能否混用

以太网 DMA 可以独立读取 SRAM。CPU 要发送一帧数据，先把缓冲区地址和长度填进描述符，再把描述符交给 DMA。假设这个描述符上次发送的是地址 `0x20003000` 的 50 字节，这次要发送的是地址 `0x20001000` 的 100 字节。

**DMA 一旦看到 `OWN = 1`，就有权按描述符取数。** 如果此时地址还是旧的，即使长度已经更新，DMA 也会从旧地址取走 100 字节。这是用来说明风险的假设场景，并非 STM32F4 的实测结果。

## 9 CPU 更新以太网 DMA 接收队列尾指针

**源码**　[STM32H7 HAL v1.11.2 · ETH_UpdateDescriptor()](https://github.com/STMicroelectronics/stm32h7xx-hal-driver/blob/v1.11.2/Src/stm32h7xx_hal_eth.c#L1182-L1215) · [CMSIS 的 __DMB()](https://github.com/ARM-software/CMSIS_5/blob/5.9.0/CMSIS/Core/Include/cmsis_gcc.h#L275-L283)

```c
/* 分配成功后填写缓冲区地址 */
WRITE_REG(dmarxdesc->DESC0, (uint32_t)buff);
/* … 省略其余字段、循环和条件判断 … */
tailidx = (descidx + 1U) % ETH_RX_DESC_CNT;
__DMB();
WRITE_REG(heth->Instance->DMACRDTPR,
          ((uint32_t)(heth->Init.RxDesc + (tailidx))));
```

### 为什么循环结束后只放一条 DMB

第 1183 行在分配新缓冲区时写入地址。第 1191 或 1195 行更新描述符控制字段。循环结束后，如果有描述符补入，驱动才在第 1212 行执行 DMB，并在第 1215 行写接收尾指针寄存器 `DMACRDTPR`。

DMA 看到新的尾指针后，就可以处理新增的描述符。如果先看到尾指针再看到缓冲区地址，接收引擎就可能使用过期信息。这道屏障约束整批描述符与一次寄存器通知的顺序。它没有给循环内部的字段写入互相排序。

### 寄存器已经声明为 volatile，为什么还需要屏障

把外设寄存器声明为 `volatile`，不能保证普通缓冲区写入与寄存器写入之间的顺序。[GCC 对 volatile 的说明](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html) 明确指出了这一点。[CMSIS 5.9.0 的 GCC 实现](https://github.com/ARM-software/CMSIS_5/blob/5.9.0/CMSIS/Core/Include/cmsis_gcc.h#L275-L283) 在发出 DMB 的同时还声明了 `"memory"`，约束编译器对内存访问的重排。

## 10 CPU 读取 DMA 写回的接收描述符

**源码**　[Linux v6.6 · Cadence MACB 驱动](https://github.com/torvalds/linux/blob/v6.6/drivers/net/ethernet/cadence/macb_main.c#L1592-L1603) · [Arm 的 dma_rmb()](https://github.com/torvalds/linux/blob/v6.6/arch/arm/include/asm/barrier.h#L63-L75) · [dmb 指令](https://github.com/torvalds/linux/blob/v6.6/arch/arm/include/asm/barrier.h#L18-L21)

```c
/* arch/arm/include/asm/barrier.h */
#define dma_rmb() dmb(osh)

/* macb_main.c */
if (!(desc->addr & MACB_BIT(RX_USED)))
    break;

dma_rmb();
ctrl = desc->ctrl;
```

### 为什么 DMB 放在检查完成位之后

第 1595 行检查 `RX_USED`，未完成就退出。成功路径上，第 1599 行的 `dma_rmb()` 在本文的 Arm 配置下执行 `dmb osh`，第 1601 行再读 `ctrl`。假如读控制字段的动作提前，CPU 就可能把本次的完成位和上次的帧信息拼在一起。

原函数第 1593 行还有一条 `rmb()`，位于两次读取之前。它不能隔开这两次读，所以驱动在两次读之间另放了 `dma_rmb()`。这里的屏障配合设备先写控制字段、再交还描述符的约定使用。

### 访问顺序正确，为什么仍然读到旧数据

假设 CPU0 已经写入新样本，但新值还留在本核的脏缓存行里。若 CPU1 的缓存与 CPU0 不一致，CPU1 可能继续命中自己的旧副本。即使双方严格按顺序读写标志，也不能靠 DMB 让两个副本自动一致。

### 如何让双方看到同一份数据

可以把共享区映射为双方都能访问的非缓存区。若使用可缓存区，应按芯片手册约定缓冲区的所有权，在交接时完成必要的缓存维护。

以 STM32H7 的非一致性 DMA 为例，发送前需要按要求清理发送缓冲区的脏缓存行，让 DMA 能读到新数据。接收时要避免 CPU 的脏缓存行回写覆盖 DMA 写入的内容，接收完成后还要在 CPU 读取前按要求使缓存失效。维护范围应考虑缓存行边界，避免影响相邻数据。参见 [ST AN4839，第 4 节](https://www.st.com/resource/en/application_note/DM00272913-.pdf#page=8)。

### STM32H7 的 SPI DMA 接收示例

在 STM32CubeH7 v1.11.2 的 NUCLEO-H743ZI 示例中，驱动先[将接收数组的起始地址和分配长度按 32 字节对齐](https://github.com/STMicroelectronics/STM32CubeH7/blob/v1.11.2/Projects/NUCLEO-H743ZI/Examples/SPI/SPI_FullDuplex_ComDMA/Src/main.c#L52-L54)，避免相邻数据和接收区占用同一条缓存行。再看 [DMA 传输和结果校验的调用顺序](https://github.com/STMicroelectronics/STM32CubeH7/blob/v1.11.2/Projects/NUCLEO-H743ZI/Examples/SPI/SPI_FullDuplex_ComDMA/Src/main.c#L141-L167)，程序退出等待循环后，先使接收区对应的缓存行失效，传输成功时才比较收发数据。

继续看 CMSIS 5.9.0 的 [`SCB_InvalidateDCache_by_Addr()`](https://github.com/ARM-software/CMSIS_5/blob/5.9.0/CMSIS/Core/Include/cachel1_armv7.h#L328-L347) 和 [`SCB_CleanDCache_by_Addr()`](https://github.com/ARM-software/CMSIS_5/blob/5.9.0/CMSIS/Core/Include/cachel1_armv7.h#L358-L377)。这两个 CMSIS 函数用的是 `DSB` 和 `ISB`，没有调用 `__DMB()`。前者逐行写 `DCIMVAC`，后者逐行写 `DCCMVAC`。这些寄存器写入执行了具体的缓存维护操作，单独插入 DMB 做不到这一点。

## 11 单核切换 MPU 内存保护配置

**源码**　[CMSIS 5.9.0 · ARM_MPU_Disable()](https://github.com/ARM-software/CMSIS_5/blob/5.9.0/CMSIS/Core/Include/mpu_armv7.h#L204-L213) · [GCC 的 __DMB() 实现](https://github.com/ARM-software/CMSIS_5/blob/5.9.0/CMSIS/Core/Include/cmsis_gcc.h#L275-L283)

```c
__STATIC_INLINE void ARM_MPU_Disable(void)
{
    __DMB();
#ifdef SCB_SHCSR_MEMFAULTENA_Msk
    SCB->SHCSR &= ~SCB_SHCSR_MEMFAULTENA_Msk;
#endif
    MPU->CTRL &= ~MPU_CTRL_ENABLE_Msk;
    __DSB();
    __ISB();
}
```

### 为什么入口用 DMB，出口用 DSB 和 ISB

第 206 行的 `__DMB()` 放在函数入口。它的左侧是调用者在旧配置下进行的普通内存访问，右侧是第 208 行可选的 `SHCSR` 更新和第 210 行对 `MPU->CTRL` 的写入。如果只在函数末尾加屏障，旧访问与配置写入已经落在同一侧。

按 [Arm AN321 §4.17，图 40](https://documentation-service.arm.com/static/5efefb97dbdee951c1cd5aaf#page=46) 的架构要求，先前的普通内存访问需要排在 MPU 配置写入之前。配置完成后，第 211 行的 DSB 等待相关访问完成，第 212 行的 ISB 让后续指令按新的执行环境重新取指。

## 如何判断是否要手写 DMB

### 架构要求与具体内核的区别

[Arm AN321 §4.18，图 41、42](https://documentation-service.arm.com/static/5efefb97dbdee951c1cd5aaf#page=47) 给出了两个熟悉的例子：写数组后启动 DMA，写共享数据后置位标志。翻到[下一页的实现说明](https://documentation-service.arm.com/static/5efefb97dbdee951c1cd5aaf#page=48)，Arm 又指出，对该文讨论的 M0、M0+、M3、M4 内核，图中这两组写操作即使省去硬件屏障，也不会因内核把两次写入重排而出错。

这两段话回答的是不同问题。架构说明告诉我们可移植代码需要保证什么顺序，具体实现说明告诉我们哪些顺序内核本身已经保证。它们都不能让普通 C 变量自动获得跨核同步语义，也不能直接套用到 [Cortex-M7 的以太网 DMA 场景](https://community.st.com/stm32-mcus-60/ethernet-not-working-on-stm32h7x3-91)。

### 代码审查时的三个问题

1. **原子性。** 两个核会不会同时对同一份状态做读改写？如果会，先用原子读改写或锁防止更新丢失。
2. **有序性。** 对方一旦看到某个标志、索引或寄存器更新，哪些数据就必须已经可用？先找出这两次访问，再检查锁、原子操作或驱动是否已经保证顺序。
3. **缓存一致性。** 双方能否看到同一份最新数据？如果不能，还要处理缓存维护与所有权交接。

如果访问顺序很重要，而现有机制又没有提供保证，就需要 DMB 或等效的排序机制。能说清楚**屏障前是哪次访问、屏障后是哪次访问、谁会观察到这个顺序**，才能判断一条 `__DMB()` 该放在哪里，或者根本不用再加。

下一篇：[DSB 与 ISB：自修改代码和关中断实验](Cortex%20M0%20内存屏障指令的应用（二）DSB%20与%20ISB.md)
