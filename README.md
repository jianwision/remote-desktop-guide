<div align="center">

# Remote Desktop Guide

**Private Network × Remote Desktop**

Tailscale · WireGuard · NetBird · Headscale

Windows · Linux · macOS

[![Guide](https://img.shields.io/badge/Guide-Cross--Platform-2563eb?style=flat-square)](#跨平台互联矩阵)
[![Scope](https://img.shields.io/badge/Scope-Ideas%20%26%20References-0f766e?style=flat-square)](#关于这份指南)
[![License: MIT](https://img.shields.io/badge/License-MIT-64748b?style=flat-square)](LICENSE)

用私有网络连接设备，用合适的桌面协议进入工作环境。

[方案概览](#方案概览) · [接入路线](#选择接入路线) · [自搭指南](docs/self-hosted.md) · [互联矩阵](#跨平台互联矩阵) · [平台指南](#平台指南) · [体验与排查](#体验与排查) · [官方参考](#官方参考) · [设计哲学](#我们的设计哲学)

</div>

---

## 关于这份指南

这是一份面向个人工作站和小型团队的远程桌面选型指南。我们希望用已有设备、成熟客户端和清晰的连接方式，让不同系统之间的远程工作更简单。

**分享思路、操作路线、平台选择和官方参考。** 不提供部署脚本、配置文件、账户凭据或具体设备信息。

## 方案概览

把远程桌面拆成三个职责明确的部分：

| 层次 | 负责什么 | 可选组件 |
| --- | --- | --- |
| 网络 | 让获得授权的设备彼此可达 | Tailscale / 自建 WireGuard / NetBird / Headscale |
| 协议 | 传输桌面画面、键鼠输入和支持的重定向功能 | RDP / VNC |
| 会话 | 决定进入哪个桌面，以及锁屏、登录和断开时的行为 | Windows 远程桌面 / GNOME 远程登录 / macOS 屏幕共享等 |

```mermaid
flowchart LR
    C["控制端<br/>Windows · Linux · macOS"]
    N["私有网络<br/>托管组网 / VPS 自搭"]
    W["Windows 桌面<br/>RDP"]
    L["Linux 桌面<br/>RDP / VNC"]
    M["macOS 桌面<br/>屏幕共享 / VNC"]
    C <-->|"匹配目标协议的客户端"| N
    N <--> W
    N <--> L
    N <--> M
    classDef client fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a
    classDef network fill:#ecfdf5,stroke:#10b981,color:#064e3b
    classDef host fill:#f8fafc,stroke:#94a3b8,color:#0f172a
    class C client
    class N network
    class W,L,M host
```

图中的私有网络可以选择托管组网，也可以用自己的 VPS 搭建。Tailscale、NetBird 等方案可能建立直连或使用中继；本文的 WireGuard 星型方案则固定经过 VPS 转发。[Tailscale 连接类型说明](https://tailscale.com/docs/reference/connection-types) · [自搭拓扑与操作](docs/self-hosted.md)

这套组合无需为桌面访问专门开放路由器的公网 RDP/VNC 入口。**网络可达仍不等于桌面可登录**：目标系统需要提供对应服务，访问策略、主机防火墙和桌面认证也需要允许连接。

## 选择接入路线

桌面协议和客户端可以保留，按自己的运维条件选择网络层。

| 你的情况 | 参考路线 | 需要自己维护 |
| --- | --- | --- |
| 希望尽快使用托管组网 | Tailscale | 设备接入、访问策略和桌面服务 |
| 有 VPS，少量设备，不使用 Tailscale 客户端 | **WireGuard 星型组网** | VPS 转发、每台设备的密钥、路由和访问规则 |
| 有 VPS，希望设备管理与自动直连 / 中继 | **自托管 NetBird** | 控制与中继服务、域名、TLS、身份和访问策略 |
| 接受 Tailscale 客户端，希望自建控制端 | **Headscale + 自建 DERP** | 控制端、客户端注册、策略与中继 |

**不想使用 Tailscale 客户端，选 WireGuard 或 NetBird；只想替换 Tailscale 托管控制端，再考虑 Headscale。** 仅自建一个 DERP 中继不会替代完整控制端。[Headscale 定位](https://headscale.net/stable/)

### 有自己的 VPS，从哪里开始？

1. 按设备数量和管理需求，选择上表的一条路线。
2. 准备 VPS、管理权限和所选方案需要的公网入口；需要域名与 TLS 的方案先完成这些准备。
3. 在 VPS 部署网络服务，在控制端和被控端安装对应组网客户端。
4. 完成设备注册或公钥交换，设置路由、转发和设备间访问权限。
5. 在被控设备启用桌面服务，并限制为获准的 VPN 来源。
6. 在桌面客户端填写**被控设备的 VPN 地址**，验证登录、锁屏与重连行为。

→ **[阅读 VPS 自搭指南](docs/self-hosted.md)**：按路线查看服务器操作、Win / Linux / Mac 客户端接入、验收和维护事项。

## 跨平台互联矩阵

**行是你手上的设备，列是你要操作的设备。** 每格列出客户端与目标端协议的参考组合；目标服务须先启用。

| 控制端 ↓ / 被控端 → | Windows | Linux | macOS |
| --- | --- | --- | --- |
| **Windows** | 远程桌面连接（mstsc）→ **RDP** | mstsc → **GNOME RDP / xrdp** | TigerVNC Viewer → **兼容 VNC 的 Mac 屏幕共享** |
| **Linux** | Remmina → **RDP** | Remmina → **RDP / VNC** | Remmina（VNC）→ **兼容 VNC 的 Mac 屏幕共享** |
| **macOS** | Windows App → **RDP** | Thincast Client → **GNOME RDP / xrdp** | 系统“屏幕共享”→ **Mac 屏幕共享** |

这些是按协议兼容性整理的参考路径，**不是九种组合均已实测的兼容性承诺**。系统版本、客户端能力、认证方式和桌面环境都会影响结果。Mac 接受第三方 VNC 连接时，还需要明确允许兼容 VNC 的访问方式。

客户端参考：[Microsoft Windows App](https://learn.microsoft.com/en-us/windows-app/get-started-connect-devices-desktops-apps?pivots=remote-pc) · [Remmina](https://remmina.org/) · [Thincast](https://thincast.com/en/products/client) · [TigerVNC](https://tigervnc.org/) · [Apple 屏幕共享](https://support.apple.com/guide/mac-help/mh14066/mac)

## 平台指南

### Windows｜以 RDP 为主

| 角色 | 参考选择 |
| --- | --- |
| 控制其他 Windows | 系统自带的“远程桌面连接”；也可参考 Windows App |
| 控制 Linux | 使用 RDP 客户端连接 Linux 提供的 RDP 服务 |
| 控制 Mac | 使用兼容目标认证方式的 VNC 客户端 |
| 被其他设备控制 | 使用支持充当远程桌面主机的 Windows 版本，并启用远程桌面 |

**Windows Home 可以作为 RDP 客户端，但不提供内置 RDP 主机功能。** 面向个人 PC，Windows Pro 是常见的主机选择；其他版本的支持范围请核对微软文档。安装客户端与启用被控服务是两件事。

参考：[Microsoft：如何使用远程桌面](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/how-to-use-remote-desktop) · [Microsoft：Windows App 连接远程 PC](https://learn.microsoft.com/en-us/windows-app/get-started-connect-devices-desktops-apps?pivots=remote-pc)

### Linux｜先选桌面环境，再选服务

Linux 的远程桌面能力由桌面环境和服务实现决定，不能只看发行版名称。

| 需求 | 参考选择 | 需要关注 |
| --- | --- | --- |
| 从 Linux 控制其他设备 | Remmina | 根据目标选择 RDP 或 VNC |
| 在受支持的 GNOME 环境中远程登录 | GNOME Remote Login | 版本支持、登录管理器、已有会话如何处理 |
| 共享 GNOME 当前桌面 | GNOME Desktop Sharing | 本地会话与锁屏状态 |
| 提供另一种 RDP 登录环境 | xrdp，通常配合 xorgxrdp | 桌面兼容性、Xorg 会话与重连行为 |
| 接入已提供 VNC 的桌面 | 兼容的 VNC 客户端 | 服务器实现、认证与显示会话 |

GNOME 的“远程登录”与“桌面共享”用途不同。xrdp 也是另一套服务实现，不必与 GNOME RDP 同时部署；多种服务并存时还要避免监听地址或端口冲突。

参考：[GNOME：远程登录](https://help.gnome.org/gnome-help/remote-login.html) · [GNOME：工作模式](https://github.com/GNOME/gnome-remote-desktop/blob/main/docs/configuration.md) · [xrdp 项目](https://github.com/neutrinolabs/xrdp) · [Remmina](https://remmina.org/)

### macOS｜RDP 客户端与屏幕共享各有用途

| 角色 | 参考选择 |
| --- | --- |
| 控制 Windows | Microsoft Windows App |
| 控制 Linux RDP 桌面 | Thincast Client；GNOME 官方将其列为可用客户端 |
| 控制另一台 Mac | macOS 自带的“屏幕共享”应用 |
| 被 Windows / Linux 控制 | Mac 端屏幕共享允许兼容 VNC 的访问，控制端使用 VNC 客户端 |

Mac 上安装 Windows App，是让 Mac **连接 RDP 主机**，并不会把 Mac 变成 RDP 主机。Mac 的屏幕共享和远程管理也有不同用途；Apple 提醒两者不能同时开启。

第三方 VNC 客户端的功能、认证和画质可能与 Mac 原生连接不同，不能据此假定享有 Apple 原生连接的全部能力。Apple 也提示第三方 VNC 的安全特性存在限制，因此访问范围和认证方式应单独核对。

参考：[Apple：开启或关闭屏幕共享](https://support.apple.com/guide/mac-help/mh11848/mac) · [Apple：连接另一台 Mac](https://support.apple.com/guide/mac-help/mh14066/mac) · [Apple：VNC 访问与控制](https://support.apple.com/guide/remote-desktop/apde0dd523e/mac) · [Thincast Client](https://thincast.com/en/products/client)

## 共享当前桌面，还是远程登录？

这是选择方案时比“用哪个客户端”更早需要回答的问题。

| 关注点 | 共享当前桌面 | 远程登录 |
| --- | --- | --- |
| 常见目的 | 协助操作、演示、共同查看 | 远程进入账户工作环境 |
| 桌面来源 | 已有的本地图形会话 | 由目标系统的登录与会话机制决定 |
| 本地锁屏的影响 | 可能暂停或终止共享 | 取决于远程登录实现 |
| 能否接回本地窗口 | 通常围绕当前桌面 | 不能默认认为可以 |
| 选型时先确认 | 本地会话是否存在、是否允许共享 | 登录权限、会话冲突、断开后是否保留 |

以 GNOME 为例，桌面共享在锁屏后会关闭连接；Remote Login 则通过登录管理器进入账户。远程登录不是“所有平台锁屏、重启、休眠后都能随时接回原桌面”的统一保证。[GNOME 工作模式说明](https://github.com/GNOME/gnome-remote-desktop/blob/main/docs/configuration.md)

## 从思路到使用

1. **明确目标。** 要接回当前桌面，还是进入一个远程工作会话？
2. **确认主机能力。** 检查系统版本、桌面环境与被控服务的支持范围。
3. **建立私有网络。** 两端接入所选网络方案，并确认访问策略允许所需方向；有 VPS 的用户可参考[自搭指南](docs/self-hosted.md)。
4. **选择匹配的客户端。** 目标是 RDP 就使用 RDP 客户端，目标是 VNC 就使用 VNC 客户端。
5. **验证完整生命周期。** 除首次连接外，还应观察锁屏、断开重连和机器重启后的行为。

具体启用步骤、凭据管理和版本限制，以文末官方文档为准。

## 体验与排查

### 流畅度来自整条链路

我们在日常使用中获得了流畅的体验，但没有做标准化延迟、帧率或跨平台基准测试。

| 因素 | 对体验的影响 |
| --- | --- |
| 直连 / 中继 | 直连通常有更低延迟和更高吞吐；中继路径可能成为限制 |
| 网络延迟、抖动与丢包 | 影响鼠标响应、画面更新和连接稳定性 |
| 分辨率与画面变化 | 高分辨率、快速滚动和视频会增加传输与编码负担 |
| 编解码与客户端支持 | 硬件能力和协议实现决定实际可用的功能 |
| 工作负载 | 文档、开发、视频和 3D 应用对远程桌面的要求不同 |

关于网络路径，参见 [Tailscale 连接类型](https://tailscale.com/docs/reference/connection-types)。不应把“使用了 Tailscale”直接等同于“必然直连”或“保证低延迟”。

### 沿连接顺序定位问题

| 现象 | 优先核对 |
| --- | --- |
| 设备不可达 | 两端在线状态、VPN 握手或注册状态、路由与访问策略 |
| 设备可达，桌面服务不可达 | 服务是否运行、监听地址、主机防火墙 |
| 服务可达，登录被拒绝 | 桌面认证、账户权限、认证方式与客户端兼容性 |
| 认证后窗口立即关闭 | 服务端会话日志、锁屏状态、会话冲突与图形环境 |
| 能连接但卡顿 | 直连或中继路径、网络质量、分辨率和编解码支持 |
| 重启后无法接入 | 系统是否已启动联网、服务启动条件、登录前网络与磁盘解锁要求 |

**窗口关闭只是现象。** 结合两端日志区分客户端崩溃、服务端主动断开和网络中断，再决定处理方式。

## 访问边界

组网方案解决设备之间的私有网络连接，桌面服务仍负责账户认证和桌面权限。网络访问控制不会自动替代主机防火墙，也不会限制服务通过其他网络接口被访问。

对团队使用，围绕“谁可以从哪台设备访问哪台主机”规划权限；不要把加入同一网络理解为所有成员都应互相拥有桌面控制权限。[Tailscale 访问控制](https://tailscale.com/docs/features/access-control/acls)

## 官方参考

| 类别 | 文档与项目 |
| --- | --- |
| 私有网络 | [Tailscale 下载](https://tailscale.com/download) · [连接类型](https://tailscale.com/docs/reference/connection-types) · [访问控制](https://tailscale.com/docs/features/access-control/acls) |
| VPS 自搭 | [操作指南](docs/self-hosted.md) · [WireGuard](https://www.wireguard.com/quickstart/) · [NetBird](https://docs.netbird.io/selfhosted/selfhosted-quickstart) · [Headscale](https://headscale.net/stable/) |
| Windows | [远程桌面使用说明](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/how-to-use-remote-desktop) · [Windows App](https://learn.microsoft.com/en-us/windows-app/get-started-connect-devices-desktops-apps?pivots=remote-pc) |
| Linux | [GNOME 远程登录](https://help.gnome.org/gnome-help/remote-login.html) · [GNOME Remote Desktop](https://github.com/GNOME/gnome-remote-desktop) · [xrdp](https://github.com/neutrinolabs/xrdp) |
| macOS | [启用屏幕共享](https://support.apple.com/guide/mac-help/mh11848/mac) · [连接另一台 Mac](https://support.apple.com/guide/mac-help/mh14066/mac) · [VNC 兼容说明](https://support.apple.com/guide/remote-desktop/apde0dd523e/mac) |
| 跨平台客户端 | [Remmina](https://remmina.org/) · [Thincast](https://thincast.com/en/products/client) · [TigerVNC](https://tigervnc.org/) |

## 参与与许可

欢迎通过 Issue 或 Pull Request 补充平台经验。描述系统版本、桌面环境、客户端和会话类型即可，请勿提交真实连接地址、凭据或包含个人信息的日志。

本仓库原创文档采用 [MIT License](LICENSE)。文中第三方软件、商标和服务分别遵循各自的许可与条款。

## 我们的设计哲学

> **未来的软件，应当从每个人自己的意图开始。**

我们期待这样的未来：一个人带着自己的需求、想法和一份清晰的方案，就能与 AI 一起，把它构建成适合自己的工具。人定义目标与边界，AI 协助实现、测试和迭代。即使不以编程为职业，也能参与决定软件如何工作。创造工具的能力，应当走进每个人的日常。

软件的交付，应当同时交付理解它、修改它和继续构建它的能力。可执行文件可以是一种便捷的交付形式，源代码、构建方法和使用者的权利也应一同交付。每个人都应该能够说：“这个功能不适合我，我可以改变它。”可以自己动手，可以请 AI 协助，也可以委托任何愿意帮助自己的开发者，无须把改变的希望寄托在唯一一家供应商身上。

我们认同 [GNU 的自由软件理念](https://www.gnu.org/philosophy/free-sw.html)：使用者应当拥有**按自己的意愿运行程序、研究和修改程序、分享副本、分享修改后版本**的四项基本自由。获得源代码是研究与修改的前提，自由许可使这些权利得以实际行使。仅仅能看到代码，或获得一个 AI 生成的程序，都不会自动带来这些自由。

我们担忧，当关键工具的代码、接口和改进权长期集中在少数主体手中，资源较少的人就更容易被迫接受价格、功能和规则；学习、修复、迁移与继续创造的机会也会变得不平等。闭源与供应商锁定可能把既有的资源差距，进一步固化为对数字生活的控制差距。我们主张让知识可以共享，让工具可以接续，让个体和小团队也有自主选择的空间。这与 GNU 对[软件自由和社会协作](https://www.gnu.org/philosophy/why-free.html)的讨论相呼应。

AI 给了我们降低创造门槛的机会。我们希望它帮助更多人从“只能使用别人提供的产品”，走向“能够表达需求、参与设计并拥有可修改的实现”。要走向这样的未来，就需要开放的知识、可替换的组件、可迁移的数据，以及持续的审查和维护。AI 放大创造力，人的判断与选择始终不可让渡。

自由软件允许商业开发和有偿服务。创造者值得获得回报，使用者也应保有运行、修改和分享的权利。我们希望好的软件能够依靠创造价值、提供服务和赢得信任而持续发展。[GNU 对自由软件与商业活动的说明](https://www.gnu.org/philosophy/selling.html)

这份指南从连接自己的设备开始，尝试把这种理念落实为可理解的方案、清晰的取舍和可以替换、自行搭建的路径。我们分享设计，希望人们能够据此继续构建，也希望 AI 能帮助更多人把这些方案变成现实。正如 [《GNU 宣言》](https://www.gnu.org/gnu/manifesto.html)所倡导的方向，软件应当让人们能够合作、互助，共同改善自己的计算环境。

**让一个人的想法成为工具，让一个人的改进成为所有人的起点。建设数字世界的权利，应该属于每一个人。**

<div align="center">

<sub>Built around a simple idea: private connectivity, familiar desktops.</sub>

</div>
