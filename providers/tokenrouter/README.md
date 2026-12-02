# TokenRouter

## 当前状态

- 文档状态：已实测通过（2026-12-02）
- 免费模型状态：带 `-free` 后缀的模型输入输出 $0，节日优惠，未公布结束日期
- 最后核验日期：2026-12-02

## 一句话说明

TokenRouter 是统一多模型的 API 聚合平台：一个 API key、统一的请求格式访问不同模型。当前提供免费的 DeepSeek V4.1 Flash 1017。

## 免费模型

- **DeepSeek V4.1 Flash 1017**（`deepseek/deepseek-v4.1-flash-1017-free`）：本目录推荐的免费 DeepSeek 模型。
- **Nemotron 3 Nano Omni 30B 推理版**（`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`）。

## 快速开始

1. 打开 https://www.tokenrouter.com/ 注册并登录。
2. 在 API Keys 页面创建 key。
3. 在模型页复制带 `-free` 的模型 ID。
4. 使用 Base URL `https://api.tokenrouter.com/v1`，配置 key 与模型 ID。

## 核心信息

- 官网：https://www.tokenrouter.com/
- 接入地址：https://api.tokenrouter.com/v1
- Chat completions endpoint：`https://api.tokenrouter.com/v1/chat/completions`
- 是否 OpenAI-compatible：是
- 推荐免费模型：`deepseek/deepseek-v4.1-flash-1017-free`
- 核验状态：已用真实 key 实测通过；注册无需信用卡

## 目录

- [官方链接](official-links.md)
- [模型列表](models.md)
- [API 接入](api.md)
- [Claude Code 接入](integrations/claude-code.md)
- [OpenClaw 接入](integrations/openclaw.md)
- [OpenCode 接入](integrations/opencode.md)
- [Codex 接入](integrations/codex.md)
- [Hermes 接入](integrations/hermes.md)
