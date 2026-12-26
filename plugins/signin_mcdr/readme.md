**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## signin_mcdr

### Basic Information

- Plugin ID: `signin_mcdr`
- Plugin Name: SignIn-mcdr
- Version: 1.0.0
  - Metadata version: 1.0.0
  - Release version: 1.0.0
- Total downloads: 5
- Authors: [che1s](https://github.com/che11111)
- Repository: https://github.com/che11111/SignIn-mcdr
- Repository plugin page: https://github.com/che11111/SignIn-mcdr/tree/main
- Labels: [`Tool`](/labels/tool/readme.md), [`Information`](/labels/information/readme.md)
- Description: Daily sign-in with streaks, retroactive sign-in, rankings and rewards for MCDR

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.16.0 \<3.0.0 |

### Requirements

| Python package | Requirement |
| --- | --- |

### Introduction

# SignIn-mcdr

A native MCDReforged sign-in plugin inspired by the core sign-in experience of LiteSignIn. It works through MCDR player events and commands without modifying the Minecraft server.

## Usage Preview

<table>
  <tr>
    <td align="center" valign="top">
      <img src="https://raw.githubusercontent.com/che11111/SignIn-mcdr/main/img/1.png" alt="Simplified Chinese sign-in interface" width="480">
    </td>
    <td align="center" valign="top">
      <img src="https://raw.githubusercontent.com/che11111/SignIn-mcdr/main/img/2.png" alt="English sign-in interface" width="480">
    </td>
  </tr>
</table>

## Features

- One sign-in per player per calendar day.
- Current streak, total sign-ins, monthly count and daily rank.
- Monthly calendar-style history.
- Retroactive sign-in cards, date validation and atomic card deduction.
- Configurable streak, cycle, weekday and ranking rewards.
- Join reminder and optional automatic sign-in.

## Requirements

- MCDReforged `2.16.x`
- Python `3.9+`
- A Minecraft server managed by MCDR, such as Vanilla, Paper or Fabric

## Installation

Place `SignIn-mcdr-1.0.0.mcdr` in the MCDR `plugins/` directory, restart MCDR, or run:

```text
!!MCDR reload plugin
```

The plugin creates:

```text
config/signin_mcdr/config.yml
config/signin_mcdr/rewards.yml
config/signin_mcdr/signin.sqlite3
```

`rewards.yml` contains all editable reward settings.

## Language

The complete player-facing interface is available in Simplified Chinese and English, including help, sign-in responses, errors, statistics, history and reward notifications.

Language is controlled by each player's MCDR preference:

```text
!!MCDR preference language set zh_cn
!!MCDR preference language set en_us
```

Player messages automatically use the requesting player's language. Console messages use the MCDR console preference.

## Commands

| Command                              | Description                                           |
| ------------------------------------ | ----------------------------------------------------- |
| `!!signin` / `!!签到`                  | Sign in today                                         |
| `!!signin info [player]`             | View statistics                                       |
| `!!signin history [YYYY-MM]`         | View monthly history                                  |
| `!!signin rank`                      | View total sign-in ranking                            |
| `!!signin cards`                     | View retroactive cards                                |
| `!!signin retroactive YYYY-MM-DD`    | Retroactive sign-in                                   |
| `!!signin givecard <player> <count>` | Change retroactive cards; requires permission level 3 |
| `!!signin reload`                    | Reload configuration; requires permission level 3     |

## Reward Configuration

Rewards are stored in `rewards.yml` inside the plugin data directory. Run `!!signin reload` after editing the file; a server restart is not required.

Default reward messages use translation keys such as `i18n:signin_mcdr.reward.normal`, so they follow the player's language. A literal custom message in one language may also be entered directly.

Current default rules:

- Normal sign-in: 1 diamond, 3 gold ingots, 6 iron ingots and 100 experience points.
- Retroactive sign-in: the normal reward plus 1 diamond, 3 gold ingots and 6 iron ingots, for totals of 2 diamonds, 6 gold ingots and 12 iron ingots.
- Three-day streak: replace the normal reward with 1 diamond, 3 gold ingots and 6 iron ingots.
- Every three consecutive days: 1 golden apple.
- Seven-day streak: 1 diamond sword and 1 golden apple in addition to the normal reward.
- Every ten consecutive days: 1 retroactive card.
- Sunday: 1 extra golden apple.
- First sign-in of the day: 1 diamond, 3 gold ingots and 6 iron ingots.

Experience is measured in Minecraft experience points, not levels. The default is 100 points and can be changed with `normal.experience` in `rewards.yml`.

Available placeholders:

```text
{prefix} {player} {streak} {total} {month} {rank} {cards} {date}
```

Item format example:

```yaml
normal:
  items:
    - "diamond:1-3"
    - "gold_ingot:3"
  commands:
    - "server:say Player {player} signed in"
```

`server:` executes the command through the MCDR console. `override_default: true` replaces the normal reward. Custom items can be implemented with commands under `custom_items`.


### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [SignIn-mcdr-1.0.0.mcdr](https://github.com/che11111/SignIn-mcdr/releases/tag/v1.0.0) | 1.0.0 | 2026/11/16 14:06:19 | 16.22KB | 5 | [Download](https://github.com/che11111/SignIn-mcdr/releases/download/v1.0.0/SignIn-mcdr-1.0.0.mcdr) |

