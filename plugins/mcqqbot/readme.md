**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## mcqqbot

### Basic Information

- Plugin ID: `mcqqbot`
- Plugin Name: McQQBot
- Version: 0.2.13
  - Metadata version: 0.2.13
  - Release version: 0.2.13
- Total downloads: 37
- Authors: [iL6hua](https://github.com/iL6hua)
- Repository: https://github.com/iL6hua/McQQBot
- Repository plugin page: https://github.com/iL6hua/McQQBot/tree/main
- Labels: [`Tool`](/labels/tool/readme.md), [`Information`](/labels/information/readme.md), [`Management`](/labels/management/readme.md)
- Description: Bridge Minecraft chat with QQ groups via the official QQ bot API

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.14.0 |

### Requirements

| Python package | Requirement |
| --- | --- |
| [requests](https://pypi.org/project/requests) | \>=2.25 |
| [websocket-client](https://pypi.org/project/websocket-client) | \>=1.3 |

```
pip install "requests>=2.25" "websocket-client>=1.3"
```

### Introduction

# McQQBot

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.21.11%20%7C%2026.4.1-green.svg)](https://www.minecraft.net/)
[![MCDReforged](https://img.shields.io/badge/MCDReforged-2.14%2B-orange.svg)](https://mcdreforged.com/)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](https://github.com/iL6hua/McQQBot/tree/main/LICENSE)

MCDReforged 插件：让 **Minecraft 服务器聊天** 与 **QQ 群** 双向互通。

使用 QQ 开放平台的 **官方群机器人 API v2**（WebSocket 长连接 + OpenAPI），不是 OneBot / go-cqhttp，不需要挂协议端，也不需要公网回调地址。

> 协议实现依据官方文档：[启动接入](https://bot.q.qq.com/wiki/develop/api-v2/dev-prepare/getting-started.html)、[获取 access_token](https://bot.q.qq.com/wiki/develop/api-v2/dev-prepare/access-token.html)、[WebSocket 网关](https://bot.q.qq.com/wiki/develop/api-v2/dev-prepare/event-emit/websocket.html)、[群 @ 消息事件](https://bot.q.qq.com/wiki/develop/api-v2/autogen/event/group_at_message_create.html)、[发送群消息](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_groups_group_openid_messages.post.html)、[消息收发与频控](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/overview.html)、[错误码](https://bot.q.qq.com/wiki/develop/api-v2/openapi/error/error.html)。

---

## 功能

- **游戏 → QQ**：玩家聊天按模板转发到配置的 QQ 群；可过滤前缀/正则、自动替换链接、多条合并。
- **QQ → 游戏**：开启「接收全量消息」后普通群聊会自动转发；只 @机器人 时用 `#send <消息>` 发送。两种模式都支持 `@机器人#help` / `@机器人 #help` 这类“@ 后跟命令”的写法。
- **群内命令**：`#help`、`#status`；管理员可选开启 `#cmd <命令>` 在服务端执行命令，普通服务器命令可走 RCON，`!!` 命令走 MCDR，结果回传 QQ。
- **MCDR 命令**：`!!mcqq status`、`!!mcqq send <消息>`、`!!mcqq mcdr <MCDR命令>`、`!!mcqq reload`、`!!mcqq reconnect`。
- **加入地域**：玩家加入时解析连接 IP 的地域，QQ 通知显示“来自：中国广东东莞”；本机/局域网显示“本机/局域网”，可配置关闭。
- **服务器事件**：可选转发玩家成就/挑战/目标、命名生物死亡（带中文生物名）、玩家死亡（含 PvP，翻译成中文）到 QQ。
- **可靠性**：
  - 被动回复优先，主动消息兜底（避免浪费配额）；
  - 主动消息按天记账并持久化，平台拒绝后当天自动停用；
  - 每群限速、失败重试、消息去重、队列限长；
  - WebSocket 心跳 + 断线重连 + 会话恢复（Resume）；
  - access_token 自动刷新（提前 60 秒）。
- **工程性**：纯 `requests` + `websocket-client` 实现，不锁定官方 SDK 版本；核心逻辑与 MCDR 解耦，225 个单元测试覆盖协议报文、限流、配额、去重与命令。

---

## 先读：官方群机器人的硬限制

这些是平台限制，不是插件能绕过的。**上线前请务必确认**：

| 限制              | 说明                                                                                             | 本插件的处理                                                              |
| --------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| 默认只能收到 @机器人 的消息 | 群机器人默认只推送 `GROUP_AT_MESSAGE_CREATE`；群主/管理员在群设置里开启「接收全量消息」后，才会收到 `GROUP_MESSAGE_CREATE`（群内全部消息） | 两种事件都处理；未开启时请让群成员 **@机器人** 再说话                                      |
| 主动消息需要群主授权      | 群主可关闭「主动推送」；关闭后主动消息返回 `40034105`                                                               | 捕获后当天停用该群的主动消息，只依赖被动窗口                                              |
| 主动消息有配额         | 群聊主动消息约 **1000 条/群/天**；机器人维度 60 qpm（认证）/30 qpm（未认证），单群 20 qpm                                  | 默认每群每天最多 100 条（`active_daily_limit`），默认 1 条/秒                       |
| 被动回复有窗口和次数      | 同一 `msg_id` 的有效期为 **60 分钟**，最多回复 **5 条**（机器人为该群群主/管理员时为 **50 条**）                              | 默认窗口 3540 秒、5 条；可在配置中调整（≤50）                                        |
| 群消息不允许 URL      | 含链接的消息可能被平台拒绝（`40054010`）                                                                      | 默认把 `http(s)://…` / `www.…` 替换成 `[链接]`；`bridge.allow_urls=true` 可关闭 |
| 内容审核            | 敏感内容会被拦截（`40034006`、`1100101` 等），主动消息还可能进入人工审核（`304023/304024`）                                | 记录错误并丢弃；人工审核中的消息按已受理处理，不重试                                          |
| 群事件不带群号         | 只有 `group_openid`，每个机器人、每个群唯一                                                                  | 首次 @ 时日志会打印 `group_openid`，复制进配置即可                                  |
| 消息可能重复推送        | 平台可能重复投递同一 `msg_id`                                                                            | 按消息 ID 做 10 分钟去重                                                    |
| 机器人必须已在群内       | 未加群或已被移出会返回 `40034101` / `40054003`                                                            | 记录错误；重新拉机器人进群后 `!!mcqq reconnect`                                   |

> 个人主体的机器人只能被添加到「创建者本人是群主/管理员」的群；企业主体才可以公开使用。新管理端不需要配置沙箱群，管理员账号可直接测试。

---

## 工作方式

```text
┌──────────────┐  on_user_info   ┌────────────────┐  有界队列  ┌──────────────┐  HTTPS   ┌────────────────┐
│ Minecraft 服 │ ──────────────> │     Bridge     │ ─────────> │   发送线程   │ ───────> │ api.bot.qq.com │
│ （MCDR 管理）│ <────────────── │ 格式化 / 过滤  │            │ 限速 / 重试  │          │  群消息接口    │
└──────────────┘  tellraw @a     │ 命令 / 去重    │            │ 被动 / 主动  │          └───────▲────────┘
                                 └───────▲────────┘            └──────────────┘                  │
                                         │ 事件回调                                              │ WebSocket
                                 ┌───────┴────────┐                                             │
                                 │   网关线程     │ <───────────────────────────────────────────┘
                                 └───────┬────────┘
                                         │ schedule_task + tellraw
                                         ▼
                                   游戏内聊天栏
```

- **网关线程**只读 WebSocket、解析事件、去重，然后把「发到游戏」的动作交给 `Bridge`；
- `Bridge` 通过 `server.schedule_task` 回到 MCDR 任务执行器线程执行 `tellraw`，不跨线程碰服务器接口；
- **发送线程**独立于 MCDR，负责限速、被动/主动选择、失败重试，避免网络抖动阻塞服务器 tick。

更细的设计见 [docs/design.md](https://github.com/iL6hua/McQQBot/tree/main/docs/design.md)。

---

## 安装

### 环境要求

| 组件          | 要求                                                                 |
| ----------- | ------------------------------------------------------------------ |
| MCDReforged | **>= 2.14.0**（使用 `schedule_task` 做线程切换）；针对 2.16.3 的 API 与插件元数据做过核对 |
| Python      | 3.11+（推荐；最低取决于 MCDR：2.14/2.15 支持 3.8+，2.16 要求 3.9+）                |
| 网络          | 能访问 `https://api.bot.qq.com` 与 `wss://api.bot.qq.com/websocket/`   |

### 兼容性

| 项              | 理论范围                                 | 实测 / 限制                                                                   |
| -------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| MCDReforged    | 2.14.0 ~ 2.16.x                      | **2.16.3 实测**；2.14/2.15 理论兼容；3.x 未验证                                      |
| Python         | 3.9+（MCDR 2.16 要求；2.14/2.15 支持 3.8+） | **3.12.4 实测**；3.11 理论兼容；README 徽章按 3.11+                                  |
| Minecraft Java | MCDR 能管理的 Java 版                     | **1.21.11 / 26.4.1 + Fabric 0.20.1 实测**；1.8+ 基础文本可用，1.12+ 推荐（成就与旧版悬浮字段差异） |
| 服务端类型          | Vanilla / Fabric / Paper / Spigot    | **Fabric 实测**；其他 vanilla 系理论兼容；Forge/自定义日志格式可能影响解析                        |
| 操作系统           | Windows / Linux / macOS              | **Windows 实测**；插件本身跨平台，Linux 只需用 `.venv/bin/python` 启动                    |

功能层面的版本差异：

- **聊天、QQ 命令、上下线**：不绑定 MC 版本，取决于 MCDR 能否识别该服务端的聊天/登录日志。已适配 Minecraft 26.3+ 的 `System chat: ` 日志前缀（包括 Styled Chat 等把玩家聊天输出为系统消息的模组）。
- **加入地域**：依赖原版登录行 `Name[/ip:port] logged in with entity id ...`；Fabric/Vanilla/Paper 一般一致，Forge 可能不同。
- **成就/挑战/目标**：依赖英文原版消息（1.12+）；服务端语言或模组改写过文案时可能不匹配。
- **玩家死亡/命名生物死亡**：依赖英文原版死亡消息；新版本新增的死亡动词可能需要补翻译。
- **命名生物中文名**：内置映射按 **1.21.11** 生成；其他 MC 版本的 `class_xxxx` 可能不同，未知会显示“未知生物”，可用 `notify.entity_names` 覆盖。
- **QQ 侧**：与 MC 版本无关，受官方群机器人接口、被动窗口和主动消息配额限制。

### 方式 A：使用打包好的 `.mcdr`

1. 直接下载 [dist/McQQBot-v0.2.13.mcdr](https://github.com/iL6hua/McQQBot/tree/main/dist/McQQBot-v0.2.13.mcdr)（或从 Releases 获取）；
2. 放入 MCDR 的 `plugins/` 目录；
3. 安装 Python 依赖（MCDR 不会自动 pip 安装，只会检查）：

```bash
# 用启动 MCDR 的那个 Python 解释器直接安装依赖
pip install "requests>=2.25" "websocket-client>=1.3"

# 或让 MCDR 的 PIM 读取 .mcdr 内的 requirements.txt
mcdreforged pim pipi plugins/McQQBot-v0.2.13.mcdr
```

4. 重启 MCDR 或执行 `!!MCDR reload plugin mcqqbot`。

> MCDR 加载前会按插件内的 `requirements.txt` 检查 `requests`、`websocket-client` 是否存在且版本满足；缺包会直接拒绝加载并在控制台给出原因。

### 方式 B：源码目录（推荐调试）

```bash
cd <MCDR 目录>/plugins
git clone <本仓库地址> McQQBot
cd McQQBot
python -m pip install -r requirements.txt   # 注意用 MCDR 的解释器
```

目录结构是 MCDR 的「文件夹插件」：`mcdreforged.plugin.json` + 同名的 `mcqqbot/` 包。启动 MCDR 即可加载；`!!MCDR reload plugin mcqqbot` 可热重载。

### 配置依赖镜像（可选）

如果机器在国内且 pip 直连慢：

```bash
# 安装 .mcdr 时
pip install "requests>=2.25" "websocket-client>=1.3" -i https://pypi.tuna.tsinghua.edu.cn/simple

# 源码目录
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

---

## 在 QQ 开放平台创建机器人

1. 打开 [QQ 开放平台](https://q.qq.com/) ，登录后创建机器人（选择 **群机器人** 场景）。
2. 进入「开发设置」，记下 **AppID** 与 **AppSecret**。
3. 用**群主/管理员**账号把机器人添加进目标 QQ 群（手机 QQ 最新版：群设置 → 机器人 → 添加）。
4. （可选，强烈建议）群设置 → 机器人 → 开启 **接收全量消息**：这样普通群聊会自动转发到 MC；不开启时，群成员仍可用 `#send <消息>` 手动发送。
5. （可选）群设置 → 机器人 → 开启 **主动推送**：MC → QQ 的实时转发依赖它；不开启时只有被动窗口内的消息能发出去。
6. 不需要填写回调地址、不需要内网穿透：插件使用 WebSocket 长连接。

> 机器人刚被拉进群时，插件会收到 `GROUP_ADD_ROBOT` 事件并在日志里打印该群的 `group_openid`。也可以让群成员 @一次机器人，从日志里的「收到未配置群的 QQ 消息（group_openid=…）」拿到。

---

## 配置

### 文件位置

首次启动后 MCDR 会生成：

```text
<MCDR 目录>/config/mcqqbot/config.json   # 插件配置
<MCDR 目录>/config/mcqqbot/state.json    # 主动消息每日用量（自动生成，可删）
```

修改 `config.json` 后执行 `!!mcqq reload` 生效（或 `!!MCDR reload plugin mcqqbot`）。

### 最小配置

```json
{
  "qq": {
    "appid": "你的 AppID",
    "secret": "你的 AppSecret",
    "group_openids": ["目标群的 group_openid"]
  }
}
```

其余字段省略时使用默认值；完整默认配置见 [config.example.json](https://github.com/iL6hua/McQQBot/tree/main/config.example.json)。

### 用环境变量放密钥（推荐）

配置文件里可以留空，改用环境变量，避免密钥进入版本库：

| 环境变量               | 覆盖字段                     |
| ------------------ | ------------------------ |
| `MCQQBOT_APPID`    | `qq.appid`               |
| `MCQQBOT_SECRET`   | `qq.secret`              |
| `MCQQBOT_GROUPS`   | `qq.group_openids`（逗号分隔） |
| `MCQQBOT_API_BASE` | `qq.api_base`            |

### 字段说明

#### `qq` —— 机器人接入与发送策略

| 字段                       | 类型       | 默认                       | 说明                                                                                                     |
| ------------------------ | -------- | ------------------------ | ------------------------------------------------------------------------------------------------------ |
| `appid`                  | string   | `""`                     | 开放平台 AppID（必填）                                                                                         |
| `secret`                 | string   | `""`                     | 开放平台 AppSecret（必填）                                                                                     |
| `group_openids`          | string[] | `[]`                     | 允许互通的群；为空时不转发（建议填写）                                                                                    |
| `api_base`               | string   | `https://api.bot.qq.com` | 开放接口域名，一般不用改                                                                                           |
| `proxy`                  | string   | `""`                     | HTTP(S) 代理，如 `http://127.0.0.1:7890`；只作用于 OpenAPI 请求，WebSocket 网关会读取系统 `HTTPS_PROXY`/`HTTP_PROXY` 环境变量 |
| `reply_mode`             | string   | `auto`                   | `auto`=被动优先、主动兜底；`passive`=只发被动；`active`=只发主动                                                          |
| `passive_window_seconds` | int      | `3540`                   | 被动窗口秒数，官方 3600，留 60 秒余量                                                                                |
| `passive_max_replies`    | int      | `5`                      | 同一 `msg_id` 最多回复条数；群主/管理员身份可设到 50                                                                      |
| `active_daily_limit`     | int      | `100`                    | 每群每天主动消息上限，`0`=禁止主动消息                                                                                  |
| `min_interval_seconds`   | float    | `1.0`                    | 每群两条消息的最小间隔，防频控                                                                                        |
| `max_queue_size`         | int      | `200`                    | 待发送队列上限，满了丢最旧的                                                                                         |
| `request_timeout`        | float    | `15.0`                   | HTTP / WebSocket 握手超时（秒）                                                                               |
| `reconnect_max_seconds`  | int      | `60`                     | 断线重连最大退避（秒）                                                                                            |
| `intents`                | int      | `33554432`               | 事件订阅位；`1<<25` 同时覆盖群 @ 与 C2C，一般不用改                                                                      |

#### `bridge` —— 消息格式与过滤

| 字段                     | 类型       | 默认                                | 说明                                                                               |
| ---------------------- | -------- | --------------------------------- | -------------------------------------------------------------------------------- |
| `mc_to_qq`             | bool     | `true`                            | 是否转发游戏聊天到 QQ                                                                     |
| `qq_to_mc`             | bool     | `true`                            | 是否转发 QQ 消息到游戏（全量消息自动转发；@模式用 `#send`）                                             |
| `accept_bot_messages`  | bool     | `false`                           | 是否接收其他 QQ 机器人发的消息；默认关闭避免机器人互相刷屏。开启后全量模式会自动转发 bot 消息，@模式需 `#send`；bot 的其他命令仍会被忽略  |
| `mc_chat_template`     | string   | `[{server}] <{player}> {message}` | 可用占位符：`{server}` `{player}` `{message}` `{time}` `{group}`                       |
| `qq_prefix`            | string   | `[QQ]`                            | QQ 消息在游戏内的前缀，实际显示 `[QQ] <昵称> 内容`                                                 |
| `server_name`          | string   | `Minecraft`                       | 模板里的 `{server}` 与所有服务器通知前缀                                                       |
| `max_qq_length`        | int      | `1200`                            | 单条 QQ 消息字符上限（官方未公开具体值）                                                           |
| `max_mc_length`        | int      | `256`                             | 单条 MC 消息字符上限                                                                     |
| `ignore_prefixes`      | string[] | `[]`                              | 游戏聊天以这些前缀开头时不转发                                                                  |
| `block_patterns`       | string[] | `[]`                              | 命中任一正则的游戏聊天不转发                                                                   |
| `merge_window_seconds` | float    | `0.0`                             | 把窗口内的多条游戏聊天合并成一条 QQ 消息，`0`=不合并；省配额时建议 `3`~`5`                                    |
| `allow_urls`           | bool     | `false`                           | 允许消息含链接；群接口默认拒绝 URL，关闭时替换为 `[链接]`                                                |
| `member_aliases`       | object   | `{}`                              | `openid → 显示名`，用于把群成员映射成游戏 ID 或昵称；发送者和被 @ 的成员都会使用（openid 可用 `!!mcqq members` 查看） |

#### `commands` —— 群内命令

| 字段                   | 类型       | 默认      | 说明                                                                                                               |
| -------------------- | -------- | ------- | ---------------------------------------------------------------------------------------------------------------- |
| `prefix`             | string   | `#`     | 命令前缀                                                                                                             |
| `admins`             | string[] | `[]`    | 允许执行管理命令的成员 openid（成员可在 QQ 发 `#whoami` 查询）                                                                       |
| `allow_group_admins` | bool     | `false` | 是否允许平台返回的群主/管理员（`member_role`）执行管理命令                                                                             |
| `allow_mc_command`   | bool     | `false` | 是否允许 QQ `#cmd` 在服务端控制台执行命令（**危险，默认关闭**）；支持 `命令1 / 命令2` 批量，单次最多 20 条，结果回传 QQ。游戏内 `!!mcqq cmd` 不受此开关影响，但仍需 admin 3 |
| `allow_mcdr_command` | bool     | `false` | 是否允许 `#mcdr` 执行 MCDR 命令（**危险，默认关闭**，以 MCDR owner 权限运行）                                                           |
| `server_executor`    | string   | `auto`  | 服务器命令执行方式：`auto`=RCON 可用时用 RCON，否则 stdin；`rcon`=强制 RCON；`stdin`=只走服务端 stdin                                      |
| `reply_unknown`      | bool     | `true`  | 未知命令是否回复提示                                                                                                       |
| `help_text`          | string   | `""`    | 追加到 `#help` 末尾的自定义说明                                                                                             |

> 群成员的 openid 可用 QQ 群 `#whoami`、MCDR 的 `!!mcqq members`（权限 3）或游戏内悬浮提示查看；它和 QQ 号无关，是平台按「机器人 × 用户」生成的标识。

#### `notify` —— 服务器事件推送

| 字段                    | 类型     | 默认      | 说明                                                  |
| --------------------- | ------ | ------- | --------------------------------------------------- |
| `server_startup`      | bool   | `false` | 服务器启动时推送到群（消耗主动消息）                                  |
| `server_stop`         | bool   | `false` | 服务器停止时推送                                            |
| `player_join`         | bool   | `false` | 玩家加入时推送；开启 `geo` 后附带地域                              |
| `player_left`         | bool   | `false` | 玩家离开时推送                                             |
| `advancements`        | bool   | `false` | 玩家达成进度/完成挑战/达成目标时推送                                 |
| `named_entity_deaths` | bool   | `false` | 命名生物（宠物、命名牌生物）死亡时推送                                 |
| `player_deaths`       | bool   | `false` | 玩家死亡（PvP、怪物、环境）时推送                                  |
| `entity_names`        | object | `{}`    | 覆盖内置生物中文名，键可为 `class_xxx` / `minecraft:pig` / `pig` |

> 这些通知会消耗主动消息配额，默认全部关闭。小服务器可以只开 `server_startup`。
> 
> `advancements` / `named_entity_deaths` / `player_deaths` 依赖服务器英文日志（Fabric 默认 `en_us`），格式分别为 `X has made the advancement [...]`、`Named entity ... died: ...` 和 `X was speared by Y` / `X fell from a high place` 等；这些事件可能比较频繁，开启前请确认配额。
> 
> 命名实体死亡会显示中文生物名并翻译死亡原因，例如：
> 
> ```text
> [Minecraft] 猪「小白」 被 Steve 杀死
> [Minecraft] Steve 被 Alex 用矛刺死
> ```
> 
> 生物名映射基于 Minecraft 1.21.11 的 Yarn 映射与官方 `zh_cn` 语言文件；无法识别的实体显示“未知生物”，升级版本后可用 `notify.entity_names` 补充。

#### 自定义生物名

两种方式：

1. **改配置（推荐，不用重新打包）**：在 `config/mcqqbot/config.json` 的 `notify.entity_names` 里加映射，然后 `!!mcqq reload`：

   ```json
   "notify": {
     "entity_names": {
       "class_1452": "猪",
       "minecraft:pig": "家猪",
       "class_9999": "神秘生物"
     }
   }
   ```

   键支持 `class_xxx`、`minecraft:pig`、`pig`、`PigEntity` 等写法；值会作为显示名，例如 `神秘生物「小白」 被 Steve 杀死`。

2. **改内置默认表**：编辑 [mcqqbot/entity_names.py](https://github.com/iL6hua/McQQBot/tree/main/mcqqbot/entity_names.py) 里的 `ENTITY_NAMES`，然后重新 `mcdreforged pack` 并替换 `.mcdr`。适合批量补充或升级 Minecraft 版本后重新生成。

如果你想改的是**死亡动词翻译**（`was slain by` → `被…杀死`），在 [mcqqbot/events.py](https://github.com/iL6hua/McQQBot/tree/main/mcqqbot/events.py) 的 `_VERB_NAMES` / `_ENV_NAMES` 里加词条；这部分没有配置覆盖。

#### `geo` —— 玩家加入地域

| 字段              | 类型     | 默认                                                                                     | 说明                              |
| --------------- | ------ | -------------------------------------------------------------------------------------- | ------------------------------- |
| `enabled`       | bool   | `false`                                                                                | 是否解析加入玩家的 IP 地域；只对公网 IP 请求第三方接口 |
| `api_url`       | string | `http://ip-api.com/json/{ip}?lang=zh-CN&fields=status,message,country,regionName,city` | 必须包含 `{ip}`；可换成其他兼容接口           |
| `timeout`       | float  | `3.0`                                                                                  | 查询超时秒数                          |
| `cache_seconds` | int    | `86400`                                                                                | 成功结果缓存秒数，`0` 表示不缓存              |

开启后加入通知示例：

```text
[Minecraft] Steve 加入了游戏，来自：中国广东
```

> - 本机（127.0.0.1 / ::1）显示“本机”，内网 IP 显示“局域网”，公网 IP 才查询；
> - 查询在后台线程进行，接口慢/失败不会卡服，失败显示“未知”；
> - 第三方接口会收到玩家 IP；介意隐私请设 `enabled=false`，或把 `api_url` 换成自建/可信接口；
> - 默认使用 ip-api.com（免费版 HTTP、45 次/分钟），有 24 小时缓存；如需 HTTPS 或中文以外的数据源，自行替换 `api_url`。

---

## 使用

### 游戏内

玩家正常聊天即可，默认转发格式：

```text
[Survival] <Steve> 有人一起挖矿吗
```

QQ 群发送 `#send 我来`，游戏内显示（带颜色与悬浮信息）：

```text
[QQ] <小明> 我来
```

### QQ 群内

| 操作                         | 效果                                                                        |
| -------------------------- | ------------------------------------------------------------------------- |
| `#send <消息>`               | 转发到游戏内聊天栏（@机器人 或全量消息均可）                                                   |
| `@机器人#help` / `@机器人 #help` | 执行命令（@ 后有无空格都可以）                                                          |
| 未开启「接收全量消息」时               | 命令需 @机器人 执行，如 `@机器人 #help`；普通内容用 `#send` 发送                               |
| 开启「接收全量消息」时                | 可无需 @机器人 直接执行命令；普通发言自动转发到游戏                                               |
| `#help`                    | 回复命令帮助                                                                    |
| `#status`                  | 回复机器人连接状态、队列、今日主动消息用量                                                     |
| `#whoami`                  | 回复发送者自己的 `member_openid` 与昵称                                              |
| `#cmd <命令1> / <命令2>`       | 管理员在服务端控制台执行命令（需 `commands.allow_mc_command=true`），单次最多 20 条              |
| `#mcdr <MCDR命令>`           | 管理员执行 MCDR 命令（需 `commands.allow_mcdr_command=true`），如 `#mcdr MCDR status` |

> 群消息里的 @ 会按事件 `mentions` 还原成 `@昵称`；拿不到昵称时显示 openid 尾部，`<@all>` 显示为 `@全体成员`。图片/语音/文件只会显示为 `[图片]`、`[语音]`、`[文件]`，不会真的传到游戏。

`#cmd` 批量示例（斜杠两侧要有空格）：

```text
#cmd time set day / weather clear / !!pb
```

`#cmd` 在服务端控制台执行，按前缀分流：`!!` 开头的交给 MCDR 命令系统（如 `!!pb`），其余作为服务器命令（如 `time set day`）。服务器命令在 `server_executor=auto` 时优先走 RCON，RCON 不可用则回退 stdin。每条命令可以带前导 `/`；返回结果保留服务器原始换行；一次超过 20 条会整批拒绝。

### RCON（可选，推荐）

开启后，`#cmd` / `!!mcqq cmd` 里的普通服务器命令会通过 MCDR 的 RCON 连接执行，返回结果更可靠；`!!` 命令仍走 MCDR。

`server.properties`：

```properties
enable-rcon=true
rcon.port=25575
rcon.password=换成一个强密码
```

MCDR `config.yml`：

```yaml
rcon:
  enable: true
  address: 127.0.0.1
  port: 25575
  password: 换成一个强密码
```

两边密码必须一致。RCON 只需绑定本机，不要暴露到公网。`server_executor=rcon` 时 RCON 不可用会直接报错；`auto` 会回退 stdin。

> `!!` 命令以 **MCDR owner 权限**执行；`#cmd` 只给可信管理员，避免通过它执行 `!!MCDR stop` 等 owner 命令。

`#mcdr` 走 MCDR 命令系统（不是服务器控制台）：

```text
#mcdr MCDR status
#mcdr mcqq status
```

- `!!` 前缀可写可不写，插件会自动补；
- 以 **MCDR owner 权限**执行，命令的 source 回复和插件日志（如 PB 的备份列表）都会转发回 QQ；
- 默认关闭，需 `commands.allow_mcdr_command=true`，且发送者必须在 `commands.admins` 里（或开启 `allow_group_admins`）；
- `#mcdr MCDR stop` 这类命令会直接控制 MCDR，请只给可信管理员。

### 获取 `group_openid`

`group_openid` **不是 QQ 群号**，平台也没有“群号 → openid”的查询接口，只能从机器人收到的事件里拿：

1. 先填好 `qq.appid`、`qq.secret`，`qq.group_openids` 可以先留空；启动插件后确认 `!!mcqq status` 显示 **QQ 网关：已连接**。
   （没填 AppID/Secret 时插件不会启动网关，收不到任何群事件。）
2. 在目标群里 **@机器人 发一条消息**（未配置群时只记录 `group_openid`，不会执行命令，也不会转发）；或者把机器人重新添加进群（触发 `GROUP_ADD_ROBOT`）。
3. 在 MCDR 控制台或 `logs/MCDR.log` 里搜索 `group_openid`，会看到类似：

   ```text
   [mcqqbot]: 收到未配置群的 QQ 消息（group_openid=B2C3D4E5...），已忽略；如确认要互通，请把它加入 qq.group_openids
   ```

   或：

   ```text
   [mcqqbot]: 机器人被添加到群 B2C3D4E5...
   ```

4. 把这段 `group_openid` 填进配置，执行 `!!mcqq reload`：

   ```json
   "qq": {
     "appid": "你的 AppID",
     "secret": "你的 AppSecret",
     "group_openids": ["B2C3D4E5..."]
   }
   ```

5. 再 @ 一次机器人，游戏内应该出现 `[QQ] <昵称> 内容`；`!!mcqq status` 里也能看到该群。

一个群对应一个 openid；多个群就在数组里写多个。它是平台按「机器人 × 群」生成的，换机器人或换应用后会变，以日志里实际收到的为准。

### 获取成员 openid

QQ 用户的 `member_openid` 同样只能从事件里拿，平台没有“QQ 号 → openid”的查询接口；它按「机器人 × 用户」生成，换机器人会变。

| 方式                                    | 说明                       |
| ------------------------------------- | ------------------------ |
| QQ 群 @机器人 发 `#whoami`                 | 机器人回复发送者自己的 openid 与昵称   |
| 游戏内 / MCDR 控制台 `!!mcqq members`（权限 3） | 列出插件最近记录到的 `openid → 昵称` |
| 游戏内悬停 `[QQ]` 前缀                       | 悬浮框里有发送者完整 openid        |

拿到后可以用于：

- `commands.admins`：允许执行 `#cmd` / `#mcdr` 的管理员 openid；
- `bridge.member_aliases`：把成员 openid 映射成游戏 ID / 显示名，发送者和被 @ 的成员都会使用。

> `#whoami`、`!!mcqq members` 都只对已配置的群生效；机器人离线期间的消息不会补发。被 @ 成员的 openid 会在渲染 `@昵称` 时一并记录，找不到昵称也可以从 `!!mcqq members` 里对照。

### MCDR 控制台 / 游戏内命令

| 命令                         | 权限   | 说明                                               |
| -------------------------- | ---- | ------------------------------------------------ |
| `!!mcqq`                   | 所有人  | 显示命令帮助                                           |
| `!!mcqq status`            | 所有人  | 连接状态、队列、发送统计、被动窗口与主动消息用量                         |
| `!!mcqq members`           | 权限 3 | 查看已记录的 QQ 成员 `openid → 昵称`                       |
| `!!mcqq cmd <命令1> / <命令2>` | 权限 3 | 在服务端控制台执行命令，结果回到游戏                               |
| `!!mcqq mcdr <MCDR命令>`     | 权限 3 | 以 owner 权限执行 MCDR 命令，如 `!!mcqq mcdr MCDR status` |
| `!!mcqq send <消息>`         | 权限 3 | 向所有配置群发送一条消息（受配额和限速）                             |
| `!!mcqq reload`            | 权限 3 | 重载配置并重启机器人                                       |
| `!!mcqq reconnect`         | 权限 3 | 主动断开并重连 QQ 网关                                    |

`!!mcqq cmd` 与 QQ 的 `#cmd` 类似，在服务端控制台执行命令：

```text
!!mcqq cmd time set day / !!pb
```

结果会按行回到游戏内，不显示 `返回` 前缀；`!!` 命令同样按 owner 权限执行，命令入口需要 admin 3。

`!!mcqq mcdr` 用于在游戏内/控制台执行 MCDR 命令，`!!` 前缀可省略：

```text
!!mcqq mcdr MCDR status
!!mcqq mcdr !!mcqq status
```

它以 **owner 权限**执行，和 `!!mcqq cmd` 的 `!!` 分支一致；例如 admin 执行 `!!mcqq mcdr MCDR stop` 也会成功。source 回复和插件日志（如 PB）都会回到调用者。入口仍需要 admin 3，请只给可信管理员。为避免递归，不能执行 `!!mcqq mcdr` 自身。QQ 侧的 `#mcdr` 同样是 owner 权限。

`status` 示例：

```text
McQQBot v0.2.13 | QQ 网关：已连接
互通群：1 个 | 队列：0 | 已发送 42 / 失败 1 / 丢弃 0
被动窗口：CDEFGH 剩 3 条
主动消息（CDEFGH）：12/100
```

---

## 发送策略：为什么有时消息没有到 QQ？

这是官方接口的限制 + 插件的取舍，不是 bug。发送线程按以下顺序决策：

1. **有可用被动窗口**（最近 60 分钟内有人 @机器人，且该 `msg_id` 未用满 5 条）→ 作为被动回复发送，**不消耗主动配额**；
2. 否则，如果 `reply_mode=auto` 且当天主动配额未用完、群主开启了主动推送 → 作为主动消息发送；
3. 否则丢弃，并在日志里给出原因（同一原因 60 秒内只打印一次，避免刷屏）。

相关配置：

- 想**完全不用主动消息**：`active_daily_limit: 0`，并让群成员先 @机器人（或开启全量消息），之后 60 分钟内的游戏聊天都能以被动回复发出；
- 想让游戏聊天尽量都到达：开启群主的「主动推送」，适当提高 `active_daily_limit`，并开启 `merge_window_seconds` 合并刷屏；
- 平台拒绝主动消息后（`40034100/40034105`），该群当天不再尝试主动消息，只等下一次群消息打开被动窗口——这是有意的，避免每次聊天都撞错误、触发风控。

> 被动窗口按「最新一条群消息」刷新：每次收到消息（包括 @ 和全量模式），插件都会用新的 `msg_id` 重新获得最多 5 次回复额度。

---

## 常见问题

**Q1：群里 @了机器人，游戏里没反应？**
依次检查：
1. 日志里是否有 `收到未配置群的 QQ 消息（group_openid=…）` → 把该 openid 加入 `qq.group_openids` 后 `!!mcqq reload`；
2. 机器人是否还在群里、是否被禁言；
3. `bridge.qq_to_mc` 是否为 `true`；只 @机器人 时还需要用 `#send <消息>`，全量模式则直接发言即可；
4. 该消息是否被 `commands.prefix` 当成命令（以 `#` 开头且 `reply_unknown` 开着时会回复“未知命令”）。

**Q2：游戏聊天没有转到 QQ？**
1. 看 `!!mcqq status` 的“已发送/失败/丢弃”与日志；
2. 没有被动窗口且 `active_daily_limit=0` → 正常丢弃（见上一节）；
3. 日志出现 `40034105` → 群主没有开启「主动推送」，或机器人无权限；
4. 日志出现 `40034100` → 主动消息超频控/配额；
5. 日志出现 `40054010` → 内容含 URL；保持 `allow_urls=false` 或改写消息；
6. 日志出现 `40034006/1100101` → 内容被平台审核拦截；
7. `bridge.mc_to_qq=false` 或 `ignore_prefixes`/`block_patterns` 命中。
8. 升级 Minecraft 26.3+ 后没有游戏聊天 → 使用 McQQBot 0.2.13 及以上版本，已兼容 `System chat: ` 日志前缀。

**Q3：`40034128` 是什么？**
被动回复时间或次数超限。官方限制是同一 `msg_id` 60 分钟、最多 5 条（群主/管理员 50 条）。插件会关闭该窗口并尝试主动消息（如果允许）。

**Q4：`304018` 是什么？**
机器人没有连上 WebSocket 网关。常见原因是同一 AppID 起了多个实例，或网络断开。停掉重复实例后 `!!mcqq reconnect`。

**Q5：日志里 `group_openid` 很长，能换成群号吗？**
不能。群事件只给 openid，平台没有“群号 → openid”的公开接口。把它当成群 ID 填进配置即可。

**Q6：日志出现 `4013` / `4014` 关闭码？**
事件订阅失败：`qq.intents` 里的位没有权限，或机器人类型不匹配。群聊只需 `33554432`（`1<<25`）；不要额外添加未申请权限的 intent，否则网关会直接断开。修正后 `!!mcqq reload`。

**Q7：群昵称和游戏 ID 对不上？**
平台返回的昵称可能为空或与游戏 ID 不同。用 `bridge.member_aliases` 做映射：

```json
{
  "bridge": {
    "member_aliases": {
      "ABCDEFG...": "Steve"
    }
  }
}
```

**Q8：能转发图片/语音吗？**
不能。QQ 图片必须先上传富媒体再以 `msg_type=7` 发送；本插件只做文本。QQ → 游戏方向只会显示 `[图片]` 等占位。

**Q9：能同时接多个群吗？**
`group_openids` 支持多个群，游戏聊天会广播到所有群；QQ → 游戏方向不区分来源群（悬浮信息里会显示来源群 openid）。

**Q10：会不会把机器人自己的消息再转回游戏，形成循环？**
默认不会。插件会忽略 `author.bot=true` 的消息；游戏内的 `[QQ]` 消息由 `tellraw` 显示，不会被 MCDR 当作玩家聊天。如果显式开启 `bridge.accept_bot_messages=true`，全量模式下 bot 消息会自动转发，@模式下需 `#send`；机器人发来的其他命令不会执行。

**Q11：中文乱码？**
配置文件和网络请求统一 UTF-8。MCDR 控制台若在 Windows GBK 代码页下显示乱码，可设置 `PYTHONUTF8=1` 或以 UTF-8 启动终端；不影响协议内容。

**Q12：为什么其他 QQ 机器人说话收不到？**
默认 `bridge.accept_bot_messages=false`，插件会主动忽略 `author.bot=true` 的消息，避免机器人之间互相转发放大。改成 `true` 后，全量模式下 bot 消息自动转发，@模式下需 `#send`；机器人发来的其他命令仍然不会执行。
前提是平台确实把该机器人的消息推送给了本机器人——QQ 群机器人对 bot 消息的推送并不总是开放；开启后游戏里仍然没有，就说明消息根本没到网关，而不是插件丢的。

---

## 安全

- **远程命令默认关闭**：`commands.allow_mc_command` / `commands.allow_mcdr_command` 都为 `false`；开启后只有 `commands.admins`（或 `allow_group_admins=true` 时的群主/管理员）能执行，且拒绝换行/超长命令，日志会记录执行者 openid。`#mcdr` 以 MCDR owner 权限运行，风险更高。
- **输出注入防护**：QQ 消息进入游戏前会去掉控制字符、`§` 格式符，并把 @ 占位符还原成 `@昵称`（拿不到昵称时用 openid 尾部），再按长度截断；`tellraw` 由 `json.dumps` 生成，玩家输入无法突破 JSON 字符串。
- **密钥不入库**：推荐用 `MCQQBOT_APPID` / `MCQQBOT_SECRET` 环境变量；`config.example.json` 不含真实凭据。
- **IP 隐私**：开启 `geo.enabled` 后，玩家的公网 IP 会发给 `geo.api_url` 指定的第三方接口；介意时关闭该功能或换成自建接口。
- **最小权限**：`!!mcqq status` 公开；`!!mcqq members/cmd/send/mcdr/reload/reconnect` 需要 MCDR 权限 3（admin）。其中 `!!mcqq cmd` 和 `!!mcqq mcdr` 的 `!!` 命令以 **owner 权限**执行，可以执行 `!!MCDR stop` 等 owner 命令，只给可信管理员。
- **日志脱敏**：插件不会打印 AppSecret / access_token；`group_openid` 会出现在群相关的日志中，成员 openid 仅在管理员执行 `#cmd` 的审计日志里记录。

---

## 开发

### 目录结构

```text
McQQBot/
├── mcdreforged.plugin.json     # MCDR 插件元数据（entrypoint=mcqqbot.entry）
├── requirements.txt            # 运行时依赖（MCDR 会检查）
├── requirements-dev.txt        # 开发/测试依赖
├── config.example.json         # 完整默认配置
├── LICENSE                     # GPL-3.0 全文
├── NOTICE                      # 版权与许可声明
├── mcqqbot/
│   ├── entry.py                # MCDR 事件适配、命令、生命周期
│   ├── bridge.py               # 互通核心：过滤、命令、队列、发送策略
│   ├── config.py               # 配置模型与校验
│   ├── events.py               # 成就/死亡事件解析与翻译
│   ├── geo.py                  # 玩家 IP 地域解析
│   ├── entity_names.py         # 1.21.11 实体中文名映射
│   ├── minecraft.py            # 聊天/登录行解析、tellraw 构造
│   ├── state.py                # 主动消息每日配额（JSON 持久化）
│   ├── templates.py            # 模板渲染
│   ├── text.py                 # 文本清洗/截断
│   └── qq/
│       ├── api.py              # access_token + OpenAPI（requests）
│       ├── gateway.py          # WebSocket 网关（心跳/重连/Resume）
│       ├── errors.py           # 错误码与诊断提示
│       └── models.py           # 群消息事件模型
├── tests/                      # pytest，225 个用例
└── docs/design.md              # 设计说明
```

### 运行测试

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows
# source .venv/bin/activate       # Linux/macOS
pip install -r requirements-dev.txt
pytest
ruff check mcqqbot tests
```

### 打包 `.mcdr`

```bash
python -m mcdreforged pack -i . -o dist
# 输出 dist/McQQBot-v0.2.13.mcdr（含 plugin.json、mcqqbot/、requirements.txt、LICENSE、NOTICE、README.md）
```

### 协议实现要点（给二次开发者）

- `access_token`：`POST https://api.bot.qq.com/app/getAppAccessToken`，`Authorization: QQBot <token>`；`expires_in` 文档示例为字符串，代码做了 `int()` 容错；官方建议过期前 60 秒刷新。
- 网关：`GET /gateway` → `wss://…`；首包 `op 10 Hello` 的 `heartbeat_interval` 是**毫秒**；`op 2 Identify` 的 token 必须带 `QQBot ` 前缀；群聊 intents = `1 << 25`（33554432）。
- 心跳：`op 1` 的 `d` 是最近事件的 `s`（首次 `null`），`op 11` 为 ACK；两倍间隔未 ACK 视为僵死连接。
- 断线：优先 `op 6 Resume`（`session_id` + `seq`）；`op 9` 才重新 Identify。
- 发群消息：`POST /v2/groups/{group_openid}/messages`，`msg_type=0`；被动回复带 `msg_id` + 递增 `msg_seq`（同一 `msg_id+msg_seq` 重复会失败）。
- 错误：普通接口看响应体 `err_code`（成功为 0），不要只看 HTTP 状态码；`getAppAccessToken` 失败时 HTTP 仍可能是 200，看 `code`。

---

## 已知限制 / 后续方向

- 只支持**群聊**（不支持 QQ 频道、C2C 私聊、群管理接口）。
- 只支持文本；图片/语音需要富媒体上传链路，暂未实现。
- 不支持消息撤回、表情表态、按钮/键盘交互。
- 多群场景下 QQ → 游戏不区分来源群（可在悬浮信息中查看）。
- 后续可做：按群配置不同模板、玩家 ↔ QQ 绑定、频道场景适配、官方审核接口接入。

---

## License

[GNU General Public License v3.0](https://github.com/iL6hua/McQQBot/tree/main/LICENSE)（GPL-3.0-only）

- 可以商业使用、修改和再分发；
- 分发程序或修改版时，必须提供对应的完整源代码；
- 修改/衍生作品必须继续使用 GPL-3.0；
- 必须保留版权与许可证声明（见 [NOTICE](https://github.com/iL6hua/McQQBot/tree/main/NOTICE)）；
- 不提供任何担保。

> 完整法律文本见 [LICENSE](https://github.com/iL6hua/McQQBot/tree/main/LICENSE)。

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [McQQBot-v0.2.13.mcdr](https://github.com/iL6hua/McQQBot/releases/tag/v0.2.13) | 0.2.13 | 2026/12/20 09:04:34 | 82.58KB | 5 | [Download](https://github.com/iL6hua/McQQBot/releases/download/v0.2.13/McQQBot-v0.2.13.mcdr) |
| [McQQBot-v0.2.12.mcdr](https://github.com/iL6hua/McQQBot/releases/tag/v0.2.12) | 0.2.12 | 2026/12/10 10:35:48 | 81.04KB | 4 | [Download](https://github.com/iL6hua/McQQBot/releases/download/v0.2.12/McQQBot-v0.2.12.mcdr) |
| [McQQBot-v0.2.11.mcdr](https://github.com/iL6hua/McQQBot/releases/tag/v0.2.11) | 0.2.11 | 2026/11/28 17:40:31 | 80.14KB | 5 | [Download](https://github.com/iL6hua/McQQBot/releases/download/v0.2.11/McQQBot-v0.2.11.mcdr) |
| [McQQBot-v0.2.10.mcdr](https://github.com/iL6hua/McQQBot/releases/tag/v0.2.10) | 0.2.10 | 2026/11/28 14:24:43 | 77.96KB | 5 | [Download](https://github.com/iL6hua/McQQBot/releases/download/v0.2.10/McQQBot-v0.2.10.mcdr) |
| [McQQBot-v0.2.9.mcdr](https://github.com/iL6hua/McQQBot/releases/tag/v0.2.9) | 0.2.9 | 2026/11/28 14:08:06 | 77.22KB | 4 | [Download](https://github.com/iL6hua/McQQBot/releases/download/v0.2.9/McQQBot-v0.2.9.mcdr) |
| [McQQBot-v0.2.8.mcdr](https://github.com/iL6hua/McQQBot/releases/tag/v0.2.8) | 0.2.8 | 2026/11/28 13:56:46 | 77.19KB | 4 | [Download](https://github.com/iL6hua/McQQBot/releases/download/v0.2.8/McQQBot-v0.2.8.mcdr) |
| [McQQBot-v0.2.7.mcdr](https://github.com/iL6hua/McQQBot/releases/tag/v0.2.7) | 0.2.7 | 2026/11/28 10:16:20 | 76.02KB | 5 | [Download](https://github.com/iL6hua/McQQBot/releases/download/v0.2.7/McQQBot-v0.2.7.mcdr) |
| [McQQBot-v0.2.5.mcdr](https://github.com/iL6hua/McQQBot/releases/tag/v0.2.5) | 0.2.5 | 2026/11/27 15:41:08 | 75.53KB | 5 | [Download](https://github.com/iL6hua/McQQBot/releases/download/v0.2.5/McQQBot-v0.2.5.mcdr) |

