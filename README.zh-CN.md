# VsTerm

[English](README.md) | **简体中文**

> [!TIP]
> **年末优惠：永久 Pro 仅需 2.9 美元**（原价 29.9 美元），折扣码 **`34RXCOCESR`**。
> 在[官网](https://www.vsterm.com/vsbuy?lang=zh)或 VsTerm 内的购买界面下单，结算时输入折扣码即可。

<p align="center">
  <img src="assets/branding/logo.png" alt="VsTerm" width="160" height="160">
</p>

<p align="center">
  <strong>跨平台 SSH 终端管理工具</strong>（Rust 原生）
</p>

<p align="center">
  集合 <strong>WindTerm</strong> / <strong>Termius</strong> / <strong>FinalShell</strong> 三大主流工具的优点：<br>
  专业终端体验 · 现代会话与凭据管理 · 文件传输与运维一体化
</p>

<p align="center">
  官网：<a href="https://www.vsterm.com">https://www.vsterm.com</a>
</p>

<p align="center">
  <a href="https://github.com/vesaaa/vsterm/releases/latest">下载</a>（Windows · macOS · Linux） ·
  <a href="https://apps.apple.com/app/id6844829493?mt=12">Mac App Store</a> ·
  <a href="https://apps.apple.com/app/id6844829493">iPhone / iPad</a>
</p>

<p align="center">
  <sub>App Store 版（Mac、iPhone、iPad）不支持中国大陆区和欧盟区的 Apple 账户。</sub>
</p>

- GUI：`egui` + `eframe`（`wgpu`：Windows DX12 / macOS Metal / Linux Vulkan）
- 终端仿真：`alacritty_terminal`
- SSH：内置 `russh`（终端、远程命令与 SFTP 复用同一认证会话）
- 配置：YAML；凭据：系统 keyring + 加密 vault

## 特色功能

### 重度使用也快

以下为 v1.6.0 的实测数据，完整表格见[性能数据](#性能数据)。

- **几百个小文件，几秒传完**：在延迟 30 毫秒的连接上，600 个小文件上传或下载都约 4 秒完成。拖一个项目目录或一堆配置文件过去，转眼就好。
- **历史再长，内存也省**：一个终端保留 10 万行日志，历史只占约 16 MiB；40 个连接各保留 4 万行，合计约 111 MiB。几十台服务器可以整天开着。
- **刷大日志不卡死**：`cat` 一个 1 GB 的日志，内存峰值约 106 MiB，按下 Ctrl+C 后 0.1 秒内停止。
- **传文件时照常打字**：在 10 Mbit/s 的连接上传输大文件，按键约 0.3 秒回显，传输速度不受影响。
- **上千台服务器依然流畅**：保存 1000 台服务器时，列表每帧不到 1 毫秒，搜索时也一样；窗口空闲时不占 CPU。
- **容器一键升级**：「容器」标签页对比镜像仓库，找出 SSH 主机上可更新的镜像，选好版本后按原有配置重建容器，数据全部保留。新容器运行健康后才删除旧容器，否则自动恢复原样。compose 服务同样支持。
- **小巧的原生程序**：安装包按平台为 22 到 31 MB，不是 Electron，也不需要 Java 运行环境。

### v1.3 里最突出的点

- **终端、文件、传输在一个工作流里**：Shell 标签、底部 SFTP 文件区、sudo 提权文件传输、ZMODEM 收发都围绕同一条 SSH 会话组织，不需要来回切工具。
- **命令行右键，直接插入**：在终端里右键，选 **快速插入**。可以插入 GUID（带或不带连字符）、Unix 秒或毫秒、ISO 8601 时间、当天日期（`YYYY-MM-DD`），或 8 位随机串（数字、字母、混合、十六进制）。内容直接出现在命令行上。
- **跳板机、证书登录、终端查找**：经已保存的跳板机连接服务器（同 `ssh -J`），用 OpenSSH 证书登录，按 ⌘F / Ctrl+Shift+F 搜索当前屏幕和全部滚动历史。
- **收藏常用路径**：路径前面的星形图标，收藏常去的目录，可以只给这台服务器，也可以给所有服务器，点一下就到。
- **SFTP 里右键就能建常用文件**：在文件列表的空白处右键，选 **新建文件**。`.sh` 会带上 `#!/bin/sh` 或 `#!/bin/bash`；`.json`、`.config`、`.yaml`、`.txt` 是空文件。文件立刻写到主机上，名字处于选中状态，可以就地改。
- **桌面宠物**：猴子、金佛、太上老君、云团、运维僵尸是 Pro（14 天试用）。小狗、气功武者、青金龙、挖掘机免费。见下面的图。
- **运维面板不是附属品，而是主功能**：路由信息、网络连接、路径追踪、IP 质量、系统信息、实时指标都内置在主界面。
- **Docker / Podman 不用切工具**：「容器」标签页直接管理 SSH 主机或本机上的容器和镜像，支持启停、日志、进入容器、检查更新、带回滚的安全升级、端口转发到本机和磁盘清理。
- **服务器进程一目了然**：「进程」标签页（Linux 和 macOS 主机）以列表或父子树展示所有进程，可查看程序路径、完整命令行、工作目录、启动来源（systemd 服务、容器、SSH 登录、cron 等）、端口与连接、磁盘读写，以及按需读取的环境变量；支持结束 / 强制结束进程，以及 systemd 服务的重启、停止和日志。
- **Java 诊断，容器也支持**：宿主机或 Docker / Podman 容器里的 JVM，可实时查看堆和 GC，找出吃 CPU 的线程及其调用栈，发现死锁，生成类直方图或堆转储并下载，还能一键启动 Arthas，服务器不能上网也可以用。
- **磁盘分析与管理**：找出占满磁盘的目录、大文件和已删除仍占用的文件并安全清理；查看磁盘、分区、LVM 和 SMART 健康，初始化新盘、云盘扩容后在线扩展，测试磁盘速度，管理 swap，检查 fstab，挂载 NFS / SMB / 对象存储或连接 iSCSI。
- **安全检查**：只读检查入侵迹象、有风险的 SSH 配置和暴力破解、账户、暴露在外的数据库、防火墙、待装的安全更新和文件权限，每项附带修复命令；一键修复（Pro）不确认就会自动撤销。
- **AI 工具可以操作服务器，范围由你定**：Claude Code、Codex 等支持 MCP 的工具，可以通过 VsTerm 查看服务器状态、执行命令、传文件。默认都不开放，可以统一、按分组或单台开放，可选逐条确认，或由 AI 直接执行。密码和私钥不会给 AI，做过什么都有记录。见 [AI 接入](#ai-接入)。
- **传输过程看得见**：**SFTP** 和 **ZMODEM（`rz` / `sz`）** 都有明确的进度 / 队列反馈，而不是只弹一个阻塞对话框或静默后台执行。
- **线路与网络定位能力明显强于普通终端**：不仅能连，还能看 OpenWrt / 梅林 / Linux 的网络拓扑（含代理 / VPN 链路、DHCP 客户端）和策略路由图、逐跳地理归属 / ASN、IP 欺诈分 / 大厂身份 / 黑名单结果。
- **原生桌面应用**：不是 Electron；Rust + `wgpu`，在无硬件 GPU 的 VM / RDP 环境下也能自动降级保证可用。

### 截图预览

#### 总体终端工作区

<img src="assets/screenshots/overview_terminal.webp" alt="VsTerm 终端总览，包含会话树、终端区与底部面板" />

#### 路由信息：网络拓扑与代理 / VPN 链路

<img src="assets/screenshots/routes_diagram.webp" alt="VsTerm 路由信息：OpenWrt 路由器拓扑，含 sing-box 与 WireGuard 链路" />

#### IP 质量检测

<img src="assets/screenshots/ip_quality.webp" alt="VsTerm IP 质量检测面板，包含风险、组织、归属地与黑名单结果" />

#### 带归属地 / ASN 的路径追踪

<img src="assets/screenshots/path_trace_geo.webp" alt="VsTerm 路径追踪，显示 RTT、丢包、组织、ASN、归属地与坐标" />

### 主流 SSH / 终端工具能力对比

说明：`✅` = 内建且是第一层工作流，`◐` = 支持但偏附属 / 伴生工具 / 插件式入口，`✗` = 不是该产品常规主打的内建能力。

| 能力 | VsTerm | WindTerm | Termius | FinalShell | MobaXterm | SecureCRT | Xshell | Tabby |
|------|--------|----------|---------|------------|-----------|-----------|--------|-------|
| 开发语言 | Rust | C/C++ | Electron | Java | C++ | C++ | C++ | Electron |
| 终端历史最大行数 | 10万 / 50万（Pro） | unlimited | - | - | 360,000 | 128,000 | ~2.1B | 25,000 |
| 终端输出代码折叠 / outline | ✅ | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 内建 SFTP 文件面板 / 远端文件管理 | ✅ | ✅ | ✅ | ✅ | ✅ | ◐ | ◐ | ◐ |
| SFTP 传输进度 / 队列可见 | ✅ | ◐ | ◐ | ✅ | ◐ | ◐ | ◐ | ◐ |
| 内建 ZMODEM（`rz` / `sz`） | ✅ | ✅ | ✗ | ✅ | ◐ | ✅ | ✅ | ✅ |
| ZMODEM 进度在界面中可见 | ✅ | ✅ | ✗ | ◐ | ◐ | ◐ | ◐ | ◐ |
| 终端 ↔ 文件区路径双向同步 | ✅ | ✗ | ◐ | ◐ | ✗ | ✗ | ✗ | ✗ |
| 文件区可跟随 `sudo -i` / `su` 提权身份 | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 图形路由 / 策略路由拓扑 | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 带归属地 / ASN 的路径追踪 | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 内建 IP 质量 / IP 信誉检测 | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| CPU / 内存 / 存储图形监控 | ✅ | ◐ | ✗ | ✅ | ✗ | ✗ | ✗ | ✗ |
| 连接数 / socket 监控面板 | ✅ | ✗ | ✗ | ◐ | ✗ | ✗ | ✗ | ✗ |
| 连接特效 / 动效打磨 | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 桌面宠物 | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 经 SOCKS5 / HTTP CONNECT 代理连 SSH | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

补充说明：

- 这里是按 **用户可直接看到的内建能力** 来比，不把“手动敲命令能做到”算成产品特性。
- 一些工具的文件传输体验依赖伴生程序、独立标签页或插件，所以标成 `◐` 而不是 `✅`。
- 历史行数优先采用公开文档中的默认值 / 上限；查不到就标 `-`。VsTerm 会动态扩容：**标准版 100,000** 行，**Pro 500,000** 行。

### 性能数据

v1.6.0 的实测数据。

| 场景 | VsTerm |
|------|--------|
| 终端保留 10 万行日志历史 | 内存占用约 16 MiB |
| 40 个服务器连接，每个保留 4 万行历史 | 历史共占用约 111 MiB |
| `cat` 一个 1 GB 的日志 | 内存峰值约 106 MiB，按 Ctrl+C 后 0.1 秒内停止 |
| 传输 600 个小文件（延迟 30 毫秒的连接） | 约 4 秒完成，上传下载相同 |
| 在 10 Mbit/s 的连接上传输大文件时打字 | 按键约 0.3 秒回显，传输速度不受影响 |
| 保存了 1000 台服务器 | 界面每帧不到 1 毫秒，空闲时 CPU 占用为 0 |
| 有 10 万行历史时调整窗口大小 | 每次调整不到 1 毫秒 |
| 传输途中连接中断 | 立即提示，重连后从断点续传 |

### 标准版 vs Pro

VsTerm 本地 SSH 功能可完全离线使用。**Personal Cloud**（账号登录、权益与加密同步）为可选项。**Pro** 需通过绑定校验的云端权益解锁（例如 GitHub Star 活动或兑换码）。每台安装另有 **14 天试用**，覆盖本地 Pro 功能：50 万行回滚、下表中的 Pro 配置工具，以及猴子、金佛、太上老君、云团、运维僵尸。云同步不在试用里。

| 能力 | 标准版 | Pro |
|------|--------|-----|
| 本地 SSH 会话、SFTP、ZMODEM、运维面板 | ✅ | ✅ |
| 本机加密凭据 vault | ✅ | ✅ |
| 终端历史最大行数 | 100,000 行 | 500,000 行 |
| 进程、磁盘分析与清理、磁盘设备 / SMART / fstab 检查、测速、swap、初始化与扩容磁盘、Java 进程概览与线程 CPU | ✅ | ✅ |
| 添加 NFS / SMB / 对象存储挂载、连接 iSCSI 目标、新盘加入 LVM 卷组 | 14 天试用 | ✅ |
| Java 类直方图、堆转储、一键 Arthas | 14 天试用 | ✅ |
| 安全检查，修复命令可复制或填入终端 | ✅ | ✅ |
| 一键安全修复（加固 SSH、启用 ufw、修复权限） | 14 天试用 | ✅ |
| 查看、重新挂载、卸载、移除、断开已有的网络存储 | ✅ | ✅ |
| 桌面宠物 — 小狗、气功武者、挖掘机、青金龙 | ✅ | ✅ |
| 桌面宠物 — 猴子、金佛、太上老君、云团、运维僵尸 | 14 天试用 | ✅ |
| Personal Cloud 账号 / 设备管理 | ✅ | ✅ |
| 云端同步（会话、命令、布局、偏好、凭据） | ✗ | ✅ |
| 后续增强功能 | 不支持 | 持续支持 |

**购买 Pro：** 打开 **偏好配置 → 账号**，登录后即可从「开通权益」里打开购买链接。也可以直接访问官网购买页：[https://www.vsterm.com/vsbuy](https://www.vsterm.com/vsbuy)。

#### 云端同步与数据安全

同步内容均为**客户端加密后再上传**。服务端只保存密文，无法读取你的会话、命令、布局、偏好或 vault 内容。

| 层级 | 算法 / 模型 |
|------|-------------|
| 设备身份（本地密钥对） | **Ed25519** — 私钥仅保存在系统钥匙串，从不上传 |
| 同步内容加密 | **AES-256-GCM**，密钥由**主密码**派生（Argon2id → VSC2 密文包） |
| 同步中的凭据 vault | 本机已加密；同步上传的是密封后的 `vault.enc`，不是明文密码 |

没有你的主密码（及由其派生的同步密钥），云端密文无法解密——包括 VsTerm 运营方也无法读取。

### 宠物与连接特效——运维不再枯燥

- **桌面宠物**（选项 → 特效 → 桌面宠物），可以在窗口里拖动。

<table>
<tr>
<td colspan="5"><strong>Pro</strong> · 14 天试用</td>
</tr>
<tr>
<td align="center"><img src="assets/screenshots/desk_pet_monkey.webp" width="200" alt="猴子"><br>猴子</td>
<td align="center"><img src="assets/screenshots/desk_pet_buddha.webp" width="200" alt="金佛"><br>金佛</td>
<td align="center"><img src="assets/screenshots/desk_pet_laojun.webp" width="200" alt="太上老君"><br>太上老君</td>
<td align="center"><img src="assets/screenshots/desk_pet_cloud.webp" width="200" alt="云团"><br>云团</td>
<td align="center"><img src="assets/screenshots/desk_pet_zombie.webp" width="200" alt="运维僵尸"><br>运维僵尸</td>
</tr>
<tr>
<td colspan="5"><strong>免费</strong></td>
</tr>
<tr>
<td align="center"><img src="assets/screenshots/desk_pet_dog.webp" width="200" alt="小狗"><br>小狗</td>
<td align="center"><img src="assets/screenshots/desk_pet_fighter.webp" width="200" alt="气功武者"><br>气功武者</td>
<td align="center"><img src="assets/screenshots/desk_pet_dragon.webp" width="200" alt="青金龙"><br>青金龙</td>
</tr>
</table>

挖掘机也是免费的。
- **连接特效**：拖影吸入 / 破碎重组；连上后标签 accent 扫光
- 无硬件 GPU（如部分 RDP / WARP）时自动降级帧率，保证稳定可用

## 首次运行

从 [Releases](https://github.com/vesaaa/vsterm/releases) 下载对应平台包并解压后运行。Mac 用户也可以从 [Mac App Store](https://apps.apple.com/app/id6844829493?mt=12) 安装；iPhone / iPad 版见[下文](#iphone-和-ipad)。首次启动会在用户目录下创建 `~/.vsterm/`（含演示会话树）。

若要从其他终端迁主机列表：菜单 **文件 → 从其他导入**，再选 **WindTerm**（`.wind` / `profiles/`）、**Xshell**（带 `.xsh` 的 `Sessions`）、**FinalShell**（数据目录或 `conn/`）、**MobaXterm**（`MobaXterm.ini` / `.mxtsessions`）、**Tabby**（`config.yaml`）、**OpenSSH**（`~/.ssh/config`）或 **SecureCRT**（带 `.ini` 的 `Sessions`）。只导入 SSH 主机与分组（最多两层文件夹）。密码因对方加密无法导入，首次连接时再输入。私钥**文件路径**会保留公钥登录；Xshell / FinalShell 密钥管理器里的名称无法解析。

macOS 版自 1.5.10 起已通过 Apple 签名和公证，可直接打开。Windows 版尚未签名，系统可能拦截——按下面步骤放行即可（仅需一次）。

### Windows（SmartScreen 拦截）

1. 解压后双击 `VsTerm.exe`
2. 若出现「Windows 已保护你的电脑」/ SmartScreen 提示，点 **更多信息**
3. 再点 **仍要运行**

也可：右键 `VsTerm.exe` → **属性** → 勾选 **解除锁定** → 确定后再打开。

### macOS

1. 下载对应芯片的 DMG：Apple Silicon 用 `vsterm-macos-arm64.dmg`，Intel 用 `vsterm-macos-x64.dmg`
2. 打开 DMG，将 **VsTerm** 拖到 **应用程序**（GeoIP 等运行时数据已打进 `.app`，无需再拷 `tools/`）

从 1.5.9 及更早版本升级：因签名证书更换，macOS 会再询问一次钥匙串中已存密码的访问授权。

### Mac App Store

VsTerm 已上架 [Mac App Store](https://apps.apple.com/app/id6844829493?mt=12)（不支持中国大陆区和欧盟区的 Apple 账户），由系统安装和更新。与 DMG 版的区别：

- 没有本机终端——商店版运行在 Apple 沙盒中。其余功能相同。
- Pro 通过 Apple 一次性购买，官网的折扣码在商店内不适用。
- 登录 VsTerm 账号后，这份购买可以在你的其他设备上使用。

### iPhone 和 iPad

VsTerm 的 iPhone / iPad 版已上架 [App Store](https://apps.apple.com/app/id6844829493)（需要 iOS / iPadOS 17 或更高版本），原生 App，与桌面端共用同一套 SSH 内核。

> [!NOTE]
> **中国大陆区**和**欧盟各国区**的 Apple 账户在 App Store 里下载不到 VsTerm，打开上面的链接会提示“在你所在的国家或地区不可用”。需要使用其他地区的 Apple 账户安装。

- 为手机设计的终端：带 Esc、Ctrl、Tab 和方向键的按键栏，键盘上方有命令提示。
- CPU、内存、磁盘、网络实时状态；进程；网络连接。
- Docker / Podman 容器：启动、停止、重启、日志、一键升级。
- 文件：浏览、预览、编辑、上传和下载。
- 支持跳板机和 SOCKS5 / HTTP 代理。
- 免费。Pro 通过 Apple 一次性购买，开启与电脑端 VsTerm 的云同步；用同一 Apple 账户在 Mac App Store 版买过的 Pro，这里也能用。

详情：<https://www.vsterm.com/ios.html>

### Linux

解压后赋予执行权限并运行：

```bash
chmod +x VsTerm
./VsTerm
```

## AI 接入

VsTerm 可以把已保存的服务器开放给同一台电脑上的 AI 工具使用（Windows、官网下载的 macOS 版、Linux；Mac App Store 版不支持）。

1. 选项 → 偏好设置 → **AI 接入**，打开开关。
2. 复制对应工具的接入命令（Claude Code、Codex，其他工具用 JSON），然后重启该工具。
3. 选择 AI 在所有服务器上能做什么：
   - **不允许**（默认）：AI 看不到这台服务器。
   - **需要确认**：状态、进程、容器和网络连接可直接查看；命令和文件操作逐条在 VsTerm 里确认，VsTerm 没开会自动打开。
   - **AI 直接执行**：不再询问，也不需要打开 VsTerm。AI 拥有该服务器登录用户的全部权限；用 root 登录就等于交出整台服务器。
4. 需要例外时，在左侧列表右键分组或服务器，选 **AI 权限**，或在服务器的编辑窗口里设置。范围小的优先：单台的设置，其次是所在分组，最后是所有服务器。设置页会列出全部例外。

说明：

- 命令输出和文件内容会发送给你所用的 AI 服务。
- “AI 直接执行”只对选择时已有的服务器生效。之后新加、移入或改过地址的服务器仍需要确认，直到你在设置页里一并放开。
- 涉及本机上 AI 工作目录以外的文件，始终需要确认。
- 服务器没有保存密码，或本机从没连接过时，VsTerm 会弹到前面，让你登录或核对主机密钥。输入的密码只留在 VsTerm 里；连接空闲 5 分钟后才断开，期间不用重输。想让 AI 在你离开时也能干活，请先保存密码并连接过一次。
- 不用 AI 工具也可以：`vsterm-cli run <服务器> -- <命令>`，其余用法见 `vsterm-cli --help`。macOS 上是 `/Applications/VsTerm.app/Contents/MacOS/VsTerm --cli`。

## 字体许可

内嵌字体均为 SIL OFL 1.1，许可文件见 `assets/fonts/`。

## ⚠️ 授权声明 (License & Copyright)

VsTerm 的官方版本（免费版与 Pro）**可免费用于个人和商业用途**，包括工作中使用和企业生产环境。授权限制的是反编译、破解、篡改和二次分发；源代码 **保留所有权利（All Rights Reserved）**。完整条款见仓库根目录 [`LICENSE`](LICENSE)。

**著作权人：** vesaa（源代码、文档、设计之著作权及知识产权均归作者所有）

| 用途 | 是否允许 |
|------|----------|
| 个人或商业使用官方版本（免费版 / Pro），含企业生产环境 | ✅ 允许 |
| Pro 在本人多台设备上使用；多人共用 Pro 账号 | ✅ 允许 |
| 在组织内部分发未修改的官方安装包 | ✅ 允许 |
| 对外公开提供下载或镜像 | ⚠️ 须作者书面同意 |
| 反编译、逆向工程，破解授权 / 试用 / Pro 限制 | ❌ 禁止 |
| 修改、二次打包、rebranding 后分发或售卖 | ❌ 禁止 |
| 公开、fork 发布或集成源代码 | ❌ 禁止 |
| 善意的安全研究（私下报告漏洞） | ✅ 允许 |

**Pro 购买、企业批量授权、安全漏洞报告：** [vesaazheng@gmail.com](mailto:vesaazheng@gmail.com)

> 说明：本项目依赖的第三方开源库及内嵌字体，仍分别受其各自许可证约束。
