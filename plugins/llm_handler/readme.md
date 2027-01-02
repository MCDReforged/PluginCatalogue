**English** | [中文](readme-zh_cn.md)

\>\>\> [Back to index](/readme.md)

## llm_handler

### Basic Information

- Plugin ID: `llm_handler`
- Plugin Name: LLM Handler
- Version: 1.0.0
  - Metadata version: 1.0.0
  - Release version: 1.0.0
- Total downloads: 7
- Authors: [Andy Zhang](https://github.com/AnzhiZhang)
- Repository: https://github.com/AnzhiZhang/MCDReforgedPlugins
- Repository plugin page: https://github.com/AnzhiZhang/MCDReforgedPlugins/tree/main/src/llm_handler
- Labels: [`Handler`](/labels/handler/readme.md)
- Description: Parse server output with an LLM

### Dependencies

| Plugin ID | Requirement |
| --- | --- |
| [mcdreforged](https://github.com/Fallen-Breath/MCDReforged) | ^2.13.0 |

### Requirements

| Python package | Requirement |
| --- | --- |

### Introduction

# LLM Handler

[简体中文](https://github.com/AnzhiZhang/MCDReforgedPlugins/tree/main/src/llm_handler/README.zh-CN.md)

> Parse server output with an LLM.

This plugin provides a [server handler](https://docs.mcdreforged.com/en/latest/customize/handler.html) that sends each line to an LLM, and uses the answer to fill in the time, logging level, content and player, and to detect these events: player joined / left, server version / address, startup done, RCON started and server stopping.

If a request fails, a warning is logged and the line is passed on unparsed.

## Usage

Install the plugin, edit `config/llm_handler/config.json`, then run `!!MCDR plugin reload llm_handler`. The `handler` option of MCDR is overridden while the plugin is loaded.

<!-- markdownlint-disable MD028 -->
> [!WARNING]
> 
> - **Lines are parsed synchronously on the MCDR main thread.** A slow LLM blocks all server output processing, by up to about `timeout` seconds per line when the API is unreachable. Use a fast endpoint, preferably a local one.
> - Every uncached line is one API request, which may cost money. Only identical lines hit the cache, and a timestamp makes lines different.
> - All server output, including chat and player IP addresses, is sent to the configured API.
> - LLMs make mistakes, and players can try to mislead them through chat. A chat line attributed to the wrong player runs MCDR commands with that player's permission, so be careful on public servers.

> [!NOTE]
> 
> - Only one plugin-provided handler is active at a time. If several plugins register one, MCDR uses the first and logs a warning.
> - It is recommended to set `handler_detection` to `false` in the MCDR config. Detection parses each line again, which repeats the request if the line is not cached.
<!-- markdownlint-enable MD028 -->

## Config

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

| Option | Description |
| - | - |
| base_url | URL of any OpenAI-compatible API, with or without `/chat/completions`, such as `http://127.0.0.1:11434/v1` for Ollama |
| api_key | API key, leave empty if not required |
| model | Model name |
| timeout | Request timeout in seconds |
| temperature | Sampling temperature, `0.0` is recommended |
| max_tokens | Maximum output tokens, long lines need more |
| cache_size | Number of parsed lines to cache, `0` to disable |

### Download

> [!IMPORTANT]
> Read the README file in plugin repository before using it.

| File | Version | Upload Time (UTC) | Size | Downloads | Operations |
| --- | --- | --- | --- | --- | --- |
| [LLMHandler-v1.0.0.mcdr](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/tag/llm_handler-v1.0.0) | 1.0.0 | 2026/12/27 01:05:58 | 4.86KB | 7 | [Download](https://github.com/AnzhiZhang/MCDReforgedPlugins/releases/download/llm_handler-v1.0.0/LLMHandler-v1.0.0.mcdr) |

