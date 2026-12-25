在现代 Linux 发行版中，systemd 作为系统的初始化管理器（init system），负责掌控整个操作系统的启动生命周期。不同于传统 SysVinit 的串行启动，systemd 采用了基于依赖关系的并行启动机制，并通过各类 **`.target` 单元**作为启动过程中的同步检查点（Synchronization Milestones）。

本文结合 Linux 官方手册 `bootup(7)` 的启动流程图，梳理 systemd 的核心启动阶段、图形界面与多用户模式的关系，以及日常运维中常用的 Target 切换与救援操作。

```
cryptsetup-pre.target veritysetup-pre.target
                     |
(various low-level   v
 API VFS mounts:   (various cryptsetup/veritysetup devices...)
 mqueue, configfs,   |
 debugfs, ...)       v
 |                 cryptsetup.target

 |                   |
 |  (various swap    |   local-fs-pre.target   remote-fs-pre.target
 |   devices...)     |    |                     |
 |   |               |    v                     v
 |   v               |   (various mounts and   (network file
 |  swap.target      |    fsck services...)     systems...)
 |   |               |    |                     |
 |   |               |    v                     v
 |   |  (various     |   local-fs.target       remote-fs.target
 |   |   low-level   |    |                     |
 |   |   services:   |    |                     |
 |   |   udevd,      |    |                     |
 |   |   tmpfiles,   |    |                     |
 |   |   random      |    |                     |
 |   |   seed,       |    |                     |
 |   |   sysctl,     |    |                     |
 |   |   ...)        |    |                     |
 |   |   |           |    |                     |
 \___\___|___________|____/                     |
          \          |                          |
           v         v                          |
         sysinit.target                         |
          /    |    \                           |
  _______/     |     \_______                   |
 /             |             \                  |
 v             v             v                  |
(various      (various      (various            |
 timers...)    paths...)     sockets...)        |

 |             |             |                  |
 v             v             v                  |
timers.target paths.target  sockets.target      |

 |             |             |                  |
 |             \______ ______/                  |
 |                    v                         |
 |              basic.target                    |
 |              /     |     \                   |
 |      _______/      |      \_______           |
 |     /              |              \          |
 |     v              v              v          |
 |  display-      (various       (various       |
 |  manager.       system         system        |
 |  service        services       services)     |
 |     |           required          |          |
 |     |           for               v          |
 |     |           graphical     multi-user.    |
 |     |           UIs)          target         |
 |     |              |              |          |
 |     \______________|______________/          |
 |                    |                         |
 |                    v                         |
 |              graphical.target                |
 |                                              |
 \____________________ _________________________/
                      v
              (additional network
               or late services...)

----------------------------------------------------------------
【独立救援分支（绕开上述主干流程）】

sysinit.target ──> rescue.service ──> rescue.target

(直接启动，不经过 sysinit.target)：
                   emergency.service ──> emergency.target
```
---

## 一、 systemd 启动全流程概览

根据 `bootup(7)` 的架构设计，Linux 从内核交接控制权到进入最终用户环境，主要经历以下四个阶段：

### 1 . 底层硬件与本地存储就绪（`sysinit.target`）

在常规系统服务运行之前，系统必须先准备好内核接口与本地存储设备：

- **底层环境初始化**：并行挂载虚拟文件系统（如 `debugfs`、`configfs`），启动设备管理器（`udevd`）、临时文件清理（`tmpfiles`）以及内核参数配置（`sysctl`）。
- **本地存储与加密卷**：依次完成加密分区解密（`cryptsetup.target`）、交换空间激活（`swap.target`）、磁盘完整性检查（`fsck`）以及 `/etc/fstab` 中的本地文件系统挂载（`local-fs.target`）。
- **汇聚点**：上述所有底层任务均汇聚于 **`sysinit.target`**，标志着本地基础运行环境已就绪。

### 2 . 核心系统接口初始化（`basic.target`）

`sysinit.target` 达成后，systemd 开始准备常规后台服务所需的调度与通信机制：

- **`timers.target`**：激活定时任务单元（替代传统 cron）。
- **`paths.target`**：启动文件与目录路径监控单元。
- **`sockets.target`**：预先打开网络与进程间通信（IPC）套接字，使支持 Socket 激活的服务能够高度并行启动。
- **汇聚点**：三者共同汇聚至 **`basic.target`**，这是绝大多数普通系统守护进程（Daemon）启动的前置基线。

### 3 . 远程存储挂载（右侧分支）

在网络环境与本地初始化就绪后，系统通过 `remote-cryptsetup.target` 和 `remote-fs.target` 挂载 NFS、SMB 等网络文件系统。

### 4 . 最终运行目标（`multi-user.target` 与 `graphical.target`）

在启动流程图的底部，系统会根据预设目标进入最终的运行状态。**图形界面状态（`graphical.target`）本质上是多用户状态（`multi-user.target`）的“超集”**，两者呈现包含与递进关系：

|对比维度|多用户文本模式 (`multi-user.target`)|完整图形界面模式 (`graphical.target`)|
|---|---|---|
|**依赖层级**|**基础层**：依赖 `basic.target` 就绪即可启动。|**上层扩展**：强依赖 `multi-user.target`，在其基础上叠加图形服务。|
|**包含服务**|网络服务、SSH、数据库、常规后台进程及文本终端登录（`getty`）。|包含 `multi-user.target` 的全部服务，额外拉起显示管理器（GDM/LightDM）与桌面环境。|
|**适用场景**|无显示器的服务器环境，或需要释放显卡/内存资源的场景。|日常办公与桌面版 Linux 发行版的默认启动状态。|


---

## 二、实战操作：关闭与切换图形界面

在实际运维中，我们经常需要在图形界面与纯命令行之间切换。`systemctl` 提供了**临时切换**与**永久修改默认项**两种方式：

### 1 . 临时关闭图形界面（立即生效，重启恢复）

如果只需暂时释放显卡或内存资源，可使用 `isolate` 命令将当前状态退回至上一层的 `multi-user.target`：

```
# 立即退出桌面环境，切换至纯命令行 TTY 界面
sudo systemctl isolate multi-user.target

# 若需重新拉起桌面环境
sudo systemctl isolate graphical.target
```


### 2 . 永久关闭图形界面（修改开机默认启动项）

如果希望系统每次开机都直接进入纯命令行模式（常见于服务器部署）：

```
# 设置开机默认进入多用户命令行模式
sudo systemctl set-default multi-user.target

# 恢复开机默认进入图形桌面
sudo systemctl set-default graphical.target

# 查看当前默认的启动目标
systemctl get-default
```


> **原理小贴士：为什么命令叫 `set-default`？**  
> 在 systemd 的设计哲学中，它不区分“UI 模式”或“服务器模式”，所有启动状态均被抽象为平等的 `.target`。内核启动后，systemd 只认一个固定的总入口文件—— `/etc/systemd/system/default.target`（它本质上是一个软链接）。执行 `systemctl set-default <目标>`，实质上就是修改这个软链接的指向。

---

## 三、其他可用的系统 Target 与极端救援模式

除了日常使用的 `graphical.target` 和 `multi-user.target`，任何配置了 `AllowIsolate=yes` 的 `.target` 单元都可以作为启动目标（可通过 `systemctl list-units --type=target --all` 查看）。在系统出现故障时，以下两个特殊的维护目标尤为关键：

### 1 . 救援模式（`rescue.target`）

- **启动流程位置**：位于 `sysinit.target` 之后（对应启动图右侧的独立虚线分支）。
- **行为特征**：它会等待本地文件系统挂载完成、底层设备服务就绪，但**跳过网络和所有常规后台服务**，直接启动 `rescue.service` 提供一个单用户 `root` 命令行。适用于常规系统配置错误或密码重置。

### 2 . 紧急模式（`emergency.target`）

- **启动流程位置**：比 `rescue.target` 更为极简，完全绕开启动图中的主干流程。
- **行为特征**：启动 `emergency.target` 时，系统**直接跳过 `sysinit.target` 和 `basic.target`**——不执行 `fsck`、不挂载 `/etc/fstab` 中的其他分区、不启用 `swap`，也不启动任何底层初始化服务，**几乎只拉起 `emergency.service`**（调用 `sulogin` 提供最原始的 Shell）。
- **注意事项**：进入紧急模式后，根文件系统（`/`）通常处于**只读（Read-Only）**状态。修复前需手动执行重新挂载命令：

    ```bash
    mount -o remount,rw /
    ```

    
- **适用场景**：当 `/etc/fstab` 配置错误导致系统无法挂载磁盘、连 `rescue.target` 都无法进入时的最后抢救手段。

## 查看 systemd 服务关系
### 1. 查看启动顺序

```text
systemd-analyze plot > order.svg
```

浏览器打开 svg 文件，显示 service 启动顺序，如图所示：

![](./pic/image-1.png)

### 2. 查看依赖关系

```bash
systemctl list-dependencies systemd-journald.service
systemctl list-dependencies --all systemd-journald.service
```

该命令显示指定单元的依赖树，默认不会递归展开所有服务。示例中的 `systemd-journald.service` 可以换成要查的实际单元名。

![](./pic/image.png)