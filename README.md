# PCL2-FoggyIsland

雾光之屿服务器客户端 — 基于 [PCL CE](https://github.com/PCL-Community/PCL-CE)（Apache-2.0）的社区二改版  
A community build of PCL CE for the "Foggy Island" private Minecraft server.

> **Not an official product.** This project is not affiliated with Mojang, Microsoft or the PCL project.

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

> 这一节是给用户和审核方看的，说明本项目如何调用 API。  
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

## 离线模式 / Offline mode

**中文**  
离线档案仅用于本地启动，不调用任何 Microsoft、Xbox 或 Mojang 接口，也不提供、不索取正版令牌。
使用离线档案无法进入正版服务器，也无法使用正版皮肤。

**English**  
Offline profiles are for local launching only. They do not call any Microsoft, Xbox or Mojang
endpoint and do not obtain or supply any genuine token. Offline profiles cannot join online-mode
servers and do not provide official skins.

---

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

> 微软登录需要在构建时通过环境变量提供 OAuth Client ID（`PCL_MS_CLIENT_ID`），
> 仓库中不包含任何凭据。  
> Microsoft sign-in requires an OAuth Client ID supplied at build time via the
> `PCL_MS_CLIENT_ID` environment variable. No credentials are stored in this repository.

---

## 许可证 / License

本项目基于 PCL CE，遵循 **Apache-2.0**，保留上游版权与许可声明。  
Licensed under **Apache-2.0**, with upstream copyright and license notices retained.

- 上游 / Upstream: https://github.com/PCL-Community/PCL-CE
- 二改分发遵循上游命名与标识规范 / Redistribution follows the upstream naming guidelines

---

## 免责声明 / Disclaimer

**中文**  
本项目仅供已购买 Minecraft: Java 版的玩家使用。不提供、不鼓励任何形式的盗版或绕过正版校验的功能。
使用本软件产生的任何后果由使用者自行承担。

**English**  
This project is intended for players who own a legitimate copy of Minecraft: Java Edition. It does
not provide or encourage piracy or any means of bypassing ownership verification. Use at your own risk.

---

## 反馈 / Feedback

Issues: https://github.com/inkideal/PCL2-FoggyIsland/issues  
Email: qq486258@outlook.com
