# Scaleway 模型

以下为 Serverless 可用的代表模型，模态与上下文来自官方[支持模型](https://www.scaleway.com/en/docs/generative-apis/model-capabilities/supported-models/)页。标注「图片理解」的模态包含 Vision。

| 模型 ID | 能力 | 上下文 |
| --- | --- | --- |
| `deepseek-v4.1-flash-1214` | 文本生成、图片理解 | 256k |
| `deepseek-v4.1-flash-1017` | 文本生成、图片理解 | 256k |
| `deepseek-v4-flash-0731` | 文本生成 | 256k |
| `glm-5.3` | 文本生成 | 256k |
| `glm-5.2` | 文本生成 | 256k |
| `qwen3.8-27b` | 文本生成、图片理解 | 256k |
| `qwen3.6-35b-a3b` | 文本生成、图片理解 | 256k |
| `gemma-4-26b-a4b-it` | 文本生成、图片理解 | 256k |
| `devstral-2-123b-instruct-2512` | 文本生成 | 200k（Serverless） |
| `gpt-oss-120b` | 文本生成 | 128k |
| `holo2-30b-a3b` | 文本生成、图片理解 | 22k |
| `qwen3.5-397b-a17b` | 文本生成、图片理解 | 250k |

官方页面另列有音频、OCR、Embeddings 等模型；旧版 `/v1/completions` 不支持。
