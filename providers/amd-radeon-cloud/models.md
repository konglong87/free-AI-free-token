# AMD Radeon Cloud 模型

以下为[模型总览](https://amd-aim.github.io/radeon-cloud-docs/models/overview/)中的对话模型（支持 `/v1/chat/completions`）。带「图片理解」的模型支持图片输入；「每日额度按点数计」为账号级共用限制。

| 模型 ID | 能力 | 上下文 |
| --- | --- | --- |
| `DeepSeek-V4.1-Flash` | 文本生成、图片理解、工具调用 | 1,048,576 |
| `DeepSeek-V4-Flash` | 文本生成 | 1,048,576 |
| `Qwen3.8-27B` | 文本生成、图片理解 | 262,144 |
| `Qwen4-35B-A3B` | 文本生成、图片理解 | 1,048,576 |
| `Qwen3.8-Flash-Next` | 文本生成 | 262,144 |
| `GLM-5.3-Flash` | 文本生成 | 262,144 |
| `MiMo-V2.6-Flash` | 文本生成、图片理解 | 1,048,576 |
| `MiniCPM5-2B` | 文本生成 | 131,072 |
| `MiniCPM-V-4.7-1B` | 文本生成、图片理解 | 262,144 |
| `MiniCPM-V-4.7-35B-A3B` | 文本生成、图片理解 | 262,144 |
| `Gemma-4-31B-IT` | 文本生成、图片理解 | 262,144 |
| `Hy4-flash` | 文本生成、图片理解 | 1,048,320 |

非对话模型使用专用端点：`MinerU2.5-Pro` → `/v1/ocr`，`OmniVoice` → `/v1/audio/speech`，`Clef` / `d3` / `d3-flash` → `/v1/systemone`。
