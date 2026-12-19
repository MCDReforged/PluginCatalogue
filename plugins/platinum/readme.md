**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## platinum

### Basic Information

- Plugin ID: `platinum`
- Plugin Name: Platinum
- Version: 26.12.19
  - Metadata version: 26.12.19
  - Release version: 26.12.19
- Total downloads: 6
- Authors: [云镜之端](https://www.skymirror.top)
- Repository: https://github.com/HzSKYMirror/Platinum
- Repository plugin page: https://github.com/HzSKYMirror/Platinum/tree/main
- Labels: [`Tool`](/labels/tool/readme.md), [`Information`](/labels/information/readme.md)
- Description: Platinum - bridge Minecraft server chat and Satori-based group chats: bidirectional forwarding with filters, formats, required prefix and per-group listen/forward settings.

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.6.0 |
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
> Its group ID is a `group_openid` hash (e.g. `FDEE23093075EAC19160F1E8378E61CD`), **not** the QQ group number.
> QQ official group bots usually only receive messages when @mentioned; proactive sending may also be platform-limited.

## Features

- ✅ **QQ official bots supported** (platform `qq`)
- Satori protocol (WebSocket `/v1/events` for events, HTTP `/v1/message.create` for sending)
- Game → Group: player chat, join, leave
- Group → Game: forward group messages into the server (optionally require a prefix)
- Filter words: messages containing any keyword are not forwarded (both directions, case-insensitive by default)
- Message format: configurable templates per direction / event
- Multiple groups: forward groups (game→group) and listen groups (group→game) are configured separately
- Listen groups may define a custom display `name`, so `[GroupName]` looks clean in game
- Only forward group messages into the game when players are online (requires `online_player_api`)
- Auto-reconnect on disconnect, with a cap on consecutive retries to avoid wasting resources

## Credits

The Satori server used during development and testing is provided by
**[linyuchen/llbot](https://github.com/linyuchen/llbot)**.

## Requirements

Install these MCDR plugins (e.g. `!!MCDR plugin install <id>` from the MCDR console):

- `online_player_api`: provides `get_player_list()`

Python dependency:

```bash
pip install websocket-client
```

> `requests` ships with MCDReforged; no separate install needed.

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

## Satori connection

| Field                                                    | Description                                                                                                                                           |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `satori.host` / `satori.port`                            | Satori server address, default `127.0.0.1:5600`                                                                                                       |
| `satori.token`                                           | Access token (`Authorization: Bearer <token>`), stored in plain text in `config.yml`; empty by default, falls back to env var `PLATINUM_SATORI_TOKEN` |
| `satori.platform`                                        | Bot platform (e.g. `qq`); empty = use the first login from READY                                                                                      |
| `satori.self_id`                                         | Bot self ID; empty = same as above                                                                                                                    |
| `satori.secure`                                          | Use `https / wss`                                                                                                                                     |
| `satori.reconnect_min_seconds` / `reconnect_max_seconds` | Reconnect backoff (seconds), lower / upper bounds of exponential backoff                                                                              |
| `satori.max_reconnect_times`                             | Max **consecutive** reconnect attempts, default `10`; when exceeded, reconnecting stops until the plugin is restarted (`<=0` = unlimited)             |

`token` is empty by default: fill it in `config.yml` or set `PLATINUM_SATORI_TOKEN`; with an empty token the plugin
will not connect. `platform` / `self_id` may be left empty. The retry counter only increases for consecutive
failures where no session was ever established; once a session connects, the counter resets.

## Group settings

- `forward_groups`: **game → group** targets, multiple allowed
- `listen_groups`: **group → game** sources, multiple allowed

They are independent; the same group can appear in both.

> For **QQ official bots**, a group ID is a `group_openid` hash (e.g. `FDEE23093075EAC19160F1E8378E61CD`),
> **not** the QQ group number. To get it: add the bot to the group, @mention it with a message, set `debug: true`,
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

Inline `- "ID": "Name"`, explicit `- {id: "ID", name: "Name"}` and bare IDs are also accepted.
The group ID must be followed by a colon (`FDEE...:`) and then an indented `name:`; if you write a bare
`- FDEE...` followed by `name:`, the plugin auto-fixes and rewrites the file.

## Group → game prefix and online gating

- `group_to_game_prefix`: only group messages starting with this prefix are forwarded into the game (prefix is stripped); **empty by default** (no prefix filtering)
- `only_when_players_online`: when `true`, group messages are not forwarded into the game if no players are online

## Filters and debug

- `filter_words`: messages containing any keyword are not forwarded (both directions); defaults to `fuck`, `操`, `shit`, `台湾`
- Filtering is **always case-insensitive**; there is no separate toggle
- `debug`: at the top of the config (right under `enabled`); when `true`, logs the channel/guild/sender of every received group message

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

> Satori `message.content` is an XML fragment, so `<` `>` `&` would be parsed as tags. The plugin
> **auto-escapes** outgoing text before sending, so `game_to_group: "<{player}> {message}"` renders as
> `<PlayerName> message` in the group instead of being swallowed.

## Reloading config

After editing `config.yml`, run `!!MCDR reload plugin platinum` (this plugin registers no in-game commands).

## Notes

- Player chat is parsed from MCDR `GeneralInfo` (`info.is_player`); lines starting with `/` are not forwarded.
- `§` color codes are **always** stripped before forwarding (not configurable); invisible control chars in nicknames are cleaned too.
- Group messages are delivered in game via a server-wide broadcast (`say`).

## License

Licensed under the [GNU Affero General Public License v3.0](https://github.com/HzSKYMirror/Platinum/tree/main/LICENSE) (AGPL-3.0).

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [Platinum-26.12.19.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.19) | 26.12.19 | 2026/12/18 19:15:45 | 35.12KB | 3 | [Download](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.19/Platinum-26.12.19.mcdr) |
| [Platinum-26.12.18.mcdr](https://github.com/HzSKYMirror/Platinum/releases/tag/v26.12.18) | 26.12.18 | 2026/12/18 19:13:34 | 35.12KB | 3 | [Download](https://github.com/HzSKYMirror/Platinum/releases/download/v26.12.18/Platinum-26.12.18.mcdr) |

