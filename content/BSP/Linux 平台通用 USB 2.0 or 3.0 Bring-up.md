在自定义载板（Carrier Board）或新硬件平台的开发过程中，USB（尤其是高速 USB 3.0/3.1）的调通（Bring-up）本质上是 **“硬件引脚复用、高速 SerDes 通道分配、电源与时钟时序、Linux 设备树三层模型”** 的对齐过程。

本文以 **NVIDIA Jetson** 平台（涵盖经典的 TX 2/Xavier 架构与主流的 Orin 架构）为核心主线，横向整合 **Rockchip (RK 3588)**、**NXP (i.MX 8 MP)** 与 **TI (AM 6 x/DRA 7)** 等主流嵌入式 Linux 平台的移植经验，沉淀为一套可直接落地的工程级 SOP。

---

## 一、通用底层原理：现代 SoC 的 USB 软硬件架构

无论使用哪家厂商的 SoC，Linux 内核对 USB 子系统的抽象都遵循严格的**三层解耦架构**，调通 USB 必须自底向上逐层打通：

```text
+-------------------------------------------------------------------+

|  4. USB 协议栈与设备驱动层 (USB Core / Hub / Mass Storage / CDC)  |
+-------------------------------------------------------------------+

|  3. 控制器层 (Controller: xHCI / Synopsys DWC3 / EHCI)            |
|     - 管理协议状态机、DMA 传输、角色控制 (Host / Device / OTG)     |
+-------------------------------------------------------------------+

|  2. 物理收发器层 (PHY / SerDes: UPHY / Combo PHY / UTMI)          |
|     - 高速差分信号编解码、时钟恢复、USB2 与 USB3 伴生通道绑定     |
+-------------------------------------------------------------------+

|  1. 引脚复用与电气层 (Pinmux / Pinctrl & Power/Clock)             |
|     - 芯片焊盘功能分配、VBUS 供电开关使能、过流保护 (OC) 引脚     |
+-------------------------------------------------------------------+
```

### 必须理解的 3 个核心物理机制
1. **高速 SerDes 通道复用（Lane Muxing）**：
   现代 SoC 封装引脚有限，高速差分线（SerDes）通常由多个外设共享（如 Jetson 的 UPHY、RK 3588 的 Combo PHY）。同一组差分引脚可能在 PCIe、USB 3.0、SATA 或 DisplayPort 之间切换。用掉一路 USB 3.0，往往意味着必须让出一路 PCIe 或 DP。
2. **USB 3.0 的“伴生握手（Companion Port）”机制**：
   物理上，一个完整的 USB 3.0 接口由 **1 对 USB 2.0 差分线（D+/D-）+ 2 对 USB 3.0 超高速差分线（SSTX/SSRX）** 组成。协议规定设备插入时必须先通过 USB 2.0 完成上电检测、枚举和速率协商，再切换到 3.0 超高速链路。因此，软件设备树中**必须将 `USB3 PHY` 与同一物理插座上的 `USB2 PHY` 显式绑定**。
3. **VBUS 供电与 ID / CC 角色检测**：
   * **纯 Host 接口**：主板对外提供 5 V VBUS 供电。
   * **OTG / Type-C 接口**：需要额外的状态检测机制（传统 Micro-AB 靠 `ID` 引脚电平，现代 Type-C 靠 CC 逻辑芯片如 FUSB 302/TUSB 320），通过 Linux 的 `extcon` 或 `usb-role-switch` 框架通知控制器在 `Host` 和 `Device` 模式间动态切换。

---

## 二、阶段一：硬件原理图与 PCB 审查（软件动手前的必查项）

软件调试卡壳时，有超过 40% 的根因出在硬件设计或焊接上。拿到原理图后应首先核对以下 5 项：

1. **高速通道复用冲突检查**：对照 SoC 官方 Pinmux 表格，确认用于 USB 3.0 的差分对没有被原理图上的 PCIe（如 M.2 接口、网卡）或 SATA 占用。
2. **物理引脚伴生关系建表**：列出载板上每一个 USB 物理插座（Type-A、Type-C、MiniPCIe/M.2 4 G/5 G 模块、板载 Hub）对应的 SoC 引脚编号，形成一张 **“物理插座 ↔ USB 2 编号 ↔ USB 3 编号 ↔ VBUS 控制脚”** 映射表。
3. **AC 耦合（隔直）电容核查**：
   * USB 3.0 的 **TX（发送端）** 差分线上**必须串联 0.1µF（100 nF）交流耦合电容**（靠近发送端放置），RX 端通常由对方设备的 TX 端提供电容。
   * *常见坑点*：芯片-to-芯片直连（如 SoC 直连板载 USB 3.0 Hub 或 5 G 模组）时，双方 TX 线上都必须有 0.1µF 电容，漏焊或错放在 RX 端会导致 USB 3.0 链路训练失败并降速为 2.0。
1. **差分线序（P/N 极性）与阻抗**：
   * USB 2.0（D+/D-）**严禁**反接。
   * USB 3.0（TX+/TX-、RX+/RX-）虽然部分 SoC 支持极性自动翻转（Polarity Inversion），但部分 PHY 需要软件显式配置或不支持翻转，原理图设计阶段应严格保证 P 对 P、N 对 N。差分阻抗需控制为 **90Ω ± 10%**。
5. **VBUS 供电时序与带载能力**：
   * 确认 VBUS 5 V 是**硬件常开（Always-On）**，还是通过负载开关（Load Switch，如 SY 6280/TPS 2051）由 SoC GPIO 控制。
   * 若为 GPIO 控制，核对使能脚（`EN`）是高有效还是低有效，以及过流保护引脚（`OC#`）是否加上拉电阻。

---

## 三、阶段二：BSP 与设备树（DTS）全链路配置

### 1. 底层高速通道分配（Lane Mapping —— 视 SoC 架构而定）
* **NVIDIA Jetson TX 2 系列**：
  TX 2 的 UPHY 通道由电源管理协处理器（BPMP）在开机早期分配。需修改刷机配置文件 `p2771-0000-xxx.conf.common` 中的 `ODMDATA` 掩码（如官方默认 `config-2`，若需 2 路 USB 3 + 3 路 PCIe 则切为 `config-3`），并同步修改设备树中 `pcie-controller` 的 `nvidia,num-lanes`（改为 `2, 1, 1`）以匹配通道拆分。
* **NVIDIA Jetson Xavier / Orin 系列**：
  Xavier 与 Orin 不再通过 `ODMDATA` 切分 UPHY，通道分配直接由 Pinmux 表格生成 `.dtsi` 文件并结合设备树中的 `xusb_padctl` 决定。
* **Rockchip RK 3588 系列**：
  需在设备树中确认 `usbdp_phy`（USB 3.0/DP 复用 PHY）的节点状态。若不用 DP 功能，确保只使能 `&usbdp_phy0_u3` 而不开启 `&dp0`，避免与 DisplayPort 驱动抢占 Combo PHY。

---

### 2. 核心控制器与 PHY 绑定配置（三大主流平台对照）

#### 范式 A：NVIDIA Jetson TX 2 / Xavier（`xusb_padctl` 分离式架构）
Jetson 早期架构将控制器（`tegra_xhci`）、物理焊盘（`pads`）和端口属性（`ports`）分开定义，最关键的是 `nvidia,usb2-companion` 必须与原理图上的物理伴生编号一致：

```dts
/* 1. 控制器节点：声明引用的全部 PHY，数量与顺序必须严格一致 */
tegra_xhci: xhci@3610000 {
    phys = <&{/xusb_padctl@3520000/pads/usb2/lanes/usb2-0}>,
           <&{/xusb_padctl@3520000/pads/usb2/lanes/usb2-3}>,
           <&{/xusb_padctl@3520000/pads/usb3/lanes/usb3-3}>;
    phy-names = "usb2-0", "usb2-3", "usb3-3";
    nvidia,xusb-padctl = <&xusb_padctl>;
    status = "okay";
};

/* 2. Pad 与 Port 节点：定义功能、供电与伴生映射 */
xusb_padctl: xusb_padctl@3520000 {
    status = "okay";
    pads {
        usb2 {
            lanes {
                usb2-0 { nvidia,function = "xusb"; status = "okay"; };
                usb2-3 { nvidia,function = "xusb"; status = "okay"; };
            };
        };
        usb3 {
            lanes {
                usb3-3 { nvidia,function = "xusb"; status = "okay"; };
            };
        };
    };
    ports {
        usb2-0 {
            mode = "otg";                   /* 支持刷机与主从切换 */
            usb-role-switch;                /* 新版内核推荐的字符切换机制 */
            vbus-supply = <&vdd_usb0_vbus>;
            status = "okay";
        };
        usb2-3 {
            mode = "host";                  /* 纯主机模式 */
            vbus-supply = <&battery_reg>;   /* 若硬件为常供电，指向常开 regulator */
            status = "okay";
        };
        usb3-3 {
            nvidia,usb2-companion = <3>;    /* 关键：物理上与 usb2-3 处于同一插座 */
            /* nvidia,usb3-gen1-only = <1>; // 若长走线导致 10Gbps 不稳，可降频锁定 5Gbps */
            status = "okay";
        };
    };
};
```

#### 范式 B：NVIDIA Jetson Orin 系列（L 4 T R 35 / R 36 新一代架构）
Jetson Orin 沿用了 `xusb_padctl` 框架，但在新内核（Linux 5.10 / 5.15）中更规范地使用了 `usb-role-switch` 替代旧版 `extcon`，且支持 USB 3.2 Gen 2（10 Gbps）：

```dts
tegra_xusb: usb@3610000 {
    phys = <&{/bus@0/padctl@3520000/pads/usb2/lanes/usb2-0}>,
           <&{/bus@0/padctl@3520000/pads/usb2/lanes/usb2-1}>,
           <&{/bus@0/padctl@3520000/pads/usb3/lanes/usb3-0}>;
    phy-names = "usb2-0", "usb2-1", "usb3-0";
    nvidia,xusb-padctl = <&xusb_padctl>;
    status = "okay";
};

/* 在 ports 节点中绑定伴生端口，Type-C 接口配合 FUSB302 等芯片实现角色切换 */
ports {
    usb3-0 {
        nvidia,usb2-companion = <0>;
        status = "okay";
    };
};
```

#### 范式 C：Synopsys DWC 3 通用架构（RK 3588 / NXP i.MX 8 MP / TI AM 6 x）
在采用 DWC 3 控制器的平台中，USB 2.0 PHY 和 USB 3.0 PHY 直接作为数组成员写在控制器节点的 `phys` 属性中，二者自动形成伴生关系：

```dts
/* Rockchip RK3588 DWC3 控制器配置示例 */
&usbdrd3_0 {
    status = "okay";
};

&usbdrd_dwc3_0 {
    dr_mode = "host";                       /* 可选 host / peripheral / otg */
    phys = <&u2phy0_otg>, <&usbdp_phy0_u3>; /* 索引 0 为 USB2 PHY，索引 1 为 USB3 PHY */
    phy-names = "usb2-phy", "usb3-phy";
    snps,dis_u2_susphy_quirk;               /* 工程常用：禁用部分休眠特性防兼容问题 */
    snps,dis_u3_susphy_quirk;
    status = "okay";
};

/* 对应的 VBUS 供电 Regulator 定义示例 */
vcc5v0_usb_host: vcc5v0-usb-host-regulator {
    compatible = "regulator-fixed";
    regulator-name = "vcc5v0_usb_host";
    regulator-boot-on;
    regulator-always-on;
    regulator-min-microvolt = <5000000>;
    regulator-max-microvolt = <5000000>;
    enable-active-high;
    gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>; /* 实际控制负载开关的 GPIO */
    pinctrl-names = "default";
    pinctrl-0 = <&vcc5v0_usb_host_en>;
};
```

---

### 3. 解除启动链中的“隐形覆盖”（Device Tree Overlay）
改了设备树却完全不生效，90% 是因为 Bootloader 在启动时动态加载了覆盖插件：
* **Jetson 平台**：检查 `plugin-manager.dtsi`（如 `t18x-common-plugin-manager`），注释掉针对官方载板 EEPROM ID（如 `>=3310-1000-500`）的 `fragment-500-xusb-config` 和 `fragment-500-pcie-config` 节点，防止自定义配置被还原。
* **NXP / TI / 树莓派平台**：检查 U-Boot 环境变量中的 `fdt_overlays`、`overlays` 或 `/boot/extlinux/extlinux.conf` 中的 `FDTOVERLAYS` 配置，确保没有加载冲突的 `.dtbo` 文件。

---

## 四、阶段三：自底向上的运行时验证 SOP

固件烧录启动后，按以下 **5 步由底向上** 验证，快速锁定问题边界：

### Step 1：核对运行时的最终设备树（“抓现行”）
不要只看源码，直接从 `/proc/device-tree/` 读取内核实际解析到的节点，确认修改未被 Overlay 覆盖：
```bash
# 1. 查看 xHCI 控制器实际启用的 PHY 名称列表
xxd /proc/device-tree/xhci@3610000/phy-names
# 或在 Orin / DWC3 平台上查找对应路径：
find /proc/device-tree/ -name "phy-names" | xargs head -n 1

# 2. 查看 Jetson 平台的 UPHY 通道归属（仅 TX2）
ls -l /sys/firmware/devicetree/base/chosen/plugin-manager/odm-data
```

### Step 2：检查内核驱动加载与 PHY 初始化日志
```bash
dmesg | grep -iE "xhci|dwc3|phy|usb|vbus|regulator|extcon"
```
* **正常特征**：看到 `xHCI Host Controller` 注册成功，分配了 `usb1`（2.0 Root Hub）和 `usb2`（3.0 Root Hub）。
* **异常特征**：
  * `phy initialization failed` / `Failed to get PHY`：检查 `phys` 引用路径或时钟/电源依赖。
  * `probe deferral`（延迟探测）：通常是 `vbus-supply` 指向的 GPIO Regulator 或 Type-C `extcon` 芯片驱动尚未就绪或 I 2 C 通信失败。

### Step 3：测量物理层 VBUS 电压与 GPIO 状态
* 用万用表测量 USB 接口的 VBUS 引脚，确认对地电压为 **4.85 V ~ 5.15 V**。
* 若无电压，通过 sysfs 检查对应 GPIO 是否被正确拉高/拉低：
  ```bash
  cat /sys/kernel/debug/gpio
  cat /sys/kernel/debug/regulator/regulator_summary
  ```

### Step 4：检查总线拓扑与协商速率（`lsusb -t`）
插入一个确认完好的 USB 3.0 设备（如 USB 3.0 固态 U 盘），执行 `lsusb -t`：
```text
/:  Bus 02.Port 1: Dev 1, Class=root_hub, Driver=tegra-xusb/4p, 5000M
    |__ Port 3: Dev 2, If 0, Class=Mass Storage, Driver=usb-storage, 5000M
/:  Bus 01.Port 1: Dev 1, Class=root_hub, Driver=tegra-xusb/4p, 480M
```
* **`5000M`（或 `10000M`）**：USB 3.0/3.1 超高速链路握手成功。
* **`480M`**：降速运行在 USB 2.0 高速模式，说明 2.0 通路正常，问题隔离在 USB 3.0 差分线、耦合电容或伴生映射上。

### Step 5：进阶底层寄存器与抓包诊断（疑难杂症专用）
当出现“时好时坏”、“休眠唤醒后掉线”或“特定设备不识别”时，使用内核 DebugFS 查看 xHCI 端口状态寄存器（`PORTSC`）：
```bash
# 查看 xHCI 控制器各端口的物理链路状态（Link State: U0/RxDetect/Polling/Compliance）
cat /sys/kernel/debug/usb/xhci/*/ports/port*/portsc
```
* 若 `Link State` 长期卡在 `Polling` 或 `Compliance Mode`，通常代表 **USB 3.0 物理信号完整性差（眼图闭合）、阻抗不连续或耦合电容异常**，导致链路训练（LTSSM）反复失败。

---

## 五、跨平台高频故障排查矩阵（Troubleshooting Matrix）

| 故障现象 | 概率最高的原因 | 排查与解决方案 |
| :--- | :--- | :--- |
| **1. USB 3.0 设备降速识别为 2.0 (`480M`)** | ① 伴生端口绑定错位<br>② TX 隔直电容漏焊或接反<br>③ 高频走线损耗过大 | ① 核对 `nvidia,usb2-companion`（Jetson）或 DWC 3 `phys` 列表中的 `usb2-phy` 是否与原理图同一物理插座严格对应。<br>② 用万用表蜂鸣档或放大镜检查 USB 3.0 TX 差分线上是否有 **0.1µF 串联电容**（直通则为漏焊）。<br>③ 尝试在设备树添加 `nvidia,usb3-gen1-only = <1>;`（Jetson）或 `maximum-speed = "super-speed";`（DWC 3，限制为 5 Gbps 而非 10 Gbps）。 |
