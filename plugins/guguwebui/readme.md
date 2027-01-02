**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## guguwebui

### Basic Information

- Plugin ID: `guguwebui`
- Plugin Name: GUGU WebUI
- Version: 1.12.0
  - Metadata version: 1.12.0
  - Release version: 1.12.0
- Total downloads: 6352
- Authors: [XueK66](https://github.com/XueK66), [LoosePrince](https://github.com/LoosePrince)
- Repository: https://github.com/PFingan-Code/PF-MCDR-WebUI
- Repository plugin page: https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src
- Labels: [`Information`](/labels/information/readme.md), [`Management`](/labels/management/readme.md)
- Description: Manage all plugins, mods, configurations, online plugin library, terminal, player and server management through webui

### Dependencies

| Plugin ID | Requirement |
| --- | --- |

### Requirements

| Python package | Requirement |
| --- | --- |

### Introduction

# PF-MCDR-WebUI

为 MCDReforged (MCDR) 开发的现代化、功能丰富的 Web 管理界面插件。

[![仓库大小](https://img.shields.io/github/repo-size/PFingan-Code/PF-MCDR-WebUI?style=flat-square&label=仓库占用)](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/..//)
[![最新版](https://img.shields.io/github/v/release/PFingan-Code/PF-MCDR-WebUI?style=flat-square&label=最新版)](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/latest/)
[![议题](https://img.shields.io/github/issues/PFingan-Code/PF-MCDR-WebUI?style=flat-square&label=Issues)](https://github.com/PFingan-Code/PF-MCDR-WebUI/issues)
[![已关闭issues](https://img.shields.io/github/issues-closed/PFingan-Code/PF-MCDR-WebUI?style=flat-square&label=已关闭%20Issues)](https://github.com/PFingan-Code/PF-MCDR-WebUI/issues?q=is%3Aissue+is%3Aclosed)
[![下载量](https://img.shields.io/github/downloads/PFingan-Code/PF-MCDR-WebUI/total?style=flat-square&label=下载量)](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases)
[![最新发布下载量](https://img.shields.io/github/downloads/PFingan-Code/PF-MCDR-WebUI/latest/total?style=flat-square&label=最新版本下载量)](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/latest)

> [!TIP]
> 
> **文档中心**: [点击访问](https://pf-doc.pfingan.com/main/#PF-webui/)

---

## ✨ 主要功能

### 服务器状态
- **实时监控**: 显示服务器在线状态、TPS、内存占用、CPU 占用、玩家数量等。
- **历史记录**: 记录服务器状态变化，支持按天查看。

### 玩家管理
- **在线玩家**: 显示在线玩家列表，支持查看详细信息、封禁、解禁等操作。
- **假人**: 支持假人标记。
- **白名单**: 支持白名单管理，支持添加、删除。
- **管理员管理**: 支持管理员列表管理，支持添加、删除。

### 📦 插件与依赖管理
- **本地管理**: 实时列出插件状态，支持启动、停止、重载及一键更新。
- **在线仓库**: 集成插件安装管理器 (PIM)，支持多仓库搜索、安装、卸载及版本切换。
- **环境维护**: 自 v1.4.0 起自动处理 Python 依赖 (pip)。

### 🧩 Minecraft 模组管理
- **本地模组**: 管理目标服务器 `mods/` 顶层的 Fabric、Quilt、Forge 与 NeoForge 模组，支持上传、搜索、启用、禁用和详情查看。
- **启动器式状态**: `example.jar` 表示启用，`example.jar.disabled` 表示禁用；运行中变更不会自动重启服务器，并会提示重启后生效。
- **安全配置编辑**: 扫描常见 `config`、`defaultconfigs` 与 `serverconfig` 目录，提供关联配置、全部配置、结构化表单和原文编辑。
- **可恢复删除**: 删除的模组会进入实例内回收站，可按原启用状态恢复；永久清理由超级管理员二次确认执行。
- **更新检查**: 支持元数据更新地址、Forge promos 和 Modrinth。

### ⚙️ 配置与表单系统
- **动态表单**: 自动将 `json`、`yaml` 配置文件解析为直观的可视化表单。
- **在线编辑器**: 内置 Web 代码编辑器，支持直接修改原始配置文件。

### 💻 运维与监控
- **实时终端**: 提供支持 RCON 反馈和历史记录的服务器控制台；RCON 未启用/连接失败时自动回退为「直接执行 + 输出捕获」，服务器命令与 MCDR 命令均可返回真实执行结果（无需 RCON）。
- **AI 辅助分析**: 集成 AI 接口，支持自动化日志分析与故障排查。
- **兼容性增强**: 联动 `player_ip_logger` 显示详细在线玩家状态与验证信息。
- **备份管理**：支持查看和管理 `PrimeBackup` 和 `QuickBackupM` 两种备份插件的备份数据。

### 🌐 多服面板合并（主服代理子服）
- **统一入口**: 浏览器只连接主服，主服可将 API 代理到选定子服，实现“一个面板看多台服”。
- **权限与鉴权**: 权限在主服判定；子服仅校验主服携带的 `X-Panel-Token` 是否有效（子服仍可允许管理员直接登录）。
- **快捷配对**: 支持“主服连接子服 / 子服接受连接”的一键配对流程，自动生成并保存 token。
- 详细说明见文档: [多服面板合并（主/子服、代理与配对）](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/../docs/多服面板合并.md)

### 💬 社交与 UI
- **公开聊天页**: 游戏消息实时同步，支持玩家通过验证后在 Web 端交互。
- **个性化体验**: 支持浅色与深色主题无缝切换。

---

## 🚀 快速开始

### 安装与更新
1. 从 [Releases](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases) 下载最新的 `.mcdr` 文件。
2. 放入 MCDR 的 `plugins` 文件夹。
3. 重启 MCDR 或在控制台执行 `!!MCDR plugin load guguweb_v1.xx.xx.mcdr`。

> [!IMPORTANT]
> **升级提示**: WebUI 会自动将旧版 `guguwebui_static` 迁移到 `config/guguwebui/guguwebui_static`，并将插件自有数据合并到 `config/guguwebui/guguwebui.sqlite3`。旧文件会保留，建议升级前备份。
> **数据说明**: 重载本插件会同步更新静态资源。若手动修改过插件目录内的文件，请注意备份。

### 账户初始化
在游戏内使用以下指令管理 WebUI 访问权限：
- **创建管理员**: `!!webui create <用户名> <密码>` （如果您不希望使用QQ免密登录请不要使用纯数字用户名）
- **修改密码**: `!!webui change <用户名> <旧密码> <新密码>`
- **临时登录**: `!!webui temp` (生成一次性授权链接)

#### QQ 扫码登录
- 登录页默认提供 **QQ扫码登录**。
- 扫码成功后，系统会使用登录得到的QQ号作为 WebUI 账号进行免密码登录。
- 前提：该QQ号对应账号必须已存在（即已执行过 `!!webui create <QQ号> <密码>`）。
- 若账号不存在，页面会提示创建命令；在 MCDR 控制台执行后即可再次扫码登录。

#### GUGUBot 集成（可选）
如果已安装 [GUGUBot](https://github.com/PFingan-Code/GUGUBot) 插件，可通过 QQ 使用以下命令：
- **显示帮助**: `#webui` （命令前缀根据 GUGUBot 命令前缀配置变化）
- **设置密码**: `#webui 设置密码 <密码>` - 设置或更新 WebUI 账户密码（用户名使用QQ号）
- **获取临时码**: `#webui 临时码` - 生成临时登录码（15分钟有效，自动关联QQ号）

> [!NOTE]
> GUGUBot 命令需要在 QQ 中对机器人发送（私聊机器人），且需要管理员权限。临时码会自动关联您的QQ号，登录时将显示QQ号作为用户名。

### 🔐 公网访问（frp / 反向代理）
通过 frp 等工具暴露到公网前，请阅读 [公网部署安全指南](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/../docs/公网部署安全指南.md)：
- 使用 frp `http`/`https` 类型，并设置 `trusted_proxies`，让登录限流识别访客真实 IP；
- 在「设置 → 两步验证」为每个管理员绑定验证器 App（TOTP）；
- 建议关闭 QQ 扫码登录（`qq_qr_login_enabled: false`）；
- 验证器丢失时在控制台执行 `!!webui 2fa reset <账号>`；注销某账号全部会话：`!!webui logout <账号>`。

### 公开聊天页使用流程
1. 访问 `/chat` 路径。
2. 点击生成验证码，并在游戏内发送 `!!webui verify <验证码>`。
3. 回到页面设置独立密码并登录。

---

## 🛠️ 开发者指南

### 事件系统
WebUI 提供事件分发机制，允许其他插件监听或向 WebUI 发送消息：
- 核心事件: `webui.chat_message_sent`
- 详细参考: [WebUI 事件系统文档](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/../docs/WebUI事件系统.md)
- 示例代码: [examples/](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/../examples/)（含 [插件网页 + 侧边栏 + 自定义 API](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/../examples/webui_plugin_page_example/)）

### 框架兼容
- **fastapi_mcdr**: 检测到该插件时，WebUI 将自动挂载为其子应用。
- **PIM (内置)**: 已集成插件安装管理功能，亦可根据需要安装到外部。

---

## ❓ 常见问题 (FAQ)

**Q: 为什么要开发这个插件？** <br>
A: 因为我乐意。

**Q: 会支持MC服务器管理的功能吗？如模组管理、玩家管理、白名单等等……** <br>
A: 已支持本地模组管理、模组配置编辑和玩家管理；其它服务器管理功能会继续按需完善，也欢迎贡献代码！

**Q: 可以加入开发吗？** <br>
A: 当然可以，您可以提交 [pr](https://github.com/PFingan-Code/PF-MCDR-WebUI/pulls) 或者参与交流来参与开发。

**Q: 会支持我的语言吗？** <br>
A: 我只会中文，您要是愿意可以参与，目前已有中文（zh-CN）和英文（en-US），在 [i18n/locales 文件夹](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/guguwebui/frontend/src/i18n/locales)。

**Q: 如何获取正在测试的开发版？** <br>
A: 前往 [Releases页面](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases?q=beta+build) 下载最新的预发布版本（Pre-release），这些版本会在每次代码更新后自动生成。或者您也可以自己执行前端构建后、打包`src`中的文件到`zip`，修改后缀为`.mcdr`。

**Q: 我有个插件，我觉得很适合WebUI，可以作为WebUI的前置吗？** <br>
A: WebUI不打算使用任何插件前置，如果有好的方案我们会考虑直接加入WebUI并在关于页感谢贡献。

**Q: WebUI中提到的[PIM插件](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/guguwebui/PIM) 是什么？** <br>
A: [PIM插件](https://github.com/PFingan-Code/PF-MCDR-WebUI/tree/main/src/guguwebui/PIM) 是WebUI的插件安装管理器，它可以帮助您安装、卸载、更新插件，并且可以查看插件信息。请注意，这并非MCDR内置的PIM，这是两个不同的东西。

**Q: 对于开发者如何提供配置文件以支持多语言（中文、英文等）描述？** <br>
A: 查看 [插件兼容](https://pf-doc.pfingan.com/main/#/PF-webui/开发/插件兼容) 文档。

---

## 🤝 贡献与致谢

| 代码贡献                                                                                                                                                      |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a href="https://github.com/PFingan-Code/PF-MCDR-WebUI/graphs/contributors"><img src="https://contrib.rocks/image?repo=PFingan-Code/PF-MCDR-WebUI" /></a> |

| 贡献项目                                                                 | 功能                            | 备注                                   |
| -------------------------------------------------------------------- | ----------------------------- | ------------------------------------ |
| [MCDR 插件仓库](https://mcdreforged.com/zh-CN/plugins)                   | 插件生态                          | 提供了丰富的 MCDR 插件生态，是本项目功能的基础           |
| [MC-Server-Info](https://github.com/Spark-Code-China/MC-Server-Info) | Minecraft 服务器信息查询 [v1.6.8及以下] | 用于获取服务器状态与玩家信息的基础实现（仓库被作者删除）         |
| [MCDReforged](https://mcdreforged.com/)                              | MCDR 本体                       | 本插件所依赖的运行平台                          |
| [WolfgangFahl](https://github.com/zauberzeug/nicegui/issues/1956)    | uvicorn 线程化                   | 参考了其在 uvicorn 线程化运行方面的实现思路           |
| [Minecraft Wiki（文本组件）](https://zh.minecraft.wiki/w/文本组件)             | 文本组件格式规范                      | RText 解析器所依据的格式规范                    |
| [mcstatus](https://github.com/py-mine/mcstatus)                      | Minecraft 服务器状态查询             | 用于查询 Minecraft Java 版服务器状态的 Python 库 |

| 联动插件                                                                    | 联动内容或功能                              | 备注                  |
| ----------------------------------------------------------------------- | ------------------------------------ | ------------------- |
| [player_ip_logger](https://github.com/PFingan-Code/PF-player_ip_logger) | 获取玩家 IP 记录，用于补充玩家信息及识别 Carpet 假人     | 未安装或未启用时，相关识别可能不准确  |
| [PrimeBackup](https://tisunion.github.io/PrimeBackup/zh/quick_start/)   | 读取备份数据，并通过插件命令执行备份、恢复、删除等操作          | 用于 WebUI 备份管理，可选安装  |
| [QuickBackupM](https://github.com/TISUnion/QuickBackupM)                | 读取备份数据，并通过插件命令执行备份、恢复、删除等操作          | 用于 WebUI 备份管理，可选安装  |
| [GUGUBot](https://github.com/PFingan-Code/PF-GUGUBot)                   | 通过 QQ 注册 WebUI 系统模块，支持设置密码和获取临时登录码   | 可选安装                |
| [fastapi_mcdr](https://github.com/PFingan-Code/PF-player_ip_logger)     | 将 WebUI 挂载为 FastAPI 子应用，共享其 Web 服务入口 | 可选安装，未检测到时使用独立服务器模式 |

| 特别鸣谢 | 说明      |
| ---- | ------- |
| 反馈者  | 感谢你们的反馈 |

## 有BUG或是新的IDEA

- 如果需要更多联动或提交想法和问题请提交 [issues](https://github.com/PFingan-Code/PF-MCDR-WebUI/issues) ，也可以联系 QQ [树梢 (1377820366)](http://wpa.qq.com/msgrd?v=3&uin=1377820366&site=qq&menu=yes) 提交！
- 如需要帮助或者交流请通过 QQ群 [726741344](https://qm.qq.com/q/TqmRHmTmcU) 进行询问或者交流
- 视情况添加，请勿联系他人，以免打扰。

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [guguweb_v1.12.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.12.0) | 1.12.0 | 2026/12/31 07:10:57 | 1.06MB | 8 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.12.0/guguweb_v1.12.0.mcdr) |
| [guguweb_v1.11.2.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.11.2) | 1.11.2 | 2026/10/16 16:47:41 | 1.45MB | 156 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.11.2/guguweb_v1.11.2.mcdr) |
| [guguweb_v1.11.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.11.1) | 1.11.1 | 2026/10/14 00:40:25 | 1.41MB | 24 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.11.1/guguweb_v1.11.1.mcdr) |
| [guguweb_v1.11.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.11.0) | 1.11.0 | 2026/10/14 00:17:11 | 1.4MB | 6 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.11.0/guguweb_v1.11.0.mcdr) |
| [guguweb_v1.10.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.10.1) | 1.10.1 | 2026/10/05 16:50:25 | 1.33MB | 38 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.10.1/guguweb_v1.10.1.mcdr) |
| [guguweb_v1.10.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.10.0) | 1.10.0 | 2026/10/04 16:14:44 | 1.31MB | 18 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.10.0/guguweb_v1.10.0.mcdr) |
| [guguweb_v1.9.2.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.9.2) | 1.9.2 | 2026/09/06 18:22:45 | 1.3MB | 91 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.9.2/guguweb_v1.9.2.mcdr) |
| [guguweb_v1.9.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.9.1) | 1.9.1 | 2026/09/04 18:38:41 | 1.28MB | 27 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.9.1/guguweb_v1.9.1.mcdr) |
| [guguweb_v1.9.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.9.0) | 1.9.0 | 2026/09/02 13:30:54 | 873.1KB | 32 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.9.0/guguweb_v1.9.0.mcdr) |
| [guguweb_v1.8.8.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.8) | 1.8.8 | 2026/08/11 13:52:30 | 635.58KB | 88 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.8/guguweb_v1.8.8.mcdr) |
| [guguweb_v1.8.7.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.7) | 1.8.7 | 2026/08/09 14:30:33 | 635.53KB | 47 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.7/guguweb_v1.8.7.mcdr) |
| [guguweb_v1.8.6.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.6) | 1.8.6 | 2026/03/31 14:43:54 | 632.24KB | 358 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.6/guguweb_v1.8.6.mcdr) |
| [guguweb_v1.8.5.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.5) | 1.8.5 | 2026/03/30 12:26:02 | 617.12KB | 37 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.5/guguweb_v1.8.5.mcdr) |
| [guguweb_v1.8.4.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.4) | 1.8.4 | 2026/03/23 12:02:39 | 602.35KB | 140 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.4/guguweb_v1.8.4.mcdr) |
| [guguweb_v1.8.3.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.3) | 1.8.3 | 2026/03/23 10:34:48 | 593.58KB | 21 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.3/guguweb_v1.8.3.mcdr) |
| [guguweb_v1.8.2.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.2) | 1.8.2 | 2026/03/23 07:13:21 | 592.86KB | 88 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.2/guguweb_v1.8.2.mcdr) |
| [guguweb_v1.8.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.1) | 1.8.1 | 2026/03/22 16:15:48 | 590.87KB | 23 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.1/guguweb_v1.8.1.mcdr) |
| [guguweb_v1.8.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.8.0) | 1.8.0 | 2026/03/17 15:56:03 | 587.08KB | 96 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.8.0/guguweb_v1.8.0.mcdr) |
| [guguweb_v1.7.10.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.10) | 1.7.10 | 2026/03/07 14:15:36 | 572.76KB | 104 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.10/guguweb_v1.7.10.mcdr) |
| [guguweb_v1.7.9.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.9) | 1.7.9 | 2026/02/20 09:55:38 | 571.96KB | 194 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.9/guguweb_v1.7.9.mcdr) |
| [guguweb_v1.7.8.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.8) | 1.7.8 | 2026/02/17 05:56:25 | 564.43KB | 130 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.8/guguweb_v1.7.8.mcdr) |
| [guguweb_v1.7.7.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.7) | 1.7.7 | 2026/02/11 13:20:39 | 575.9KB | 139 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.7/guguweb_v1.7.7.mcdr) |
| [guguweb_v1.7.6.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.6) | 1.7.6 | 2026/02/08 13:53:14 | 575.78KB | 120 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.6/guguweb_v1.7.6.mcdr) |
| [guguweb_v1.7.5.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.5) | 1.7.5 | 2026/02/08 11:15:08 | 575.78KB | 23 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.5/guguweb_v1.7.5.mcdr) |
| [guguweb_v1.7.4.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.4) | 1.7.4 | 2026/02/04 14:32:44 | 573.81KB | 150 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.4/guguweb_v1.7.4.mcdr) |
| [guguwebui_v1.7.3.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.3) | 1.7.3 | 2026/02/03 15:07:24 | 557.7KB | 115 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.3/guguwebui_v1.7.3.mcdr) |
| [guguweb_v1.7.2.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.2) | 1.7.2 | 2026/02/03 10:58:29 | 574.74KB | 25 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.2/guguweb_v1.7.2.mcdr) |
| [guguweb_v1.7.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.1) | 1.7.1 | 2026/01/31 12:53:21 | 597.49KB | 120 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.1/guguweb_v1.7.1.mcdr) |
| [guguweb_v1.7.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.7.0) | 1.7.0 | 2026/01/30 14:34:59 | 597.08KB | 127 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.7.0/guguweb_v1.7.0.mcdr) |
| [guguweb_v1.6.12.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.12) | 1.6.12 | 2026/01/16 13:56:17 | 371.22KB | 171 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.12/guguweb_v1.6.12.mcdr) |
| [guguweb_v1.6.11.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.11) | 1.6.11 | 2025/11/16 14:53:47 | 370.82KB | 301 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.11/guguweb_v1.6.11.mcdr) |
| [guguweb_v1.6.10.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.10) | 1.6.10 | 2025/11/05 10:33:08 | 370.65KB | 152 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.10/guguweb_v1.6.10.mcdr) |
| [guguweb_v1.3.9.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.9) | 1.6.9 | 2025/10/22 09:50:19 | 370.64KB | 185 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.9/guguweb_v1.3.9.mcdr) |
| [guguweb_v1.6.8.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.8) | 1.6.8 | 2025/09/27 08:05:31 | 369.29KB | 222 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.8/guguweb_v1.6.8.mcdr) |
| [guguweb_v1.6.7.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.7) | 1.6.7 | 2025/09/17 10:10:43 | 352.49KB | 89 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.7/guguweb_v1.6.7.mcdr) |
| [guguweb_v1.6.6.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.6) | 1.6.6 | 2025/08/29 06:02:25 | 349.66KB | 122 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.6/guguweb_v1.6.6.mcdr) |
| [guguweb_v1.6.5.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.5) | 1.6.5 | 2025/08/28 14:28:46 | 339.54KB | 62 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.5/guguweb_v1.6.5.mcdr) |
| [guguweb_v1.6.4.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.4) | 1.6.4 | 2025/08/27 01:06:23 | 339.26KB | 66 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.4/guguweb_v1.6.4.mcdr) |
| [guguweb_v1.6.3.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.3) | 1.6.3 | 2025/08/23 01:01:31 | 337.82KB | 76 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.3/guguweb_v1.6.3.mcdr) |
| [guguweb_v1.6.2.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.2) | 1.6.2 | 2025/08/20 06:15:12 | 336.64KB | 74 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.2/guguweb_v1.6.2.mcdr) |
| [guguweb_v1.6.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.1) | 1.6.1 | 2025/08/18 16:47:25 | 328.93KB | 68 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.1/guguweb_v1.6.1.mcdr) |
| [guguweb_v1.6.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.6.0) | 1.6.0 | 2025/08/18 10:37:24 | 324.18KB | 54 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.6.0/guguweb_v1.6.0.mcdr) |
| [guguwebui-v1.5.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.5.1) | 1.5.1 | 2025/08/12 07:18:35 | 300.79KB | 81 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.5.1/guguwebui-v1.5.1.mcdr) |
| [guguwebui-v1.5.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.5.0) | 1.5.0 | 2025/08/12 04:03:44 | 298.85KB | 58 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.5.0/guguwebui-v1.5.0.mcdr) |
| [guguwebui-v1.4.3.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.4.3) | 1.4.3 | 2025/08/01 15:51:17 | 264.46KB | 103 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.4.3/guguwebui-v1.4.3.mcdr) |
| [guguwebui-v1.4.2.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.4.2) | 1.4.2 | 2025/07/11 11:03:57 | 255.01KB | 124 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.4.2/guguwebui-v1.4.2.mcdr) |
| [guguwebui-v1.4.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.4.1) | 1.4.1 | 2025/06/04 07:02:07 | 252.19KB | 179 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.4.1/guguwebui-v1.4.1.mcdr) |
| [guguwebui-v1.4.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.4.0) | 1.4.0 | 2025/06/04 06:23:13 | 252.55KB | 56 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.4.0/guguwebui-v1.4.0.mcdr) |
| [guguwebui-v1.3.10.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.10) | 1.3.10 | 2025/06/02 11:30:47 | 420.91KB | 51 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.10/guguwebui-v1.3.10.mcdr) |
| [guguwebui-v1.3.9.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.9) | 1.3.9 | 2025/05/19 11:54:00 | 254.32KB | 114 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.9/guguwebui-v1.3.9.mcdr) |
| [guguwebui-v1.3.8.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.8) | 1.3.8 | 2025/05/13 11:10:29 | 248.9KB | 111 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.8/guguwebui-v1.3.8.mcdr) |
| [guguwebui-v1.3.7.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.7) | 1.3.7 | 2025/05/05 09:15:31 | 247.46KB | 89 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.7/guguwebui-v1.3.7.mcdr) |
| [guguwebui-v1.3.6.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.6) | 1.3.6 | 2025/05/04 14:45:18 | 241.03KB | 57 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.6/guguwebui-v1.3.6.mcdr) |
| [guguwebui-v1.3.5.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.5) | 1.3.5 | 2025/05/04 06:01:21 | 226.55KB | 70 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.5/guguwebui-v1.3.5.mcdr) |
| [guguwebui-v1.3.4.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.4) | 1.3.4 | 2025/04/23 08:46:34 | 223.36KB | 194 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.4/guguwebui-v1.3.4.mcdr) |
| [guguwebui-v1.3.3.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.3) | 1.3.3 | 2025/04/15 10:05:53 | 197.07KB | 81 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.3/guguwebui-v1.3.3.mcdr) |
| [guguwebui-v1.3.2.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.2) | 1.3.2 | 2025/04/08 01:04:38 | 187.58KB | 90 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.2/guguwebui-v1.3.2.mcdr) |
| [guguwebui-v1.3.1.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.1) | 1.3.1 | 2025/04/07 09:01:56 | 179.37KB | 59 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.1/guguwebui-v1.3.1.mcdr) |
| [guguwebui-v1.3.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.3.0) | 1.3.0 | 2025/04/04 05:44:22 | 131.38KB | 60 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.3.0/guguwebui-v1.3.0.mcdr) |
| [guguwebui-v1.2.5.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.2.5) | 1.2.5 | 2025/03/12 00:44:19 | 107.53KB | 101 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.2.5/guguwebui-v1.2.5.mcdr) |
| [guguwebui-v1.2.4.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.2.4) | 1.2.4 | 2025/01/25 12:56:01 | 105.43KB | 64 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.2.4/guguwebui-v1.2.4.mcdr) |
| [guguwebui-v1.2.3.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.2.3) | 1.2.3 | 2025/01/22 15:03:59 | 97.76KB | 90 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.2.3/guguwebui-v1.2.3.mcdr) |
| [guguwebui-v1.2.2.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.2.2) | 1.2.2 | 2025/01/21 10:46:29 | 92.95KB | 70 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.2.2/guguwebui-v1.2.2.mcdr) |
| [guguwebui-v1.2.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.2.0) | 1.2.0 | 2025/01/19 12:34:03 | 123.17KB | 74 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.2.0/guguwebui-v1.2.0.mcdr) |
| [guguwebui-v1.1.0.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.1.0) | 1.1.0 | 2025/01/18 11:07:05 | 89.12KB | 60 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.1.0/guguwebui-v1.1.0.mcdr) |
| [guguwebui-v1.0.0-beta.mcdr](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/tag/v1.0.0) | 1.0.0 | 2024/11/12 06:31:18 | 112.38KB | 129 | [Download](https://github.com/PFingan-Code/PF-MCDR-WebUI/releases/download/v1.0.0/guguwebui-v1.0.0-beta.mcdr) |

