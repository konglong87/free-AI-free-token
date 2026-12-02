# Claude Code 接入 TokenRouter

## 当前状态

不支持直连。Claude Code 使用 Anthropic Messages 协议，TokenRouter 未见官方 Anthropic 端点；需自建协议转换代理，本目录未验证。

## 可用于配置的字段

| 字段 | 值 |
| --- | --- |
| API Key | 本人的 TokenRouter API key；不可提交到仓库 |
| OpenAI Base URL | `https://api.tokenrouter.com/v1` |
| Model ID | `deepseek/deepseek-v4.1-flash-1017-free` |

## 说明与待核验

- 不要把 `/chat/completions` 写进 Base URL。
- 先用短问答验证，再测试流式与工具调用。

## 验证记录

| 日期 | Claude Code 版本 | 模型 | 结果 | 备注 |
| --- | --- | --- | --- | --- |
| 2026-12-02 | 待核验 | 待核验 | 待核验 | 未持有 key，未实测 |
