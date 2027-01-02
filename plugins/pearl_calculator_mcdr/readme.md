**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## pearl_calculator_mcdr

### Basic Information

- Plugin ID: `pearl_calculator_mcdr`
- Plugin Name: PearlCalculator_MCDR
- Version: 1.3.3
  - Metadata version: 1.3.3
  - Release version: 1.3.3
- Total downloads: 30
- Authors: [DiTang_CN](https://github.com/DiTangCN)
- Repository: https://github.com/DiTangCN/PearlCalculator_MCDR
- Repository plugin page: https://github.com/DiTangCN/PearlCalculator_MCDR/tree/main/src
- Labels: [`Tool`](/labels/tool/readme.md)
- Description: In-game pearl cannon solver: compute trajectories from a cannon's config, list feasible TNT setups, and output the ROM bit string for the cannon you picked

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.0.0 |

### Requirements

| Python package | Requirement |
| --- | --- |

### Introduction

# PearlCalculator_MCDR

在 Minecraft 游戏内解算珍珠炮的配置：按炮的原始配置计算弹道和红、蓝 TNT 数量，再把结果写成**可以直接照着摆的 ROM 位串**。手动输入和插件输出的方向统一使用英文全称 `North` / `South` / `East` / `West`。本项目是 [PearlCalculatorRS](https://github.com/addre98/PearlCalculatorRS)（MIT，[在线版](https://pcrs.lolicon.best/)）的 MCDR 纯 Python 移植，并额外实现了弱加载炮的实物 ROM 标定与输出。

## 先认炮种：本插件支持什么

| 炮种                                  | 工作方式                                                               | 本插件当前支持                                                                                    |
| ----------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| **强加载炮（强炮）**，对应 RS 的 `Standard`     | 在强加载区块中工作；加速珍珠的 TNT 只复制一次，用常规红蓝组加速并靠打角器改变朝向                        | **弹道解算 + ROM 输出**。支持传统有序对称布局、内嵌 Bit 模板的通用配置，以及显式 `rom`                                     |
| **弱加载炮（弱炮）**，对应 RS 的 `Accumulation` | 利用弱加载区块的实体特性积攒加速，TNT 数量通常远大于强炮；用二进制倍率的复制/蓄力放大单次发射的当量，再用零散 TNT 补偿精度 | **弹道解算 + 经实物标定的 ROM 输出**。`!!pc calc` 可用；只有炮定义写明了 `weak_rom` 才能出实物位串，原版 RS 导出配置不会自动变成实物 ROM |
| **三维矢量炮**                           | 由多门炮、各自的方向和速度矢量组合打击空中目标，是独立于强炮、弱炮的第三类珍珠炮                           | **暂不支持**。目前不能解算三维矢量炮，也不能生成它的 ROM；不要用强炮或弱炮的配置代替                                             |

> **注意**：`Standard` / `Accumulation` 是 PearlCalculatorRS 配置里的原始字段名，在本文里分别对应强加载炮（强炮）/ 弱加载炮（弱炮）。弱加载的弹道仍沿用上游的一次叠加自由飞行模型，不模拟逐 tick 的弱加载复制物理；倍率与实物柱序见[技术手册](https://github.com/DiTangCN/PearlCalculator_MCDR/tree/main/src/../docs/TECHNICAL_MANUAL.md)。

## 1. 安装

- 服务器需要 MCDReforged（依赖 `mcdreforged>=2.0.0`），不需要另装 Python 库、Node 或 WASM。
- 把构建好的 `dist/pearl_calculator_mcdr-1.3.3.mcdr` 放进 MCDR 的 `plugins/`，重启服务器，或执行 `!!MCDR reload plugin`（游戏内重载炮配置用 `!!pc reload`）。
- 从旧版本升级时，请先停用或替换 `plugins/` 里旧的 `pearl_calculator_mcdr-*.mcdr`，避免同时保留多个版本。插件数据目录是 `config/pearl_calculator_mcdr/`；从 1.0.x 的 `pearl_cannon` 升级会自动复制一次旧炮配置。

> 当前正式版本是 **1.3.3**。用户已把本包放到服务端测试，反馈没有出错；可以在 [Releases](https://github.com/DiTangCN/PearlCalculator_MCDR/releases) 下载附件 `pearl_calculator_mcdr-1.3.3.mcdr`，或按下方步骤从源码打包。

## 2. 开箱即用：先放炮配置

把炮配置放进 `config/pearl_calculator_mcdr/cannons/`，然后在游戏里执行 `!!pc reload`、`!!pc list`。所有配置都是 UTF-8 JSON；原始 RS 导出配置通常可以直接使用。

### 2.1 仓库自带的两个完整例子

| 你想试的炮                  | 要复制的文件（都在 `examples/`）                                                             | 放好后能做到什么                                            |
| ---------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------- |
| 强加载炮 `Magnolia-640FTL` | `Magnolia-640FTL.json`（原始 RS 配置）和 `Magnolia-640FTL.cannon.json`（炮定义）               | 可直接 `calc`，也可 `pick` 出 24 位 ROM                     |
| 弱加载炮 `360FTL-ELEVATE`  | `360FTL-ELEVATE.json`（原始 RS 配置）和 `360FTL-ELEVATE.cannon.json`（带显式 `weak_rom` 的炮定义） | 可直接 `calc`，也可 `pick` / `rom` 出 23 柱、上下两层共 46 位的实物位串 |

两个文件必须放在同一个 `cannons/` 目录；炮定义里的 `"calculator"` 指向原始配置文件名。也可以给它们改名，但两者要同步改。

- `Magnolia-640FTL` 的示例含短别名 `magnolia`、`mag`；`360FTL-ELEVATE` 的示例含 `360`、`elevate`。炮名和别名都不区分大小写。
- `Magnolia-640FTL` 原炮作者 **Sylph_茜尔芙**，参考 B 站视频 [https://www.bilibili.com/video/BV1i58b6nEBH](https://www.bilibili.com/video/BV1i58b6nEBH)。
- `360FTL-ELEVATE` 示例给 `weak_rom` 标注了作者署名与参考视频：原炮作者 **Sea_Of_StarS丶**，参考 B 站视频 [https://www.bilibili.com/video/BV1H4Fcz9EiT](https://www.bilibili.com/video/BV1H4Fcz9EiT)。署名也写在炮定义的 `note` 中，`!!pc info 360FTL-ELEVATE` 会显示。这个示例是照实物蓝图告示牌整理的，红蓝层与方向编码仍建议在服务器实测一次。

### 2.2 其他炮怎么放

| 手里的文件                                                                                | 放置方式                                                       | 结果                                                                    |
| ------------------------------------------------------------------------------------ | ---------------------------------------------------------- | --------------------------------------------------------------------- |
| 较新 RS 导出的**强加载炮**纯配置，带内嵌 Bit 模板（`SideMode`、`RedValues`、`DirectionMasks`），实物是有序对称 ROM | 直接放 `炮名.json`                                              | 不必另写炮定义；炮名取文件名。见[内嵌模板推导](#43-强加载炮的有序对称模板自动推导)                         |
| **强加载炮**原始配置，模板不符/无序/红蓝交错，或只给了分享码解出的旧配置                                              | 写一个 `炮名.cannon.json`，用 `calculator` 指向它，并在 `rom` 里按实物顺序写挡位 | 解算 + 该炮自己的 ROM                                                        |
| **弱加载炮**原始配置，如 `360FTL-ELEVATE.json`、`Lavandula-320FTL.json`，无论是否带倍率模板               | 可以直接放纯配置；或写炮定义仅指向它                                         | 可以 `!!pc calc`。**没有 `weak_rom` 时不会生成 ROM**，`list` 显示 `仅计算·未配置弱加载 ROM` |
| **弱加载炮**需要游戏内出 ROM                                                                   | 写炮定义，并在项目自有的 `weak_rom` 中逐列标明实物柱序、上下层、方向和倍率                | 解算 + 实物 ROM；详见[弱加载炮的显式标定](#42-弱加载炮的显式标定weak_rom)                      |

为什么弱加载不能直接从 RS 模板推？RS 的 `RedValues` / `MultiplierValues` 描述的是计算器里的位权模板，`DirectionMasks` 只映射一对两位方向；而实物弱加载炮通常是每柱上下一红一蓝各一位，方向由红、蓝各两位**联合查表**，柱序和方向表还因炮而异。因此插件只按蓝图或接线人工确认后的 `weak_rom` 出位串，不内置某一门炮、不按配置数值猜。原始 `Lavandula-320FTL.json` 没有模板，也可解算但需另写 `weak_rom` 才能出 ROM。

## 3. 玩家用法：解算或手算，出 ROM 照摆

输入 `!!pc` 或 `!!pc help` 会显示一页欢迎与帮助：首行是【珍珠炮计算器】和一句简介，下面每条指令与说明在同一行，共 9 行，不用按 `t` 打开聊天栏也能读完。

| 指令                          | 作用                                   |
| --------------------------- | ------------------------------------ |
| `!!pc calc <炮> <x> <z>`     | 计算到目标的方案，只算地面落点（不设拦截高度）              |
| `!!pc calc <炮> <x> <y> <z>` | 计算到目标的方案，算在 y 截面拦截（推荐，与网页版勾选 y 截面一致） |
| `!!pc pick <序号>`            | 从当前玩家的上一次 `calc` 方案里选一条，出 ROM        |
| `!!pc rom <炮> <红> <蓝> <方向>` | **已知红蓝数量时直接出 ROM 摆放方式**，不重新算弹道；方向必填  |
| `!!pc list`                 | 看已加载的炮；弱加载会标出是否已标定 ROM               |
| `!!pc info <炮>`             | 看这门炮的坐标、模式、ROM 来源、柱序/挡位/方向表          |
| `!!pc reload`               | 重载炮配置，默认需要管理员权限                      |

坐标支持负数、小数和逗号分隔；手动 `rom` 的方向必须明确写英文全称 `North` / `South` / `East` / `West`（不区分大小写，可带首尾空格），不支持汉字方向、拼音或 `N` 等缩写。**省略方向会直接报红字错误，不会再按炮的默认角自动补一个方向位。** `calc` / `pick` 的方向来自候选解算，无需手动输入；插件显示的方位也统一为英文全称。

### 3.1 有明确目标：`calc` → `pick`

```text
> !!pc calc magnolia 1000 128 -1000
[珍珠炮] Magnolia-640FTL → (1000, 128, -1000)  [y=128 截面]
1. East  蓝 21 红 0  偏差 35.49 格  t=127  [选择]
2. North  蓝 21 红 0  偏差 35.49 格  t=127  [选择]
3. East  蓝 20 红 0  偏差 41.85 格  t=127  [选择]
4. North  蓝 20 红 0  偏差 41.85 格  t=127  [选择]
共 4 条方案，偏差由小到大。

> !!pc pick 1
[珍珠炮] Magnolia-640FTL  方案 1/4  East  蓝 21  红 0
蓝组 21 = 20+1
  01000100000   (320, 1, 10, 640, 2, 20, 3, 4, 40, 80, 160)
打角器 10 → East   (10→East)
红组 0 = 0
  00000000000   (160, 80, 40, 4, 3, 20, 2, 640, 10, 1, 320)
ROM 01000100000 10 00000000000  (24 位)
```

- `calc` 计算珍珠炮到目标地点的可行配置，列出所有可行候选，按偏差从小到大排列；偏差是弹着点与目标在对应截面上的距离。列表显示条数由配置 `max_results_shown` 控制（默认 6），`pick` 可选全部候选序号。
- `pick` 只针对自己的上一次解算结果；超过 30 分钟或重新 `calc` 会更换会话。游戏里点击 `[选择]` 等价于 `!!pc pick <序号>`。
- 强炮输出按该炮定义的 ROM 顺序分段：红/蓝组等式里是实际选中的 TNT 挡位，下面是到实物开关的位串，打角器两位映射成方向。鼠标悬停位串可看每位权重，点击 ROM 那一行会把整串放进聊天栏便于复制。
- Magnolia 的红蓝组朝向在当前模型中落点相同，所以同一种红蓝搭配会出现 `East` 和 `North` 两条，区别只在打角器两位。

### 3.2 红蓝数量已知：直接 `!!pc rom` 或手算

ROM 解算本身不复杂，**不需要先知道目标坐标**。如果已经根据炮表、经验或网页版知道要多少红 TNT、蓝 TNT 和朝哪打，直接：

```text
!!pc rom <炮名> <红 TNT 总当量> <蓝 TNT 总当量> <方向>
!!pc rom magnolia 0 21 East
!!pc rom 360 99999 0 East
```

- 这一步只把给定整数编码成该炮的位串，不验证该数量是否真能打到某个目标。想验证目标请用 `calc`。
- 强炮就是在其挡位表中给红、蓝各选一个子集，和为各自的 TNT 数；再查打角器的两位。也可以直接手算子集，再用 `!!pc rom` 核对或生成。
- 弱炮先选粗倍率位、再用标准位补余数。以 **360 示例** 为例，`Multiplier=1360`，倍率柱的每档贡献是档位权 × 1360：
  - 红 99999：先用倍率位 `64×1360 + 8×1360 + 1×1360 = 99280`，余 `719`；再用标准位 `680 + 20 + 10 + 4 + 3 + 2 = 719`。`{64,8,1}` 在实物倍率柱 `[256,128,64,32,16,8,4,2,1]` 上选为 `001001001`。
  - 该配置 `MultiplierValues` 的和是 511，乘以 1360 得 694960；标准位之和 1360。因此红/蓝各最大 `696320`，其中标准位同时承担最后一段及余数补齐。这个上限是 360 的标定数据，不是所有弱炮的固定规律。
- 不同炮的 `factor`、倍率表、标准表都不同，以 `!!pc info <炮>` 的输出为准。

### 3.3 怎么读弱加载炮的输出并照摆

弱加载炮的实物 ROM 有**上下两层**，每根柱上下各一个开关位。`!!pc rom 360 99999 0 East` 在示例配置下的输出如下（颜色、悬停与末尾按钮是游戏内效果）：

```text
[珍珠炮] 360FTL-ELEVATE  弱加载  方案 1/1  East  蓝 0  红 99999
蓝组 0 = 倍率位 无（0）；标准位 无（0）
红组 99999 = 倍率位 64×1360 + 8×1360 + 1×1360（99280）；标准位 680 + 20 + 10 + 4 + 3 + 2（719）
方向 East  红位 BIT1=0 BIT2=1  蓝位 BIT1=0 BIT2=0  四位(红+蓝) 0100
ROM 柱序（上层红｜下层蓝，从左到右，共23柱）
标准 柱1–12  权 [1, 2, 3, 4, 100, 80, 80, 40, 20, 10, 680, 340]
  上层红 011100001110
  下层蓝 000000000000
方向 柱13–14  BIT1 BIT2
  上层红 01
  下层蓝 00
倍率 柱15–23  权 [256, 128, 64, 32, 16, 8, 4, 2, 1]  ×1360
  上层红 001001001
  下层蓝 000000000
整串（上层后接下层，共46位）0111000011100100100100100000000000000000000000
```

上面的文本来自 360 示例的真实输出，颜色与悬停提示在游戏中查看；末尾整串可点击放进聊天栏复制。若先 `!!pc calc 360 1000 128 -1000`，会得到 `East  蓝 2 红 29` 一条方案，再 `!!pc pick 1` 会套用同一柱序：蓝组标准位选 2，红组标准位选 `20+4+3+2`，方向仍为 `East`，上下两层与整串随之更新。

照摆时的关键：

1. **按物理柱序**：输出从左到右就是炮上 ROM 的柱位顺序（360 是沿 +z 依次 1→23）。标准柱、方向柱、倍率柱的相对位置在不同炮上可能不同，不可套用 360。
2. **每柱看上下两层**：360 是上层红 TNT、下层蓝 TNT；同一根柱的上层位和下层位可能同时为 1，例如倍率 `256×1360=348160` 时两层都亮。`flat` / 整串用于复制，是上层全部位后接下层全部位，**不是单层 23 位**。
3. **方向柱红蓝各一位**：360 方向表如下（BIT1、BIT2 对应第 13、14 柱；方向位不计 TNT 贡献）：

| 最终方向（输出即英文全称） | 上层红 BIT1 BIT2 | 下层蓝 BIT1 BIT2 | 红红蓝蓝四位 |
| ------------- | ------------- | ------------- | ------ |
| North         | 1 1           | 0 1           | 1101   |
| South         | 1 0           | 0 0           | 1000   |
| East          | 0 1           | 0 0           | 0100   |
| West          | 1 1           | 1 0           | 1110   |

360 示例的标定来源是蓝图告示牌：配置里 `DefaultRedTNTDirection=SouthEast` 角、`DefaultBlueTNTDirection=NorthWest` 角只说明默认 TNT 放在哪个角，不等于方向位编码，也不会在省略方向时替你填表；上表两个红位/两个蓝位各是独立开关。其他炮的方向表必须另外标定，不能从 RS 的 `DirectionMasks` 套用。

## 4. 炮配置与标定参考

### 4.1 炮定义字段（`*.cannon.json`）

```json
{
  "name": "Magnolia-640FTL",
  "aliases": ["magnolia", "mag"],
  "calculator": "Magnolia-640FTL.json",
  "pearl_x": -18,
  "pearl_z": -6,
  "rom": {
    "layout": ["blue", "angle", "red"],
    "blue": [320, 1, 10, 640, 2, 20, 3, 4, 40, 80, 160],
    "red":  [160, 80, 40, 4, 3, 20, 2, 640, 10, 1, 320],
    "angle": {"00": "West", "10": "East", "01": "South", "11": "North"}
  },
  "max_distance": 50,
  "max_ticks": 10000,
  "version": "Post1212"
}
```

| 字段                    | 必填   | 说明                                                                                                      |
| --------------------- | ---- | ------------------------------------------------------------------------------------------------------- |
| `name`                | 否    | 显示名与指令里的名字，不分大小写；省略用文件名去扩展名。                                                                            |
| `aliases`             | 否    | 额外别名。                                                                                                   |
| `calculator`          | 是    | 同目录的原始计算器配置文件名，或直接内联一个计算器配置对象。                                                                          |
| `pearl_x` / `pearl_z` | 实战建议 | 珍珠炮口世界坐标。不填用配置里的 `Pearl.Position.x/z`（上游导出通常为 0,0，仅相对坐标；实战要填）。                                          |
| `rom`                 | 强炮可选 | 旧的显式三段 ROM：给出则完全以它为准，否则强炮从配置内嵌 Bit 模板推导。与 `weak_rom` 互斥（空对象也算同时填写）。                                     |
| `weak_rom`            | 弱炮可选 | 仅用于 `Mode=Accumulation` 的实物 ROM 标定；是本项目自有格式，见 4.2。不写就只能解算。                                              |
| `max_distance`        | 否    | 候选偏差上限（格），默认 50。                                                                                        |
| `max_ticks`           | 否    | 最大飞行 tick，默认 10000。                                                                                     |
| `version`             | 否    | 珍珠物理版本：`Legacy`（≤1.20.4）、`Post1205`（1.20.5~1.21.1）、`Post1212`（≥1.21.2）。默认 `Post1212`，实测 MC 26.1.2 用这一版。 |
| `max_tnt`             | 否    | 候选单侧上限。强炮默认取配置 `MaxTNT`（无则 1280），超出的候选被过滤；弱炮沿上游不按它截断解算，只作为参考显示。                                         |
| `max_vertical_tnt`    | 否    | 竖组上限；不使用竖组的两色炮不用填，当前 ROM 生成不支持竖组。                                                                       |
| `enabled`             | 否    | 写 `false` 时跳过加载该定义。                                                                                     |
| `note`                | 否    | 备注，`!!pc info` 会显示，可写作者、来源与注意事项。                                                                        |

原始计算器配置中的 `Offset.X/Z` 会按上游规则先平移四个 TNT 角点（及竖组点）的 x/z，不动珍珠与初速；`Mode=Accumulation` 识别为弱加载。`!!pc reload` 后在控制台查看 `炮配置加载失败：...` 可知具体原因。

### 4.2 弱加载炮的显式标定：`weak_rom`

这是为本插件实物输出定义的项目自有字段，**不是 PearlCalculatorRS 的导出字段**。完整可复制文件：[examples/360FTL-ELEVATE.cannon.json](https://github.com/DiTangCN/PearlCalculator_MCDR/tree/main/src/../examples/360FTL-ELEVATE.cannon.json)。标定应按你手里这门炮的蓝图告示牌或逐柱实测填写，不要仅凭原配置猜。

下面只是结构示意（省略了部分列，省略号字符串不是真实列，不能直接加载）；完整可复制的文件见上面的示例。

```json
{
  "weak_rom": {
    "upper": "red",
    "lower": "blue",
    "factor": 1360,
    "max_tnt": 696320,
    "columns": [
      {"role": "standard", "red": 1, "blue": 1},
      "... 其余标准列 ...",
      {"role": "direction", "label": "BIT1"},
      {"role": "direction", "label": "BIT2"},
      {"role": "multiplier", "red": 256, "blue": 256},
      "... 其余倍率列 ..."
    ],
    "directions": {
      "North": {"red": [1, 1], "blue": [0, 1]},
      "South": {"red": [1, 0], "blue": [0, 0]},
      "East":  {"red": [0, 1], "blue": [0, 0]},
      "West":  {"red": [1, 1], "blue": [1, 0]}
    }
  }
}
```

| 字段                     | 必填  | 规则                                                                                                                                                                            |
| ---------------------- | --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `upper` / `lower`      | 否   | 上层、下层各是哪一色；只能一红一蓝，默认上红下蓝。                                                                                                                                                     |
| `factor`               | 否   | 倍率位的乘数，1~2^32-1 的整数，默认 1。一档倍率位的 TNT 贡献 = 该色权重 × `factor`。360 为 1360。                                                                                                          |
| `columns`              | 是   | 按**实物从左到右（或沿你自己的坐标轴由小到大）**逐柱写，至少含一根方向柱和一根 TNT 权重柱；三类的顺序任意、可交错。`number` 是插件按数组顺序编的 1 起始柱号。                                                                                     |
| 列 `role: "standard"`   | 是   | 标准/补偿 TNT 柱，必须同时给该柱 `red`、`blue` 正整数权重。每一色把所有标准权重升序后必须能从 1 连续覆盖（排序后每项 ≤ 前面总和 +1），否则报缺口。允许重复权重（360 有两个 80）。                                                                    |
| 列 `role: "multiplier"` | 是   | 倍率 TNT 柱，也必须同时给 `red`、`blue` 正整数权重；要求权重 × `factor` ≤ 2^32-1。不要求二进制或从 1 起。                                                                                                     |
| 列 `role: "direction"`  | 是   | 方向柱，上下各一位开关。`label` 可选非空字符串，省略按出现顺序编 `BIT1`、`BIT2`…；不给该列权重。                                                                                                                   |
| `directions`           | 是   | `North`/`South`/`East`/`West` 四方向必须给全（键名用 `North` / `South` / `East` / `West`）；每个方向的 `red`、`blue` 都是长度等于方向柱数量的 0/1 整数数组，按方向柱在 `columns` 中出现顺序排列。四方向的 `红位+蓝位` 完整元组必须互不相同，不能重复。 |
| `max_tnt`              | 否   | 非负整数，只作标定备注/参考，不参与截断。                                                                                                                                                         |

**两阶段编码规则**（红、蓝各自独立算，共用同一套柱表与 `factor`）：

1. 先用该色的倍率柱：按 `权重×factor` 从大到小稳定排序，能减就减，余下整数 TNT；并列权重先取物理顺序靠前的柱。
2. 再用该色的标准柱：按权重从大到小稳定排序，从余数里能减就减。
3. 若标准阶段后仍差任何整数，明确报错“红组/蓝组 N 无法用 weak_rom 的两阶段挡位精确表示”，包含倍率抵扣、余数和仍差多少，不输出半成品。标准权重没有缺口只保证模板连续，不保证任意总数都能由该炮的两阶段贪心表示。
4. 方向位直接查 `directions` 对应方向在红、蓝两层各取 0/1；不计入 TNT 总和。贡献完全由所选各柱权重给出，输出会同时列出倍率与标准段的算式便于核对。

弱加载标定是人工按炮型提供的，不等于自动逆向电路。上游 v3.0.2/v3.1.0 本身没有逐 tick 弱加载物理或四位实物 ROM 模型；本插件的两阶段算式沿用上游倍率模板，实物柱序和方向表由 `weak_rom` 补足。

### 4.3 强加载炮的有序对称模板自动推导

较新的 PearlCalculatorRS「导出配置 / 分享码」得到的强加载炮纯配置，可能自带 Bit 模板。它只描述红蓝两组各自有序、槽位关于中央打角器镜像对称的 ROM；**不用于弱加载**。

| 配置字段               | 含义                                    |
| ------------------ | ------------------------------------- |
| `SideMode`         | 每侧槽位数；总位数 = 2 × SideMode + 2（打角器两位）   |
| `RedValues`        | 计算器界面顺序导出的挡位数组，长度必须等于 `SideMode`      |
| `DirectionMasks`   | 两位打角器位串 → 方向，`00/01/10/11` 四组给全且方向不重复 |
| `IsRedArrowCenter` | 红组是否在打角器左侧；省略按 `false`                |

下表是从左到右的实物布局与 `IsRedArrowCenter` 的对应关系：

| `IsRedArrowCenter` | layout（左→右）      | 红组物理顺序（左→右）     | 蓝组物理顺序（左→右）     | 打角器                 |
| ------------------ | ---------------- | --------------- | --------------- | ------------------- |
| `false`            | blue, angle, red | `RedValues` 原顺序 | `RedValues` 逆序  | `DirectionMasks` 原样 |
| `true`             | red, angle, blue | `RedValues` 逆序  | `RedValues` 原顺序 | `DirectionMasks` 原样 |

以 `tests/fixtures/test.json` 为例：`SideMode=13`，`RedValues=[640,320,120,100,60,40,20,10,5,4,3,2,1]`，`IsRedArrowCenter=false`，推导为：

```text
layout = blue, angle, red
蓝组（左→右）= 1, 2, 3, 4, 5, 10, 20, 40, 60, 100, 120, 320, 640
打角器 = 00→North, 01→East, 10→West, 11→South
红组（左→右）= 640, 320, 120, 100, 60, 40, 20, 10, 5, 4, 3, 2, 1
总位数 = 13 + 2 + 13 = 28
```

注意：这只是按上游导出格式推导；字段不全、长度或映射不符会明确报错。若炮的实物 ROM 无序、红蓝交错或打角器位置不同，请写显式 `rom`。用 `!!pc info <炮>` 核对位数（`!!pc list` 也会显示），并在服务器实测。`Mode=Accumulation` 配置即使带 `RedValues`、`MultiplierValues`、`Multiplier` 等字段，也不会拿这套推导当实物 ROM。

### 4.4 强加载炮显式 `rom` 的顺序

`rom.layout` 是从左到右的段顺序，`blue` / `red` 数组的第一个数就是该段最左一位，按这门炮实物开关顺序填。`angle` 固定两位，键是字面位串。Magnolia 示例为 `blue(11) + angle(2) + red(11) = 24 位`。`!!pc info` 会显示类似 `蓝11位+角2位+红11位=24位`，位数与实物不符先检查列表。强加载炮的显式编码使用各自挡位表的精确子集选择（旧 DP），与弱加载的两阶段稳定贪心是两条独立路径，旧配置结果不变。

如果只是想给带内嵌模板的强炮纯配置改上限/距离，可以不写 `rom`，让它继续从模板推导：

```json
{
  "name": "test",
  "calculator": "test.json",
  "pearl_x": 0,
  "pearl_z": 0,
  "max_distance": 2000
}
```

## 5. 和 PearlCalculatorRS 的关系与差异

- **计算部分**：弹道、候选搜索、红蓝 TNT 数量和不同 MC 版本物理来自上游闭式解算；Minecraft 26.1.2 的实测配置对应 `Post1212`。早期离线镜像与当前源码在停点/tick 口径上可能有差异：本次对两门弱加载炮的 y 截面实算中红蓝方案一致，旧构建少报 1 tick、偏差相差约 0.15 格；更早 Magnolia 开发记录的 1~3 格不能当作固定偏差，详见[5.1 实算对照](#51-与离线-rs-构建的实算对照2026-12-26)。
- **弱加载计算**：上游（含 v3.0.2/v3.1.0）没有逐 tick 弱加载物理；它和本插件一样只跳过 `MaxTNT` 候选过滤、继续自由飞行闭式解算。插件不会凭空精确模拟每一步累计动能，所以 `calc` 给的是上游模型下的红蓝方案。
- **ROM 是插件增值部分**：上游网页只给计算器模板和位权编码结果，不读取实体蓝图、不输出可直接照摆的上层红/下层蓝 23 柱物理位串。本插件按 `weak_rom` 显式给出实物顺序、四位方向表、上下层位与倍率贡献；需要先正确标定。
- **地面落点模式**：`!!pc calc <炮> <x> <z>` 是插件保留的地面模式（达到地面即停，`min_descent=5`）；想尽量对齐网页版请用带 y 的三维目标 `!!pc calc <炮> <x> <y> <z>`。
- **其他未支持**：三维矢量炮、强/弱竖组 ROM 生成（`VerticalTNT` 解出竖组时明确报错）、读取 `.litematic` 自动标定、任意红蓝交错强炮超出 `layout` 三段旧格式的情况。

### 5.1 与离线 RS 构建的实算对照（2026-12-26）

对照实算在 1.3.2 包上采集；1.3.3 只改方向显示与手动 `rom` 方向规则，未改解算代码。对照对象是用户提供的早期离线构建（`PearlCalculatorRS-offline` 文件夹），不是从当前 Rust 源码重编的版本。其 `README.txt` 标明为 `pcrs.lolicon.best` 镜像（文件日期 2026-11-29，无 git commit 可读），原始 WASM 文件 `pearl_calculator_wasm_bg-BuG-dDte.wasm` 为 413022 字节，SHA-256 `eaca4ea2609861cd42cc328dcd82e84e68388a76d704940866f2697fe98d2c78`。原件未改动：把三个 assets 文件复制到临时目录，只将胶水 JS 里的 WASM 加载地址改为 base64 data URL，在 Node v24.22.3 下调用它导出的 `calculate_tnt_amount`；插件侧调用当前源码的 `calc_core.calculate_tnt_amount`。两边用同一份原始配置和世界坐标目标，并按同一物理版本 `Post1212` 调用（离线接口参数 `version="Post1212"`，插件示例默认亦为 `Post1212`）。

**y 截面目标（同一输入口径）：**

| 炮与原始配置                                                  | 目标 `(x,y,z)`       | 实现                   | 方案数 | 方向   | 蓝 / 红 / 合计   | 偏差（格）     | tick |
| ------------------------------------------------------- | ------------------ | -------------------- | --- | ---- | ------------ | --------- | ---- |
| 360FTL-ELEVATE，`tests/fixtures/360FTL-ELEVATE.json`     | `(1000,128,-1000)` | 离线 RS WASM           | 1   | East | 2 / 29 / 31  | 30.025142 | 582  |
| 同上                                                      | 同上                 | 本插件 1.3.3（解算同 1.3.2） | 1   | East | 2 / 29 / 31  | 30.189559 | 583  |
| Lavandula-320FTL，`tests/fixtures/Lavandula-320FTL.json` | `(1000,128,-1000)` | 离线 RS WASM           | 1   | East | 28 / 18 / 46 | 39.687879 | 475  |
| 同上                                                      | 同上                 | 本插件 1.3.3（解算同 1.3.2） | 1   | East | 28 / 18 / 46 | 39.834961 | 476  |

- 两门炮的方案数、方向、蓝/红 TNT 与合计完全一致；插件 `!!pc calc` 的偏差、tick 取整显示也与表中一致（`30.19 / t=583`、`39.83 / t=476`）。偏差相差约 0.14~0.16 格，tick 相差 1；360 的离线终点为 `(1003.0192, 129.2642, -1030.0251)`，插件为 `(1003.0308, 128.0, -1030.0370)`，旧接口落点还在 y 截面上方约 1.26 格，推测是截面命中那一 tick 的编号/取点不同，而非红蓝配置或方向不一致。
- `Offset.X/Z`：360 原件的四角要先按 `Offset=-0.135` 归一化到 `±0.625` 附近。离线接口直接喂未归一化的四角时，同一目标会得到 2 条且方向、红蓝数改变；归一化后即上表。插件的 `Cannon` 会按上游规则自动归一化，所以示例无需手工改配置。Lavandula 原件没有这一偏移，直接映射。
- `MaxTNT` 与模式：旧 WASM 的弹道导出 ABI 没有 `mode` 字段，同一输入额外传 `Accumulation` / `Bogus` / `Vector3D` 输出逐位相同；它只按传入的 `maxTnt` 截断候选。360 在 y=128 目标下，传 `maxTnt=28` 得 0 条、`29` 得 1 条、`100` 或 `696320` 得同 1 条、`0` 或不传则不截断；插件对 `Mode=Accumulation` 默认不截断，等于旧接口的 `0`/足够大上限。原件 `MaxTNT=696320` 对这个目标不构成限制；Lavandula 原件 `MaxTNT=0` 或改 `696320`，离线首行结果也相同。这说明两边可用同一自由飞行模型对照，不表示旧构建已实现逐 tick 弱加载物理。

**“地面落点”两坐标模式要特别区分：**

| 炮与目标 `(x,z)`             | 离线 RS WASM                                        | 本插件 1.3.3（解算同 1.3.2）                          |
| ------------------------ | ------------------------------------------------- | --------------------------------------------- |
| 360，`(1000,-1000)`       | 1556 条；首条 tick=1、East、蓝 2 / 红 1624、偏差 0.261259 格  | 1 条；tick=541、East、蓝 2 / 红 29、偏差 28.547652 格   |
| Lavandula，`(1000,-1000)` | 1791 条；首条 tick=1、East、蓝 28 / 红 1474、偏差 0.386238 格 | 1 条；tick=3725、East、蓝 28 / 红 18、偏差 31.840367 格 |

旧接口的两坐标模式不要求珍珠先下降，tick=1 时珍珠还在炮口上空约 267 格就因水平投影接近目标而给出极小偏差，所以出现大量早 tick 候选。插件保留了既有的地面模式：达到地面、且下降至少 `min_descent=5` 后才停（因此与上游网页/离线接口的两坐标行为不同；这不是弱加载模式特有的问题）。**要与网页/离线 RS 对齐，请使用带 y 的三坐标截面模式；** 若想复现旧两坐标输出，不能用本插件当前的地面模式直接替代。

**倍率模板与位编码：** 离线 WASM 确实带倍率与标准位编码 API，并非“完全不认识倍率”。读取 360 原件可得标准模板 `sideValues=[1,2,3,4,100,80,80,40,20,10,680,340]`、倍率模板（界面升序）`[1,2,4,8,16,32,64,128,256]`、`multiplier=1360`；Lavandula 原件缺 `SideMode`/`RedValues`/`MultiplierValues`，这些函数报错。对 99999，离线 `decode_with_multiplier([1,2,4,8,16,32,64,128,256],1360,99999)` 返回激活权重 `64,8,1`、余数 `719`；再用 360 标准模板解 719，离线 `calculate_bits` 选中权重 `680,20,10,4,3,2`。这与插件示例 `weak_rom` 的两阶段算术闭合完全一致（插件 red 贡献 99999）。但旧接口只返回抽象模板的激活索引和一对方向布尔值；它不返回上红下蓝的实物层序或 23 柱 46 位整串，也不能为没有模板的 Lavandula 生成位串。插件的实物 ROM 仍需显式 `weak_rom` 标定，不是把旧结果原样打印。

**复现范围与限制：** 上述是离线 WASM 的弹道/位权导出函数对真实配置的实测：弹道完整配对了 360 与 Lavandula 各一组 y 截面目标和一组地面目标，位编码完整配对了 360 的 TNT=99999；没有扫遍所有坐标、高度、红蓝分布或接近上限的弹道，也没有验证旧版 Magnolia 或游戏内每 tick 的弱加载累积。离线版本只能按上述镜像日期、文件名和哈希识别，无法对应到某个线上发布号。对拍临时脚本与原始输出只放在开发机临时目录，不属于插件发行包；插件不依赖 Node/WASM，正常运行只需 MCDR 与纯 Python。

## 6. 排错速查

| 现象                                                                                        | 可能原因                                    | 处理                                                                                   |
| ----------------------------------------------------------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------ |
| 游戏内提示没有 `!!pc` 指令                                                                         | MCDR 没加载插件或放错包                          | 看 MCDR 日志；`plugins/` 里只保留一个当前版本 `.mcdr`，重启或 `!!MCDR reload plugin`。                  |
| `!!pc list` 里没有炮                                                                          | 文件未识别、JSON 语法错或校验失败                     | 看控制台 `炮配置加载失败：...`；纯强炮配置需带有效内嵌模板，否则请写炮定义。                                            |
| 提示没有这门炮                                                                                   | 名字或别名不对                                 | 用 `!!pc list` 看当前加载的名字；炮名不分大小写。                                                      |
| `calc` 没方案                                                                                | 目标超出偏差/最大 tick，或该配置下模型不可达               | 调大炮定义或插件 `config.json` 的 `max_distance`（默认 50）、`max_ticks`；确认 `version`、`pearl_x/z`。 |
| 落点差几千格                                                                                    | 珍珠 x/z 没填或填反，或玩家填ROM时出错                 | `!!pc info <炮>` 看珍珠位置；在炮定义补 `pearl_x/z` 并 `!!pc reload`。                             |
| 强炮 `pick` 报 `红组 N 用挡位...凑不出来`                                                             | 显式 `rom.red/blue` 挡位表漏了权重，或该数不能由表子集表示   | 核对 `!!pc info <炮>` 的挡位表，与炮实际能表示的当量比对。                                                |
| 强炮位串长度和实物开关数不符                                                                            | `rom` 段位数或顺序错；内嵌模板推导不适用该实物              | 核对 `layout` 和列表；必要时改成显式 `rom`。                                                       |
| 弱炮 `list` 显示 `仅计算·未配置弱加载 ROM`，或 `rom`/`pick` 报 `生成 ROM 失败：...弱加载炮没有配置实物 ROM 标定（weak_rom）` | 只放了 RS 原始弱加载配置，或炮定义没有 `weak_rom`        | `calc` 仍可用；要出 ROM 请在炮定义写 `weak_rom`，参考 360 示例。插件不会因为文件名是 360 就自动生成。                  |
| 弱炮报 `红组/蓝组 N 无法用 weak_rom 的两阶段挡位精确表示`                                                     | 该色超过容量，或 `factor`、倍率/标准权重有误，或两阶段贪心余数补不齐 | 看错误中倍率抵扣、标准抵扣与仍差多少；对照 `!!pc info <炮>` 的柱序和贡献。360 每色最大 696320。不会输出半成品。                |
| 弱炮出串但方向/某层与实物不符                                                                           | `weak_rom` 的柱序、上下层或方向表与你的实际炮不一致         | 逐柱核对蓝图告示牌并用 `info` 检查，修正标定后 `reload`，重新 `calc`/`rom`；不要借用别的炮的方向表。                    |
| 位串看起来太长                                                                                   | 弱炮把上下两层整串当成了一层                          | 上层位数 = 下层位数 = 柱数；照摆用分段显示的每柱上下位，整串只是复制用。                                              |
| 提示竖组 TNT 暂不支持                                                                             | 解出方案包含竖组，ROM 生成不建模第三组或竖向挡位              | 删除/忽略竖组或用不带竖组的二维发射；当前不支持三维矢量炮。                                                       |
| 改了配置没生效                                                                                   | 没有重载，或只是改了文件但 JSON 无效                   | 修正语法错误后 `!!pc reload`，看控制台是否报加载失败；旧玩家会话保留旧结果，重新 `calc`。                              |

指令权限、默认距离等在 `config/pearl_calculator_mcdr/config.json`（首次启动生成）：`permission=0` 所有人可用解算/查询，`admin_permission=3` 重载，`max_results_shown=6`，`default_max_distance=50.0`，`default_max_ticks=10000`，`default_version="Post1212"`，`cannon_dir="cannons"`。插件只使用 MCDR 自带能力，无外部网络请求。

## 7. 开发、测试与目录

```text
PearlCalculator_MCDR/
├── src/pearl_calculator_mcdr/       插件源码（calc_core 解算、cannon_data 配置、rom 编码、__init__ 指令）
├── examples/                       Magnolia 与 360 的配置和炮定义（每门炮各两个文件）
├── docs/TECHNICAL_MANUAL.md        实现者手册：公式、数据结构、渲染、测试与扩展
├── tests/test_plugin.py            旧强炮/内嵌模板/权限/元数据回归入口
├── tests/test_weak_load.py         弱加载两阶段、实物标定、帮助页、仅计算等回归
├── build.py                        打包为 dist/pearl_calculator_mcdr-<版本>.mcdr
├── README.md / CHANGELOG.md / LICENSE
```

本地验证与打包（Windows 示例，使用装有真实 `mcdreforged` 与测试桩的 Python）：

```powershell
C:/Users/ASUS/.local/bin/python3.15.exe tests/test_plugin.py
C:/Users/ASUS/.local/bin/python3.15.exe build.py
```

当前 1.3.3 本地回归 289 项全部通过（强加载旧流程 54 项 + 弱加载/帮助页/纯英文方向规则 235 项）。测试覆盖强加载与弱加载的手动英文方向、大小写与首尾空白、拒绝汉字方向与缩写、省略方向只报错且不自动加位、不同显式方向生成不同位串。用户后续把 1.3.3 包放到服务端实测，反馈没有出错；这是对已测试用法的反馈，不代表所有炮配置或电路都已逐项验收。最新验证记录与离线对照见 [CHANGELOG.md](https://github.com/DiTangCN/PearlCalculator_MCDR/tree/main/src/../CHANGELOG.md)。

## 8. 同类、致谢与许可

- 计算器原项目：[addre98/PearlCalculatorRS](https://github.com/addre98/PearlCalculatorRS)（MIT），及其在线版 [https://pcrs.lolicon.best/](https://pcrs.lolicon.best/)。
- 炮配置与示例的作者署名保留在各自文件的 `note` 字段，感谢原炮作者与蓝图标定资料。`Magnolia-640FTL` 原炮作者 Sylph_茜尔芙、参考视频 [https://www.bilibili.com/video/BV1i58b6nEBH](https://www.bilibili.com/video/BV1i58b6nEBH)；`360FTL-ELEVATE` 原炮作者 Sea_Of_StarS丶、参考视频 [https://www.bilibili.com/video/BV1H4Fcz9EiT](https://www.bilibili.com/video/BV1H4Fcz9EiT)。
- 其他 MCDR 珍珠炮插件可参考社区同类项目；本插件与其无关、不捆绑。
- 本仓库代码遵循 [LICENSE](https://github.com/DiTangCN/PearlCalculator_MCDR/tree/main/src/../LICENSE)（MIT）。上游和示例署名归原作者；搬运或二次发布请保留署名。

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [pearl_calculator_mcdr-1.3.3.mcdr](https://github.com/DiTangCN/PearlCalculator_MCDR/releases/tag/v1.3.3) | 1.3.3 | 2026/12/26 14:01:21 | 31.39KB | 8 | [Download](https://github.com/DiTangCN/PearlCalculator_MCDR/releases/download/v1.3.3/pearl_calculator_mcdr-1.3.3.mcdr) |
| [pearl_calculator_mcdr-1.2.0.mcdr](https://github.com/DiTangCN/PearlCalculator_MCDR/releases/tag/v1.2.0) | 1.2.0 | 2026/12/26 08:59:29 | 23.73KB | 13 | [Download](https://github.com/DiTangCN/PearlCalculator_MCDR/releases/download/v1.2.0/pearl_calculator_mcdr-1.2.0.mcdr) |
| [pearl_calculator_mcdr-1.1.1.mcdr](https://github.com/DiTangCN/PearlCalculator_MCDR/releases/tag/v1.1.1) | 1.1.1 | 2026/12/26 08:26:39 | 21.61KB | 9 | [Download](https://github.com/DiTangCN/PearlCalculator_MCDR/releases/download/v1.1.1/pearl_calculator_mcdr-1.1.1.mcdr) |

