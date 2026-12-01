# 隐私政策 / Privacy Policy

**项目 / Project:**&#8203; PCL2-FoggyIsland（雾光之屿服务器客户端）
**最后更新 / Last updated:**&#8203; 2026-12-01

---

## 中文

### 1. 概述

PCL2-FoggyIsland 是一个免费、开源的第三方 Minecraft: Java 版启动器，基于 PCL CE（Apache-2.0）
二次开发，主要服务于「雾光之屿」社区服务器的玩家。本政策说明本程序如何处理你的数据。

**一句话总结：我们不收集、不上传你的任何个人数据；所有账号信息只保存在你自己的电脑上。**&#8203;

### 2. 我们不会收集的信息

- 你的 Microsoft 账号、密码、邮箱
- 你的游戏存档、截图、日志内容
- 你的真实姓名、电话、地址、设备标识
- 任何用于广告画像或商业分析的数据

本程序不包含广告、不包含付费功能、不进行用户画像。

### 3. 本地保存的信息（仅存于你的电脑）

| 数据 | 用途 | 位置 |
|---|---|---|
| Microsoft 刷新令牌（refresh token） | 下次免登录 | 启动器配置目录 |
| Minecraft 访问令牌（access token） | 启动游戏时验证身份 | 启动器配置目录 |
| 玩家档案（用户名、UUID、皮肤地址） | 显示账号信息 | 启动器配置目录 |
| 启动器设置与实例配置 | 记住你的偏好 | 启动器配置目录 |
| 运行日志 | 排查故障 | 启动器目录 `PCL/Log/` |

以上数据**不会上传到我们或任何第三方的服务器**。删除启动器目录即可清除全部数据。

### 4. 网络请求

本程序只会向以下类型的地址发起请求：

1. **微软身份平台**（`login.microsoftonline.com`）——完成 OAuth 设备码登录；
2. **Xbox Live 服务**（`*.xboxlive.com`）——将微软身份转换为 Xbox 身份；
3. **Minecraft 服务 API**（`api.minecraftservices.com`）——获取游戏令牌、校验游戏拥有权、读取玩家档案；
4. **游戏资源下载源**（Mojang 官方源或用户自行选择的镜像源，如 BMCLAPI）；
5. **本项目的更新服务**——检查新版本、获取公告（地址见下文联系方式）。

在上述请求中，本程序不会附带任何超出协议要求的额外个人信息。

### 5. 遥测

本启动器**默认不启用**任何遥测或使用统计（`SystemTelemetry` 默认为关闭）。
即使用户在设置中手动开启，上报内容也仅限于匿名的版本号、平台与崩溃计数，
不包含账号信息、路径、存档或任何可识别个人身份的内容。

### 6. 第三方服务

使用本程序时，你与微软、Mojang 之间的数据交互受其各自隐私政策约束：

- Microsoft 隐私声明：https://privacy.microsoft.com/
- Mojang / Minecraft 隐私政策：https://www.minecraft.net/privacy

本程序不是 Mojang 或 Microsoft 的官方产品，与其无隶属关系。

### 7. 你的权利

- **查看**：所有数据都在本地配置文件中，可直接查看
- **删除**：删除启动器目录即删除全部本地数据
- **撤销授权**：前往 https://account.microsoft.com/privacy/app-access 移除本应用的访问权限
- **退出登录**：在启动器内删除对应档案即可

### 8. 未成年人

本程序不面向 13 岁以下儿童单独收集任何信息。Microsoft 账号的使用受其自身的家长控制与年龄限制约束。

### 9. 政策变更

本政策如有更新，将同步修改本文件并在仓库提交记录中体现。

### 10. 联系方式

- 问题反馈：https://github.com/inkideal/PCL2-FoggyIsland/issues
- 邮箱：qq486258@outlook.com

---

## English

### 1. Overview

PCL2-FoggyIsland is a free, open-source third-party launcher for Minecraft: Java Edition,
derived from PCL CE (Apache-2.0) and maintained for players of the "Foggy Isle" community server.

**In short: we do not collect or upload any of your personal data. All account data stays on your
own computer.**

### 2. What we never collect

- Your Microsoft account, password or email address
- Your game saves, screenshots or log contents
- Your real name, phone number, address or device identifiers
- Any data used for advertising or commercial profiling

This application contains no ads, no paid features and performs no user profiling.

### 3. Data stored locally (on your machine only)

| Data | Purpose | Location |
|---|---|---|
| Microsoft refresh token | Keep you signed in | Launcher config folder |
| Minecraft access token | Authenticate when launching | Launcher config folder |
| Profile info (username, UUID, skin URL) | Display account info | Launcher config folder |
| Settings and instance config | Remember your preferences | Launcher config folder |
| Runtime logs | Troubleshooting | `PCL/Log/` |

None of this is transmitted to us or any third party. Deleting the launcher folder removes all of it.

### 4. Network requests

The application contacts only:

1. **Microsoft identity platform** (`login.microsoftonline.com`) — OAuth device code sign-in;
2. **Xbox Live services** (`*.xboxlive.com`) — convert the Microsoft identity to an Xbox identity;
3. **Minecraft services API** (`api.minecraftservices.com`) — obtain a game token, verify ownership, read the player profile;
4. **Game asset download sources** (official Mojang sources or a mirror selected by the user, e.g. BMCLAPI);
5. **This project's update service** — check for updates and announcements.

No additional personal information beyond what these protocols require is sent.

### 5. Telemetry

Telemetry is **disabled by default** (`SystemTelemetry` defaults to off). Even if enabled by the user,
only anonymous version, platform and crash counters are reported — never account data, file paths,
saves or anything personally identifiable.

### 6. Third-party services

Your interactions with Microsoft, Xbox and Mojang are governed by their own privacy policies:

- Microsoft: https://privacy.microsoft.com/
- Minecraft: https://www.minecraft.net/privacy

This application is not an official Mojang or Microsoft product and is not affiliated with them.

### 7. Your rights

- **Access**: all data lives in local config files and is directly readable
- **Deletion**: delete the launcher folder to remove everything
- **Revoke access**: https://account.microsoft.com/privacy/app-access
- **Sign out**: delete the profile inside the launcher

### 8. Children

This application does not knowingly collect information from children under 13. Microsoft account
usage is subject to Microsoft's own parental controls and age restrictions.

### 9. Changes

Any update to this policy will be reflected in this file and visible in the repository history.

### 10. Contact

- Issues: https://github.com/inkideal/PCL2-FoggyIsland/issues
- Email: qq486258@outlook.com
