# PCL2-FoggyIsland

雾光之屿服务器客户端 — 基于 [PCL CE](https://github.com/PCL-Community/PCL-CE) 的第三方二次创作产物  
A third-party derivative build of PCL CE for the "FoggyIsland" private Minecraft server.

---

## 声明 / Disclaimer of Affiliation

**中文**

- 此版本为**雾光之屿第三方基于 PCL 独立进行二次创作的产物**，面向服务器内玩家**私域使用**。
- 与 **LTCat（龙腾猫跃）**&#8203;、**PCL-Community**、**Mojang AB** 等**无隶属、授权等关系**。
- **请不要向官方仓库反馈任何问题**，本版本的问题请提交至本仓库的 Issues。
- 作者层级：
  - 一级作者：**LTCat（龙腾猫跃）**&#8203;
  - 二级作者：**PCL-Community**
  - 三级作者：**ink_ideal**
- 请支持 LTCat（龙腾猫跃）：https://ifdian.net/a/LTcat
- 请支持 PCL-Community：https://github.com/PCL-Community/PCL-CE
- **一级、二级作者不承担任何责任**；**此版本不代表一级、二级作者的意志**。

**English**

- This build is an **independent third-party derivative work based on PCL**, created by the FoggyIsland
  community and intended for **private use by players of that server**.
- It has **no affiliation, endorsement or authorization relationship** with **LTCat (龙腾猫跃)**&#8203;,
  **PCL-Community**, **Mojang AB**, or any related entity.
- **Please do not report issues caused by this build to the official repositories**; report them in
  this repository's issue tracker instead.
- Attribution chain: original author **LTCat (龙腾猫跃)**&#8203; → **PCL-Community** → this build's
  maintainer **ink_ideal**.
- Please support LTCat: https://ifdian.net/a/LTcat
- Please support PCL-Community: https://github.com/PCL-Community/PCL-CE
- **The original and upstream authors accept no liability** for this build, and **this build does not
  represent their intentions**.

---

## 简介 / About

**中文**  
免费、开源、非商业的第三方 Minecraft: Java 版启动器，服务于「雾光之屿」社区服务器的玩家。
基于 PCL CE 二次开发，遵循 Apache-2.0 许可证及上游二改分发规范（因此保留 `PCL2-` 前缀）。

**English**  
A free, open-source, non-commercial third-party launcher for Minecraft: Java Edition, maintained for
players of a small private community server. Derived from PCL CE under the Apache-2.0 license,
following the upstream redistribution guidelines (hence the `PCL2-` prefix).

---

## 功能 / Features

| 中文 | English |
|---|---|
| 微软账号正版登录（官方 OAuth 设备码流程） | Microsoft sign-in via the official OAuth device code flow |
| 离线档案（不连接任何 Microsoft/Mojang 服务） | Offline profiles (no Microsoft/Mojang services involved) |
| 实例管理、模组与整合包下载 | Instance management, mod and modpack downloads |
| Java 运行时管理 | Java runtime management |
| 服务器整合客户端一键更新（实验性） | One-click private-server client updater (experimental) |
| 深色/浅色主题、多语言 | Dark/light themes, multiple languages |

---

## 微软登录说明 / Microsoft sign-in

> 本节说明本项目如何调用 API，供用户与审核方查阅。  
> This section documents how the API is used.

| 项目 / Item | 实现 / Implementation |
|---|---|
| 登录页面 / Login page | 跳转 `https://microsoft.com/devicelogin`，不自建密码输入框 / Redirects to the official device login page; no self-hosted credential form |
| 客户端类型 / Client type | 公共客户端（设备码流程），不使用 client secret / Public client (device code), no client secret |
| 申请的 scope / Scope | 仅 `XboxLive.signin offline_access` / Only `XboxLive.signin offline_access` |
| 拥有权校验 / Ownership check | 调用 `/entitlements/mcstore`，未持有正版直接拒绝 / Verified via `/entitlements/mcstore`; sign-in is rejected otherwise |
| 读取数据 / Data read | 仅当前玩家的用户名、UUID、皮肤地址 / Only the signed-in player's name, UUID and skin URL |
| 令牌存储 / Token storage | 仅本机配置目录 / Local config folder only |
| 批量操作 / Bulk operations | 无；单账号交互并按会话限流 / None; single-account, session rate-limited |
| 账号托管、共享、代登 / Account hosting, sharing, proxy login | 均不提供 / Not offered |

登录过程中程序会提示用户支持正版。  
The launcher also shows a reminder encouraging users to purchase the game.

---

## 离线模式与正版校验边界 / Offline mode and verification boundary

**中文**

- 离线档案**仅用于本地单机或局域网游玩**，不联网、不连接任何在线服务器。
- 离线模式**完全离线**：不调用 Microsoft、Xbox、Mojang 的任何接口，也不获取、不使用、不伪造任何正版令牌。
- 离线档案的身份**仅在本机生成**（用户名 + 本地 UUID），不具备 Microsoft 正版身份，无法用于任何需要正版验证的场景。
- 本项目**不提供、不引导**用离线身份连接在线服务器：启动器不会为离线档案配置服务器地址，也不提供"一键进服"入口。
- 使用微软账号登录时，程序会强制调用 `/entitlements/mcstore` 校验游戏所有权，未持有正版**直接拒绝登录**；所有权校验不存在任何绕过路径。

**English**

- Offline profiles are intended **for local single-player or LAN play only**. They work entirely
  offline and do not connect to any online server.
- Offline mode is **fully offline**: it contacts no Microsoft, Xbox or Mojang endpoint, and it never
  obtains, uses or forges a genuine token.
- An offline identity is **generated locally only** (username + local UUID). It carries no Microsoft
  identity and cannot be used in any scenario that requires ownership verification.
- This project **does not offer or encourage** joining online servers with an offline identity: the
  launcher does not configure server addresses for offline profiles and provides no one-click join
  entry for them.
- When signing in with a Microsoft account, the launcher always verifies ownership through
  `/entitlements/mcstore` and **rejects the sign-in** if the account does not own the game. There is
  no path that bypasses ownership verification.
## 隐私 / Privacy

所有账号令牌仅存储在本机；不收集账号密码，不上传用户数据，遥测默认关闭。  
详见 [隐私政策 / Privacy Policy](https://github.com/inkideal/PCL2-FoggyIsland/blob/main/PRIVACY.md)。

All tokens stay on the local machine. No credentials are collected, no user data is uploaded, and
telemetry is disabled by default.

---

## 系统要求 / Requirements

- Windows 10 1809+ / Windows 11（x64）
- [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)
- Minecraft: Java Edition 正版账号（使用微软登录时）

---

## 下载 / Download

从 [Releases](https://github.com/inkideal/PCL2-FoggyIsland/releases) 获取最新版本。  
Get the latest build from [Releases](https://github.com/inkideal/PCL2-FoggyIsland/releases).

---

## 构建 / Build

需要 .NET 10 SDK。  
Requires the .NET 10 SDK.

```bash
git clone https://github.com/inkideal/PCL2-FoggyIsland.git
cd PCL2-FoggyIsland

dotnet restore "Plain Craft Launcher 2.slnx"
dotnet build   "Plain Craft Launcher 2.slnx" -c Release
dotnet publish "Plain Craft Launcher 2/Plain Craft Launcher 2.csproj" \
  -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true
```

> 微软登录需要在构建时通过环境变量提供 OAuth Client ID（`PCL_MS_CLIENT_ID`），仓库中不包含任何凭据。  
> Microsoft sign-in requires an OAuth Client ID supplied at build time via the `PCL_MS_CLIENT_ID`
> environment variable. No credentials are stored in this repository.

---

## 许可证 / License

本项目基于 PCL CE，遵循 **Apache-2.0**，保留上游版权与许可声明。  
Licensed under **Apache-2.0**, with upstream copyright and license notices retained.

- 上游 / Upstream: https://github.com/PCL-Community/PCL-CE
- 二改分发遵循上游命名与标识规范 / Redistribution follows the upstream naming guidelines

---

## 反馈 / Feedback

本版本的问题请**只提交到本仓库**，不要反馈给官方仓库。  
Please report issues of this build **only in this repository**, not in the official ones.

- Issues: https://github.com/inkideal/PCL2-FoggyIsland/issues
- Email: qq486258@outlook.com
