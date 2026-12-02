# OpenCode 接入 TokenRouter

## 当前状态

按 OpenAI 兼容接口整理，**未实测**。

## 配置示例

在 `~/.config/opencode/opencode.json` 中增加自定义 provider（key 通过环境变量注入，不要写进文件）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "tokenrouter": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "TokenRouter",
      "options": {
        "baseURL": "https://api.tokenrouter.com/v1",
        "apiKey": "{env:TOKENROUTER_API_KEY}"
      },
      "models": {
        "deepseek/deepseek-v4.1-flash-1017-free": {
          "name": "DeepSeek V4.1 Flash 1017 (free)"
        }
      }
    }
  }
}
```

```bash
export TOKENROUTER_API_KEY="你的 TokenRouter API key"
```

## 说明与待核验

- 模型 ID 要带 `-free` 后缀。
- 在 OpenCode 里选择 provider `tokenrouter` 与上述模型。
- 配置文件路径和字段以当前 OpenCode 版本文档为准，待核验。
- 流式与工具调用待核验。

## 验证记录

| 日期 | OpenCode 版本 | 模型 | 结果 | 备注 |
| --- | --- | --- | --- | --- |
| 2026-12-02 | 待核验 | `deepseek/deepseek-v4.1-flash-1017-free` | 待核验 | 未持有 key，未实测 |
