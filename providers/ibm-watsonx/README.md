# IBM watsonx.ai

IBM Cloud 的模型平台。Lite 计划每月提供 300,000 tokens 基础模型推理额度（1,000 tokens = 1 RU），另含 20 CUH、2 inference requests/s。接口为 watsonx.ai REST API（`/ml/v1/chat/completions`），需用 IAM Bearer Token 并传 `project_id` 或 `space_id`；不是原样 OpenAI 兼容，接入前需适配。

[模型列表](models.md) · [调用示例](api.md) · [客户端接入](integrations/) · [官方来源](official-links.md)
