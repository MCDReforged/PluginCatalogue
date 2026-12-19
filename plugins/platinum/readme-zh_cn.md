[English](readme.md) | **中文**

\>\>\> [回到索引](/readme-zh_cn.md)

## platinum

### 基本信息

- 插件 ID: `platinum`
- 插件名: Platinum
- 版本: 26.12.19
  - 元数据版本: 26.12.19
  - 发布版本: 26.12.19
- 总下载量: 6
- 作者: [云镜之端](https://www.skymirror.top)
- 仓库: https://github.com/HzSKYMirror/Platinum
- 仓库插件页: https://github.com/HzSKYMirror/Platinum/tree/main
- 标签: [`工具`](/labels/tool/readme-zh_cn.md), [`信息`](/labels/information/readme-zh_cn.md)
- 描述: 铂 — 群服互联：基于**Satori协议**，协议适配的平台众多：QQ官方机器人可用！

### 插件依赖

| 插件 ID | 依赖需求 |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.6.0 |
| [online_player_api](/plugins/online_player_api/readme-zh_cn.md) | \>=1.2.0 |

### 包依赖

| Python 包 | 依赖需求 |
| --- | --- |
| [websocket-client](https://pypi.org/project/websocket-client) | \>=1.6 |

```
pip install "websocket-client>=1.6"
```

### 介绍

# Platinum（铂）

简体中文 | [English](https://github.com/HzSKYMirror/Platinum/tree/main/README.en.md)

MCDReforged 插件：基于**Satori协议的群服互联**，协议适配的平台众多：QQ官方机器人可用！

> ✅ **支持 QQ 官方机器人**:可直接用 QQ 官方机器人(platform `qq`,如 llbot 等适配器)接入。
> 注意其群 ID 是 `group_openid`(哈希,如 `FDEE23093075EAC19160F1E8378E61CD`),**不是 QQ 群号**。
> QQ 官方群机器人通常只在被 @ 时收到消息,主动发消息也可能受平台限制。

## 功能

- ✅ **支持 QQ 官方机器人**(platform `qq`)
- 基于 Satori 协议（WebSocket `/v1/events` 收事件，HTTP `/v1/message.create` 发消息）
- 游戏 → 群：玩家聊天、玩家加入、玩家离开
- 群 → 游戏：群消息转发进服务器（可要求以指定前缀开头才转发）
- 过滤词：命中任一关键词的消息不转发（双向，固定忽略大小写）
- 消息格式：可自定义各方向 / 各事件的模板
- 多群：转发群（游戏→群）与监听群（群→游戏）可分别设置，各自支持多个
- 监听群可自定义群显示名（`name`），游戏内 `[群名]` 更清晰
- 仅当有玩家在线时才把群消息转发进游戏（依赖 `online_player_api`）
- 断线自动重连，可限制最大重连次数，避免无谓的资源消耗

## 开发测试致谢

本插件开发与联调所使用的 Satori 服务端由 **[linyuchen/llbot](https://github.com/linyuchen/llbot)** 提供。

## 前置依赖

在 MCDR 的插件目录安装以下插件（可在 MCDR 控制台执行 `!!MCDR plugin install <id>`）：

- `online_player_api`：提供在线玩家查询 `get_player_list()`

另需 Python 依赖：

```bash
pip install websocket-client
```

> `requests` 由 MCDReforged 自带，无需单独安装。

## 安装 / 更新

**优先使用 MCDR 命令**（会自动从 MCDR 插件库拉取，装好即生效）：

```bash
# 安装
!!MCDR plugin install platinum
# 更新到最新版本
!!MCDR plugin install -U platinum
```

> 也可以手动下载 `Platinum-<version>.mcdr` 放到 MCDR 的 `plugins/` 目录，再执行 `!!MCDR reload plugin`。

首次加载会在 `config/platinum/config.yml` 生成带注释的默认配置；更新到最新版用 `!!MCDR plugin install -U platinum`，配置会保留。

## 连接参数（Satori）

| 字段                                                       | 说明                                                                                             |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `satori.host` / `satori.port`                            | Satori 服务端地址，默认 `127.0.0.1:5600`                                                               |
| `satori.token`                                           | 访问令牌（`Authorization: Bearer <token>`），明文写在 `config.yml`；默认留空，留空则回退环境变量 `PLATINUM_SATORI_TOKEN` |
| `satori.platform`                                        | 机器人所在平台（如 `qq`），留空则自动取 READY 返回的第一个登录                                                          |
| `satori.self_id`                                         | 机器人自身 ID，留空同上                                                                                  |
| `satori.secure`                                          | 是否使用 `https / wss`                                                                             |
| `satori.reconnect_min_seconds` / `reconnect_max_seconds` | 重连退避（秒），指数退避的下限 / 上限                                                                           |
| `satori.max_reconnect_times`                             | 最大**连续**重连次数，默认 `10`；超过后停止重连，需重启插件才会再尝试（`<=0` 表示无限）                                            |

`token` 默认为空，请明文填入 `config.yml` 或设置环境变量 `PLATINUM_SATORI_TOKEN`；为空时插件不会发起连接。
`platform` / `self_id` 可留空，插件会自动使用服务端 READY 返回的第一个登录账号。
重连计数只在「连续多次连不上、从未成功建立会话」时累加；一旦成功连上过，计数会清零重新计。

## 群设置

- `forward_groups`：**游戏 → 群** 的转发目标，可多个
- `listen_groups`：**群 → 游戏** 的监听来源，可多个

两者可分别配置，同一个群也可以同时出现在两边。

> **QQ 官方机器人** 的群 ID 是 `group_openid`（哈希，如 `FDEE23093075EAC19160F1E8378E61CD`），**不是 QQ 群号**。
> 获取方法：把机器人拉进目标群后，在群里 @ 机器人发一条消息，打开 `debug: true`，从日志读取 `channel=...`，填入 `forward_groups` / `listen_groups`。

### 群名映射（可选）

不需要单独的 `group_names` 段，直接把 `name` 写在 `listen_groups` 里对应群 ID 的下一级即可；
不写 `name` 则自动向 Satori 查询真实群名并缓存：

```yaml
listen_groups:
  - FDEE23093075EAC19160F1E8378E61CD:
      name: "云镜之端"
  - "987654321"          # 不需要自定义名字时，直接写群 ID
```

也兼容内联映射 `- "FDEE...": "云镜之端"`、显式字段 `- {id: "FDEE...", name: "云镜之端"}` 与裸群 ID。
注意群 ID 后面必须带冒号（`FDEE...:`）再换行缩进写 `name:`；若写成裸 `- FDEE...` 再换行 `name:`，
插件会自动补冒号修正并写回文件。

## 群 → 游戏 的前缀与在线判定

- `group_to_game_prefix`：群消息需以该前缀开头才会转发进游戏，转发时前缀会被去掉；**默认为空**（不做前缀过滤）
- `only_when_players_online`：为 `true` 时，服务器没有在线玩家就不把群消息转发进游戏

## 过滤词与调试

- `filter_words`：命中任一关键词的消息不转发（双向），默认包含 `fuck`、`操`、`shit`、`台湾`
- 过滤**固定忽略大小写**，不提供单独开关
- `debug`：位于配置最上方（`enabled` 之下），为 `true` 时打印收到的每条群消息的 channel/guild/发送者，便于确认群 openid

## 消息格式

在 `format` 下自定义，可用占位符：

| 占位符         | 含义    |
| ----------- | ----- |
| `{player}`  | 玩家名   |
| `{message}` | 消息内容  |
| `{sender}`  | 群昵称   |
| `{group}`   | 群号或群名 |

默认：

```yaml
format:
  game_to_group: "<{player}> {message}"
  group_to_game: "[{group}] {sender}: {message}"
  join: "🟢 {player} 加入了艾欧尼亚"
  leave: "🔴 {player} 转投了诺克萨斯"
```

> Satori 的消息 `content` 是 XML 片段，`<` `>` `&` 会被当作标签解析。插件发送前会**自动转义**再发出，
> 所以 `game_to_group: "<{player}> {message}"` 在群里能正常显示为 `<玩家名> 消息`，不会被吞掉。

## 重载配置

修改 `config.yml` 后执行 `!!MCDR reload plugin platinum` 即可（本插件不注册游戏内命令）。

## 说明

- 玩家聊天由 MCDR `GeneralInfo` 解析（`info.is_player`），以 `/` 开头的命令不会被转发。
- 转发前会**固定**去除 `§` 颜色符号（不可配置），昵称中的不可见控制符也会被清洗。
- 群消息发进游戏使用服务器全体广播（`say`）。

## 许可证

本项目基于 [AGPL-3.0](https://github.com/HzSKYMirror/Platinum/tree/main/LICENSE) 许可证开源。

### 下载

> [!IMPORTANT]
> 使用插件之前，先阅读仓库中的 README。

| 文件 | 版本 | 上传时间 (UTC) | 大小 | 下载数 | 操作 |
| --- | --- | --- | --- | --- | --- |
| [Platinum-26.12.19.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.19) | 26.12.19 | 2026/12/18 19:15:45 | 35.12KB | 3 | [下载](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.19/Platinum-26.12.19.mcdr) |
| [Platinum-26.12.18.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.18) | 26.12.18 | 2026/12/18 19:13:34 | 35.12KB | 3 | [下载](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.18/Platinum-26.12.18.mcdr) |

