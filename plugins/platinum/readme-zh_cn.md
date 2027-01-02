[English](readme.md) | **中文**

\>\>\> [回到索引](/readme-zh_cn.md)

## platinum

### 基本信息

- 插件 ID: `platinum`
- 插件名: Platinum
- 版本: 26.12.25
  - 元数据版本: 26.12.25
  - 发布版本: 26.12.25
- 总下载量: 17
- 作者: [云镜之端](https://www.skymirror.top)
- 仓库: https://github.com/HzSKYMirror/Platinum
- 仓库插件页: https://github.com/HzSKYMirror/Platinum/tree/main
- 标签: [`工具`](/labels/tool/readme-zh_cn.md), [`信息`](/labels/information/readme-zh_cn.md)
- 描述: 铂 — 群服互联：调用 Palladium 的 Satori API，在 Minecraft 服务器与群聊之间双向转发消息，支持过滤词、消息格式、转发前缀、多群分别监听/转发。

### 插件依赖

| 插件 ID | 依赖需求 |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.6.0 |
| [palladium](/plugins/palladium/readme-zh_cn.md) | \>=26.12.20 |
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
> 注意其群 ID 是 `group_openid`(哈希,如 `FDExxx`),**不是 QQ 群号**。
> QQ 官方群机器人通常只在被 @ 时收到消息,主动发消息也可能受平台限制, **不过你可以通过设置让机器人监听全部消息并主动发送消息**。

## 功能

- ✅ **支持 QQ 官方机器人**(platform `qq`)
- 基于 Satori 协议，通过 [Palladium（钯）](https://github.com/HzSKYMirror/Palladium) 提供的 API 收发消息
- 游戏 → 群：玩家聊天、玩家加入、玩家离开
- 群 → 游戏：群消息转发进服务器（可要求以指定前缀开头才转发）
- 过滤词：命中任一关键词的消息不转发（双向，固定忽略大小写）
- 消息格式：可自定义各方向 / 各事件的模板
- 多群：转发群（游戏→群）与监听群（群→游戏）可分别设置，各自支持多个
- 监听群可自定义群显示名（`name`），游戏内 `[群名]` 更清晰
- 默认仅当有玩家在线时才把群消息转发进游戏（依赖 `online_player_api`）
- 断线重连与 XML 自动转义由 [Palladium（钯）](https://github.com/HzSKYMirror/Palladium) 统一处理

## 开发测试致谢

本插件开发与联调所使用的 Satori 服务端由 **[linyuchen/llbot](https://github.com/linyuchen/llbot)** 提供。

## 前置依赖

在 MCDR 的插件目录安装以下插件（可在 MCDR 控制台执行 `!!MCDR plugin install <id>`）：

- [Palladium（钯）](https://github.com/HzSKYMirror/Palladium)：提供 Satori 连接与收发消息 API
- `online_player_api`：提供在线玩家查询 `get_player_list()`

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

## 默认配置

首次加载生成的 `config/platinum/config.yml` 大致如下（省略注释；`filter_words` 的具体默认值请以首次生成的配置文件为准）：

```yaml
enabled: true
debug: false

forward_game_to_group: true
forward_group_to_game: true
forward_join: true
forward_leave: true

forward_groups:
#  - "123456789"
#  - FDEE23093075EAC19160F1E8378E61CD

listen_groups:
#  - FDEE23093075EAC19160F1E8378E61CD:
#      name: "云镜之端"
#  - "987654321"

group_to_game_prefix: ""
only_when_players_online: true

filter_words:
  # 首次生成时插件会写入一组内置默认过滤词，可自行修改

format:
  game_to_group: "<{player}> {message}"
  group_to_game: "[{group}] {sender}: {message}"
  join: "🟢 {player} 加入了艾欧尼亚"
  leave: "🔴 {player} 转投了诺克萨斯"
```

## 连接参数（由 [Palladium（钯）](https://github.com/HzSKYMirror/Palladium) 提供）

v26.12.20起本插件不再直连 Satori，连接参数全部在 [Palladium（钯）](https://github.com/HzSKYMirror/Palladium) 的 `config/palladium/config.yml` 中配置详见 [Palladium（钯）](https://github.com/HzSKYMirror/Palladium) 文档。

## 群设置

- `forward_groups`：**游戏 → 群** 的转发目标，可多个
- `listen_groups`：**群 → 游戏** 的监听来源，可多个

两者可分别配置，同一个群也可以同时出现在两边。

> **QQ 官方机器人** 的群 ID 是 `group_openid`（哈希，如 `FDEExxx`），**不是 QQ 群号**。
> 获取方法1：把机器人拉进目标群后，在群里 @ 机器人发一条消息，打开 `debug: true`，从日志读取 `channel=...`，填入 `forward_groups` / `listen_groups`。

### 群名映射（可选）

不需要单独的 `group_names` 段，直接把 `name` 写在 `listen_groups` 里对应群 ID 的下一级即可；
不写 `name` 则自动向 Satori 查询真实群名并缓存：

```yaml
listen_groups:
  - FDEE23093075EAC19160F1E8378E61CD:
      name: "云镜之端"
  - "987654321"          # 不需要自定义名字时，直接写群 ID
```

注意群 ID 后面必须带冒号（`FDEE...:`）再换行缩进写 `name:`；若写成裸 `- FDEE...` 再换行 `name:`，
插件会自动补冒号修正并写回文件。

## 群 → 游戏 的前缀与在线判定

- `group_to_game_prefix`：群消息需以该前缀开头才会转发进游戏，转发时前缀会被去掉；**默认为空**（不做前缀过滤）
- `only_when_players_online`：为 `true` 时，服务器没有在线玩家就不把群消息转发进游戏

## 过滤词

- `filter_words`：命中任一关键词的消息不转发（双向）；首次生成配置时会写入一组内置默认过滤词，设为 `[]` 可清空过滤词
- 过滤**固定忽略大小写**，不提供单独开关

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

## 重载配置

修改 `config.yml` 后执行 `!!MCDR reload plugin platinum` 即可。

## 说明

- 玩家聊天由 MCDR `GeneralInfo` 解析（`info.is_player`），以 `/` ，!! 开头的命令不会被转发。
- 转发前会**固定**去除 `§` 颜色符号，昵称中的不可见控制符也会被清洗。

## 许可证

本项目基于 [AGPL-3.0](https://github.com/HzSKYMirror/Platinum/tree/main/LICENSE) 许可证开源。

### 下载

> [!IMPORTANT]
> 使用插件之前，先阅读仓库中的 README。

| 文件 | 版本 | 上传时间 (UTC) | 大小 | 下载数 | 操作 |
| --- | --- | --- | --- | --- | --- |
| [Platinum-26.12.25.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.25) | 26.12.25 | 2026/12/27 12:05:20 | 29.58KB | 3 | [下载](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.25/Platinum-26.12.25.mcdr) |
| [Platinum-26.12.21.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.21) | 26.12.21 | 2026/12/20 23:18:04 | 29.72KB | 3 | [下载](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.21/Platinum-26.12.21.mcdr) |
| [Platinum-26.12.20.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.20) | 26.12.20 | 2026/12/20 00:26:31 | 29.72KB | 3 | [下载](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.20/Platinum-26.12.20.mcdr) |
| [Platinum-26.12.19.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.19) | 26.12.19 | 2026/12/18 19:15:45 | 35.12KB | 4 | [下载](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.19/Platinum-26.12.19.mcdr) |
| [Platinum-26.12.18.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.18) | 26.12.18 | 2026/12/18 19:13:34 | 35.12KB | 4 | [下载](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.18/Platinum-26.12.18.mcdr) |

