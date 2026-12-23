# IBM watsonx.ai API

按[API 凭证](https://www.ibm.com/docs/en/SSYOK8/wsj/getting-started/wx-api-credentials.html)获取 IBM Cloud API Key，并在项目设置中确认 region 与 project_id：

```sh
export IBM_CLOUD_API_KEY="<你的 IBM Cloud API Key>"
export IBM_WATSONX_REGION="us-south"
export IBM_WATSONX_PROJECT_ID="<你的 project_id>"
```

用 API Key 换取 IAM Bearer Token：

```sh
export IBM_IAM_TOKEN="$(curl -sS -X POST 'https://iam.cloud.ibm.com/identity/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=urn:ibm:params:oauth:grant-type:apikey' \
  -d "apikey=${IBM_CLOUD_API_KEY:?请设置 IBM Cloud API Key}" \
  | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')"
```

调用 chat completions（注意区域域名和 `project_id`）：

```sh
curl -sS "https://${IBM_WATSONX_REGION:?请设置区域}.ml.cloud.ibm.com/ml/v1/chat/completions" \
  -H "Authorization: Bearer ${IBM_IAM_TOKEN:?请先获取 IAM Token}" \
  -H 'Content-Type: application/json' \
  -d "{\"model\":\"ibm/granite-4-h-small\",\"project_id\":\"${IBM_WATSONX_PROJECT_ID:?请设置 project_id}\",\"messages\":[{\"role\":\"user\",\"content\":\"你好\"}]}"
```

Lite 计划限制为每月 300,000 tokens 基础模型推理（1,000 tokens = 1 RU）、20 CUH、2 inference requests/s。详见 [REST API](https://www.ibm.com/docs/en/watsonx/saas?topic=resources-rest-api)。
