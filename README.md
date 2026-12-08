# 壁虎 Behoo · 适用于 华硕路由器 官改/梅林固件的 网络代理插件

壁虎 Behoo (顾名思义) 是面向已启用 Koolshare / Koolcenter 软件中心的梅林改版和华硕官改固件的路由器网络代理插件。
A practical censorship-circumvention project in network security.

当前离线包版本 **v0.1.12** · [安装包与机型](#安装包与机型) · [安装与使用](#安装与使用) · [界面预览](#界面预览)

## 功能

| 功能 | 支持内容 |
| --- | --- |
| 订阅管理 | 导入 **壁虎 JSON v1** 和 **Clash YAML**。查看订阅用量、到期时间及更新状态，支持手动和定时更新。 |
| XHTTP | 支持订阅中的 **VLESS + XHTTP** 节点，节点参数遵循 [Mihomo 的 XHTTP 配置说明](https://github.com/MetaCubeX/Meta-Docs/blob/main/docs/config/proxies/transport.md)。 |
| 线路配置 | 四步向导依次选择订阅、规则或全局模式、网络出口，再确认配置。可手动选线，也可由 Mihomo 按延迟自动选择出口。 |
| 设备接管 | 按主 LAN 设备的 MAC 地址设置「通过代理」或「直连」。新设备默认直连，可单独添加接管设备。 |
| 代理入口 | 支持透明代理，也可在局域网设备上手动配置 **HTTP / SOCKS5**。 |
| 状态与流量 | 查看连接状态、当前默认出口、最近 60 秒的上下行速率及活跃连接。可按目标、来源设备或出口搜索连接。 |
| 更新与启动 | 支持开机启动。订阅可优先直连或优先代理更新，另一路径可用时自动重试。配置通过 Mihomo 校验后才应用，启动失败时尝试恢复上一份可用配置。 |


## 界面预览

截图取自当前版本的插件页面。连接、流量、订阅与设备均为本地演示数据。

| 连接概览 | 四步线路配置 |
| --- | --- |
| ![连接概览，显示代理开关、实时流量、当前线路和局域网设备](docs/screenshots/overview.jpg) | ![线路配置，显示订阅、网络模式、网络出口和确认四个步骤](docs/screenshots/routing.jpg) |
| **我的订阅** | **局域网设备** |
| ![订阅列表，显示流量用量、到期时间和更新操作](docs/screenshots/subscriptions.jpg) | ![局域网设备列表，可逐台选择通过代理或直连](docs/screenshots/devices.jpg) |
| **当前连接** | **插件设置** |
| ![当前连接表，显示目标、来源设备、出口和下载量](docs/screenshots/connections.jpg) | ![插件设置，包含接管方式、开机启动和订阅更新选项](docs/screenshots/settings.jpg) |

## 安装包与机型

安装包以 **固件平台及用户态位数** 区分。一个版本包含下表七种离线包。机型是对应固件平台的选型示例，安装由检测到的固件环境决定。

| 平台 | 固件用户态及 SoC | 机型示例 | v0.1.12 离线包 |
| --- | --- | --- | --- |
| `arm` | ARMv7 32 位，旧 Broadcom BCM4708 / BCM4709 | RT-AC68U、RT-AC88U、RT-AC3100、RT-AC5300、R6300v2 | `behoo_arm_0.1.12.tar.gz` |
| `hnd` | ARMv7 32 位，Broadcom HND BCM6750 / BCM6755 / BCM6756 | RT-AX56U、RT-AX56U V2、RT-AX58U、RT-AX82U、RT-AX1800、TUF-AX3000、TUF-AX3000 V2、TUF-AX5400、ZenWiFi XT8、ZenWiFi XD4、RAX50、RAX70 | `behoo_hnd_0.1.12.tar.gz` |
| `hnd_v8` | ARM64 64 位，Broadcom HND BCM4906 / BCM4908 / BCM4912 / BCM4916 | RT-AC86U、GT-AC2900、GT-AC5300、RT-AX68U、RT-AX86U、RT-AX86U Pro、RT-AX88U、RT-AX92U、GT-AX11000、GT-AX11000 Pro、GT-AXE11000、GT-AX6000、ZenWiFi Pro XT12、RAX80、RT-BE86U、RT-BE88U、RT-BE96U、GT-BE96、GT-BE98 Pro | `behoo_hnd_v8_0.1.12.tar.gz` |
| `qca` | ARMv7 32 位，Qualcomm IPQ806x / IPQ807x 固件平台 | RT-AX89X | `behoo_qca_0.1.12.tar.gz` |
| `mtk` | ARM64 64 位，MediaTek MT798x / MT799x 固件平台 | TX-AX6000、TUF-AX4200Q、GS7、ZenWiFi BT8P | `behoo_mtk_0.1.12.tar.gz` |
| `ipq32` | ARMv7 32 位，Qualcomm IPQ53xx / IPQ54xx 固件平台 | ZenWiFi BD4 | `behoo_ipq32_0.1.12.tar.gz` |
| `ipq64` | ARM64 64 位，Qualcomm IPQ53xx / IPQ54xx 固件平台 | TUF-BE6500 | `behoo_ipq64_0.1.12.tar.gz` |

```sh
nvram get odmpid
nvram get productid
uname -m
uname -r
od -An -t u1 -j 4 -N 1 /bin/busybox
```

离线包均已交叉编译并通过 SHA256 校验。

## 安装与使用

1. 在路由器后台打开已启用的 **Koolshare / Koolcenter 软件中心**。
2. 进入 **离线安装**，上传和固件平台匹配的 `behoo_<平台>_<版本>.tar.gz`，并查看安装日志。
3. 打开 **壁虎 Behoo**，点 **添加订阅**，填入订阅地址。在线路配置里选好模式和出口，点 **应用配置**。
4. 使用透明代理时，在 **局域网设备** 为一台设备选择 **通过代理**并应用。回到 **连接概览** 开启代理，再查看状态和当前连接。
5. 卸载可在软件中心操作。卸载会停止代理、撤销壁虎接管规则与启动钩子，并删除本机壁虎订阅和设置。

### 接管方式

| 工作方式 | 实际行为 |
| --- | --- |
| 透明代理 · IPv4 TCP / UDP | 固件支持 TPROXY 时，接管主 LAN 已选设备的公网 IPv4 TCP 和 UDP。 |
| 透明代理 · IPv4 仅 TCP | TPROXY 探测失败时采用 REDIRECT，接管主 LAN 已选设备的公网 IPv4 TCP。 |
| HTTP / SOCKS5 | 在需要代理的设备上，将代理地址设为路由器 LAN IPv4，端口为 `17990`。 |

透明模式也会处理已选设备发往路由器 IPv4 地址的标准 DNS 请求。

### 安装所需空间

以下按 v0.1.12 的实际安装包统计。JFFS 一栏估算正常安装写入的文件大小，升级暂存空间、软件中心预留空间以及订阅数据和规则库另计。

| 平台 | 离线包 | 写入 JFFS | 默认解压到 `/tmp` 的内核 |
| --- | ---: | ---: | ---: |
| `arm` | 15.0 MiB | 18.7 MiB | 33.0 MiB |
| `hnd`、`qca`、`ipq32` | 17.7 MiB | 22.2 MiB | 39.3 MiB |
| `hnd_v8`、`mtk`、`ipq64` | 17.0 MiB | 21.2 MiB | 39.0 MiB |

默认将压缩内核保存在 JFFS，校验或运行时解压到 `/tmp`。空间不足时，可将内核装到允许执行程序的 USB 文件系统。以下以 `hnd_v8` 为例，实际操作时替换挂载点和离线包名。订阅及插件设置存储在软件中心分区。

```sh
mkdir -p /tmp/mnt/USB/behoo-install /tmp/mnt/USB/behoo
tar -xzf /tmp/mnt/USB/behoo_hnd_v8_0.1.12.tar.gz -C /tmp/mnt/USB/behoo-install
BEHOO_STORAGE=/tmp/mnt/USB/behoo /bin/sh /tmp/mnt/USB/behoo-install/behoo/install.sh
```
