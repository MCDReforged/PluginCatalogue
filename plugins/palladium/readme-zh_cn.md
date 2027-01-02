[English](readme.md) | **中文**

\>\>\> [回到索引](/readme-zh_cn.md)

## palladium

### 基本信息

- 插件 ID: `palladium`
- 插件名: Palladium
- 版本: 26.12.25
  - 元数据版本: 26.12.25
  - 发布版本: 26.12.25
- 总下载量: 10
- 作者: [云镜之端](https://www.skymirror.top)
- 仓库: https://github.com/HzSKYMirror/Palladium
- 仓库插件页: https://github.com/HzSKYMirror/Palladium/tree/main
- 标签: [`API`](/labels/api/readme-zh_cn.md)
- 描述: 钯 — Satori连接API：连接Satori服务端，提供收发消息、群名查询与事件订阅接口，供其它插件复用。QQ官方机器人/Telegram等平台均可转成Satori协议

### 插件依赖

| 插件 ID | 依赖需求 |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | \>=2.6.0 |

### 包依赖

| Python 包 | 依赖需求 |
| --- | --- |
| [websocket-client](https://pypi.org/project/websocket-client) | \>=1.6 |

```
pip install "websocket-client>=1.6"
```

### 介绍

# Palladium（钯）

简体中文 | [English](https://github.com/HzSKYMirror/Palladium/tree/main/README.en.md)

MCDReforged 插件：基于 **Satori 协议** 的连接 API。只负责连接 Satori 服务端并提供收发消息接口，不处理业务逻辑；业务插件（如 [Platinum（铂）](https://github.com/HzSKYMirror/Platinum)）通过本插件实现群服互联。

> ✅ **支持 QQ 官方机器人**（platform `qq`，如 llbot 等适配器）。QQ 官方群的 ID 是 `group_openid`（哈希），不是 QQ 群号。

## 功能

- WebSocket `/v1/events` 接收 Satori 事件，HTTP `/v1/message.create` 发送消息
- 自动识别登录账号（platform / self_id），支持配置覆盖
- 断线自动重连，可设最大连续失败次数。每 10 秒发送 Satori 心跳，等待 READY 或 PONG 超时后重连
- 发消息自动做 XML 转义（`& < >`），业务插件无需关心 Satori content 格式
- 可配置 `debug` 开关，开启后输出配置、重连等详细日志

## 公开 API

业务插件中：

```python
palladium = server.get_plugin_instance("palladium")
```

模块上可直接调用：

| 函数                                                                              | 说明                                     |
| ------------------------------------------------------------------------------- | -------------------------------------- |
| `get_api()`                                                                     | 获取 `PalladiumAPI` 对象（见下文，推荐）           |
| `get_connected() -> bool` / `get_platform()` / `get_self_id()` / `get_logins()` | 连接状态与登录身份                              |
| `send_message(channel_id, content) -> bool`                                     | 成功入队返回 True。身份不完整、客户端已停止或队列已满时返回 False |
| `fetch_channel_name(channel_id) -> Optional[str]`                               | 查询群名，失败返回 None                         |
| `prefetch_channel_name(channel_id) -> Optional[str]`                            | 命中缓存时返回群名，否则在后台查询，缓存有效期 30 秒           |
| `add_listener(callback)` / `remove_listener(callback)`                          | 订阅/退订事件，`callback(event: dict)`        |

`get_api()` 返回的 `PalladiumAPI` 对象还提供属性 `connected` / `platform` / `self_id` / `logins` / `available`，
以及同名方法 `send_message` / `fetch_channel_name` / `add_listener` / `remove_listener`。

`event` 是 Satori op:0 EVENT 的原始 body（如 `{"type": "message-created", "message": {...}}`）。**回调在 WS 接收线程执行，请勿做耗时操作。**

示例：

```python
def on_satori_event(event: dict):
    if event.get("type") != "message-created":
        return
    # 处理消息...

palladium.add_listener(on_satori_event)
palladium.send_message("GROUP_OPENID", "hello")
```

## 安装 / 升级 配置

```bash
# 安装
!!MCDR plugin install palladium
# 更新
!!MCDR plugin install -U palladium
```

首次加载生成 `config/palladium/config.yml`：

```yaml
enabled: true
debug: false         # 调试：输出配置、重连等详细日志
satori:
  host: "127.0.0.1"
  port: 5600
  token: ""            # 留空回退环境变量 PALLADIUM_SATORI_TOKEN
  platform: ""         # 留空使用 READY 第一个登录账号
  self_id: ""
  secure: false        # true = https / wss
  reconnect_min_seconds: 1.0
  reconnect_max_seconds: 30.0
  max_reconnect_times: 10
```

Python 依赖：`websocket-client`。

## 开发测试致谢

开发与联调所用 Satori 服务端由 **[linyuchen/llbot](https://github.com/linyuchen/llbot)** 提供。

## 许可证

本项目基于 [AGPL-3.0](https://github.com/HzSKYMirror/Palladium/tree/main/LICENSE) 许可证开源。
欢迎基于本项目的扩展开发

### 下载

> [!IMPORTANT]
> 使用插件之前，先阅读仓库中的 README。

| 文件 | 版本 | 上传时间 (UTC) | 大小 | 下载数 | 操作 |
| --- | --- | --- | --- | --- | --- |
| [Palladium-26.12.25.mcdr](https://github.com/HzSKYMirror/Palladium/releases/tag/v26.12.25) | 26.12.25 | 2026/12/27 12:05:16 | 25.51KB | 4 | [下载](https://github.com/HzSKYMirror/Palladium/releases/download/v26.12.25/Palladium-26.12.25.mcdr) |
| [Palladium-26.12.21.mcdr](https://github.com/HzSKYMirror/Palladium/releases/tag/v26.12.21) | 26.12.21 | 2026/12/20 23:18:02 | 24.49KB | 3 | [下载](https://github.com/HzSKYMirror/Palladium/releases/download/v26.12.21/Palladium-26.12.21.mcdr) |
| [Palladium-26.12.20.mcdr](https://github.com/HzSKYMirror/Palladium/releases/tag/v26.12.20) | 26.12.20 | 2026/12/20 00:26:29 | 24.44KB | 3 | [下载](https://github.com/HzSKYMirror/Palladium/releases/download/v26.12.20/Palladium-26.12.20.mcdr) |

