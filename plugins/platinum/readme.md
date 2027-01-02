**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## platinum

### Basic Information

- Plugin ID: `platinum`
- Plugin Name: Platinum
- Version: 26.12.25
  - Metadata version: 26.12.25
  - Release version: 26.12.25
- Total downloads: 17
- Authors: [云镜之端](https://www.skymirror.top)
- Repository: https://github.com/HzSKYMirror/Platinum
- Repository plugin page: https://github.com/HzSKYMirror/Platinum/tree/main
- Labels: [`Tool`](/labels/tool/readme.md), [`Information`](/labels/information/readme.md)
- Description: Platinum - bridge Minecraft server chat and Satori group chats via the Palladium API: bidirectional forwarding with filters, formats, required prefix and per-group listen/forward settings.

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.6.0 |
| [palladium](/plugins/palladium/readme.md) | \>=26.12.20 |
| [online_player_api](/plugins/online_player_api/readme.md) | \>=1.2.0 |

### Requirements

| Python package | Requirement |
| --- | --- |
| [websocket-client](https://pypi.org/project/websocket-client) | \>=1.6 |

```
pip install "websocket-client>=1.6"
```

### Introduction

# Platinum

[简体中文](https://github.com/HzSKYMirror/Platinum/tree/main/README.md) | English

A **MCDReforged** plugin for **Satori-based group-chat bridging**. The protocol supports many platforms — **QQ official bots work!**

> ✅ **QQ official bots are supported.** You can connect a QQ official bot (platform `qq`, e.g. the llbot adapter) directly.
> Its group ID is a `group_openid` hash (e.g. `FDExxx`), **not** the QQ group number.
> QQ official group bots usually only receive messages when @mentioned, and proactive sending may also be platform-limited; **however, you can configure the bot to listen to all messages and send messages proactively**.

## Features

- ✅ **QQ official bots supported** (platform `qq`)
- Satori protocol via the [Palladium](https://github.com/HzSKYMirror/Palladium) API for sending/receiving
- Game → Group: player chat, join, leave
- Group → Game: forward group messages into the server (optionally require a prefix)
- Filter words: messages containing any keyword are not forwarded (both directions, case-insensitive by default)
- Message format: configurable templates per direction / event
- Multiple groups: forward groups (game→group) and listen groups (group→game) are configured separately
- Listen groups may define a custom display `name`, so `[GroupName]` looks clean in game
- By default, only forward group messages into the game when players are online (requires `online_player_api`)
- Reconnect and automatic XML escaping are handled centrally by [Palladium](https://github.com/HzSKYMirror/Palladium)

## Credits

The Satori server used during development and testing is provided by
**[linyuchen/llbot](https://github.com/linyuchen/llbot)**.

## Requirements

Install these MCDR plugins (e.g. `!!MCDR plugin install <id>` from the MCDR console):

- [Palladium](https://github.com/HzSKYMirror/Palladium): provides the Satori connection and messaging API
- `online_player_api`: provides `get_player_list()`

## Install / Update

**Prefer the MCDR command** (it pulls from the MCDR plugin catalogue and applies it):

```bash
# install
!!MCDR plugin install platinum
# update to the latest version
!!MCDR plugin install -U platinum
```

> Alternatively, download `Platinum-<version>.mcdr`, put it into MCDR's `plugins/` directory, then run `!!MCDR reload plugin`.

On first load a commented default `config/platinum/config.yml` is generated; to update to the latest version run `!!MCDR plugin install -U platinum` — your config is preserved.

## Default config

The first load generates a commented `config/platinum/config.yml`. Without comments, it is roughly:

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
#      name: "Cloud Mirror"
#  - "987654321"

group_to_game_prefix: ""
only_when_players_online: true

filter_words:
  # The plugin writes a set of built-in default filter words on first generation;
  # edit this list as needed.

format:
  game_to_group: "<{player}> {message}"
  group_to_game: "[{group}] {sender}: {message}"
  join: "🟢 {player} joined Ionia"
  leave: "🔴 {player} defected to Noxus"
```

## Satori connection (provided by [Palladium](https://github.com/HzSKYMirror/Palladium))

Since v26.12.20, this plugin no longer connects to Satori directly. All connection parameters are configured in the
[Palladium](https://github.com/HzSKYMirror/Palladium)'s `config/palladium/config.yml`; see the
[Palladium](https://github.com/HzSKYMirror/Palladium) docs for details.

## Group settings

- `forward_groups`: **game → group** targets, multiple allowed
- `listen_groups`: **group → game** sources, multiple allowed

They are independent; the same group can appear in both.

> For **QQ official bots**, a group ID is a `group_openid` hash (e.g. `FDEExxx`),
> **not** the QQ group number. Method 1 to get it: add the bot to the group, @mention it with a message, set `debug: true`,
> and read `channel=...` from the log.

### Group name mapping (optional)

No separate `group_names` section is needed. Put `name` directly under the group ID in `listen_groups`;
omit it to auto-query the real group name from Satori and cache it:

```yaml
listen_groups:
  - FDEE23093075EAC19160F1E8378E61CD:
      name: "Cloud Mirror"
  - "987654321"          # just the group ID when no custom name is needed
```

The group ID must be followed by a colon (`FDEE...:`) and then an indented `name:`; if you write a bare
`- FDEE...` followed by `name:`, the plugin auto-fixes and rewrites the file.

## Group → game prefix and online gating

- `group_to_game_prefix`: only group messages starting with this prefix are forwarded into the game (prefix is stripped); **empty by default** (no prefix filtering)
- `only_when_players_online`: when `true`, group messages are not forwarded into the game if no players are online

## Filters

- `filter_words`: messages containing any keyword are not forwarded (both directions). The first generated config contains a set of built-in default filter words; set `filter_words` to `[]` to clear the list.
- Filtering is **always case-insensitive**; there is no separate toggle

## Message format

Customize under `format`. Placeholders:

| Placeholder | Meaning          |
| ----------- | ---------------- |
| `{player}`  | Player name      |
| `{message}` | Message          |
| `{sender}`  | Group nickname   |
| `{group}`   | Group ID or name |

Defaults:

```yaml
format:
  game_to_group: "<{player}> {message}"
  group_to_game: "[{group}] {sender}: {message}"
  join: "🟢 {player} joined Ionia"
  leave: "🔴 {player} defected to Noxus"
```

## Reloading config

After editing `config.yml`, run `!!MCDR reload plugin platinum`.

## Notes

- Player chat is parsed from MCDR `GeneralInfo` (`info.is_player`); lines starting with `/` or `!!` are not forwarded.
- `§` color codes are **always** stripped before forwarding; invisible control chars in nicknames are cleaned too.

## License

Licensed under the [GNU Affero General Public License v3.0](https://github.com/HzSKYMirror/Platinum/tree/main/LICENSE) (AGPL-3.0).

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [Platinum-26.12.25.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.25) | 26.12.25 | 2026/12/27 12:05:20 | 29.58KB | 3 | [Download](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.25/Platinum-26.12.25.mcdr) |
| [Platinum-26.12.21.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.21) | 26.12.21 | 2026/12/20 23:18:04 | 29.72KB | 3 | [Download](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.21/Platinum-26.12.21.mcdr) |
| [Platinum-26.12.20.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.20) | 26.12.20 | 2026/12/20 00:26:31 | 29.72KB | 3 | [Download](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.20/Platinum-26.12.20.mcdr) |
| [Platinum-26.12.19.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.19) | 26.12.19 | 2026/12/18 19:15:45 | 35.12KB | 4 | [Download](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.19/Platinum-26.12.19.mcdr) |
| [Platinum-26.12.18.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.18) | 26.12.18 | 2026/12/18 19:13:34 | 35.12KB | 4 | [Download](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.18/Platinum-26.12.18.mcdr) |

