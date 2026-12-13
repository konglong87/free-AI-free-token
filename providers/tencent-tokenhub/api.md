# TokenHub API

按[快速入门](https://cloud.tencent.com/document/product/1823/130058)领取体验包，保持后付费关闭，创建可访问目标模型的 API Key，存入 `TENCENT_TOKENHUB_API_KEY`。

```sh
curl -sS https://tokenhub.tencentmaas.com/v1/chat/completions \
  -H "Authorization: Bearer ${TENCENT_TOKENHUB_API_KEY:?请设置 TokenHub 密钥}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"hy4-flash","messages":[{"role":"user","content":"你好"}]}'
```

OpenAI 兼容 Base URL：`https://tokenhub.tencentmaas.com/v1`。真实调用待核验。
