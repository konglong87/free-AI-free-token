# 百炼 API

先开启「免费额度用完即停」，再创建[北京地域的百炼 API Key](https://help.aliyun.com/zh/model-studio/get-api-key)，存入环境变量 `ALIYUN_BAILIAN_API_KEY`。以下为低限流试用入口，不使用 Coding Plan 密钥。

```sh
curl -sS https://trial.cn-beijing.maas.aliyuncs.com/compatible-mode/v1/chat/completions \
  -H "Authorization: Bearer ${ALIYUN_BAILIAN_API_KEY:?请设置北京地域密钥}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen4-max","messages":[{"role":"user","content":"你好"}]}'
```

[各协议 Base URL](https://help.aliyun.com/zh/model-studio/base-url)；真实调用待核验。
