# 快手万擎模型

以下为[模型服务价格](https://www.streamlake.com/document/WANQING/mdsorb4ejjptsmfyrn)中当前在线推理可用的代表模型。实际请求时 `model` 需填写控制台在线推理接入点 ID（`ep-...`），不是下表模型名称。

| 系列 | 模型名称 / 控制台模型 | 上下文 |
| --- | --- | --- |
| DeepSeek | `DeepSeek-V4.1-Flash`、`DeepSeek-V4.1-Flash-1017`、`DeepSeek-V4-Flash`、`DeepSeek-V4-Pro` | 1M |
| Qwen | `Qwen3.5-397B-A17B`、`Qwen3.6-27B`、`Qwen3.6-35B-A3B` | 256K |
| 月之暗面 | `Kimi-K3.1-Pro`（1024K）、`Kimi-K2.7-Code`（256K） | 256K–1024K |
| 智谱 | `GLM-5.3`、`GLM-5.3-Flash` | 1M |
| MiniMax | `MiniMax-M3.1-Flash` | 以控制台为准 |
| 小米 | `MiMo-V2.6-Pro` | 以控制台为准 |
| 腾讯混元 | `HY4-Flash` | 以控制台为准 |

调用前在控制台「模型服务 → 在线推理」新建推理服务，等待实例状态为「运行中」，复制接入点 ID 作为 `model`。免费券仅适用于在线推理，不适用于批量推理。
