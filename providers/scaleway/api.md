# Scaleway API

按[官方文档](https://www.scaleway.com/en/docs/generative-apis/)在控制台创建 API Key，存入环境变量：

```sh
export SCALEWAY_API_KEY="<你的 Scaleway API Key>"
```

OpenAI 兼容调用：

```sh
curl -sS 'https://api.scaleway.ai/v1/chat/completions' \
  -H "Authorization: Bearer ${SCALEWAY_API_KEY:?请设置 Scaleway API Key}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"deepseek-v4.1-flash-1214","messages":[{"role":"user","content":"你好"}]}'
```

新客户 Serverless 免费额度为 1,000,000 tokens（最低计费单位 1,000 tokens），用完后按量计费；详见[常见问题](https://www.scaleway.com/en/docs/generative-apis/faq/)。
