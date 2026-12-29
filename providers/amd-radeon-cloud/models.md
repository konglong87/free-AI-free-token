# AMD Radeon Cloud 模型

以下为[官方模型目录](https://amd-aim.github.io/radeon-cloud-docs/models/overview/)中支持 `/v1/chat/completions` 的 **16 个聊天模型（14 个在役、2 个已退役）**。`GET /v1/models` 是可用性的最终权威；模型页存在不代表当前已发布。

## 在役聊天模型（14 个）

| 模型 ID（`model` 字段） | 上下文 | 图片输入 | 默认思考 |
| --- | --- | :-: | :-: |
| `DeepSeek-V4-Flash` | 1,048,576 | ❌ | ❌ |
| `DeepSeek-V4.1-Flash` | 1,048,576 | ✅ | ❌ |
| `Qwen3.8-27B` | 262,144 | ✅ | ✅ |
| `ROCm-Handbook-27B` | 262,144 | ✅ | ❌ |
| `Qwen4-35B-A3B` | 1,048,576 | ✅ | ✅ |
| `Qwen3.8-Flash-Next` | 262,144 | ❌ | ✅ |
| `GLM-5.3-Flash` | 262,144 | ❌ | ✅ |
| `MiMo-V2.6-Flash` | 1,048,576 | ✅ | ✅ |
| `MiniCPM5-2B` | 131,072 | ❌ | ❌ |
| `MiniCPM-V-4.7-1B` | 262,144 | ✅ | ❌ |
| `MiniCPM-V-4.7-35B-A3B` | 262,144 | ✅ | ❌ |
| `Gemma-4-31B-IT` | 262,144 | ✅ | ❌ |
| `Hy4.1-flash` | 1,048,320 | ✅ | ✅ |
| `Muse-Glimmer-1.5-30B` | 1,048,576 | ✅ | ✅ |

**已退役（不在主清单，勿用于新调用）**：`DeepSeek-V4-Flash-Vision-Exp`（1,048,576，支持图片）、`Inkling-2-Mini`（131,072，支持图片）。

## 模型 ID 与别名

`model` 字段必须发送模型 ID，不要用卡片标题或 `name`。当前可用别名：

- `DeepSeek-V4.1-Flash-1214` → `DeepSeek-V4.1-Flash`
- `Hy4-flash` → `Hy4.1-flash`

其余模型的 ID、卡片标题与 `name` 一致，个别例外（如 `Gemma-4-31B-IT` 的 `name` 为 `Gemma 4 31B`、`Muse-Glimmer-1.5-30B` 的 `name` 为 `Muse Glimmer 1.5 30B`）以卡片 **Model** 字段为准。

## 结构化输出与工具调用

官方说明：**所有聊天模型**都支持 `response_format: {"type":"json_object"}`，以及通过 `tools` + `tool_choice` 的 function calling。`parallel_tool_calls` 各模型均接受，但是否一次返回多个 `tool_calls` 由模型自行决定，不要依赖。

## Thinking 与 `reasoning_effort`

- 默认会思考的模型：Qwen3.8-27B、Qwen4-35B-A3B、Qwen3.8-Flash-Next、GLM-5.3-Flash、MiMo-V2.6-Flash、Hy4.1-flash、Muse-Glimmer-1.5-30B。
- `MiMo-V2.6-Flash` 接受所有 `reasoning_effort` 值但不生效，`none` 也照样思考，无法关闭。
- `ROCm-Handbook-27B` 接受所有值但从不思考；`Muse-Glimmer-1.5-30B` 总是思考，`none`/`minimal` 等同 `low`。
- `MiniCPM5-2B` 直接作答，`reasoning_effort` 不适用。
- `MiniCPM-V-4.7-1B`、`MiniCPM-V-4.7-35B-A3B`、`Gemma-4-31B-IT` 改用 `chat_template_kwargs: {"enable_thinking": true}` 开启思考。
- 通用稳妥取值：`reasoning_effort: "medium"` 或直接省略（`low` 在部分模型上会 400）。各模型接受的档位见官方目录。

## 图片输入

支持图片的聊天模型，在 `content` 数组里放 `image_url` 内容块（`data:` 或 `https:` URL）。纯文本模型：`DeepSeek-V4-Flash`、`Qwen3.8-Flash-Next`、`GLM-5.3-Flash`、`MiniCPM5-2B`。要从 PDF/扫描件提取文字，用 `MinerU2.5-Pro`（按页计费，返回 Markdown）。

## 非聊天模型（专用端点）

| 模型 | 端点 | 输入 → 输出 | 计费 |
| --- | --- | --- | --- |
| `Qwen3-Embedding-8B` | `POST /v1/embeddings` | 文本 → 每条文本一个向量 | 输入 token |
| `MinerU2.5-Pro` | `POST /v1/ocr` | PDF 或图片 → Markdown | 按页 |
| `OmniVoice` | `POST /v1/audio/speech` | 文本（≤4096 字符）→ 音频 | 输入字符 |
| `Clef` / `d3` / `d3-flash` | `POST /v1/systemone` | 状态 + 可选图片/视频 + 选择题 → 各答案概率 | 输入 token |

## 计费与用量

Token Factory 按点数（pts）计量，点数不是金额、与 credits 独立，详见[用量与配额](https://amd-aim.github.io/radeon-cloud-docs/api/usage/)。费率按 pts/百万 token（除注明外），可能变动，以模型卡片当前值为准。文本/思考模型的输入费率约 0.035–0.28 pts/百万、输出约 0.07–0.56 pts/百万，另有缓存读取费率。
