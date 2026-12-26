**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## where2go

### Basic Information

- Plugin ID: `where2go`
- Plugin Name: Where2go
- Version: 1.1.0
  - Metadata version: 1.1.0
  - Release version: 1.1.0
- Total downloads: 2579
- Authors: [tanh_Heng](https://github.com/tanhHeng)
- Repository: https://github.com/LazyAlienServer/Where2go
- Repository plugin page: https://github.com/LazyAlienServer/Where2go/tree/main
- Labels: [`Information`](/labels/information/readme.md)
- Description: An advanced 'location' plugin including sharing waypoints, search player pos, etc.

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.16.0 |
| [minecraft_data_api](/plugins/minecraft_data_api/readme.md) | * |

### Requirements

| Python package | Requirement |
| --- | --- |

### Introduction

# Where2go

[![Release](https://img.shields.io/github/v/release/LazyAlienServer/Where2go?style=flat-square)](https://github.com/LazyAlienServer/Where2go/releases)
[![Downloads](https://img.shields.io/github/downloads/LazyAlienServer/Where2go/total?style=flat-square)](https://github.com/LazyAlienServer/Where2go/releases)
[![License](https://img.shields.io/github/license/LazyAlienServer/Where2go?style=flat-square)](https://github.com/LazyAlienServer/Where2go/tree/main/LICENSE)
[![Python](https://img.shields.io/badge/Python-%3E%3D3.10-3776AB?style=flat-square)](https://www.python.org/)
[![MCDReforged](https://img.shields.io/badge/MCDReforged-%3E%3D2.16.0-blue?style=flat-square)](https://github.com/MCDReforged/MCDReforged)

简体中文 | [English](https://github.com/LazyAlienServer/Where2go/tree/main/README_en.md)

一个功能强大的位置插件，包含共享坐标点、查询玩家位置等功能。

## 依赖

- **Python**：`Python >= 3.10`
- **MCDR**：`MCDReforged >= 2.16.0`
- **MCDR 插件**：[MinecraftDataAPI](https://github.com/Fallen-Breath/MinecraftDataAPI)

## 功能

> [!NOTE]
> README 中指令全部按照默认配置文件书写，指令前缀可通过配置文件更改。

### 共享坐标点

在 Xaero 地图或 Conflux Map 中分享坐标点后，插件会**自动识别**，点击临时坐标点后方的 `[+]` 即可添加。

插件显示的坐标点后方还有快捷添加按钮：

- `[+X]`：在 Xaero's Minimap 中打开预填好的新建坐标点界面，需要 Xaero's Minimap v24.5 及以上版本。
- `[+C]`：在 [Conflux Map](https://github.com/Conflux-Union/conflux-map) 中打开预填好的新建坐标点界面。

坐标点所在的维度既没有在 [dimension.json](#dimensionjson) 中配置，也不是 `命名空间:路径` 格式的完整维度 ID（如 `twilightforest:twilight_forest`）时，不显示这两个按钮，以免坐标点被添加到玩家当前所在的维度。

显示哪些按钮见配置项 [buttons](#buttons)，按钮样式见 [xaero](#xaero) 和 [conflux](#conflux)。

> [!IMPORTANT]
> Minecraft 1.19.1 以下的服务器，或客户端安装了 [LetMeClickAndSend](https://modrinth.com/mod/let-me-click-and-send) 模组时，才能使用 `"xaero-legacy"` 格式的 `[+X]` 按钮。
> 
> Conflux Map 的 `[+C]` 按钮不需要 LetMeClickAndSend 模组。

#### `!!wp add <x> <y> <z> <dimension> <name> [title] [color]`

添加名为 `name`，坐标为 `(x, y, z)`，位于 `dimension` 维度的坐标点。对于原版维度，`dimension` 可以为 `overworld` `the_nether` `the_end` 或分别简写为 `o` `n` `e`。其他维度见 [dimension.json](#dimensionjson)。

`title` 和 `color` 可以省略：省略时标题取名称的第一个字符，颜色随机。`color` 为 `0-9` 或 `a-f` 中的一个字符。名称或标题中有空格时，用双引号括起来，例如 `!!wp add 0 64 0 o "My Base" MB c`。

附近已有坐标点时（默认 32m 内，见配置项 [distance](#distance)），插件会进行提示，以防重复添加。确认要添加的话，点击提示中的“仍要添加”，或使用参数相同的 `!!wp forceadd`。坐标完全相同时无法添加。

#### `!!wp addhere <name>`

将玩家当前位置添加为名为 `name` 的坐标点。名称中有空格时，用双引号括起来，例如 `!!wp addhere "My Base"`。

#### `!!wp edit`

- `!!wp edit <id> name <name>`：修改坐标点名称。
- `!!wp edit <id> title <title>`：修改坐标点标题。
- `!!wp edit <id> color [color]`：修改坐标点颜色，`color` 为 `0-9` 或 `a-f` 中的一个字符。省略 `color` 时显示颜色面板，点击色块即可修改；在 `!!wp info` 中点击颜色后的 `[▦]` 也会打开颜色面板。
- `!!wp edit <id> pos <x> <y> <z> [dimension]`：修改坐标点坐标。`dimension` 可以省略，省略时维度不变。

注意：

- 新坐标不能与同一维度中其他坐标点的坐标完全相同；
- 修改后，坐标点原有的连接保持不变。

修改过的坐标点，在 `!!wp info` 中会显示最后修改者和修改时间。

#### `!!wp remove <id>`

移除坐标点。

#### `!!wp link <id> <target_id>`

建立两个坐标点之间的连接。例如连接下界传送门的两侧，或末地折跃门的两端。连接后查询坐标点时会自动显示对应维度的链接目标。

#### `!!wp unlink <id>`

解除坐标点的连接。

#### `!!wp autolink [page]`

自动为未连接的坐标点寻找合适的连接目标。

#### `!!wp list [page]`

列出所有的坐标点。`page` 为可选项，不填则默认为 `1`。

#### `!!wp search <name>`

按照坐标点名称 `name` 搜索坐标点，`name` 中可以有空格。

#### `!!wp info <id>`

查看 id 为 `id` 的坐标点详情，点击 `[✎]` 可以快捷修改坐标点信息。鼠标悬停在坐标点前的 `@` 上可以查看 id，点击 `@` 可以直接查看详情。

### 更先进的 `!!here` 与 `!!vris`

#### `!!here`

广播自身位置。若附近有坐标点（默认 100m 内，见配置项 [distance](#distance)），则同时提示“附近的坐标点”。

#### `!!vris <player>`

查询玩家 `player` 位置。若该玩家附近有坐标点，则同时提示“附近的坐标点”。

此功能用于快速辨别玩家位置，如玩家位于全物品附近。同时在部分情况下可以快速找到该玩家附近的地狱门。

### 更“智能”的查询

聊天发送 `XXX在哪` 即可快速查询坐标点 `XXX` 或玩家 `XXX` 的位置。查询玩家时，同样会提示该玩家附近的坐标点。

## 演示

![show](https://raw.githubusercontent.com/LazyAlienServer/Where2go/main/show_zh_cn.svg)

## 配置文件

### buttons

**buttons** `list`
- 坐标点后方显示的快捷添加按钮，按列表顺序显示，默认为 `["xaero", "conflux"]`。可选：
  - `"xaero"`：金色的 `[+X]`，适用于 Minecraft 1.19.1 及以上版本。
  - `"xaero-legacy"`：黄色的 `[+X]`，适用于 Minecraft 1.19 及以下版本；更高版本中，客户端需要安装 LetMeClickAndSend。
  - `"conflux"`：青色的 `[+C]`。未安装 Conflux Map 的玩家点击后，只会复制一段文本。
- 空列表 `[]` 不显示按钮；重复的值只显示一次。
- 填写了不支持的值时，MCDR 会重新生成整个配置文件，所有配置项都会恢复为默认值。
- 两种 `[+X]` 都需要 Xaero's Minimap v24.5 及以上版本。
- 只有坐标点维度的完整 ID 是合法的 `命名空间:路径` 时才会显示 `[+C]`。已配置的维度取 `prefix` 加 `dimension`，未配置的维度取它本身。
- 旧版本插件的 `xaero.click_event_format` 已移除，加载插件时会被删除，按钮恢复为默认值。推荐使用最新版本的地图模组，条件允许时优先使用 Conflux Map。

### xaero

**button** `dict`
- `"xaero"` 按钮的样式，默认为 `{"text": "[+X]", "color": "gold", "styles": []}`。

**legacy_button** `dict`
- `"xaero-legacy"` 按钮的样式，默认为 `{"text": "[+X]", "color": "yellow", "styles": []}`。

按钮样式的各项：

- `text`：按钮文本。
- `color`：Minecraft 颜色名（如 `aqua`），或 `#RRGGBB`。
- `styles`：文本样式列表，可选 `bold`、`italic`、`underlined`、`strikethrough`、`obfuscated`。

样式填写有误时，插件会加载失败。只填写其中几项时，其余项使用该按钮的默认值。

### conflux

**button** `dict`
- `"conflux"` 按钮的样式，默认为 `{"text": "[+C]", "color": "aqua", "styles": []}`，各项同上。

### command

**waypoints** `str`
- 坐标点相关指令的指令前缀。

**whereis** `str`
- 查询玩家位置的指令前缀。

**here** `str`
- 发送自身位置的指令。

**fastsearch_regex** `str`
- 快速询问的正则匹配。如果你想要支持英文，可以改成像这样：`[wW]here ((is)|(are)|(r)) (?P<name>[\w:]+)\??`

**fastsearch_prompt** `str`
- 快速询问在 MCDR 的 `!!help` 界面显示的命令帮助。

### distance

距离的单位均为格。

**nearby** `int`
- `!!here`、`!!vris` 和快速查询玩家时，显示这个距离内最近的坐标点。默认为 `100`。

**add_warning** `int`
- 添加坐标点时，这个距离内已有坐标点就提示可能重复。默认为 `32`。

### player_api

获取玩家位置等指令、识别指令回显相关。一般服务端无需更改。

### dimension.json

维度配置单独存放在 `config/where2go/dimension.json`，首次加载插件时自动生成，内置主世界、下界和末地。

插件支持自定义维度配置，直接在文件中添加一项即可，例如：

```jsonc
"7": {
    "prefix": "twilightforest:",
    "dimension": "twilight_forest",
    "alias": ["tf"],
    "color": {"title": "dark_aqua", "pos": "#55FFFF"},
    "translation": {"zh_cn": "暮色森林", "en_us": "Twilight Forest"}
}
```

其中，键为维度的整数 id。原版维度为 `0` 主世界、`-1` 下界、`1` 末地。其中 `prefix` 通常为模组 ID 等标识，`dimension` 为维度名，`prefix+dimension` 即为完整维度名。

**prefix** `str`
- 维度的命名空间前缀，默认为 `minecraft:`。

**dimension** `str`
- 维度名，坐标点按这个名字保存。不能为空，也不能与其他维度重复。

**alias** `list`
- 维度别名。`add`、`edit` 的 `dimension` 参数可以使用别名、维度名，或带前缀的维度名。

**color** `dict`
- `title` 为维度名的颜色，`pos` 为坐标的颜色。可以是 Minecraft 颜色名（如 `dark_green`），或 `#RRGGBB`。

**translation** `dict`
- 各语言下显示的维度名，如 `zh_cn`、`en_us`。

> [!WARNING]
> 文件格式有误时，插件会加载失败，请按控制台报错修改。插件不会覆盖这个文件。

## ToDo

- [x] 将主世界和地狱的两个坐标点进行关联
- [x] `!!wp add here/<player>` 快速将玩家位置添加为坐标点
- [x] `!!wp edit` 修改坐标点

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [Where2go-v1.1.0.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v1.1.0) | 1.1.0 | 2026/12/21 12:12:39 | 40.55KB | 16 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v1.1.0/Where2go-v1.1.0.mcdr) |
| [Where2go-v1.0.0.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v1.0.0) | 1.0.0 | 2026/11/28 14:44:22 | 36.05KB | 17 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v1.0.0/Where2go-v1.0.0.mcdr) |
| [Where2go-v0.6.0.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.6.0) | 0.6.0 | 2026/01/25 14:01:23 | 28.32KB | 483 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.6.0/Where2go-v0.6.0.mcdr) |
| [Where2go-v0.5.0.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.5.0) | 0.5.0 | 2026/01/01 09:44:42 | 24.36KB | 168 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.5.0/Where2go-v0.5.0.mcdr) |
| [Where2go-v0.4.2.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.4.2) | 0.4.2 | 2025/12/28 14:29:36 | 23.72KB | 110 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.4.2/Where2go-v0.4.2.mcdr) |
| [Where2go-v0.4.1.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.4.1) | 0.4.1 | 2025/07/28 03:34:26 | 23.62KB | 234 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.4.1/Where2go-v0.4.1.mcdr) |
| [Where2go-v0.4.0.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.4.0) | 0.4.0 | 2025/07/23 05:10:26 | 23.59KB | 81 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.4.0/Where2go-v0.4.0.mcdr) |
| [Where2go-v0.3.0.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.3.0) | 0.3.0 | 2025/03/19 13:55:21 | 23.42KB | 420 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.3.0/Where2go-v0.3.0.mcdr) |
| [Where2go-v0.2.5.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.2.5) | 0.2.5 | 2024/09/27 16:16:38 | 23.17KB | 412 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.2.5/Where2go-v0.2.5.mcdr) |
| [Where2go-v0.2.4.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.2.4) | 0.2.4 | 2024/09/15 11:54:46 | 23.17KB | 107 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.2.4/Where2go-v0.2.4.mcdr) |
| [Where2go-v0.2.3.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.2.3) | 0.2.3 | 2024/08/31 14:58:18 | 23.16KB | 120 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.2.3/Where2go-v0.2.3.mcdr) |
| [Where2go-v0.2.2.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.2.2) | 0.2.2 | 2024/08/03 12:59:43 | 23.17KB | 110 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.2.2/Where2go-v0.2.2.mcdr) |
| [Where2go-v0.2.1.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.2.1) | 0.2.1 | 2024/07/30 06:17:13 | 23.21KB | 75 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.2.1/Where2go-v0.2.1.mcdr) |
| [Where2go-v0.2.0.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.2.0) | 0.2.0 | 2024/07/28 10:20:13 | 23.22KB | 76 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.2.0/Where2go-v0.2.0.mcdr) |
| [Where2go-v0.1.2.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.1.2) | 0.1.2 | 2024/07/24 08:54:35 | 22.19KB | 78 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.1.2/Where2go-v0.1.2.mcdr) |
| [Where2go-v0.1.1.mcdr](https://github.com/LazyAlienServer/Where2go/releases/tag/v0.1.1) | 0.1.1 | 2024/07/23 10:11:02 | 22.19KB | 72 | [Download](https://github.com/LazyAlienServer/Where2go/releases/download/v0.1.1/Where2go-v0.1.1.mcdr) |

