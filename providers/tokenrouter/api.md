# TokenRouter API 接入

## 协议与地址

- OpenAI 兼容 Base URL：`https://api.tokenrouter.com/v1`
- 对话：`POST https://api.tokenrouter.com/v1/chat/completions`
- 模型列表：`GET https://api.tokenrouter.com/v1/models`（`Authorization: Bearer`）
- 鉴权：`Authorization: Bearer <TOKENROUTER_API_KEY>`
- Anthropic Messages 端点：未见官方说明
- 客户端处理 URL 的方式不同：有的只填根地址，有的需要 `/v1`，原始 HTTP 工具用完整路径

## 最小请求

```bash
export TOKENROUTER_API_KEY="<你的 TokenRouter API key>"
curl 'https://api.tokenrouter.com/v1/chat/completions' \
  -H "Authorization: Bearer ${TOKENROUTER_API_KEY}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"deepseek/deepseek-v4.1-flash-1017-free","messages":[{"role":"user","content":"你好"}]}'
```

已用真实 key 实测通过。

## 常见错误

| 错误 | 可能原因 | 处理方式 |
| --- | --- | --- |
| 401 | key 错误或未携带 | 重新创建 key，检查 Authorization 头 |
| 404 | 模型 ID 错误 | 到模型页复制带 `-free` 的完整 ID |
| 429 / 5xx | 免费算力有限，并发或限流 | 降低并发，稍后重试 |
