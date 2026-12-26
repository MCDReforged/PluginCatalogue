[English](readme.md) | **中文**

\>\>\> [回到索引](/readme-zh_cn.md)

## player_last_rec

### 基本信息

- 插件 ID: `player_last_rec`
- 插件名: PlayerLastRec
- 版本: 1.0.1
  - 元数据版本: 1.0.1
  - 发布版本: 1.0.1
- 总下载量: 14
- 作者: [chuan_yi_awa](https://github.com/wellcy666)
- 仓库: https://github.com/wellcy666/PlayerLastRec
- 仓库插件页: https://github.com/wellcy666/PlayerLastRec/tree/main/src
- 标签: [`工具`](/labels/tool/readme-zh_cn.md), [`信息`](/labels/information/readme-zh_cn.md)
- 描述: 记录与查询玩家最近游玩时间,方便检查服务器玩家活跃度 (列表显示颜色优化版)

### 插件依赖

| 插件 ID | 依赖需求 |
| --- | --- |

### 包依赖

| Python 包 | 依赖需求 |
| --- | --- |
| [mcdreforged](https://pypi.org/project/mcdreforged) | \>=2.6.0 |

```
pip install "mcdreforged>=2.6.0"
```

### 介绍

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

### 下载

> [!IMPORTANT]
> 使用插件之前，先阅读仓库中的 README。

| 文件 | 版本 | 上传时间 (UTC) | 大小 | 下载数 | 操作 |
| --- | --- | --- | --- | --- | --- |
| [PlayerLastRec-v1.0.1.mcdr](https://github.com/wellcy666/PlayerLastRec/releases/tag/1.0.1) | 1.0.1 | 2026/12/15 13:12:13 | 9.32KB | 14 | [下载](https://github.com/wellcy666/PlayerLastRec/releases/download/1.0.1/PlayerLastRec-v1.0.1.mcdr) |

