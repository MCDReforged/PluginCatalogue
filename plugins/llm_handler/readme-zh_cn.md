[English](readme.md) | **中文**

\>\>\> [回到索引](/readme-zh_cn.md)

## llm_handler

### 基本信息

- 插件 ID: `llm_handler`
- 插件名: LLM Handler
- 版本: 1.0.0
  - 元数据版本: 1.0.0
  - 发布版本: 1.0.0
- 总下载量: 7
- 作者: [Andy Zhang](https://github.com/AnzhiZhang)
- 仓库: https://github.com/AnzhiZhang/MCDReforgedPlugins
- 仓库插件页: https://github.com/AnzhiZhang/MCDReforgedPlugins/tree/main/src/llm_handler
- 标签: [`服务端处理器`](/labels/handler/readme-zh_cn.md)
- 描述: 使用大语言模型解析服务端输出

### 插件依赖

| 插件 ID | 依赖需求 |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | ^2.13.0 |

### 包依赖

| Python 包 | 依赖需求 |
| --- | --- |

### 介绍

# LLM Handler

[English](https://github.com/AnzhiZhang/MCDReforgedPlugins/tree/main/src/llm_handler/README.md)

> 使用大语言模型解析服务端输出。

本插件提供一个[服务端处理器](https://docs.mcdreforged.com/zh-cn/latest/customize/handler.html)，将每行输出发送给大语言模型，根据其回答填写时间、日志等级、内容和玩家，并识别以下事件：玩家加入 / 离开、服务端版本 / 地址、启动完成、RCON 启动、服务端关闭。

如果请求失败，会输出一条警告，并将该行以未解析的形式继续传递。

## 使用方法

安装插件，编辑 `config/llm_handler/config.json`，然后执行 `!!MCDR plugin reload llm_handler`。插件加载期间会覆盖 MCDR 的 `handler` 配置。

<!-- markdownlint-disable MD028 -->
> [!WARNING]
> 
> - **解析在 MCDR 主线程上同步进行。** 缓慢的模型会阻塞所有服务端输出的处理，API 无法连接时每行最多阻塞约 `timeout` 秒。请使用快速的接口，最好是本地接口。
> - 每一行未缓存的输出都是一次 API 请求，可能产生费用。只有完全相同的行才会命中缓存，而时间戳会使各行不同。
> - 所有服务端输出都会发送至所配置的 API，包括聊天内容和玩家 IP 地址。
> - 大语言模型会出错，玩家也可能通过聊天内容误导它。如果聊天消息被识别为其他玩家发送，其中的 MCDR 指令会以该玩家的权限执行，请在公开服务器上谨慎使用。

> [!NOTE]
> 
> - 同一时间只有一个插件提供的处理器生效。如果多个插件都注册了处理器，MCDR 会使用第一个并输出警告。
> - 建议将 MCDR 配置中的 `handler_detection` 设为 `false`。该检测会再次解析每一行，如果该行未被缓存则会重复请求。
<!-- markdownlint-enable MD028 -->

## 配置

```json
{
    "base_url": "https://api.openai.com/v1",
    "api_key": "",
    "model": "gpt-4o-mini",
    "timeout": 10.0,
    "temperature": 0.0,
    "max_tokens": 1024,
    "cache_size": 512
}
```

| 配置项 | 说明 |
| - | - |
| base_url | 任意 OpenAI 兼容 API 的地址，是否包含 `/chat/completions` 均可，例如 Ollama 为 `http://127.0.0.1:11434/v1` |
| api_key | API 密钥，不需要则留空 |
| model | 模型名称 |
| timeout | 请求超时时间，单位为秒 |
| temperature | 采样温度，推荐 `0.0` |
| max_tokens | 最大输出 token 数，较长的行需要更大的值 |
| cache_size | 缓存的已解析行数，`0` 为禁用 |

### 下载

> [!IMPORTANT]
> 使用插件之前，先阅读仓库中的 README。

| 文件 | 版本 | 上传时间 (UTC) | 大小 | 下载数 | 操作 |
| --- | --- | --- | --- | --- | --- |
| [LLMHandler-v1.0.0.mcdr](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/tag/llm_handler-v1.0.0) | 1.0.0 | 2026/12/27 01:05:58 | 4.86KB | 7 | [下载](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/download/llm_handler-v1.0.0/LLMHandler-v1.0.0.mcdr) |

