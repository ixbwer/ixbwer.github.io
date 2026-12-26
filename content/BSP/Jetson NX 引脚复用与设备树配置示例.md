
以 Xavier NX 外接 SPI Flash 为例，先根据原理图把引脚从 GPIO 切换到 SPI3，再在内核设备树中声明 SPI 设备。检查时分两步走。反编译最终的 DTB，确认内核将读到的设备描述。上板后再读引脚寄存器，确认实际的复用和上下拉配置。

## Pinmux 配置

### 从原理图找到引脚

在原理图上找到 SPI 信号对应的模组引脚号，再打开 [Jetson Xavier NX Pinmux Table v1.06](https://developer.nvidia.com/downloads/jetson-xavier-nx-pinmux-configuration-template-v106)，按引脚号查表。以 106 和 108 为例，先看 `Customer Usage` 一栏。如果还是 `GPIO3_PY.00` 和 `GPIO3_PY.01`，就需要修改引脚复用功能。

![图 1-1 · Xavier NX 的模组引脚号和芯片信号对照](pic/xavier-nx-spi-pin-map.png)

图 1-1 中，106 号引脚在 `Module Pin Name` 一栏叫 `SPI1_SCK`，在 `Xavier Signal` 一栏叫 `SPI3_SCK`。108 号引脚同样对应 `SPI1_MISO` 和 `SPI3_MISO`。所以按模组引脚号查表，后面查控制器的寄存器基地址时用 SPI3。

### 设置复用功能、方向和初始状态

看图 1-2 下半部分。SCK、MISO 和 MOSI 共用，外设接 CS0 还是 CS1，要根据原理图确认。这里用 CS1，对应模组的 112 号引脚。

![图 1-2 · Xavier NX 的两组 SPI 接口和片选连接](pic/xavier-nx-spi-connections.png)

先修改 `Customer Usage`，再设置 `Pin Direction` 和 `Initial State`。下表按 Jetson 作主机时的信号方向填写。

| 模组引脚 | 信号 | 修改前（GPIO） | Customer Usage | Pin Direction | Initial State |
| --- | --- | --- | --- | --- | --- |
| 106 | SCK | `GPIO3_PY.00` | `SPI3_SCK` | Output | 下拉（Int PD） |
| 108 | MISO | `GPIO3_PY.01` | `SPI3_DIN` | Input | 下拉（Int PD） |
| 104 | MOSI | `GPIO3_PY.02` | `SPI3_DOUT` | Output | 下拉（Int PD） |
| 110 | CS0 | `GPIO3_PY.03` | `SPI3_CS0` | Output | 上拉（Int PU） |
| 112 | CS1 | `GPIO3_PY.04` | `SPI3_CS1` | Output | 上拉（Int PU） |

本例要求片选线初始为高，时钟和数据线初始下拉。也可以在驱动初始化时设置，但要在首次使用引脚前完成。实际上下拉还要结合外部电路和 Flash 手册确认。

如果表格里的名字与 CFG 中的名字对不上，可以对照图 1-3。比如 108 号引脚在表中选 `SPI3_DIN`，在引脚配置中查 `spi3_miso_py1`。

![图 1-3 · 反编译 Xavier NX 的 40 针扩展接口 DTBO，查找 SPI3 的五个引脚名](pic/xavier-nx-spi-pads.png)

图 1-3 只用来核对引脚名。表中 106、108 等是模组连接器的编号，接开发套件的 40 针排针时要再查载板原理图。

### 生成 DTSI 和 CFG

在 Excel 模板中点击 **Generate DT File**，会生成以下三份文件。

- `tegra19x-jetson_xavier_nx_module-pinmux.dtsi`
- `tegra19x-jetson_xavier_nx_module-gpio-default.dtsi`
- `tegra19x-jetson_xavier_nx_module-padvoltage-default.dtsi`

下面的 `--pinmux` 命令只用前两份。把文件复制到 `Linux_for_Tegra/kernel/pinmux/t19x/`，对照目录下的 `README.txt` 检查脚本参数。第三份用于焊盘电压配置，按对应 BSP 的说明另行处理。

用下面的命令生成 `galen.cfg`，重复修改时可将命令放入脚本。

```bash
python pinmux-dts2cfg.py --pinmux \
  addr_info.txt gpio_addr_info.txt por_val.txt \
  --mandatory_pinmux_file mandatory_pinmux.txt \
  tegra19x-jetson_xavier_nx_module-pinmux.dtsi \
  tegra19x-jetson_xavier_nx_module-gpio-default.dtsi \
  1.0 > galen.cfg
```

### 核对 SPI3 的五条寄存器配置

在 `galen.cfg` 中按 `spi3_` 查找这五项。下面是按上述方向和上下拉设置的一组示例值。上板比对时，同时核对地址和数值，以当前表格实际生成的 CFG 为准。

```text
pinmux.0x0243d048 = 0x00000404; # spi3_sck_py0: spi3, pull-down, tristate-disable, input-disable, io_high_voltage-disable, lpdr-disable
pinmux.0x0243d008 = 0x00000454; # spi3_miso_py1: spi3, pull-down, tristate-enable, input-enable, io_high_voltage-disable, lpdr-disable
pinmux.0x0243d060 = 0x00000404; # spi3_mosi_py2: spi3, pull-down, tristate-disable, input-disable, io_high_voltage-disable, lpdr-disable
pinmux.0x0243d018 = 0x00000408; # spi3_cs0_py3: spi3, pull-up, tristate-disable, input-disable, io_high_voltage-disable, lpdr-disable
pinmux.0x0243d028 = 0x00000408; # spi3_cs1_py4: spi3, pull-up, tristate-disable, input-disable, io_high_voltage-disable, lpdr-disable
```

### 确认 BCT 使用的 CFG

`Linux_for_Tegra/bootloader/t186ref/BCT/` 下面有很多 CFG 文件，怎么确定要改哪一个？

从目标平台的烧录脚本 `flash.sh` 找到板型对应的 `.conf` 文件，再顺着它引用的配置往下查。以 Xavier NX 为例，如果最终选用的是 `tegra19x-mb1-pinmux-p3668-a01.cfg`，就在这份文件中核对上面五项。

> [!warning] 烧录前先确认更新范围
> 确认当前板型和 BSP 是否支持单独更新 BCT。需要整机烧录时，先备份板上数据。只更新内核 DTB 不会把上面生成的 Pinmux CFG 一起写进去。

## 内核设备树修改

### 定位实际参与构建的 DTS

从烧录脚本确认目标板选用的 DTB，再回到工程中找到对应的顶层 DTS。Xavier NX 示例路径为 `source/kernel_src/hardware/nvidia/platform/t19x/jakku/kernel-dts/tegra194-p3668-all-p3509-0000.dts`。

顶层 DTS 会包含多份 DTSI，同一个设备节点可能在多处被定义或修改。沿包含关系查找 SPI 控制器节点，最后用构建产物核对生效的属性。

### 添加 SPI Flash 设备节点

在 Xavier 芯片手册中查 SPI3 的寄存器基地址，也可以直接读开发套件的 DTB。图 2-1 中 `reg` 返回 `0 3230000 0 10000`，前两个数给出基地址 `0x03230000`，对应 `spi@3230000`。

![图 2-1 · 从 Xavier NX 官方 DTB 读取 SPI3 基地址、状态和子节点](pic/xavier-nx-spi3-reg.png)

图中已经有 `spi@0` 和 `spi@1`。本例将片选 1 改接支持 JEDEC ID 识别的 SPI NOR Flash，保留片选 0 和控制器的其他配置。

在板级 DTS 中，用 `flash@1` 替换原来的 `spi@1`。如果原节点定义在 DTSI 中，先在板级 DTS 中禁用原节点，避免两个设备同时占用片选 1。下面只列出相关部分。

```dts
spi@3230000 {
    status = "okay";
    flash@1 {
        compatible = "jedec,spi-nor";
        reg = <0x1>;
        spi-max-frequency = <10000000>;
    };
};
```

子节点 `flash@1` 使用片选 1，对应上表的 112 号引脚。这里以 10 MHz 为例，实际最高频率根据 Flash 手册和板上信号质量确定。如果外围电路还需要复位或信号切换引脚，按实际接线和驱动支持的属性配置。

按工程原有构建流程处理头文件、宏和 DTSI，生成目标板的 DTB，再进行下面的检查。

## DTS 与 DTB 互转

### DTB 反编译为 DTS

内核源码树中的工具位于 `scripts/dtc/`。在该目录下可用 `./dtc`，若工具已在 `PATH` 中则直接用 `dtc`。将 `board.dtb` 替换为实际构建产物的路径，每次指定一个输入和一个新的输出文件，避免通配符展开为多个参数。

```bash
./dtc -I dtb -O dts -o board.check.dts board.dtb
```

打开 `board.check.dts`，搜索 `spi@3230000`，检查控制器是否启用、`flash@1` 是否存在，以及 `compatible`、`reg` 和 `spi-max-frequency` 是否符合预期。

![图 3-1 · 在 Xavier NX 开发套件 DTB 副本上核对片选 1 修改前后的属性](pic/xavier-nx-spi3-cs1.png)

图 3-1 中，`original.dtb` 是开发套件的原始文件，`board.dtb` 是按本例修改后重新编译的副本。片选 0 仍保留 `spi@0`，片选 1 由 `spi@1` 改为 `flash@1`。按新的节点名检查。

```bash
fdtget -t s board.dtb /spi@3230000/flash@1 compatible
fdtget -t u board.dtb /spi@3230000/flash@1 reg
fdtget -t u board.dtb /spi@3230000/flash@1 spi-max-frequency
```

按本例应分别读到 `jedec,spi-nor`、`1` 和 `10000000`。注意 `dtc` 的 `-I` 指定输入格式，`-O` 指定输出格式，`-o` 指定输出文件名。

### DTS 编译为 DTB

下面用 **Tegra186** 的文件演示往返转换。前面的 Xavier NX 使用 Tegra194，两组示例的 DTB 文件不能混用。

```bash
dtc -I dtb -O dts -o test.dts kernel/dtb/tegra186-quill-p3310-1000-c03-00-base.dtb
dtc -I dts -O dtb -o test.rebuilt.dtb test.dts
dtc -I dtb -O dts -o test.check.dts test.rebuilt.dtb
```

保留原始 DTB，比较 `test.dts` 和 `test.check.dts` 中关心的节点、属性和引用。反编译能还原设备树内容，但无法完整恢复源码注释、预处理宏和 DTSI 的文件划分。

## 上板验证

按目标板的烧录流程更新 BCT 和内核 DTB 后，在目标板上分别查看 GPIO 状态和引脚复用寄存器。

```bash
sudo cat /sys/kernel/debug/gpio
sudo cat /sys/kernel/debug/tegra_pinctrl_reg | grep spi
```

- **反编译结果缺少设备节点**　回查顶层 DTS、包含的 DTSI 和烧录脚本选择的 DTB。
- **设备节点正确，但引脚配置不符**　把寄存器读数与 [SPI3 的五条配置](Jetson%20NX%20引脚复用与设备树配置示例.md#核对%20SPI3%20的五条寄存器配置) 逐项对照，再核对 BCT 选用的 CFG。


**核对资料**　[NVIDIA Jetson Linux R32.7.6 · Xavier NX 载板适配](https://docs.nvidia.com/jetson/archives/l4t-archived/l4t-3276/Tegra%20Linux%20Driver%20Package%20Development%20Guide/adaptation_and_bringup_xavier_nx.html) · [Linux 4.9 SPI NOR 设备树绑定](https://raw.githubusercontent.com/torvalds/linux/v4.9/Documentation/devicetree/bindings/mtd/jedec%2Cspi-nor.txt) · [Device Tree Compiler 手册](https://manpages.debian.org/bookworm/device-tree-compiler/dtc.1.en.html)
