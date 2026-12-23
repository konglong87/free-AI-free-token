# SambaNova API

按[API Key 与 URL](https://docs.sambanova.ai/docs/en/get-started/api-keys-urls)在 SambaCloud 创建 API Key：

```sh
export SAMBANOVA_API_KEY="<你的 SambaNova API Key>"
```

OpenAI 兼容调用：

```sh
curl -sS 'https://api.sambanova.ai/v1/chat/completions' \
  -H "Authorization: Bearer ${SAMBANOVA_API_KEY:?请设置 SambaNova API Key}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-oss-120b","messages":[{"role":"user","content":"你好"}]}'
```

Anthropic Messages 端点：

```sh
curl -sS 'https://api.sambanova.ai/v1/messages' \
  -H 'x-api-key: '"${SAMBANOVA_API_KEY:?请设置 SambaNova API Key}" \
  -H 'anthropic-version: 2023-06-01' \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-oss-120b","max_tokens":64,"messages":[{"role":"user","content":"你好"}]}'
```

Free Tier 限额为 20 RPM / 20 RPD / 200,000 TPD。详见[速率限制](https://docs.sambanova.ai/docs/en/models/rate-limits)。
