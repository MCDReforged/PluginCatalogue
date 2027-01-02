**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## iridium

### Basic Information

- Plugin ID: `iridium`
- Plugin Name: Iridium
- Version: 26.12.25
  - Metadata version: 26.12.25
  - Release version: 26.12.25
- Total downloads: 97
- Authors: [云镜之端](https://www.skymirror.top)
- Repository: https://github.com/HzSKYMirror/Iridium
- Repository plugin page: https://github.com/HzSKYMirror/Iridium/tree/main
- Labels: [`Tool`](/labels/tool/readme.md)
- Description: Iridium: Item share / hat / player head / calculator / join MOTD (server switch) / scheduled tips

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.6.0 |
| [online_player_api](/plugins/online_player_api/readme.md) | \>=1.2.0 |

### Requirements

| Python package | Requirement |
| --- | --- |

### Introduction

# Iridium

MCDReforged 插件：物品展示 / 戴头 / 获取头颅 / 游戏内计算器 / 进服 MOTD / 定时 Tips。

**English**: [README_en.md](https://github.com/HzSKYMirror/Iridium/tree/main/README_en.md)

|     |                                                                                                                                           |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 版本  | **26.12.25**                                                                                                                              |
| 作者  | 云镜之端/SKYMirror                                                                                                                            |
| 许可  | **GPL-3.0**                                                                                                                               |
| 前置  | MCDReforged `>= 2.6.0` + [OnlinePlayerAPI](https://github.com/AnzhiZhang/MCDReforgedPlugins/tree/master/src/online_player_api) `>= 1.2.0` |
| MC  | **1.7.10+**（按版本分支；不支持的功能会提示）                                                                                                              |
| 依赖  | 无第三方 Python 包                                                                                                                             |

## 功能一览

| 功能                | 说明                                    |
| ----------------- | ------------------------------------- |
| `!!share`         | 展示主手物品：聊天栏显示物品名，悬停查看完整数据              |
| `!!hat`           | 主手与头部装备互换                             |
| `!!head [player]` | 给自己或指定玩家 **1 个** 头颅；有冷却               |
| `!!c <表达式>`       | 四则运算 + 括号：`+ - * / // % ** ^`         |
| 进服 MOTD           | 开服天数、自定义行、可点击链接、`§` 颜色                |
| 进服命令提示            | 只列出已启用且玩家有权使用的命令，点击填入聊天框              |
| 定时 Tips           | 每隔一段时间向全服广播一条提示，支持本地 `tips.yml` 与云端接口 |

## 安装

### 方式 A：一条命令安装（推荐）

服务器控制台或游戏内执行（会同时自动安装依赖 OnlinePlayerAPI）：

```text
# 安装
!!MCDR plugin install iridium
# 更新到最新版本
!!MCDR plugin install -U iridium
```

MCDR 会从插件目录仓库安装/更新本插件。

### 方式 B：手动安装发布包

1. 安装 [OnlinePlayerAPI](https://github.com/AnzhiZhang/MCDReforgedPlugins/tree/master/src/online_player_api)（`>= 1.2.0`）
2. 下载 Release 中的 `Iridium-<版本号>.mcdr`（当前版本为 `Iridium-26.12.25.mcdr`），放入 MCDR 的 `plugins/` 目录
3. `!!MCDR reload plugin` 或重启 MCDR

### 方式 C：从源码打包

```bash
./pack.sh
```

### 使用 `!!hat` / 无 RCON 的 `!!share`

在 `server.properties` 中启用 RCON，并在 MCDR 配置里填好连接信息：

```properties
enable-rcon=true
rcon.port=25575
rcon.password=your_password
```

| 功能        | 无 RCON               | 有 RCON |
| --------- | -------------------- | ------ |
| `!!share` | 可用（解析控制台回包，空手可能超时提示） | 推荐     |
| `!!hat`   | 不可用（会提示）             | 必需     |

## 命令

| 命令                           | 权限（默认）       | 说明                                          |
| ---------------------------- | ------------ | ------------------------------------------- |
| `!!share`                    | `permission` | 展示主手物品                                      |
| `!!hat`                      | `permission` | 手与头盔交换                                      |
| `!!head` / `!!head <player>` | `permission` | 给自己一个头颅，冷却 `head.cooldown_seconds`（默认 60 秒） |
| `!!c <表达式>`                  | `permission` | 计算并私聊回复结果                                   |
| `!!tips`                     | `2`          | 查看定时 Tips 状态                                |
| `!!tips now`                 | `2`          | 立即广播一条 Tips                                 |

帮助列表可用 `!!help` 查看（已注册 help message）。

## 版本能力

| 功能          | 1.7.10 |   1.8–1.12   | 1.13–1.16  | 1.17–1.20.4 |   1.20.5+    |
| ----------- | :----: | :----------: | :--------: | :---------: | :----------: |
| `!!c`       |   ✅    |      ✅       |     ✅      |      ✅      |      ✅       |
| `!!head`    |   ✅    |      ✅       |     ✅      |      ✅      | ✅ profile 组件 |
| `!!share`   |  ❌ 提示  | ✅ entitydata | ✅ data get |      ✅      |      ✅       |
| `!!hat`     |  ❌ 提示  |    ✅ RCON    |   ✅ RCON   |   ✅ RCON    |    ✅ RCON    |
| MOTD / 进服提示 |   ✅    |      ✅       |     ✅      |      ✅      |      ✅       |
| 定时 Tips     |   ✅    |      ✅       |     ✅      |      ✅      |      ✅       |

无法检测版本时会提示；可在配置中设置 `force_version`（如 `"1.12.2"`）。

## 配置

路径：`config/iridium/iridium.yml`（YAML，`#` 注释；首次加载自动生成；旧的 `config/iridium.json` / `config/iridium/iridium.json` 会自动迁移）

配置按**功能分块**，每块结构统一：

- `enabled`：是否启用该功能（禁用后相关命令/功能不注册）
- `permission`：该功能所需权限等级（`0` 访客 / `1` 用户 / `2` 助手 / `3` 管理员 / `4` 所有者）
- 其余字段：该功能的专属配置

插件更新后重载，会**自动把新增配置项补进现有 iridium.yml**，不会丢失已有设置。

```yaml
force_version: ""

share:
  enabled: true
  permission: 1
  sound: true

hat:
  enabled: true
  permission: 1
  cooldown_seconds: 3

head:
  enabled: true
  permission: 1
  cooldown_seconds: 60

calculator:
  enabled: true
  permission: 1

join_tip:
  enabled: true
  permission: 1
  delay_seconds: 1.5

motd:
  enabled: true
  permission: 1
  start_day: "2026-12-16"
  lines:
    - "§6欢迎 §e{player}§6 加入服务器！"
    - "§7服务器已开服 §b{days}§7 天"
    - "§7官网: {link:§b点击打开官网|https://www.skymirror.top}"
    - "§7QQ群: {link:§f985402607|https://skymirror.top/qq}"
  servers:
    - name: "lobby"
      display: "大厅服"
      color: "b"

tips:
  enabled: true
  permission: 2
  interval_seconds: 300
  source: "cloud"
  cache_size: 40
  cloud_url: "https://www.skymirror.top/apis/public.api.hitokotohub.puresky.top/v1alpha1/sentence/random?limit="
  prefix: "[Tips]"
  ignore_prefixes:
    - "bot"
```

| 块            | 字段                       | 默认           | 说明                                 |
| ------------ | ------------------------ | ------------ | ---------------------------------- |
| 通用           | `force_version`          | `""`         | 强制 MC 版本；留空自动检测                    |
| `share`      | `enabled` / `permission` | `true` / `1` | 展示主手物品开关与权限                        |
| `share`      | `sound`                  | `true`       | `!!share` 是否播放提示音                  |
| `hat`        | `enabled` / `permission` | `true` / `1` | 手头互换开关与权限                          |
| `hat`        | `cooldown_seconds`       | `3`          | `!!hat` 冷却；`0` 不限制                 |
| `head`       | `enabled` / `permission` | `true` / `1` | 获取头颅开关与权限                          |
| `head`       | `cooldown_seconds`       | `60`         | `!!head` 冷却；`0` 不限制                |
| `calculator` | `enabled` / `permission` | `true` / `1` | 计算器开关与权限                           |
| `join_tip`   | `enabled` / `permission` | `true` / `1` | 进服命令提示开关与权限                        |
| `join_tip`   | `delay_seconds`          | `1.5`        | 进服消息延迟；`0` 立即                      |
| `motd`       | `enabled` / `permission` | `true` / `1` | MOTD 开关与权限                         |
| `motd`       | `start_day`              | 生成配置当天       | 开服日期 `YYYY-MM-DD`（当天算第 1 天）        |
| `motd`       | `lines`                  | 见上           | MOTD 文本行                           |
| `motd`       | `servers`                | 见上           | 可点击跳转子服列表                          |
| `tips`       | `enabled` / `permission` | `true` / `2` | 定时 Tips 开关与命令权限                    |
| `tips`       | `interval_seconds`       | `300`        | Tips 输出间隔（秒），默认 5 分钟               |
| `tips`       | `source`                 | `"cloud"`    | `cloud` 云端 / `local` 本地 `tips.yml` |
| `tips`       | `cache_size`             | `40`         | 云端模式下加载时缓存条数                       |
| `tips`       | `cloud_url`              | 见上           | 云端接口；末尾拼接缓存条数（`...?limit=40`）      |
| `tips`       | `prefix`                 | `"[Tips]"`   | 输出前缀，支持 `§` 颜色代码                   |
| `tips`       | `ignore_prefixes`        | `["bot"]`    | 判定“有无真实玩家”时忽略的玩家名前缀（这些玩家仍会收到广播）    |

修改配置后执行 `!!MCDR reload plugin` 生效。

### 定时 Tips

到点后向**全服**广播一条提示。发送前通过 **OnlinePlayerAPI** 检查在线玩家，忽略 `tips.ignore_prefixes` 指定前缀（默认 `bot` 开头）的玩家；没有真实玩家时跳过本次发送。两种来源二选一，由 `tips.source` 决定。

**本地 Tips（`tips.source: "local"`）**

- 数据目录下的 `tips.yml`，首次加载自动生成，可自由编辑（支持 `§` 颜色）
- 修改后再 `!!MCDR reload plugin` 生效

```yaml
tips:
  - "§e[提示] §f不要挖直上或直下！"
  - "新人在晚上建议「挖三填一」"
```

**云端 Tips（`tips.source: "cloud"`，默认）**

- 从 `tips.cloud_url` 获取并缓存 `tips.cache_size` 条（默认 40）
- **只在插件加载时请求一次**，之后一直使用缓存，直到 `!!MCDR reload plugin` 才会重新请求
- 由于每次重载都会重新随机拉取，因此每次重载后刷出的 Tips 都不一样
- 接口单次返回有上限（当前约 20 条），若要缓存 40 条，插件会在**加载时**连续请求几次凑满（去重）
- 云端请求失败时自动回退到本地 `tips.yml`，本地也为空则使用内置默认 Tips

> 提示：`!!tips now` 可立即手动广播一条，方便验证；`!!tips` 查看当前状态（两者需权限等级 2）。

### MOTD 语法

| 语法                      | 含义                                               |
| ----------------------- | ------------------------------------------------ |
| `{player}`              | 进服玩家名（已清洗）                                       |
| `{days}` / `{day}`      | 开服天数                                             |
| `{online}`              | 在线人数，拿不到为 `?`                                    |
| `{link:文字|https://url}` | 可点击链接                                            |
| `{link:https://url}`    | 可点击链接，显示完整 URL                                   |
| `{server:名称}`           | 可点击跳转子服（执行 `/server 名称`），名称需在 `motd.servers` 中配置 |
| `§`                     | 原版颜色/样式（§a §e §l §r 等）                           |

仅当 `motd.lines` 中**没有** `{days}`/`{day}` 时，才会在末尾自动追加「开服第 N 天」。

## 常见问题

**`!!hat` 说需要 RCON？**  
未开启 RCON，或 MCDR 未配置 RCON 连接。见上文「使用 !!hat」。

**进服没有 MOTD？**  
检查 `motd.enabled`、`join_tip.delay_seconds`；若延迟 >0，消息会在进服后约 1.5 秒出现。

**版本检测失败？**  
等待 VersionDetector 完成，或配置 `force_version`。

**`!!share` 超时？**  
多为无 RCON 且空手（控制台无 `SelectedItem` 回包）。可开 RCON 或先手持物品再试。

**如何关闭进服提示？**  
`join_tip` 与 `motd.enabled` 可分别设为 `false`。

## 安全说明

- 计算器：字符 + AST 白名单，不执行任意 Python；指数绝对值上限 64，整数中间结果和最终结果最多 2048 位（二进制），仅接受有限实数。
- 玩家名进入游戏命令前统一清洗为 `[A-Za-z0-9_]`（最长 32）。
- 控制台命令会去掉换行，避免拆成多行执行。
- MOTD 链接仅 `http(s)`。
- `!!head` 每次固定 1 个，并受冷却限制。

## 开发与测试

```bash
python3 tests/test_pure.py
```

无需启动 Minecraft；覆盖命令拼装、NBT 解析、计算器、MOTD 与清洗逻辑。

## 版权

Copyright (c) 2026 云镜之端/SKYMirror.

本项目采用 **GNU GPL v3.0** 许可，详见 [LICENSE](https://github.com/HzSKYMirror/Iridium/tree/main/LICENSE)。  
This project is licensed under the **GNU GPL v3.0**. See [LICENSE](https://github.com/HzSKYMirror/Iridium/tree/main/LICENSE).

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [Iridium-26.12.25.mcdr](https://github.com/HzSKYMirror/Iridium/releases/tag/v26.12.25) | 26.12.25 | 2026/12/27 12:05:24 | 41.97KB | 6 | [Download](https://github.com/HzSKYMirror/Iridium/releases/download/v26.12.25/Iridium-26.12.25.mcdr) |
| [Iridium-26.12.18.mcdr](https://github.com/HzSKYMirror/Iridium/releases/tag/v26.12.18) | 26.12.18 | 2026/12/18 12:31:16 | 41.52KB | 15 | [Download](https://github.com/HzSKYMirror/Iridium/releases/download/v26.12.18/Iridium-26.12.18.mcdr) |
| [Iridium-26.12.16.mcdr](https://github.com/HzSKYMirror/Iridium/releases/tag/v26.12.16) | 26.12.16 | 2026/12/16 07:52:29 | 41.51KB | 8 | [Download](https://github.com/HzSKYMirror/Iridium/releases/download/v26.12.16/Iridium-26.12.16.mcdr) |
| [Iridium-26.12.11.mcdr](https://github.com/HzSKYMirror/Iridium/releases/tag/v26.12.11) | 26.12.11 | 2026/12/10 20:46:39 | 38.05KB | 7 | [Download](https://github.com/HzSKYMirror/Iridium/releases/download/v26.12.11/Iridium-26.12.11.mcdr) |
| [Iridium.mcdr](https://github.com/HzSKYMirror/Iridium/releases/tag/v26.9.14) | 26.9.14 | 2026/09/14 16:43:11 | 31.84KB | 61 | [Download](https://github.com/HzSKYMirror/Iridium/releases/download/v26.9.14/Iridium.mcdr) |

