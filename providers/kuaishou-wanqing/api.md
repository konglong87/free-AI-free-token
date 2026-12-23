# 快手万擎 API

按[快速开始](https://www.streamlake.com/document/WANQING/me6yi4shauyxx5fhdtv)创建 API Key，并在「模型服务 → 在线推理」新建推理服务、复制接入点 ID（`ep-...`）。将 API Key 存入环境变量：

```sh
export WQ_API_KEY="<你的 API Key>"
export WQ_ENDPOINT_ID="ep-..."
```

调用示例（`model` 填接入点 ID）：

```sh
curl -sS 'https://wanqing.streamlakeapi.com/api/gateway/v1/endpoints/chat/completions' \
  -H "Authorization: Bearer ${WQ_API_KEY:?请设置万擎 API Key}" \
  -H 'Content-Type: application/json' \
  -d "{\"model\":\"${WQ_ENDPOINT_ID:?请设置接入点 ID}\",\"messages\":[{\"role\":\"user\",\"content\":\"你好\"}]}"
```

OpenAI 兼容 Base URL：`https://wanqing.streamlakeapi.com/api/gateway/v1/endpoints`。每周自动 smoke 未适配接入点 ID，需手动实测。
