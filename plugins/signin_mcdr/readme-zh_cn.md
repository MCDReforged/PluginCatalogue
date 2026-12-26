[English](readme.md) | **中文**

\>\>\> [回到索引](/readme-zh_cn.md)

## signin_mcdr

### 基本信息

- 插件 ID: `signin_mcdr`
- 插件名: SignIn-mcdr
- 版本: 1.0.0
  - 元数据版本: 1.0.0
  - 发布版本: 1.0.0
- 总下载量: 5
- 作者: [che1s](https://github.com/che11111)
- 仓库: https://github.com/che11111/SignIn-mcdr
- 仓库插件页: https://github.com/che11111/SignIn-mcdr/tree/main
- 标签: [`工具`](/labels/tool/readme-zh_cn.md), [`信息`](/labels/information/readme-zh_cn.md)
- 描述: 支持连续签到、补签、排行和分段奖励的 MCDR 签到插件

### 插件依赖

| 插件 ID | 依赖需求 |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.16.0 \<3.0.0 |

### 包依赖

| Python 包 | 依赖需求 |
| --- | --- |

### 介绍

# SignIn-mcdr

一个原生 MCDReforged 签到插件，参考 LiteSignIn 的核心签到体验实现，使用 MCDR 的玩家事件和命令系统工作。

## 使用展示

<table>
  <tr>
    <td align="center" valign="top">
      <img src="https://raw.githubusercontent.com/che11111/SignIn-mcdr/main/img/1.png" alt="中文签到界面" width="480">
    </td>
    <td align="center" valign="top">
      <img src="https://raw.githubusercontent.com/che11111/SignIn-mcdr/main/img/2.png" alt="英文签到界面" width="480">
    </td>
  </tr>
</table>

## 功能

- 每日签到，同一玩家同一日期只能记录一次。
- 连续签到、累计签到、当月签到和今日排名。
- 月历式历史记录。
- 补签卡、日期范围校验和原子扣卡。
- 连续签到里程碑奖励，可执行任意服务端命令。
- 进服签到提醒，可选自动签到。

## 环境

- MCDReforged `2.16.x`
- Python `3.9+`
- 支持 MCDR 管理的 Vanilla、Paper、Fabric 等服务端

## 安装

把构建出的 `SignIn-mcdr-1.0.0.mcdr` 放入 MCDR 的 `plugins/` 目录，然后重启 MCDR 或在控制台执行：

```text
!!MCDR reload plugin
```

首次加载会创建：

```text
config/signin_mcdr/config.yml
config/signin_mcdr/rewards.yml
config/signin_mcdr/signin.sqlite3
```

其中 `rewards.yml` 专门用于编辑签到奖励。

## 语言

插件内置完整的简体中文和英文界面，包括帮助、签到提示、错误信息、统计页面、历史记录和奖励消息。

语言由 MCDR 的玩家偏好控制。玩家可以使用：

```text
!!MCDR preference language set zh_cn
!!MCDR preference language set en_us
```

切换简体中文或英文。游戏内消息会自动按命令来源玩家的偏好语言显示，不会因为服务器默认语言而固定。控制台消息使用 MCDR 控制台偏好语言。

## 命令

| 命令                            | 说明             |
| ----------------------------- | -------------- |
| `!!签到` / `!!signin`           | 今日签到           |
| `!!签到 info [玩家]`              | 查看签到统计         |
| `!!签到 history [YYYY-MM]`      | 查看指定月份记录       |
| `!!签到 rank`                   | 查看累计签到排行       |
| `!!签到 cards`                  | 查看补签卡          |
| `!!签到 retroactive YYYY-MM-DD` | 补签指定日期         |
| `!!签到 givecard <玩家> <数量>`     | 增减补签卡，需要权限等级 3 |
| `!!签到 reload`                 | 重载配置，需要权限等级 3  |

## 奖励配置

奖励位于插件数据目录的 `rewards.yml`。修改后执行 `!!signin reload` 即可生效，无需重启服务器。

默认奖励消息使用翻译键，例如 `i18n:signin_mcdr.reward.normal`，因此会随玩家语言自动切换。也可以在 `rewards.yml` 中直接填写自定义的单一语言文本。

当前默认规则：

- 普通签到：钻石 1、金锭 3、铁锭 6、100 点经验。
- 补签成功：普通奖励，再额外获得钻石 1、金锭 3、铁锭 6，合计钻石 2、金锭 6、铁锭 12。
- 连续 3 天：用钻石 1、金锭 3、铁锭 6 替换普通奖励。
- 每连续 3 天：额外获得金苹果。
- 连续 7 天：普通奖励之外，额外获得钻石剑和金苹果。
- 每连续 10 天：额外增加 1 张补签卡。
- 周日：额外获得金苹果。
- 当日第一名：额外获得钻石 1、金锭 3、铁锭 6。

经验值使用 Minecraft 经验点，不表示等级。默认值为 100 点，可在 `rewards.yml` 的 `normal.experience` 中修改。

可用占位符：

```text
{prefix} {player} {streak} {total} {month} {rank} {cards} {date}
```

物品格式示例：

```yaml
normal:
  items:
    - "diamond:1-3"
    - "gold_ingot:3"
  commands:
    - "server:say 玩家 {player} 完成签到"
```

`server:` 表示通过 MCDR 控制台执行命令。`override_default: true` 会覆盖普通签到奖励。自定义物品可在 `rewards.yml` 的 `custom_items` 中配置发奖命令。

### 下载

> [!IMPORTANT]
> 使用插件之前，先阅读仓库中的 README。

| 文件 | 版本 | 上传时间 (UTC) | 大小 | 下载数 | 操作 |
| --- | --- | --- | --- | --- | --- |
| [SignIn-mcdr-1.0.0.mcdr](https://github.com/che11111/SignIn-mcdr/releases/tag/v1.0.0) | 1.0.0 | 2026/11/16 14:06:19 | 16.22KB | 5 | [下载](https://github.com/che11111/SignIn-mcdr/releases/download/v1.0.0/SignIn-mcdr-1.0.0.mcdr) |

