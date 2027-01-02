**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## mcdr_command_http_api

### Basic Information

- Plugin ID: `mcdr_command_http_api`
- Plugin Name: MCDR Command HTTP API
- Version: 1.1.1
  - Metadata version: 1.1.1
  - Release version: 1.1.1
- Total downloads: 160
- Authors: [Andy Zhang](https://github.com/AnzhiZhang)
- Repository: https://github.com/AnzhiZhang/MCDReforgedPlugins
- Repository plugin page: https://github.com/AnzhiZhang/MCDReforgedPlugins/tree/main/src/mcdr_command_http_api
- Labels: [`API`](/labels/api/readme.md)
- Description: Provide an interface for calling MCDR commands via HTTP

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [fastapi_mcdr](/plugins/fastapi_mcdr/readme.md) | ^2.0.0 |

### Requirements

| Python package | Requirement |
| --- | --- |

### Introduction

# MCDR Command HTTP API

> 提供 HTTP 调用 MCDR 命令的接口

## 依赖

| 插件 | 版本 |
| - | - |
| [fastapi_mcdr](https://github.com/AnzhiZhang/MCDReforgedPlugins/tree/main/src/fastapi_mcdr) | \>=2.0.0 |

## 配置

配置文件路径：`config/mcdr_command_http_api/config.json`

| 配置项 | 默认值 | 说明 |
| - | - | - |
| `token` | 随机生成 | 接口鉴权 Token，首次加载时自动生成 |

## 接口

所有接口均挂载在 `/mcdr_command_http_api` 路径下。

### 鉴权

请求时需在 HTTP Header 中携带 Bearer Token：

```http
Authorization: Bearer <token>
```

### POST /mcdr_command_http_api/execute

在 MCDR 命令系统中执行一条命令。

#### 请求体

```json
{
  "command": "!!MCDR status",
  "timeout": 2000
}
```

| 字段 | 类型 | 说明 |
| - | - | - |
| `command` | `string` | 要执行的 MCDR 命令 |
| `timeout` | `int` | 等待回复的最长时间（ms），默认 `2000`，为 `0` 时不等待，直接返回已收集的回复 |

#### 响应

```json
{
  "status": "ok",
  "command": "!!MCDR status",
  "reply": {
    "id": 1,
    "is_finished": false,
    "messages": [
      "MCDReforged version: 2.15.7",
      "MCDR state: Running",
      "Server state: Running",
      "Server startup: True",
      "Exit after server stops: True",
      "Rcon: Offline",
      "Plugin count: 5",
      "Server PID: 26804",
      "  cmd.exe: 26804",
      "  └── java.exe: 53608",
      "Info queue load: 0/2048",
      "Task queue load: 0/1048576",
      "Thread count: 13"
    ]
  }
}
```

#### reply 收集逻辑

- 大部分插件的命令均能正常响应：即命令回调函数正常释放了 `CommandSource`。
- 当 `timeout` 为 `0` 时不等待，但如果命令执行完时 `CommandSource` 已释放，`reply.is_finished` 仍为 `true`。
- 若命令回调函数执行结束后 `CommandSource` 未被释放，则不保证能收到全部消息，且在 `timeout` 毫秒后的消息会被丢弃，以下为可能的技术细节：
  - 命令回调函数将 `CommandSource` 放到了新的线程，命令回调函数返回后仍然通过 `CommandSource.reply` 回复消息。
  - 命令回调函数创建了 `CommandSource` 的作用域外部的应用，如将 `CommandSource` 放到了全局列表，且后续有其他方法通过 `CommandSource.reply` 回复消息。

#### reply 结构

| 字段 | 类型 | 说明 |
| - | - | - |
| `id` | int | 回复 ID |
| `is_finished` | bool | 是否返回了命令的全部回复。`true` 表示一定已收集全部回复，`false` 表示不保证回复完整性 |
| `messages` | list[str] | 回复消息 |

#### 错误码

| 状态码 | 说明 |
| - | - |
| `401` | Token 无效 |

## 在线调试

启动 MCDR 后访问 `http://<服务器IP>:8080/mcdr_command_http_api/docs` 可使用 Swagger UI 在线测试接口。

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [MCDRCommandHTTPAPI-v1.1.1.mcdr](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/tag/mcdr_command_http_api-v1.1.1) | 1.1.1 | 2026/12/27 01:04:21 | 2.21KB | 5 | [Download](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/download/mcdr_command_http_api-v1.1.1/MCDRCommandHTTPAPI-v1.1.1.mcdr) |
| [MCDRCommandHTTPAPI-v1.1.0.mcdr](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/tag/mcdr_command_http_api-v1.1.0) | 1.1.0 | 2026/12/26 21:39:33 | 2.21KB | 3 | [Download](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/download/mcdr_command_http_api-v1.1.0/MCDRCommandHTTPAPI-v1.1.0.mcdr) |
| [MCDRCommandHTTPAPI-v1.0.0.mcdr](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/tag/mcdr_command_http_api-v1.0.0) | 1.0.0 | 2026/04/18 01:19:12 | 1.55KB | 152 | [Download](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/download/mcdr_command_http_api-v1.0.0/MCDRCommandHTTPAPI-v1.0.0.mcdr) |

