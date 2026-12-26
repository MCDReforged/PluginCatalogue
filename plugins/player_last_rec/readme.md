**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## player_last_rec

### Basic Information

- Plugin ID: `player_last_rec`
- Plugin Name: PlayerLastRec
- Version: 1.0.1
  - Metadata version: 1.0.1
  - Release version: 1.0.1
- Total downloads: 14
- Authors: [chuan_yi_awa](https://github.com/wellcy666)
- Repository: https://github.com/wellcy666/PlayerLastRec
- Repository plugin page: https://github.com/wellcy666/PlayerLastRec/tree/main/src
- Labels: [`Tool`](/labels/tool/readme.md), [`Information`](/labels/information/readme.md)
- Description: Record player lastime left the server

### Dependencies

| Plugin ID | Requirement |
| --- | --- |

### Requirements

| Python package | Requirement |
| --- | --- |
| [mcdreforged](https://pypi.org/project/mcdreforged) | \>=2.6.0 |

```
pip install "mcdreforged>=2.6.0"
```

### Introduction

# PlayerLastRec

MCDReforged 玩家活跃度插件：记录每位玩家最近一次下线时间与累计在线时长，一条 `!!plr` 看清服务器里谁还活着、谁在潜水。

## 特性

- 在线玩家绿色置顶，实时显示本次在线与累计时长
- 离线玩家灰色，按最后游玩时间由近到远排列
- 鼠标悬停玩家名：本次上线、最后下线（精确到分钟）、本次在线、累计在线
- 默认只显示白名单玩家，机器人昵称可用正则忽略
- 从旧版 PlayerLastPlay 1.3.x 升级时自动迁移配置与游玩数据
- 无硬性依赖，不装 online_player_api 也能用

## 安装

1. 从 [Releases](https://github.com/wellcy666/PlayerLastRec/releases) 下载 `PlayerLastRec-x.y.z.mcdr`
2. 放入 MCDR 的 `plugins/` 目录
3. 重启 MCDR

要求 MCDR >= 2.6.0，无需额外 Python 依赖。

## 命令

| 命令                     | 说明        | 权限      |
| ---------------------- | --------- | ------- |
| `!!plr` / `!!plr help` | 显示帮助      | 所有人     |
| `!!plr list [页码]`      | 玩家列表，在线置顶 | 所有人     |
| `!!plr get <玩家>`       | 查询指定玩家    | 所有人     |
| `!!plr clean <玩家>`     | 清除某玩家的记录  | OP（3 级） |
| `!!plr reset <玩家>`     | 清零累计在线时长  | OP（3 级） |

`!!plr list` 输出：

```
------ 玩家列表 ------
|-> Steve     | 在线 1h 23m | 累计 13h 53m
|-> Alex      | 最后 昨天 | 累计 5h 20m
|-> Herobrine | 最后 23 天前 | 累计 1m
<<<第1页/共1页>>>
```

把鼠标悬停在玩家名上，可查看本次上线时间、最后下线时间、本次在线时长与累计在线时长。

## 配置

首次加载生成 `config/player_last_rec/config.json`：

```json
{
    "active": 7,
    "normal": 14,
    "inactive": 21,
    "reverse": true,
    "pageSize": 10,
    "ignorePlayerRegexes": [
        "^bot_.*$",
        "^Bot_.*$"
    ],
    "only_whitelist_player": true,
    "whitelist_only_migrated": true
}
```

| 键                         | 说明                      |
| ------------------------- | ----------------------- |
| `active`                  | 多少天没上线算"还活跃"            |
| `normal`                  | 多少天没上线算"一般活跃"           |
| `inactive`                | 超过多少天算"潜水"              |
| `reverse`                 | 列表是否由近到远排序              |
| `pageSize`                | 列表每页条数                  |
| `ignorePlayerRegexes`     | 忽略的玩家名正则，常用于过滤机器人       |
| `only_whitelist_player`   | `true` 时列表只显示白名单玩家，默认开启 |
| `whitelist_only_migrated` | 配置迁移标记，勿手动修改            |

游玩数据保存在 `config/player_last_rec/data.json`，记录每位玩家的最后下线时间、本次上线时间与累计在线时长。

## 从 PlayerLastPlay 升级

本插件由 PlayerLastPlay 1.3.x 重铸。首次加载时会自动把旧目录 `config/player_last_play/` 下的 `config.json` 与 `data.json` 复制到 `config/player_last_rec/`，游玩记录不丢；旧数据只精确到日期，玩家下次下线后自动升级为精确到分钟。

## License

GPL-3.0。本插件基于 [PlayerLastPlay](https://github.com/Aimerny/MCDRPlugins/tree/main/src/player_last_play)（GPL-3.0）修改，沿用同一许可证。

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [PlayerLastRec-v1.0.1.mcdr](https://github.com/wellcy666/PlayerLastRec/releases/tag/1.0.1) | 1.0.1 | 2026/12/15 13:12:13 | 9.32KB | 14 | [Download](https://github.com/wellcy666/PlayerLastRec/releases/download/1.0.1/PlayerLastRec-v1.0.1.mcdr) |

