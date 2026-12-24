# IBM watsonx.ai

IBM Cloud 的模型平台。Lite 计划每月提供 300,000 tokens 基础模型推理额度（1,000 tokens = 1 RU），另含 20 CUH、2 inference requests/s。接口为 watsonx.ai REST API（`/ml/v1/chat/completions`），需用 IAM Bearer Token 并传 `project_id` 或 `space_id`；不能只改 Base URL 就当 OpenAI 接口用，接入前需适配。另有预览版 Model Gateway 路径 `/ml/gateway/v1/chat/completions`，未实测。注册 IBM Cloud 需信用卡验证身份（联合登录是否需要未说明）。

[模型列表](models.md) · [调用示例](api.md) · [客户端接入](integrations/) · [官方来源](official-links.md)
