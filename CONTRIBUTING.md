# 贡献指南 / Contributing

感谢你对本项目的关注。

## 这个项目是什么

PCL2-FoggyIsland 是 [PCL CE](https://github.com/PCL-Community/PCL-CE)（Apache-2.0）的社区二改版，
面向「雾光之屿」服务器玩家私域使用。**它不是官方项目**，与 LTCat（龙腾猫跃）、PCL-Community、
Mojang AB 均无隶属关系，也不代表上游作者的意志。

## 在提交之前

1. **请先搜索已有 Issue**，避免重复。
2. **不要向 PCL 上游仓库反馈本版本的问题**，请只在本仓库提交。
3. 与大范围重构、UI 风格相关的改动，建议先开 Issue 讨论再动手。

## 代码要求

- 目标分支：`main`
- 提交信息格式：`type(scope): 描述`，类型用 `feat` / `fix` / `docs` / `style` /
  `refactor` / `perf` / `chore`（详见 `cliff.toml`）
- 提交前请本地构建通过：

  ```bash
  dotnet build "Plain Craft Launcher 2.slnx" -c Release
  ```

## 不要做的事

- 不要提交任何凭据（OAuth Client ID、API Key 等），构建时通过环境变量注入
- 不要提交 `bin/`、`obj/` 或发布产物
- 不要引入绕过 Minecraft 正版校验的改动（本项目只对持有正版的账号调用官方接口）

## 许可

提交的代码默认以 Apache-2.0 协议授权，并保留上游版权声明。
