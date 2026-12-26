**先在 A 建隧道，再从 C 经 B 登录 A。** A 和 B 的 SSH 服务都用 `22`。只有 B 上的转发入口用 `22022`。

| 终端 | 负责的操作 | 示例账号 |
| --- | --- | --- |
| A · Linux 设备 | 建立、保持和关闭隧道 | 用 B 上的 `demo_forward` |
| B · 中转机 | 登记公钥，检查转发端口 | 由管理员操作 |
| C · 研发电脑 | 经 B 登录 A | 先用 B 上的 `demo_jump`，再用 A 上的 `demo_user` |

截图来自本机隔离实验，A、B 用不同的回环地址各自监听 `22`。实际操作时将 `relay.example.org`、账号和密钥路径换成获授权的配置。

## 三台机器如何配合

图中数字对应下方步骤。**5a–5d 只需在 C 执行一条登录命令。**

```mermaid
sequenceDiagram
    participant A as A · Linux 设备
    participant B as B · 中转机
    participant C as C · 研发电脑
    A->>A: 1 检查本机 22
    Note over A,B: 2 A 提供公钥，B 管理员登记
    A->>B: 3 ssh -R 建隧道
    B->>B: 3 监听 22022
    B->>B: 4 用 ss 确认监听
    Note over A,C: 5 在 C 运行一次 ssh -J，触发以下四个动作
    C->>B: 5a 登录跳板
    B->>B: 5b 连接本机 22022
    B-->>A: 5c 沿已有隧道转发
    A->>A: 5d 连接本机 22
    Note over A,C: C 经 B 登录 A，命令在 A 上执行
    C->>B: 6 exit 结束调试会话
    B-->>A: 6 关闭本次转发通道
    Note over A,B: 原隧道仍在，B 继续监听 22022
    A->>B: 7 Ctrl+C 停止隧道
    B->>B: 8 用 ss 确认入口消失
```

| 操作完成后 | A · 设备 | B · 中转机 | C · 研发电脑 |
| --- | --- | --- | --- |
| [第 1 步](SSH%20反向隧道（反向端口转发）与远程设备调试.md#第%201%20步%20A%20检查设备的%20SSH%20服务) 检查设备的 SSH 服务 | 监听 22 | 等待连接 | 未连接 |
| [第 2 步](SSH%20反向隧道（反向端口转发）与远程设备调试.md#第%202%20步%20A%20准备密钥并登记公钥) 准备密钥并登记公钥 | 保管私钥 | 登记 A 的公钥 | 未连接 |
| [第 3 步](SSH%20反向隧道（反向端口转发）与远程设备调试.md#第%203%20步%20A%20建立反向隧道) 建立反向隧道 | 保持到 B 的连接 | 开始监听 22022 | 未连接 |
| [第 4 步](SSH%20反向隧道（反向端口转发）与远程设备调试.md#第%204%20步%20B%20核对转发入口) 核对转发入口 | 隧道保持 | 确认回环监听 | 未连接 |
| [第 5 步](SSH%20反向隧道（反向端口转发）与远程设备调试.md#第%205%20步%20C%20通过%20B%20登录%20A) 通过 B 登录 A | 接受 C 的登录 | 转发会话 | 正在操作 A |
| [第 6 步](SSH%20反向隧道（反向端口转发）与远程设备调试.md#第%206%20步%20C%20退出设备会话) 退出设备会话 | 隧道仍在 | 仍监听 22022 | 回到本地 |
| [第 7 步](SSH%20反向隧道（反向端口转发）与远程设备调试.md#第%207%20步%20A%20停止反向隧道) 停止反向隧道 | 停止转发，22 仍在 | 释放 22022 | 无法再经此入口登录 |
| [第 8 步](SSH%20反向隧道（反向端口转发）与远程设备调试.md#第%208%20步%20B%20确认端口已释放) 确认端口已释放 | 仍监听 22 | 已无转发监听 | 本次调试结束 |

## 现场操作

### 第 1 步 A 检查设备的 SSH 服务

```bash
ss -ltn 'sport = :22'
```

![第 1 步 · A · 检查设备的 SSH 服务](pic/openssh-demo-before.png)

看 `Local Address:Port`。有 `LISTEN` 且监听范围覆盖 `127.0.0.1:22`，再继续。

### 第 2 步 A 准备密钥并登记公钥

只在需要新密钥时生成。已有专用密钥时，直接核对公钥，勿覆盖原文件。

```bash
ssh-keygen -t ed25519 -C demo-device-a -f ~/.ssh/demo_forward_key
ssh-keygen -lf ~/.ssh/demo_forward_key.pub
```

![第 2 步 · A · 准备密钥并登记公钥](pic/openssh-demo-key.png)

核对两次输出的 SHA256 指纹。只把 `~/.ssh/demo_forward_key.pub` 交给 B 的管理员，登记到 `demo_forward` 账号。私钥留在 A。

### 第 3 步 A 建立反向隧道

先核对 B 的主机指纹。运行后保留这个窗口，后续都不要关闭。

```bash
ssh -NT -i ~/.ssh/demo_forward_key \
    -o IdentitiesOnly=yes \
    -o ExitOnForwardFailure=yes \
    -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
    -R 127.0.0.1:22022:127.0.0.1:22 \
    demo_forward@relay.example.org
```

![第 3 步 · A · 建立反向隧道](pic/openssh-demo-tunnel.png)

光标停在空行是正常现象。**保留这个终端**，切到 B 验证。

## 研发端登录

### 第 4 步 B 核对转发入口

```bash
ss -ltn 'sport = :22022'
```

![第 4 步 · B · 核对转发入口](pic/openssh-demo-port.png)

确认 `Local Address:Port` 是 **`127.0.0.1:22022`**。若该列显示监听所有接口，先停隧道，再请管理员核对 [GatewayPorts](https://man.openbsd.org/sshd_config.5#GatewayPorts)。

### 第 5 步 C 通过 B 登录 A

在 C 登录，首次连接时分别核对 B 和 A 的主机指纹。

```bash
ssh -J demo_jump@relay.example.org -p 22022 \
    -o HostKeyAlias=demo-device-a demo_user@127.0.0.1
```

提示符从 `demo@C` 变为 `demo_user@A` 后，在远端运行以下命令。

```bash
uname -s
```

![第 5 步 · C · 通过 B 登录 A](pic/openssh-demo-login.png)

返回 `Linux`，提示符仍是 `demo_user@A`。现在可以在这个窗口调试 A。

## 结束调试

### 第 6 步 C 退出设备会话

```bash
exit
```

![第 6 步 · C · 退出设备会话](pic/openssh-demo-exit.png)

提示符回到 `demo@C`。B 仍监听 `22022`，需要再次登录时直接重复第 5 步。

### 第 7 步 A 停止反向隧道

回到 A 上第 3 步的终端，按 **`Ctrl+C`**。

![第 7 步 · A · 停止反向隧道](pic/openssh-demo-stop.png)

出现 `^C`，提示符回到 `demo@A`。若使用了自动重连工具，也要停止对应进程。

### 第 8 步 B 确认端口已释放

```bash
ss -ltn 'sport = :22022'
```

![第 8 步 · B · 确认端口已释放](pic/openssh-demo-end.png)

与第 4 步对比，只剩表头、没有 `LISTEN` 行即为已释放。请管理员撤销临时授权。

## 第 5 步的转发路径

第 3 步 [`-R`](https://man.openbsd.org/ssh.1#R) 左边的 `127.0.0.1:22022` 属于 B，右边的 `127.0.0.1:22` 属于 A。第 5 步 [`-J`](https://man.openbsd.org/ssh.1#J) 指定 B 为跳板，`-p 22022` 选中 B 上的入口。

| 图中编号 | 方向 | 动作 |
| --- | --- | --- |
| 5a | C → B | 用 demo_jump 登录 B 的 22 端口。 |
| 5b | B → B | B 连接自己的 127.0.0.1:22022。 |
| 5c | B → A | 沿第 3 步建立的隧道转发。 |
| 5d | A → A | A 连接本机 22，验证 C 提供的 demo_user 凭据。 |

## 故障排查

| 失败位置 | 先做什么 |
| --- | --- |
| 第 3 步报 `Permission denied` | 核对 A 的私钥与 B 上 `demo_forward` 登记的公钥。 |
| 第 3 步报 `remote port forwarding failed` | 在 B 执行第 4 步，检查端口占用和转发权限。 |
| 第 5 步报 `Connection refused` | 先查 B 的 `22022`（第 4 步），再查 A 的 `22`（第 1 步）。 |
| 第 5 步认证失败 | 先核对 B 的 `demo_jump`，再核对 A 的 `demo_user`。 |
| 主机指纹发生变化 | 停止连接，向管理员核实主机身份。 |
| 第 8 步仍有监听 | 检查 A 的转发进程和自动重连工具，请管理员确认 B 的端口归属。 |

## 网络中断与自动重连

断线后先在 B 检查旧入口是否释放，再重复第 3–5 步。若获准使用 [autossh](https://manpages.debian.org/bookworm/autossh/autossh.1.en.html)，可把第 3 步的 `ssh -NT` 改成 `autossh -M 0 -NT`。隧道恢复后仍需重新登录 A。

**参数速查**　[密钥文件](https://man.openbsd.org/ssh-keygen.1#FILES) · [转发失败退出](https://man.openbsd.org/ssh_config.5#ExitOnForwardFailure) · [连接保活](https://man.openbsd.org/ssh_config.5#ServerAliveInterval) · [设备别名](https://man.openbsd.org/ssh_config.5#HostKeyAlias)
