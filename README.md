<h1 align="center">free-AI-free-token</h1>

<p align="center">免费 LLM 供应商、模型与 API 接入资料库</p>

<p align="center">
  <!-- providers-count:start --><a href="https://github.com/konglong87/free-AI-free-token"><img src="https://img.shields.io/badge/providers-26-2563eb?style=flat-square" alt="供应商数量"></a><!-- providers-count:end -->
  <a href="https://github.com/konglong87/free-AI-free-token/tree/main/providers"><img src="https://img.shields.io/badge/models-curated-059669?style=flat-square" alt="模型清单"></a>
  <a href="https://github.com/konglong87/free-AI-free-token"><img src="https://img.shields.io/badge/docs-Markdown-f59e0b?style=flat-square" alt="文档格式"></a>
  <!-- updated:start --><a href="https://github.com/konglong87/free-AI-free-token/commits/main"><img src="https://img.shields.io/badge/updated-2026--12--30-7c3aed?style=flat-square" alt="最后更新日期"></a><!-- updated:end -->
</p>

<p align="center">
  <a href="#免费供应商">浏览供应商</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#agent-接入--agent-quickstart">Agent 接入</a> ·
  <a href="readme-B.md">方案 B 预览</a> ·
  <a href="docs/architecture.md">架构说明</a> ·
  <a href="docs/contribution-guide.md">贡献指南</a>
</p>

<p align="center">
  <img src="providers/agnes/assets/agnes-free-models.png" width="280" alt="Agnes AI 免费模型证据截图">
  <img src="providers/sensenova/assets/sensenova-model-docs.png" width="280" alt="SenseNova 模型文档证据截图">
  <img src="providers/b-ai/assets/b-ai-free-models.png" width="280" alt="B.AI 免费模型证据截图">
</p>

<p align="center"><sub>证据图片来自仓库内已归档的供应商页面截图；详细来源见各供应商目录。</sub></p>

## 快速开始

| 目标 | 入口 |
| --- | --- |
| 选择免费模型 | [免费供应商](#免费供应商) · [模型文档](providers/) · [免费大模型合计](docs/free-models.md) |
| 查看目录优先版首页 | [readme-B.md](readme-B.md) |
| 获取接入地址 | 打开对应供应商的 `api.md` |
| 配置 Agent / Coding Client | 查看供应商目录下的 `integrations/` |
| 新增供应商 | [贡献指南](docs/contribution-guide.md) |

## Agent 接入 · Agent Quickstart

让 Agent 帮你挑供应商、带你注册、验证 key：把下面的提示词发给你的 Agent（Claude Code、Codex、OpenClaw 等均可）。

```text
请从 free-AI-free-token 仓库（https://github.com/konglong87/free-AI-free-token）里帮我挑一个免费 LLM 供应商，并带我完成注册和接入：

1. 读取 providers/*/provider.yaml（或在 tools/catalog 下运行 `go run . export`）。先问我的需求（是否要图片理解/工具调用、国内能否直连、能否接受绑卡/实名），再推荐 1~3 家，并说明免费条件和门槛。
2. 我选定后，用浏览器打开该家的注册链接（signup），带我走流程。账号密码、验证码、实名、绑卡、同意条款都由我本人操作，你不要代填。
3. 我拿到 API key 后，提醒我自己写进环境变量；不要让我把 key 发到聊天里，也不要写进代码或提交到仓库。
4. 按该家 api.md 里的 Base URL 和模型 ID，发一个最小的 /chat/completions 请求验证可用。
5. 我需要时，再按该目录 integrations/ 里的说明配置 Claude Code、Codex、OpenCode 等客户端。
```

<details>
<summary>English prompt</summary>

```text
Help me pick a free LLM provider from the free-AI-free-token repo (https://github.com/konglong87/free-AI-free-token), then walk me through signup and setup:

1. Read providers/*/provider.yaml (or run `go run . export` in tools/catalog). First ask what I need (image understanding / tool calling, reachable from my region, OK with a credit card / real-name verification), then recommend 1-3 providers with their free terms and requirements.
2. Once I choose, open that provider's signup link in the browser and guide me through it. I handle passwords, CAPTCHAs, identity verification, payment cards and terms of service myself; do not fill those in for me.
3. After I get an API key, remind me to put it in an environment variable myself. Never ask me to paste the key into chat, and never write it into code or commit it.
4. Using the Base URL and model ID from that provider's api.md, send a minimal /chat/completions request to confirm it works.
5. If I ask, configure Claude Code, Codex, OpenCode, etc. using that provider's integrations/ docs.
```

</details>

> Agent 只负责选型、导航和验证；注册与密钥始终由用户本人操作。每家的免费条件以 `provider.yaml` 与官方页面为准。

## 免费供应商

按左侧标签找能力，再看右侧对应的模型 ID；点击供应商名称进入目录。

**理解 ≠ 生成**：👁 图片理解是看图回答；🖼 文生图 / 图生图是生成图片；🎬 文生视频 / 图生视频是生成视频。[查看标签说明](docs/model-capabilities.md)。

标签只汇总仓库已收录的模型，不代表平台全部能力或永久免费承诺；免费条件、限流和核验状态以供应商目录及官方资料为准。标注「待核验」的能力不作已确认推荐。

<!-- providers:start -->
<table width="100%">
<thead>
<tr><th width="30%">供应商 · 免费能力</th><th width="70%">代表性模型 · 接入</th></tr>
</thead>
<tbody>
<tr>
<td valign="top"><a href="providers/zhipu-glm/"><strong>智谱 GLM</strong></a><br><sub>📝 文本生成<br>👁 图片理解<br>🖼 文生图<br>🎬 视频生成</sub></td>
<td valign="top"><strong>文本生成</strong><br><code>glm-4.7-flash</code><br><code>glm-4-flash-250414</code><br><br><strong>图片理解</strong><br><code>glm-4.6v-flash</code><br><code>glm-4.1v-thinking-flash</code><br><code>glm-4v-flash</code><br><br><strong>文生图</strong><br><code>cogview-3-flash</code><br><br><strong>视频生成</strong><br><code>cogvideox-flash</code><br><br><a href="https://open.bigmodel.cn/api/paas/v4/">API</a> · <a href="https://bigmodel.cn/">注册</a> · <a href="providers/zhipu-glm/models.md">完整模型</a><br><sub>状态：✅</sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/sensenova/"><strong>商汤 SenseNova</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：限时活动</sub></td>
<td valign="top"><strong>文本生成 · 图片理解</strong><br><strong>DeepSeek V4.1 Flash</strong><br><code>deepseek-flash</code><br><strong><code>kimi-k3</code></strong><br><br><strong>文本生成</strong><br><code>sensenova-6.7-flash-lite</code><br><code>glm-5.2</code><br><br><a href="https://token.sensenova.cn/v1">API</a> · <a href="https://www.sensenova.cn/">注册</a> · <a href="providers/sensenova/models.md">完整模型</a><br><sub>状态：✅ · <a href="https://platform.sensenova.cn/docs">官方模型文档</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/iflytek-spark/"><strong>科大讯飞星火</strong></a><br><sub>📝 文本生成</sub><br><br><sub>免费方式：一次性赠金</sub></td>
<td valign="top"><strong>文本生成 · 10 亿 Token 限时赠额</strong><br><code>spark-x2.6</code><br><br><a href="https://maas-api.cn-huabei-1.xf-yun.com/v2">API</a> · <a href="https://maas.xfyun.cn/">领取入口</a> · <a href="providers/iflytek-spark/models.md">完整模型</a><br><sub>状态：🟡 官方活动与接口已核对，领取条件 / 调用待实测 · <a href="providers/iflytek-spark/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/volcengine-ark/"><strong>火山方舟（豆包）</strong></a><br><sub>📝 文本生成<br>👁 图片理解<br>（待核验）</sub><br><br><sub>免费方式：一次性赠金</sub></td>
<td valign="top"><strong>文本生成 · 图片理解 · 新用户一次性额度，覆盖范围待核验（待核验）</strong><br><code>doubao-seed-2-0-mini-260428</code><br><br><strong>文本生成 · 图片理解（待核验）</strong><br><code>doubao-seed-2-1-lite-260915</code><br><code>doubao-seed-evolving</code><br><br><a href="https://ark.cn-beijing.volces.com/api/v3">API</a> · <a href="https://ark.volcengine.com/region:cn-beijing/apikey">注册</a> · <a href="providers/volcengine-ark/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对，控制台额度与调用待实测 · <a href="https://docs.volcengine.com/docs/ark/free-inference-quota">免费额度说明</a> · <a href="providers/volcengine-ark/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/siliconflow/"><strong>硅基流动（国内站）</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：长期免费<br>门槛：无需绑卡 · 需实名</sub></td>
<td valign="top"><strong>文本生成 · 永久免费，需实名认证</strong><br><code>Qwen/Qwen3-8B</code><br><br><strong>文本生成</strong><br><code>THUDM/GLM-Z1-9B-0414</code><br><br><strong>文本生成 · 图片理解</strong><br><code>Qwen/Qwen3.5-4B</code><br><br><strong>图片理解</strong><br><code>deepseek-ai/DeepSeek-OCR</code><br><br><a href="https://api.siliconflow.cn/v1">API</a> · <a href="https://cloud.siliconflow.cn">注册</a> · <a href="providers/siliconflow/models.md">完整模型</a><br><sub>状态：🟡 官方页面已核对，免费模型 ID 与限速待登录实测 · <a href="https://www.siliconflow.cn/pricing">价格页（免费标记）</a> · <a href="providers/siliconflow/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/modelscope/"><strong>ModelScope</strong></a><br><sub>📝 文本生成</sub></td>
<td valign="top"><strong>文本生成</strong><br><code>MiniMax/MiniMax-M2.5</code><br><code>qwen-qwen3-5-35b-a3b</code><br><code>qwen-qwen3-5-27b</code><br><br><a href="https://api-inference.modelscope.cn/v1">API</a> · <a href="https://modelscope.cn/">注册</a> · <a href="providers/modelscope/models.md">完整模型</a><br><sub>状态：🟡</sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/agnes/"><strong>Agnes AI</strong></a><br><sub>📝 文本生成<br>👁 图片理解<br>🖼 文生图<br>🖼 图生图<br>🎬 文生视频<br>🎬 图生视频</sub></td>
<td valign="top"><strong>文本生成 · 图片理解</strong><br><code>agnes-3.0-flash</code><br><br><strong>文本生成</strong><br><code>agnes-2.5-flash</code><br><br><strong>文生图 · 图生图</strong><br><code>agnes-image-2.5-flash</code><br><br><strong>文生图 · 图像编辑</strong><br><code>agnes-image-2.1-flash</code><br><br><strong>文生视频 · 图生视频</strong><br><code>agnes-video-2.5-flash</code><br><br><a href="https://apihub.agnes-ai.com/v1">API</a> · <a href="https://agnes-ai.com/">注册</a> · <a href="providers/agnes/models.md">完整模型</a><br><sub>状态：✅ · <a href="https://www.agnes-ai.com/zh-Hans/docs/pricing">官方定价</a> · <a href="providers/agnes/assets/agnes-free-models.png">模型截图</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/lg-exaone/"><strong>LG EXAONE</strong></a><br><sub>📝 文本生成</sub><br><br><sub>免费方式：限时活动</sub></td>
<td valign="top"><strong>文本生成 · 免费（非商用，Key 30 天有效）</strong><br><code>k-exaone_v2.5</code><br><br><a href="https://api.exaone.ai/v1">API</a> · <a href="https://docs.exaone.ai">申请入口</a> · <a href="providers/lg-exaone/models.md">完整模型</a><br><sub>状态：🟡 官方公告、接口与条款已核对，申请 / 调用待实测 · <a href="providers/lg-exaone/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/openrouter/"><strong>OpenRouter</strong></a><br><sub>📝 文本生成</sub><br><br><sub>免费方式：每日额度</sub></td>
<td valign="top"><strong>文本生成</strong><br><code>*:free</code> 模型（能力随具体模型变化）<br><br><a href="https://openrouter.ai/api/v1">API</a> · <a href="https://openrouter.ai/">注册</a> · <a href="providers/openrouter/models.md">完整模型</a><br><sub>状态：✅</sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/b-ai/"><strong>B.AI</strong></a><br><sub>📝 文本生成<br>👁 图片理解<br>（待核验）</sub></td>
<td valign="top"><strong>文本生成</strong><br><code>DeepSeek-V4-Flash</code><br><code>Hy3</code><br><br><strong>文本生成 · 图片理解（待核验）</strong><br><code>DeepSeek-V4-Flash-Vision-Exp</code><br><br><a href="https://api.b.ai/v1">API</a> · <a href="https://chat.b.ai/">注册</a> · <a href="providers/b-ai/models.md">完整模型</a><br><sub>状态：✅ · <a href="providers/b-ai/assets/b-ai-free-models.png">模型截图</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/nvidia-nim/"><strong>NVIDIA NIM</strong></a><br><sub>📝 文本生成</sub></td>
<td valign="top"><strong>文本生成</strong><br><code>z-ai/glm-5.2</code><br><code>poolside/laguna-xs-2.1</code><br><code>z-ai/glm-5.1</code><br><code>qwen/qwen3.5-397b-a17b</code><br><br><a href="https://integrate.api.nvidia.com/v1">API</a> · <a href="https://build.nvidia.com/">注册</a> · <a href="providers/nvidia-nim/models.md">完整模型</a><br><sub>状态：🟡</sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/groq/"><strong>Groq</strong></a><br><sub>📝 文本生成</sub></td>
<td valign="top"><strong>文本生成</strong><br><code>moonshotai/kimi-k2-instruct</code><br><code>moonshotai/kimi-k2-instruct-0905</code><br><code>groq/compound</code><br><br><a href="https://api.groq.com/openai/v1">API</a> · <a href="https://console.groq.com/">注册</a> · <a href="providers/groq/models.md">完整模型</a><br><sub>状态：🟡</sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/ai21-labs/"><strong>AI21 Labs</strong></a><br><sub>📝 文本生成</sub></td>
<td valign="top"><strong>文本生成</strong><br><code>jamba-large-1-7</code><br><code>jamba-mini-2</code><br><br><a href="https://api.ai21.com/studio/v1">API</a> · <a href="https://studio.ai21.com/">注册</a> · <a href="providers/ai21-labs/models.md">完整模型</a><br><sub>状态：🟡</sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/cerebras/"><strong>Cerebras</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：一次性赠金<br>门槛：需绑卡</sub></td>
<td valign="top"><strong>文本生成 · $5 一次性额度，30 天过期，需绑定支付方式</strong><br><code>gpt-oss-120b</code><br><br><strong>文本生成 · 图片理解</strong><br><code>qwen-3.8-27b</code><br><br><a href="https://api.cerebras.ai/v1">API</a> · <a href="https://cloud.cerebras.ai">注册</a> · <a href="providers/cerebras/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对，注册与调用待实测 · <a href="https://inference-docs.cerebras.ai/support/rate-limits">限流说明</a> · <a href="providers/cerebras/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/google-ai-studio/"><strong>Google AI Studio（Gemini）</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：长期免费<br>门槛：无需绑卡 · 有地区限制</sub></td>
<td valign="top"><strong>文本生成 · 图片理解 · 永久免费层，数据用于改进产品</strong><br><code>gemini-4-hydrogen</code><br><br><strong>文本生成</strong><br><code>gemini-3.8-flash</code><br><code>gemini-3.6-flash</code><br><code>gemini-3.5-flash-lite</code><br><br><a href="https://generativelanguage.googleapis.com/v1beta/openai/">API</a> · <a href="https://aistudio.google.com">注册</a> · <a href="providers/google-ai-studio/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对，免费层数值限额与调用待实测 · <a href="https://aistudio.google.com/docs/pricing">免费层定价</a> · <a href="providers/google-ai-studio/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/cloudflare-workers-ai/"><strong>Cloudflare Workers AI</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：每日额度</sub></td>
<td valign="top"><strong>文本生成 · 每日 10,000 Neurons 免费</strong><br><code>@cf/openai/gpt-oss-120b</code><br><br><strong>文本生成</strong><br><code>@cf/openai/gpt-oss-20b</code><br><br><strong>文本生成 · 图片理解</strong><br><code>@cf/google/gemma-4-26b-a4b-it</code><br><code>@cf/qwen/qwen3.8-27b</code><br><br><strong>文本生成</strong><br><code>@cf/zai-org/glm-4.7-flash</code><br><br><a href="https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1">API</a> · <a href="https://dash.cloudflare.com">注册</a> · <a href="providers/cloudflare-workers-ai/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对，账号注册与调用待实测 · <a href="https://developers.cloudflare.com/workers-ai/platform/pricing/">免费额度说明</a> · <a href="providers/cloudflare-workers-ai/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/cohere/"><strong>Cohere</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：长期免费</sub></td>
<td valign="top"><strong>文本生成 · Trial key 每月 1,000 次，不得商用</strong><br><code>command-a-03-2025</code><br><br><strong>文本生成</strong><br><code>command-a-reasoning-08-2025</code><br><code>north-mini-code-1.0</code><br><br><strong>文本生成 · 图片理解</strong><br><code>command-a-vision-07-2025</code><br><br><a href="https://api.cohere.ai/compatibility/v1">API</a> · <a href="https://dashboard.cohere.com/api-keys">注册</a> · <a href="providers/cohere/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对，注册与调用待实测；Trial key 不得商用 · <a href="https://docs.cohere.com/docs/rate-limits">限流说明</a> · <a href="providers/cohere/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/tokenrouter/"><strong>TokenRouter</strong></a><br><sub>📝 文本生成</sub><br><br><sub>免费方式：限时活动<br>门槛：无需绑卡</sub></td>
<td valign="top"><strong>文本生成</strong><br><strong>DeepSeek V4.1 Flash 1017</strong><br><code>deepseek/deepseek-v4.1-flash-1017-free</code><br><code>nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free</code><br><br><a href="https://api.tokenrouter.com/v1">API</a> · <a href="https://www.tokenrouter.com/">注册</a> · <a href="providers/tokenrouter/models.md">完整模型</a><br><sub>状态：✅ · <a href="https://www.tokenrouter.com/models">模型列表</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/aliyun-bailian/"><strong>阿里云百炼（北京）</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：一次性赠金<br>门槛：需实名 · 有地区限制</sub></td>
<td valign="top"><strong>文本生成 · 图片理解</strong><br><code>qwen4-max</code><br><br><a href="https://trial.cn-beijing.maas.aliyuncs.com/compatible-mode/v1">API</a> · <a href="https://bailian.console.aliyun.com/">控制台</a> · <a href="providers/aliyun-bailian/models.md">完整模型</a><br><sub>状态：🟡 新人 100 万 Token / 90 天；先开启用完即停。API 待实测</sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/tencent-tokenhub/"><strong>腾讯云 TokenHub（中国站）</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：一次性赠金<br>门槛：需实名</sub></td>
<td valign="top"><strong>文本生成 · 图片理解</strong><br><code>hy4-flash</code><br><code>hy4</code><br><br><a href="https://tokenhub.tencentmaas.com/v1">API</a> · <a href="https://cloud.tencent.com/document/product/1823/130053">领取入口</a> · <a href="providers/tencent-tokenhub/models.md">完整模型</a><br><sub>状态：🟡 2026-12-31 前领取，100 万 Token / 1 年；不开后付费，用完即停。API 待实测</sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/kuaishou-wanqing/"><strong>快手万擎（Vanchin）</strong></a><br><sub>📝 文本生成</sub><br><br><sub>免费方式：限时活动<br>门槛：需实名</sub></td>
<td valign="top"><strong>文本生成 · model 填控制台接入点 ID</strong><br><code>DeepSeek-V4.1-Flash</code><br><code>DeepSeek-V4.1-Flash-1017</code><br><code>DeepSeek-V4-Flash</code><br><code>DeepSeek-V4-Pro</code><br><code>Qwen3.5-397B-A17B</code><br><code>Kimi-K3.1-Pro</code><br><code>GLM-5.3</code><br><code>GLM-5.3-Flash</code><br><br><a href="https://wanqing.streamlakeapi.com/api/gateway/v1/endpoints">API</a> · <a href="https://console.streamlake.com/console/home/index">注册</a> · <a href="providers/kuaishou-wanqing/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对；需控制台接入点 ID，API 待实测 · <a href="https://www.streamlake.com/document/WANQING/mdsor5767ob7s796sp6">免费额度说明</a> · <a href="providers/kuaishou-wanqing/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/amd-radeon-cloud/"><strong>AMD Radeon Cloud Token Factory（中国站）</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：每日额度<br>门槛：有地区限制</sub></td>
<td valign="top"><strong>文本生成 · 图片理解 · 每日额度按点数计</strong><br><code>DeepSeek-V4.1-Flash</code><br><br><strong>文本生成 · 每日额度按点数计</strong><br><code>DeepSeek-V4-Flash</code><br><br><strong>文本生成 · 图片理解 · 每日额度按点数计</strong><br><code>Qwen3.8-27B</code><br><code>ROCm-Handbook-27B</code><br><code>Qwen4-35B-A3B</code><br><br><strong>文本生成 · 每日额度按点数计</strong><br><code>Qwen3.8-Flash-Next</code><br><code>GLM-5.3-Flash</code><br><br><strong>文本生成 · 图片理解 · 每日额度按点数计</strong><br><code>MiMo-V2.6-Flash</code><br><br><strong>文本生成 · 每日额度按点数计</strong><br><code>MiniCPM5-2B</code><br><br><strong>文本生成 · 图片理解 · 每日额度按点数计</strong><br><code>MiniCPM-V-4.7-1B</code><br><code>MiniCPM-V-4.7-35B-A3B</code><br><code>Gemma-4-31B-IT</code><br><code>Hy4.1-flash</code><br><code>Muse-Glimmer-1.5-30B</code><br><br><a href="https://developer.amd.com.cn/radeon/api/v1">API</a> · <a href="https://developer.amd.com.cn/radeon/tokenfactory">开通 Token Factory</a> · <a href="providers/amd-radeon-cloud/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对；API 与 Key 待实测 · <a href="https://amd-aim.github.io/radeon-cloud-docs/guides/token-factory/">Token Factory 指南</a> · <a href="providers/amd-radeon-cloud/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/ibm-watsonx/"><strong>IBM watsonx.ai</strong></a><br><sub>📝 文本生成</sub><br><br><sub>免费方式：长期免费<br>门槛：需绑卡 · 无地区限制</sub></td>
<td valign="top"><strong>文本生成 · 需 project_id/space_id + IAM token</strong><br><code>ibm/granite-4-h-small</code><br><code>meta-llama/llama-3-3-70b-instruct</code><br><code>openai/gpt-oss-120b</code><br><code>mistralai/mistral-small-3-1-24b-instruct-2503</code><br><code>meta-llama/llama-4-maverick-17b-128e-instruct-fp8</code><br><br><a href="https://{region}.ml.cloud.ibm.com/ml/v1">API</a> · <a href="https://dataplatform.cloud.ibm.com/registration/stepone?context=wx">注册 watsonx.ai</a> · <a href="providers/ibm-watsonx/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对；需替换区域、IAM token 与 project_id，API 待实测 · <a href="https://www.ibm.com/docs/en/watsonx/saas?topic=cloud-watsonxai-runtime-plans">Lite 计划说明</a> · <a href="providers/ibm-watsonx/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/sambanova/"><strong>SambaNova</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub><br><br><sub>免费方式：每日额度<br>门槛：无需绑卡</sub></td>
<td valign="top"><strong>文本生成 · Free Tier 仅 2 个模型</strong><br><code>gpt-oss-120b</code><br><br><strong>文本生成 · 图片理解 · Free Tier 仅 2 个模型</strong><br><code>gemma-4-31B-it</code><br><br><a href="https://api.sambanova.ai/v1">API</a> · <a href="https://cloud.sambanova.ai/apis">注册</a> · <a href="providers/sambanova/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对；API 待实测 · <a href="https://docs.sambanova.ai/docs/en/models/rate-limits">速率限制</a> · <a href="providers/sambanova/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/scaleway/"><strong>Scaleway Generative APIs</strong></a><br><sub>📝 文本生成<br>👁 图片理解</sub></td>
<td valign="top"><strong>文本生成 · 图片理解 · 免费额度 1,000,000 tokens</strong><br><code>deepseek-v4.1-flash-1214</code><br><code>deepseek-v4.1-flash-1017</code><br><br><strong>文本生成 · 免费额度 1,000,000 tokens</strong><br><code>deepseek-v4-flash-0731</code><br><code>glm-5.3</code><br><code>glm-5.2</code><br><br><strong>文本生成 · 图片理解 · 免费额度 1,000,000 tokens</strong><br><code>qwen3.8-27b</code><br><code>qwen3.6-35b-a3b</code><br><code>gemma-4-26b-a4b-it</code><br><br><strong>文本生成 · 免费额度 1,000,000 tokens</strong><br><code>devstral-2-123b-instruct-2512</code><br><code>gpt-oss-120b</code><br><br><strong>文本生成 · 图片理解 · 免费额度 1,000,000 tokens</strong><br><code>holo2-30b-a3b</code><br><code>qwen3.5-397b-a17b</code><br><br><a href="https://api.scaleway.ai/v1">API</a> · <a href="https://console.scaleway.com/">注册</a> · <a href="providers/scaleway/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对；API 与免费额度待实测 · <a href="https://www.scaleway.com/en/docs/generative-apis/faq/">免费额度说明</a> · <a href="providers/scaleway/official-links.md">官方来源</a></sub></td>
</tr>
<tr>
<td valign="top"><a href="providers/aion-labs/"><strong>AionLabs</strong></a><br><sub>📝 文本生成</sub><br><br><sub>免费方式：每日额度<br>门槛：需绑卡</sub></td>
<td valign="top"><strong>文本生成 · 需先完成支付卡验证</strong><br><code>aion-labs/aion-3.5</code><br><code>aion-labs/aion-3.5-mini</code><br><code>aion-labs/aion-3.0</code><br><code>aion-labs/aion-3.0-mini</code><br><code>aion-labs/aion-2.0</code><br><code>aion-labs/aion-rp-llama-3.1-8b</code><br><br><a href="https://api.aionlabs.ai/v1">API</a> · <a href="https://www.aionlabs.ai/accounts/signup/?next=%2Fapp%2Fapi-keys%2F">注册</a> · <a href="providers/aion-labs/models.md">完整模型</a><br><sub>状态：🟡 官方文档已核对；支付卡验证与 API 待实测 · <a href="https://www.aionlabs.ai/docs/rate-limits/">速率限制</a> · <a href="providers/aion-labs/official-links.md">官方来源</a></sub></td>
</tr>
</tbody>
</table>
<!-- providers:end -->

## 仓库架构

```text
free-AI-free-token/
├── README.md
├── docs/
│   ├── architecture.md
│   └── contribution-guide.md
├── providers/
│   ├── <provider-slug>/
│   │   ├── provider.yaml
│   │   ├── README.md
│   │   ├── official-links.md
│   │   ├── models.md
│   │   ├── api.md
│   │   └── integrations/
│   └── _template/
├── tools/
│   └── catalog/
└── scripts/
    └── validate-layout.sh
```

## 供应商目录规则

每个供应商必须放在 `providers/<provider-slug>/` 下，并从 `providers/_template/` 复制固定文件结构。这样每家供应商都能独立更新、审阅和核验。

## 采集边界

只收集公开、可追溯、可接入的信息：官网和官方文档、API key 获取入口、接入地址、免费模型、OpenAI-compatible 状态、客户端接入方式、核验日期和核验状态。

不收录真实 API key、token、cookie、账号信息、敏感截图或无法追溯来源的结论。未实测能力统一标记为 `待核验`。

## 固定文档模板

| 文件 | 作用 |
| --- | --- |
| `provider.yaml` | 供应商结构化数据，首页供应商表由它生成 |
| `README.md` | 供应商总览、适用场景、快速开始 |
| `official-links.md` | 官网、控制台、文档、模型来源和核验记录 |
| `models.md` | 免费模型、模型能力、上下文和限制 |
| `api.md` | 接入地址、鉴权、兼容性和错误处理 |
| `integrations/*.md` | Claude Code、OpenClaw、OpenCode、Codex、Hermes 接入说明 |

## 新增供应商

1. 复制模板：`cp -R providers/_template providers/<provider-slug>`
2. 改 `providers/<provider-slug>/provider.yaml`：名称、首页排序、能力标签、模型、链接、状态。
3. 填写五类固定文档和 integrations 文件。
4. 运行生成：`cd tools/catalog && go run .`，自动更新本页与 `readme-B.md` 的供应商表和数量；不要手改标记注释之间的内容。
5. 运行校验：`./scripts/validate-layout.sh`。
6. 保留官方来源链接、核验日期和状态。

## 文档与贡献

- [架构说明](docs/architecture.md)
- [贡献指南](docs/contribution-guide.md)
- [供应商目录](providers/)

欢迎补充新的免费供应商、修正模型状态或完善客户端接入记录。所有贡献都应附带可追溯的官方来源，并避免提交任何敏感凭据。
