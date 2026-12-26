**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## ban_manager

### Basic Information

- Plugin ID: `ban_manager`
- Plugin Name: BanManager
- Version: 1.0.0
  - Metadata version: 1.0.0
  - Release version: 1.0.0
- Total downloads: 8
- Authors: [chuan_yi_awa](https://space.bilibili.com/3493080913152075)
- Repository: https://github.com/wellcy666/BanManager
- Repository plugin page: https://github.com/wellcy666/BanManager/tree/main/src
- Labels: [`Management`](/labels/management/readme.md)
- Description: Player ban manager with timed bans, auto unban and ban list with hover details.

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.6.0 |

### Requirements

| Python package | Requirement |
| --- | --- |

### Introduction

# BanManager

MCDReforged 玩家封禁管理插件：支持限时封禁、到期自动解封、封禁列表悬停查看详情。

## 特性

- 限时封禁：`1y1d1h1m1s` 语法，省略时长即永久
- 到期自动解封，服务端重启后自动补偿
- 写入服务端黑名单，玩家连接被拒，**不会加载区块**
- 封禁页面显示原因与解封时间（原版 `/ban` 的 reason 会展示给被拒玩家）
- 封禁列表三列对齐，鼠标悬停看详情，OP 可直接点 `[解封]`
- 数据原子写入，文件损坏自动备份，不会丢记录

## 安装

1. 从 [Releases](https://github.com/wellcy666/BanManager/releases) 下载 `BanManager-x.y.z.mcdr`
2. 放入 MCDR 的 `plugins/` 目录
3. 重启 MCDR

要求 MCDR >= 2.6.0，无需额外 Python 依赖。

## 命令

| 命令                          | 说明           | 权限                |
| --------------------------- | ------------ | ----------------- |
| `!!ban add <玩家> <原因> [-时长]` | 封禁玩家，省略时长即永久 | `perm`（默认 3）      |
| `!!ban <玩家> <原因> [-时长]`     | 同上，简写        | 同上                |
| `!!ban remove <玩家>`         | 解除封禁         | 同上                |
| `!!ban list [页码]`           | 查看封禁列表       | `list_perm`（默认 0） |
| `!!ban help`                | 显示帮助         | 所有人               |

示例：

```
!!ban add 111 破坏机器 该罚 -1y1d1h1s
[封禁] 111 已被封禁 | 原因: 破坏机器 该罚 | 封禁时间: 1年1天1小时1秒

!!ban add Steve 恶意刷屏
[封禁] Steve 已被封禁 | 原因: 恶意刷屏 | 封禁时间: 永久
```

`!!ban list` 输出：

```
------ 封禁列表 (3) ------
|-> Alex  | 2026-12-05 20:54 | 剩余 1小时59分钟  [解封]
|-> Steve | 2026-12-05 20:54 | 永久              [解封]
|-> 111   | 2026-12-05 20:54 | 剩余 1年1天       [解封]
<<< 第1页/共1页 >>>
```

把鼠标悬停在玩家名上，可查看原因、操作者、封禁时间、封禁时长、到期时间与剩余时间。点击名字会补全 `!!ban remove <玩家>`，避免误操作。

## 时长格式

`<数字><单位>` 连续书写，单位可选 `y` `d` `h` `m` `s`，顺序随意，大小写不敏感：

| 单位  | 含义  | 换算    |
| --- | --- | ----- |
| `y` | 年   | 365 天 |
| `d` | 天   | 24 小时 |
| `h` | 小时  | 60 分钟 |
| `m` | 分钟  | 60 秒  |
| `s` | 秒   | —     |

例：`1y1d1h1s`、`2h30m`、`30d`、`1m`。上限 100 年。

## 配置

首次加载生成 `config/ban_manager/config.json`：

```json
{
    "perm": 3,
    "list_perm": 0,
    "page": 10,
    "reason": "未填写原因",
    "broadcast": {
        "add": true,
        "remove": true
    },
    "interval": 60.0,
    "ban_cmd": true
}
```

| 键                  | 说明                                   |
| ------------------ | ------------------------------------ |
| `perm`             | 执行封禁 / 解封所需 MCDR 权限等级，3 = OP         |
| `list_perm`        | 查看封禁列表所需权限等级，0 = 所有人                 |
| `page`             | 列表每页条数                               |
| `reason`           | 未填写原因时的默认原因                          |
| `broadcast.add`    | 封禁时是否全服播报                            |
| `broadcast.remove` | 解封时是否全服播报                            |
| `interval`         | 后台兜底检查间隔（秒）。进服时会即时检查，这里只负责没人进服时的到期解封 |
| `ban_cmd`          | 是否调用服务端原版 `ban` / `pardon`           |

### 关于 `ban_cmd`

| 取值         | 效果                                                       |
| ---------- | -------------------------------------------------------- |
| `true`（默认） | 写入 `banned-players.json`，玩家连接被拒，进不了世界、不加载区块；封禁页显示原因与解封时间 |
| `false`    | 不写黑名单，玩家能进服，由插件拦截并提示剩余时间                                 |

默认 `true`，因为它更严格，且不会让被 ban 玩家触发区块加载。

## 工作原理

解封时机有三条路径，互为兜底：

1. **玩家进服时即时检测**：已到期自动解封放行；封禁中则告知剩余时间后踢出
2. **后台动态等待**：按最近一条记录的到期时间唤醒，没有到期记录时按 `interval` 兜底
3. **服务端启动补偿**：覆盖关机期间到期的记录，并补发关机期间新增的封禁

数据保存在 `config/ban_manager/bans.json`，采用临时文件 + 原子替换写入；文件损坏时自动备份为 `bans.json.broken` 并重建。

## 开发

```bash
# 单元测试（不依赖 MCDR）
python tests/test_ban_manager.py
```

测试桩位于 `tests/mock_mcdreforged/`，仅用于本地回归，不会打包进插件。

## License

MIT

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [BanManager-v1.0.0.mcdr](https://github.com/wellcy666/BanManager/releases/tag/v1.0.0) | 1.0.0 | 2026/12/05 13:17:02 | 13.9KB | 8 | [Download](https://github.com/wellcy666/BanManager/releases/download/v1.0.0/BanManager-v1.0.0.mcdr) |

