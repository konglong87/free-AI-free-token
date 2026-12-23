# AionLabs API

在[控制台](https://www.aionlabs.ai/accounts/signup/?next=%2Fapp%2Fapi-keys%2F)完成注册并验证支付卡后创建 API Key：

```sh
export AION_LABS_API_KEY="<你的 AionLabs API Key>"
```

调用示例：

```sh
curl -sS 'https://api.aionlabs.ai/v1/chat/completions' \
  -H "Authorization: Bearer ${AION_LABS_API_KEY:?请设置 AionLabs API Key}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"aion-labs/aion-3.5","messages":[{"role":"user","content":"你好"}]}'
```

验证前调用会返回 403 `permission_error`；免费限额 15 RPM / 20,000 TPM / 每日 20,000 tokens。详见[速率限制](https://www.aionlabs.ai/docs/rate-limits/)。
