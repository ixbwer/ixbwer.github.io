# Linux 4G/5G 模块调试

插上模块，`lsusb` 能看到设备，浏览器也能打开网页。流量就一定走了蜂窝网络吗？**保留有线和 Wi-Fi 连接，把测试流量绑定到蜂窝网卡**，就能单独验证这条链路。

以下以一台 Linux 主机、一个 USB 蜂窝模块和一张已开通数据业务的 SIM 卡为例。主流程使用 ModemManager 和 NetworkManager，示例按 IPv4 测试。

![从模块识别、驻网、拨号到指定网卡验证和稳定性测试的五步排查图](pic/linux-wwan-debug.png)

## 1. 识别模块

```bash
lsusb
lsusb -t
mmcli -L
nmcli device status
```

- `lsusb` 没有模块条目，先查供电、USB 数据线和接口。
- USB 已识别，但 `mmcli -L` 找不到模块，查看 `lsusb -t` 的驱动绑定和 `systemctl status ModemManager`。
- 如果看到 `/Modem/0`，后面就用 `mmcli -m 0`。重插或复位后重新查询编号。

## 2. 检查 SIM 和驻网

```bash
nmcli radio wwan
mmcli -m 0
```

若蜂窝无线开关为 `disabled`，执行 `sudo nmcli radio wwan on`，等待模块搜网后再查。

| 观察项 | 如何判断 |
| --- | --- |
| SIM 和锁状态 | 未识别 SIM 时检查卡座。提示 `sim-pin` 时先用正确的 PIN 解锁 |
| `registration` | `home` 表示已在本地网络注册，`roaming` 表示漫游。持续 `searching` 时查天线和覆盖 |
| `access tech` | 记录当前上报的 LTE 或 5G NR。模块支持 5G，也可能实际驻留在 LTE |

**用串口排查时**，在未被管理服务占用的 AT 端口逐条发送。以下是典型响应，具体以对应型号的手册为准。

| AT 指令 | 示例响应 | 含义 |
| --- | --- | --- |
| `AT+CPIN?` | `+CPIN: READY` | SIM 就绪 |
| `AT+CSQ` | `+CSQ: 17,99` | 第一项为信号强度指示值，不能据此判断是否已联网 |
| `AT+CEREG?` | `+CEREG: 0,1` | EPS 注册状态看第二项，1 为本地，5 为漫游 |
| `AT+C5GREG?` | `+C5GREG: 0,1` | 查询 5GS 注册，需模块支持 |
| `AT+CGDCONT?` | 按上下文列出 APN | 核对接入点名称 |

## 3. 建立数据连接

### 方式一　NetworkManager 管理拨号

APN 由运营商或专网管理员提供。下面的 `gsm` 是 NetworkManager 的连接类型，也适用于 LTE 和 5G 模块。

```bash
# 仅首次创建，输入这张卡的实际 APN
read -r -p 'APN: ' APN
sudo nmcli connection add type gsm ifname '*' con-name cell-test \
  gsm.apn "$APN" connection.autoconnect no

# 后续直接激活已有配置
sudo nmcli connection up cell-test
nmcli -f GENERAL,IP4,IP6 connection show cell-test
ip -br address
```

用 `mmcli -m 0` 找到当前 Bearer 编号。例如路径以 `/Bearer/2` 结尾，就执行 `mmcli -b 2`，查看 `interface`。记录拿到 IP 的**数据网卡**，如 `wwan0`。拨号失败时查看本次启动日志。

```bash
sudo journalctl -b -u ModemManager -u NetworkManager -n 60 --no-pager
```

### 方式二　华为 ME909s 的 NDIS 示例

仅适用于支持 `^NDISDUP` 的固件、已配置 APN 的上下文 1 和由主机手动管理的 `usb0`。与方式一任选其一。

| 顺序 | 操作位置 | 操作 |
| --- | --- | --- |
| 1 | Linux 终端 | `sudo ip link set usb0 up` |
| 2 | AT 串口 | 发送 `AT^NDISDUP=1,1`，等待数据连接建立 |
| 3 | Linux 终端 | `sudo udhcpc -i usb0 -n -q`，再用 `ip -br addr show usb0` 核对地址 |

AT 返回 `OK` 只表示命令已被接受。两种方式都要继续验证实际流量。

## 4. 确认流量走蜂窝网卡

把 `IF` 改为上一步的数据网卡。公网示例使用 IPv4，专网卡请换成网内允许访问的测试地址和业务 URL。

```bash
IF=wwan0
ip -4 addr show dev "$IF"
ip -4 route get 1.1.1.1 oif "$IF"
ping -4 -I "$IF" -c 5 1.1.1.1
curl -4 --noproxy '*' --interface "$IF" --max-time 15 -I https://example.com/
```

- **没有 IPv4 地址**　先确认套餐是否只分配 IPv6，再查 APN 和地址配置。
- **ping 超时，HTTP 有响应**　目标可能限制 ICMP。以实际业务请求为准。
- **IP 可达，域名解析失败**　检查 DNS。若系统使用 systemd-resolved，执行 `resolvectl query -i "$IF" example.com` 单独验证该链路的解析。

## 5. 测试稳定性和速率

在自己的测速服务器上运行 `iperf3 -s`。客户端沿用上一步的 `IF`，使用支持 `--bind-dev` 的 iperf3。测速会消耗套餐流量。

```bash
read -r -p '测速服务器 IPv4: ' SERVER
sudo iperf3 -c "$SERVER" --bind-dev "$IF" -t 10      # 上行
sudo iperf3 -c "$SERVER" --bind-dev "$IF" -t 10 -R   # 下行
```

| 测试 | 操作 | 记录 |
| --- | --- | --- |
| 冷启动和热重启 | 分别断电再上电、执行系统重启。每轮重新识别模块并激活连接 | 从开机到首次业务请求成功的耗时、首个失败步骤 |
| 性能对比 | 固定服务器和测试时长，每组测 3 次 | 网络制式、丢包率、平均往返时延、上下行速率中位数 |
| 环境变化 | 分别改变位置、遮挡、温度或振动条件，每轮只改变一项 | 信号变化、USB 是否掉线、重新驻网耗时 |

自动化测试时，为识别、驻网、拨号和业务访问分别设置超时。每轮记录首个失败步骤，区分“设备没识别”和“已联网但业务不通”。分享日志前遮盖 IMEI、IMSI、ICCID 和专网地址。

测试完成后，方式一执行 `sudo nmcli connection down cell-test`，方式二在 AT 串口发送 `AT^NDISDUP=1,0`。

## 参考资料

[ModemManager 的 LTE 地址配置](https://modemmanager.org/docs/modemmanager/ip-connectivity-setup-in-lte-modems/) · [NetworkManager 蜂窝连接参数](https://networkmanager.dev/docs/api/latest/settings-gsm.html) · [移远 5G 模块 AT 手册](https://www.quectel.com/content/uploads/2025/09/Quectel_RG520NRG525FRG5x0FRM5x0N_Series_AT_Commands_Manual_V1.1.pdf#page=82) · [iperf3 参数](https://software.es.net/iperf/invoking.html)
