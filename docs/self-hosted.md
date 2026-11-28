# 有自己的 VPS：远程桌面自搭指南

[← 返回主指南](../README.md)

已有一台 VPS，可以用它搭建自己的私有网络，再沿用主指南中的 RDP / VNC 和跨平台客户端。桌面运行在被控设备上，VPS 负责组网、转发或中继，不需要为了转发而安装图形桌面。

本文提供操作顺序与验收方法，不附部署脚本或可直接导入的配置。安装命令、版本要求与字段格式以链接的官方文档为准。下列路线是文档参考，尚未在本项目中完成自搭部署实测。

## 先选路线

| 路线 | 两端使用什么 | VPS 的角色 | 桌面数据路径 |
| --- | --- | --- | --- |
| **A · WireGuard 星型组网** | WireGuard | VPN 转发节点 | 固定经过 VPS |
| **B · 自托管 NetBird** | NetBird | 控制、信令与自建中继等服务 | 可直连；无法直连时按可用中继回退 |
| **C · Headscale + DERP** | Tailscale 客户端 | 自建控制端与中继 | 可直连；无法直连时使用配置的中继 |

少量设备、希望明确控制网络路径，可从 A 开始。希望由系统管理设备与连接协商，可考虑 B。C 适合不想依赖托管控制服务、但接受 Tailscale 客户端的用户；它并不是“无需 Tailscale 客户端”的方案。

## 开始前准备

| 项目 | 用户需要完成的准备 |
| --- | --- |
| VPS | 可管理的 Linux 系统、稳定公网入口、足够的带宽与流量额度 |
| 网络可达性 | 控制端和被控端都能访问 VPS；核对运营商、云安全组和主机防火墙是否允许所需协议 |
| 域名与证书 | B、C 按对应官方部署要求准备域名与可信 TLS；A 的基础组网可以使用公网地址，不要求 HTTPS 域名 |
| 地址规划 | 选择与现有局域网、其他 VPN 不重叠的私有网段，为设备分配独立地址 |
| 被控设备 | 系统和桌面环境支持所需远程桌面模式；参见主指南的平台限制 |
| 运维 | 能保管密钥、续期证书、更新服务，并在失联时通过云控制台恢复 VPS |

选择 VPS 时比较**控制端到 VPS、VPS 到被控端**两段网络质量。对于固定经过 VPS 的方案，单看服务器的标称带宽无法判断桌面体验。

## A · WireGuard 星型组网

适用于两台或少量设备，不需要 Tailscale 账户或客户端。

```mermaid
flowchart LR
    A["控制端<br/>WireGuard + 桌面客户端"]
    V["自有 VPS<br/>WireGuard 转发节点"]
    B["被控端<br/>WireGuard + 桌面服务"]
    A <-->|"加密隧道 A"| V
    V <-->|"加密隧道 B"| B
    classDef endpoint fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a
    classDef hub fill:#ecfdf5,stroke:#10b981,color:#064e3b
    class A,B endpoint
    class V hub
```

这是两段分别终止在 VPS 的 VPN 隧道。VPS 是受信任的转发节点，隧道内数据在此解封装后再转发；RDP 等应用层自身的 TLS 加密仍可独立存在。不要把这种拓扑理解为桌面流量对 VPS 天然不可见。

### 1. 安装客户端与服务

在 VPS、控制端、被控端分别安装 WireGuard。Windows 和 macOS 使用官方应用；Linux 按发行版安装内核支持及配套工具。[官方安装入口](https://www.wireguard.com/install/)

### 2. 给每台设备建立独立身份

分别生成密钥对。私钥仅保存在所属设备，交换公钥；不要让两台客户端复用同一私钥或 VPN 地址。记录每台设备的名称、公钥和计划分配的 VPN 地址，便于后续撤销。

### 3. 配置 VPS 的两个对等端

给 VPS 建立 VPN 接口和地址，选择一个 UDP 监听端口；在云安全组与 VPS 防火墙放行该端口。为控制端、被控端分别添加 peer，每个 peer 关联相应公钥及其独立 VPN 地址。

在 VPS 侧，普通 IPv4 单机 peer 的 `AllowedIPs` 通常对应它自己的 `/32` 地址；不要把同一个完整 VPN 网段重复分配给两个 peer，否则发往设备的路由归属会冲突。[WireGuard 参数手册](https://git.zx2c4.com/wireguard-tools/about/src/man/wg.8)

### 4. 启用受控转发

在 Linux VPS 启用并持久化 IPv4 转发，同时配置防火墙的转发链，允许授权 VPN 设备之间所需的桌面流量与返回流量。**能和 VPS 握手，不代表两个客户端之间已经能转发。** 同一 WireGuard 接口进出也需要核对转发规则。

仅访问双方 VPN 地址、且来回路由完整时，通常不需要为这条设备间路径添加源地址 NAT；访问其他局域网或公网属于额外的网关场景，应另行设计。[Linux 转发说明](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)

### 5. 接入两台设备并设置返回路径

两端将 VPS 公钥与公网地址作为对等端信息，使用各自独立的本地 VPN 地址。客户端侧 `AllowedIPs` 与系统路由应覆盖需要经 VPS 访问的 VPN 目标，且双方都要有返回路径。

只访问远程桌面时，采用分流，让相关 VPN 地址走隧道；无需把所有上网流量都送进 VPS。位于 NAT 后、需要保持可接收状态的设备，可按官方说明设置 `PersistentKeepalive`；官方列出的常用参考间隔为 25 秒。[WireGuard Quick Start](https://www.wireguard.com/quickstart/)

### 6. 启用桌面服务并连接

在被控设备启用所选 RDP / VNC 服务，确认监听地址包含 VPN 接口。主机防火墙只允许授权的 VPN 来源访问对应桌面服务；Windows 还需检查新网络接口所属的防火墙配置文件是否匹配规则。

在桌面客户端填写**被控设备的 VPN 地址和实际服务端口**。VPS 公网地址用于 WireGuard 接入，不是此处应填写的桌面目标地址。VPN 密钥与桌面账户凭据分别管理。

### 7. 验收并设置自启动

按本文末尾的验收表检查，再配置 VPS 与两端所需的自启动。仅运行在登录后用户会话中的客户端，未必能在设备无人登录时提供网络连接，应验证实际启动条件。

**这条路线不自动升级为设备间 P2P，也不自带 DERP 回退。** 若当前网络不允许所需 UDP，先确认限制；需要自动协商和中继时可选择 B 或 C，而不是假设基础 WireGuard 会自行完成这些工作。

## B · 自托管 NetBird

适合希望不使用 Tailscale 客户端，同时需要设备管理、策略以及直连 / 中继能力的用户。

按 [NetBird 官方自托管指南](https://docs.netbird.io/selfhosted/selfhosted-quickstart) 完成以下操作：

1. 核对当前版本的 VPS 资源、域名、Docker Compose 和网络要求。
2. 将域名解析到 VPS，按所选部署方式准备证书及入口，检查端口占用。
3. 部署控制与连接协商所需服务，完成管理员及身份认证初始化。
4. 确认客户端能使用的中继、发现服务也已部署和可达，不能只验收管理页面。
5. 在两端安装 NetBird，将管理服务地址指向自己的实例并注册设备。
6. 建立设备分组和访问策略，允许控制端访问被控端所需桌面服务及返回流量。
7. 通过被控设备的 NetBird 地址连接桌面，分别验证直连和中继回退。

公开入口、证书获取方式及中继端口随版本和拓扑变化，按官方当前要求放行；仅将流量指向自建实例并不等于已确认所有组件都由自己托管。

客户端参考：[Windows](https://docs.netbird.io/get-started/install/windows) · [Linux](https://docs.netbird.io/get-started/install/linux) · [macOS](https://docs.netbird.io/get-started/install/macos)

## C · Headscale + 自建 DERP

Headscale 是自托管的 Tailscale 控制端实现。设备仍使用兼容版本的 Tailscale 客户端。[项目定位](https://headscale.net/stable/)

1. 按[部署要求](https://headscale.net/stable/setup/requirements/)准备公网 VPS、域名和 HTTPS 入口。
2. 部署 Headscale 并完成用户、地址分配和访问策略的规划。
3. 按[设备注册流程](https://headscale.net/stable/usage/getting-started/)将客户端指向自建控制端，完成注册与授权。
4. 如需自建中继，显式启用内嵌 DERP 或部署匹配的独立中继，并开放所需 HTTPS / STUN 入口。
5. 如希望不使用 Tailscale 公共 DERP，按官方说明移除默认公共 DERP 映射，并核对客户端实际收到的中继列表。
6. 通过分配的 VPN 地址连接桌面，验证直连和自建中继；之后维护版本兼容、证书、数据库与备份。

内嵌 DERP 默认未启用；启用后也不等于自动删除公共中继。仅配置一个 DERP 服务，不会替代设备注册、控制端或身份管理。[DERP 部署与映射说明](https://headscale.net/stable/ref/derp/)

客户端接入参考：[Windows](https://headscale.net/stable/usage/connect/windows/) · [macOS](https://headscale.net/stable/usage/connect/apple/) · [Linux / 通用流程](https://headscale.net/stable/usage/getting-started/)

## Win / Linux / Mac 用户分别要做什么？

三条路线都只替换网络层。私有网络建立后，沿用主指南的跨平台互联矩阵。

| 平台 | 网络接入 | 作为控制端 | 作为被控端 |
| --- | --- | --- | --- |
| Windows | 安装所选客户端，完成独立身份或设备注册并连接 | 使用 mstsc / 兼容 VNC 客户端连接目标 VPN 地址 | 确认版本支持 RDP 主机功能，启用服务并限制 VPN 来源 |
| Linux | 按发行版安装客户端，配置所需路由与启动方式 | 使用 Remmina 等匹配协议的客户端 | 启用 GNOME RDP、xrdp 或所选 VNC 服务，核对会话条件 |
| macOS | 安装所选客户端，按系统要求完成 VPN 授权 | 连接 Windows 用 Windows App；连接 Linux RDP 可用 Thincast；连接 Mac 用屏幕共享 | 启用屏幕共享；跨平台 VNC 需额外核对认证兼容与访问范围 |

详细客户端选择和官方系统文档见[主指南](../README.md#跨平台互联矩阵)。

## 上线前验收

| 检查项 | 验收方式 |
| --- | --- |
| 两端身份 | 每台设备有独立密钥或注册身份，可以单独撤销 |
| 基础网络 | 检查握手、路由及双向返回路径；不要只凭管理页面显示“在线”判断 |
| 桌面入口 | 从控制端测试被控端的 VPN 地址与实际桌面端口，确认协议握手和认证 |
| 访问范围 | 授权设备能连接；未授权设备与公网来源不能连接桌面端口 |
| 连接路径 | A 确认经过 VPS；B、C 分别验证预期直连与中继路径 |
| 会话行为 | 验证锁屏、断开后重连、已有会话冲突是否符合需求 |
| 重启恢复 | 分别重启 VPS 和端设备，验证登录前后网络与桌面服务的启动条件 |
| 负载与成本 | 观察桌面操作延迟、VPS 吞吐及提供商流量计费方式 |

重启测试应在保存工作、保留备用管理入口后安排。重启恢复也不等于能够远程唤醒已关机或休眠的设备。

## 常见问题与维护

| 现象 | 优先检查 |
| --- | --- |
| WireGuard 无握手 | VPS 公网入口、UDP 放行、对等端公钥与 endpoint 是否正确 |
| 两端都能连 VPS，但互相不通 | VPS 的 IP 转发、转发链、peer 地址归属和客户端返回路由 |
| VPN 通，桌面不通 | 桌面服务监听、主机防火墙、实际端口与系统版本支持 |
| NetBird / Headscale 能注册，但连接异常 | 策略、节点路由、直连条件和中继入口；不能仅检查 HTTPS 管理页 |
| 开网页正常，桌面画面卡住 | 网络丢包、MTU / 路径 MTU、VPS 带宽和资源占用 |
| 换网络或重启后失联 | 客户端自启动、网络认证条件、endpoint 解析和 NAT 保活 |

持续维护包括系统与服务更新、证书续期、最小权限策略、设备撤销和恢复演练。备份配置、必要密钥、控制端数据库和策略文件，并对备份加密、限制访问。

WireGuard 星型拓扑中，VPS 故障会中断该转发路径。自托管控制端 / 中继也需要单独规划恢复；“自搭”意味着维护责任转移给自己，不自动带来高可用。

## 官方入口

- WireGuard：[安装](https://www.wireguard.com/install/) · [Quick Start](https://www.wireguard.com/quickstart/) · [参数手册](https://git.zx2c4.com/wireguard-tools/about/src/man/wg.8)
- Linux：[IP 转发说明](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)
- NetBird：[自托管指南](https://docs.netbird.io/selfhosted/selfhosted-quickstart)
- Headscale：[要求](https://headscale.net/stable/setup/requirements/) · [设备注册](https://headscale.net/stable/usage/getting-started/) · [自建 DERP](https://headscale.net/stable/ref/derp/)
