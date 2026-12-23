# IBM watsonx.ai 模型

以下为代表模型，模型 ID 与上下文来自官方[支持的模型](https://www.ibm.com/docs/en/watsonx/saas?topic=solutions-supported-foundation-models)页。请求时需在 `POST /ml/v1/chat/completions` 中使用对应模型 ID，并附带 `project_id` 或 `space_id`。

| 模型 ID | 能力 | 上下文 |
| --- | --- | --- |
| `ibm/granite-4-h-small` | 文本生成 | 131,072 |
| `meta-llama/llama-3-3-70b-instruct` | 文本生成 | 131,072 |
| `openai/gpt-oss-120b` | 文本生成 | 131,072 |
| `mistralai/mistral-small-3-1-24b-instruct-2503` | 文本生成 | 131,072 |
| `meta-llama/llama-4-maverick-17b-128e-instruct-fp8` | 文本生成 | 131,072 |

其他可用模型以控制台/官方支持列表为准。
