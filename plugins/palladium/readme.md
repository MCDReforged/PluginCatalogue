**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## palladium

### Basic Information

- Plugin ID: `palladium`
- Plugin Name: Palladium
- Version: 26.12.25
  - Metadata version: 26.12.25
  - Release version: 26.12.25
- Total downloads: 10
- Authors: [云镜之端](https://www.skymirror.top)
- Repository: https://github.com/HzSKYMirror/Palladium
- Repository plugin page: https://github.com/HzSKYMirror/Palladium/tree/main
- Labels: [`API`](/labels/api/readme.md)
- Description: Palladium - Satori connection API: connects to a Satori server and exposes send/receive, channel lookup and event subscription for other MCDR plugins.

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.6.0 |

### Requirements

| Python package | Requirement |
| --- | --- |
| [websocket-client](https://pypi.org/project/websocket-client) | \>=1.6 |

```
pip install "websocket-client>=1.6"
```

### Introduction

# Palladium

[简体中文](https://github.com/HzSKYMirror/Palladium/tree/main/README.md) | English

A MCDReforged plugin exposing a **Satori protocol** connection API. It only manages the Satori server connection and message send/receive; business plugins (e.g. [Platinum](https://github.com/HzSKYMirror/Platinum)) build features on top of it.

> ✅ **QQ official bots are supported** (platform `qq`, e.g. the llbot adapter). QQ official group IDs are `group_openid` hashes, not QQ group numbers.

## Features

- WebSocket `/v1/events` for events, HTTP `/v1/message.create` for sending
- Auto-discovers login identity (config can override `platform` / `self_id`)
- Automatic reconnect with a configurable retry limit and Satori heartbeats every 10 seconds
- Automatic XML escaping (`& < >`) on outgoing messages, so callers do not need to care
- Optional `debug` switch for detailed config and reconnect logs

## Public API

From any plugin:

```python
palladium = server.get_plugin_instance("palladium")
```

Direct module-level functions:

| Function                                                                        | Description                                                                           |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `get_api()`                                                                     | Get the `PalladiumAPI` object (recommended; see below)                                |
| `get_connected() -> bool` / `get_platform()` / `get_self_id()` / `get_logins()` | Connection state and login identity                                                   |
| `send_message(channel_id, content) -> bool`                                     | True when queued. Returns False for a missing identity, stopped client or full queue. |
| `fetch_channel_name(channel_id) -> Optional[str]`                               | Look up a group/channel name; None on failure                                         |
| `prefetch_channel_name(channel_id) -> Optional[str]`                            | Return a cached name or start a background lookup. Entries expire after 30 seconds.   |
| `add_listener(callback)` / `remove_listener(callback)`                          | Subscribe/unsubscribe, `callback(event: dict)`                                        |

The `PalladiumAPI` object from `get_api()` also exposes attributes `connected` / `platform` /
`self_id` / `logins` / `available`, plus the same methods listed above.

`event` is the raw Satori op:0 EVENT body (e.g. `{"type": "message-created", "message": {...}}`).
**Callbacks run on the WS receive thread — keep them fast.**

Example:

```python
def on_satori_event(event: dict):
    if event.get("type") != "message-created":
        return
    # handle message...

palladium.add_listener(on_satori_event)
palladium.send_message("GROUP_OPENID", "hello")
```

## Install / Upgrade / Config

```bash
# install
!!MCDR plugin install palladium
# update
!!MCDR plugin install -U palladium
```

First load generates `config/palladium/config.yml`:

```yaml
enabled: true
debug: false         # debug: detailed config and reconnect logs
satori:
  host: "127.0.0.1"
  port: 5600
  token: ""            # empty -> env var PALLADIUM_SATORI_TOKEN
  platform: ""         # empty -> first login from READY
  self_id: ""
  secure: false        # true = https / wss
  reconnect_min_seconds: 1.0
  reconnect_max_seconds: 30.0
  max_reconnect_times: 10
```

Python dependency: `websocket-client`.

## Credits

The Satori server used during development and testing is provided by
**[linyuchen/llbot](https://github.com/linyuchen/llbot)**.

## License

Licensed under the [GNU Affero General Public License v3.0](https://github.com/HzSKYMirror/Palladium/tree/main/LICENSE) (AGPL-3.0).
Extensions built on this project are welcome.

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [Palladium-26.12.25.mcdr](https://github.com/HzSKYMirror/Palladium/releases/tag/v26.12.25) | 26.12.25 | 2026/12/27 12:05:16 | 25.51KB | 4 | [Download](https://github.com/HzSKYMirror/Palladium/releases/download/v26.12.25/Palladium-26.12.25.mcdr) |
| [Palladium-26.12.21.mcdr](https://github.com/HzSKYMirror/Palladium/releases/tag/v26.12.21) | 26.12.21 | 2026/12/20 23:18:02 | 24.49KB | 3 | [Download](https://github.com/HzSKYMirror/Palladium/releases/download/v26.12.21/Palladium-26.12.21.mcdr) |
| [Palladium-26.12.20.mcdr](https://github.com/HzSKYMirror/Palladium/releases/tag/v26.12.20) | 26.12.20 | 2026/12/20 00:26:29 | 24.44KB | 3 | [Download](https://github.com/HzSKYMirror/Palladium/releases/download/v26.12.20/Palladium-26.12.20.mcdr) |

