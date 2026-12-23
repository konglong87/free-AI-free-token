# AMD Radeon Cloud API

按 [Token Factory 指南](https://amd-aim.github.io/radeon-cloud-docs/guides/token-factory/)注册并开通服务，生成 `rc-` 开头的 API Key：

```sh
export AMD_RADEON_CLOUD_API_KEY="rc-..."
```

OpenAI 兼容调用：

```sh
curl -sS 'https://developer.amd.com.cn/radeon/api/v1/chat/completions' \
  -H "Authorization: Bearer ${AMD_RADEON_CLOUD_API_KEY:?请设置 AMD Token Factory API Key}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"DeepSeek-V4.1-Flash","messages":[{"role":"user","content":"你好"}]}'
```

Anthropic Messages 端点：

```sh
curl -sS 'https://developer.amd.com.cn/radeon/api/v1/messages' \
  -H "x-api-key: ${AMD_RADEON_CLOUD_API_KEY:?请设置 AMD Token Factory API Key}" \
  -H 'anthropic-version: 2023-06-01' \
  -H 'Content-Type: application/json' \
  -d '{"model":"DeepSeek-V4.1-Flash","max_tokens":64,"messages":[{"role":"user","content":"你好"}]}'
```

查询每日用量与限额：`GET https://developer.amd.com.cn/radeon/api/v1/usage`。具体认证头以[认证方式](https://amd-aim.github.io/radeon-cloud-docs/api/authentication/)为准。
