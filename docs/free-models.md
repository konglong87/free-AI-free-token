# 免费大模型合计

按「免费程度」汇总当前可注册使用的免费大模型渠道。只记录模型、模型 ID、额度与使用门槛。

- 整理日期：2026-12-24
- 免费政策变化很快，多数为限时活动；接入前请以平台页面为准。
- 带 ⚠ 的渠道有地区、客户端或数据使用限制，先看清再注册。
- 已收录为完整供应商目录的渠道，见 [providers/](../providers/)。

## 一、首选：注册即可用，限额相对宽松

| 平台 | 免费模型 | 模型 ID | 限额 | 门槛 |
| --- | --- | --- | --- | --- |
| [SandBase](https://sandbase.ai) | DeepSeek V4.1 Flash | `deepseek/deepseek-v4.1-flash:free` | 按账号等级限 RPM：默认 30/分钟，单次充值 ≥$10 升至 60，≥$100 升至 200，≥$500 升至 500；1M 上下文，384K 最大输出 | 注册即可，无需信用卡 |
| [TokenRouter](../providers/tokenrouter/README.md) | DeepSeek V4.1 Flash 1017 · Nemotron 3 Nano Omni 30B | `deepseek/deepseek-v4.1-flash-1017-free`<br>`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | 输入输出 $0；免费算力有限，稳定性与并发不保证 | 注册账号，模型 ID 换成带 `-free` 的版本；节日优惠，随时可能停 |
| [Runcrate](https://runcrate.ai) | DeepSeek V4.1 Flash 1017 · GLM 5.3 / Flash · gpt-oss 120B · Qwen 3.8 Flash | `deepseek-ai/DeepSeek-V4.1-Flash-1017` | 每周免费额度，周一 00:00 UTC 重置；忙时报 529 | GitHub 登录，账号需满 30 天；无需信用卡 |
| [OrcaRouter](https://orcarouter.ai) | DeepSeek V4.1 Flash | `deepseek/deepseek-v4.1-flash-free` | 10 RPM、50 次/天（累计消费 $20 后升至 20 RPM、800 次/天） | GitHub 账号需有历史，或有任意付费记录 |
| [Numes](https://numes.ai) | Kimi K3.1 Pro · DeepSeek V4.1 Flash · GLM 5.3 · Nemotron 3 Ultra | 以控制台为准 | 限时免费，未公布结束时间 | 注册并验证邮箱；⚠ 部分模型速度参差，提示词会到达服务方 |
| [OpenCode Console](https://opencode.ai/zen) | DeepSeek V4.1 Flash Free · MiMo V2.6 Flash Free · Nemotron 3.5 Super VL / Lightning Free · Hy4 Flash Free 等 11 个 | `deepseek-v4.1-flash-free`<br>`mimo-v2.6-flash-free`<br>`nemotron-3.5-super-vl-free`<br>`nemotron-3.5-lightning-free`<br>`hy4-flash-free`<br>`jev-1.13-free`<br>`beam-free`<br>`flint-40b-free`<br>`iceman-free`<br>`big-pickle`<br>`seaglass-alpha-free` | 限时免费，免费池会轮换 | 在 OpenCode 内使用免费模型无需账单信息；⚠ 只能在 OpenCode 内使用，不能当通用 API |
| [Packet.ai Token Factory](https://packet.ai/token-factory-free) | DeepSeek V4.1 Flash NVFP4 · MiniMax M3.1 Flash · Qwen2.5-1.5B Instruct | `DeepSeek-V4.1-Flash-NVFP4`<br>`MiniMax-M3.1-Flash`<br>`Qwen2.5-1.5B-Instruct` | 输入输出 $0，免费至 2026-12-16；131K 上下文 | 注册即可；需手机验证；Base URL `https://api.packet.ai/v1` |
| [AMD Radeon Cloud Token Factory](../providers/amd-radeon-cloud/README.md) | 14 个聊天模型：DeepSeek V4.1/V4 Flash · Qwen3.8-27B · Qwen4-35B-A3B · ROCm-Handbook-27B · GLM 5.3 Flash · MiMo V2.6 Flash · Hy4.1-flash · Muse-Glimmer-1.5-30B · MiniCPM/Gemma 系列等 | `DeepSeek-V4.1-Flash` 等 14 个 | 每日点数上限（官方示例 10 点），00:00（北京时间）重置；平台 30 RPM/Key、120 RPM/IP，网关 20 RPM/账号；所有聊天模型支持 function calling | 仅中国站账号，开通 Token Factory 并等审核通过；⚠ 仅限开发测试，不用于生产 |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | DeepSeek V4.1 Flash 1017 · DeepSeek V4 Flash · GLM 5.3 Flash · gpt-oss 120B · Llama 3.3 70B | `@cf/deepseek-ai/deepseek-v4.1-flash-1017`<br>`@cf/deepseek-ai/deepseek-v4-flash-0731`<br>`@cf/zai-org/glm-5.3-flash` | 每天 10,000 Neurons，00:00 UTC 重置；超量需 Workers Paid | Cloudflare 账号即可，无需信用卡；部分模型需付费计划 |
| [Z.AI](https://docs.z.ai/guides/overview/pricing) | GLM-4.7-Flash · GLM-4.5-Flash · GLM-4.6V-Flash | `glm-4.7-flash`<br>`glm-4.5-flash`<br>`glm-4.6v-flash` | 输入/输出/缓存输入 $0；速率限制未公布 | 注册取 key 即可，无需信用卡；GLM-5.3-Flash 为付费模型 |
| [APIsFreeLLM](https://apisfreellm.com) | free-ai（约 35B 微调模型） | `free-ai` | 每天 10,000 请求或 10,000,000 tokens（按公网 IP），1 请求/秒、2 并发；32K 上下文 | 无需注册、无需 key（key 栏填任意字符串）；⚠ 会记录请求技术信息，勿发敏感内容 |
| [AnyAPI](https://anyapi.ai/) | Qwen3.8-27B Free · Ling 3.0 Flash Fin / Sante Free | `qwen/qwen3.8-27b:free`<br>`inclusionai/ling-3.0-flash-fin:free`<br>`inclusionai/ling-3.0-flash-sante:free` | 每天 100,000 AnyTokens（平台内部计费单位），UTC 午夜重置 | 免费账号 + API key，无需信用卡；每人限一个账号 |

## 二、限额较紧：适合轻量试用

| 平台 | 免费模型 | 模型 ID | 限额 | 门槛 |
| --- | --- | --- | --- | --- |
| [UnoRouter](https://unorouter.com) | DeepSeek V4.1 Flash 1017 · V4 Pro · Chat | `deepseek-v4.1-flash-1017:free` | 约 1 请求/分钟，延迟较高 | 注册即可；⚠ 部分上游会保留提示词或用于训练 |
| [BeatAPI](https://beatapi.io/deepseek-v4-1-flash-api) | DeepSeek V4.1 Flash（另有 GLM 5.3 Flash、Hunyuan HY4 Flash 限时免费） | `deepseek-v4.1-flash-free` | 充值前每账号 1 次/分钟，充值后 10 次/分钟；可随时限流或下线 | 注册取 key，无需充值；Base URL `https://api.beatapi.io/v1` |
| [BazaarLink](https://bazaarlink.ai/free) | DeepSeek V4 Flash 0731 Free · Qwen 3.7 Flash · Nemotron 3.5 Lightning Free 等 6–7 个轮换模型 | `deepseek-v4-flash-0731free`<br>`nemotron-3.5-lightning-free` | 10 RPM、每天 60 加权单位（UTC 0 点重置），2 并发 | 注册即可，无需信用卡；免费模型轮换 |
| [IBM watsonx.ai](../providers/ibm-watsonx/README.md) | Granite 4 H Small · Llama 3.3 70B · gpt-oss 120B · Mistral Small 3.1 · Llama 4 Maverick | `ibm/granite-4-h-small` 等 | Lite 计划每月 300,000 tokens（1,000 tokens = 1 RU）、20 CUH、2 请求/秒 | 注册 IBM Cloud（需信用卡验证身份）并创建 Lite 服务与项目；需 IAM Token + `project_id`/`space_id`，OpenAI 兼容性未实测 |
| [SambaNova](../providers/sambanova/README.md) | gpt-oss-120b · Gemma 4 31B IT | `gpt-oss-120b`<br>`gemma-4-31B-it` | Free Tier 20 RPM / 20 RPD / 200,000 TPD | 注册即用，无需绑卡；绑定支付方式进入 Developer Tier；⚠ 模型均为 Preview，仅限评估 |

## 三、一次性额度：用完即止

| 平台 | 可用模型 | 模型 ID | 额度 | 门槛 |
| --- | --- | --- | --- | --- |
| [Openference](https://openference.com) | DeepSeek V4.1 Flash 1017 Free · GLM 5.3 Flash Free · OFL 26B Uncensored Free | `DeepSeek-V4.1-Flash-1017-Free`<br>`GLM-5.3-Flash-Free`<br>`OFL-26B-Uncensored-Free` | 免费至 2026-12-31（GLM 5.3 Flash Free 至 2026-12-04） | 无订阅账号需余额 > $1；免费模型仅响应流式请求 |
| [AMD Token Lab](https://api.tokenlab.amd.com) | DeepSeek V4.1 Flash 1017 · DeepSeek V4 Flash · Qwen3.8-27B · Gemma 4 31B | `DeepSeek-V4.1-Flash-1017` | 10 点数、30 天有效，约 20 RPM；可续领 | 加入免费的 AMD AI 开发者计划领 key；仅限开发测试 |
| [Regolo](https://regolo.ai/pricing) | DeepSeek V4.1 Flash 等全部 Core 模型 | `deepseek-v4.1-flash` | 30 天试用，每天 1M tokens，每账号一次；到期转按量计费，不自动扣费 | 注册即可，无需信用卡；欧盟托管，零数据留存 |
| [ModAPI](https://modapi.ai/) | DeepSeek V4.1 Flash · GLM-5.3 Flash · Kimi K3.1 Pro | `deepseek-v4.1-flash`<br>`glm-5.3-flash`<br>`kimi-k3.1-pro` | 注册赠 $10，绑定 Discord 再得 $20，用完即停 | 注册即可，无需付费方式 |
| [SmarToken](https://thesmartoken.com/campaign) | DeepSeek Chat · Kimi K2 · Qwen Plus 等 | `deepseek-chat`<br>`kimi-k2`<br>`qwen-plus` | 获批账号一次性 $1，发放后 30 天有效 | Google / GitHub 登录，无需信用卡 |
| [freeaiapi.ai](https://freeaiapi.ai) | 181 个模型 | 以平台目录为准 | 连接 Telegram 并加入频道后一次性 $1 | 无需信用卡 |
| [SiliconFlow](https://siliconflow.com/pricing) | DeepSeek V4.1 Flash · Qwen 3.8 · GLM-5.3 · Kimi K3.1 Pro 等 | `deepseek-ai/DeepSeek-V4.1-Flash` | 新账号 $1，用完按量付费 | Google / GitHub 注册；2026 年 5 月起须实名验证 |
| [Inception（Mercury）](https://www.inceptionlabs.ai/) | Mercury 2 | `mercury-2` | 每个新 API key 一次性 1 亿 token；限速 1000 请求/分钟 | 注册建 key；⚠ 提交内容可能用于训练；该 API 计划于 2026-12-28 停服 |
| [Public AI](https://platform.publicai.co/plans) | 开源/主权模型（如 Apertus） | 以控制台目录为准 | 新账号 $2；每 key 100 请求/分钟 | 注册建 key，无需信用卡；Base URL `https://api.publicai.co/v1` |
| [Dahl Inference](https://inference.dahl.global/) | MiniMax M2.7 · DeepSeek V4 Flash · GLM-5.3 Flash · Qwen 3.8 Flash | 以 `GET /v1/models` 为准 | 新账号一次性 100M tokens；7 天无请求则失效；需先把额度从 pool 分配到 key | 仅需用户名，无需邮箱与绑卡；登录码丢失无法找回 |
| [Sarvam AI Token Factory](https://www.sarvam.ai/try/deepseek-v4-1-flash-api) | DeepSeek V4.1 Flash 1017 · GLM-5.3 · Sarvam 105B · Gemma 4 31B | `deepseekv4.1-flash-1017` | 注册赠免费 credits，金额与有效期未公布；1M 上下文 | 注册并验证身份；Base URL `https://api.sarvam.ai/v2`；⚠ 默认可能用内容改进模型 |
| [Scaleway Generative APIs](../providers/scaleway/README.md) | DeepSeek V4.1 Flash · GLM 5.3 · Qwen 3.8 27B · gpt-oss 120B 等 | `deepseek-v4.1-flash-1214` 等 | Serverless 1,000,000 tokens（另含 60 分钟音频转写；官方 FAQ 未说明是否一次性），最低计费 1,000 tokens，用完按量计费 | 注册 Scaleway 控制台并开通 Generative APIs |

## 四、有条件免费

| 平台 | 免费模型 | 模型 ID | 额度 | 条件 |
| --- | --- | --- | --- | --- |
| [xplabs](https://platform.xplabs.ai) | DeepSeek V4.1 Flash 1017 Free · GPT-6 Luna Free · Clef Free | `deepseek/deepseek-v4.1-flash-1017-free` | 核心模型共享每天 1M tokens、10 RPM、250K TPM（00:00 UTC 重置） | 需临时 $1 银行卡验证（会退还） |
| [Experiential Labs](https://www.experientiallabs.ai/pricing) | DeepSeek V4.1 Flash · GPT-6 Luna · Clef | 以平台目录为准 | 共享每天 1M tokens、10 RPM、250K TPM | 需临时 $1 银行卡验证（会退还）；Base URL `https://api.experientiallabs.ai/v1` |
| [UnleashedAPI](https://unleashedapi.com) | 无审查 DeepSeek V4.1 Flash · DeepSeek V4.1 Flash Fast · MiniMax M3.1 Flash | `deepseek-v4.1-flash-abliterated`<br>`deepseek-v4.1-flash-fast`<br>`minimax-m3.1-flash` | 约 830 次/5 小时、2500 次/7 天、7500 次/30 天；2 并发 | 仅已有 Free 账号；Free 档 2026-12-15 结束，新账号从付费档起步 |
| [Token Harbor](https://tokenharbor.ai) | DeepSeek V4.1 Flash · MiMo V2.6 Flash | `deepseek-v4.1-flash:free`<br>`mimo-v2.6-flash:free` | 每周免费额度（滚动 7 天）；60 请求/分钟、1800 请求/小时 | ⚠ 对中国大陆、香港、澳门屏蔽；免费路线默认不记录提示词，需手动开启 |
| [DeepInfra DeepStart](https://deepinfra.com/deepstart) | DeepSeek V4.1 Flash · V4 Flash · V4 Pro | `deepseek-ai/DeepSeek-V4.1-Flash` | 获批初创企业约 50B tokens，1 年有效 | 仅限成立不足 2 年、融资 $25 万–$1000 万的初创企业，每公司一次 |
| [CCode](https://ccode.si) | DeepSeek V4.1 Flash · GLM 5.3/Flash · Kimi K3.1 Pro · Qwen 4 Max · Qwen 3.8 Max | 以平台为准 | 每月 $10 credits，每 30 天补充 | 绑定 GitHub，无需信用卡；本质是终端编码 agent，非纯通用 API |
| [FreeModel](https://freemodel.in/) | DeepSeek V4.1 Flash 1017 · GLM-5.3 Flash · Claude Haiku 5.5 · GPT-6 Luna · Grok 4.6/4.7 · Qwen 3.8 Omni Flash | `deepseek-v4.1-flash-1017` | 每月 1M tokens，30 RPM，共 8 个免费模型 | 注册免卡，需一次性 Telegram 验证；⚠ 转售渠道，勿传敏感数据 |
| [AI Horde](https://aihorde.net) | 众包 worker 提供的开源模型 | 以 `GET /v1/models` 实时列表为准 | 队列制，无固定额度；注册攒 kudos 可提高优先级 | 无需注册，匿名 key `0000000000` 即可；⚠ 无 SLA，勿传敏感信息 |
| [JetBrains Junie Lite](https://junie.jetbrains.com/docs/junie-lite.html) | GPT-6 Luna（底层模型可随时更换） | `gpt-6-luna` | 额度未公布，容量触顶即停 | 任意 JetBrains 账号；⚠ 仅限 Junie CLI 与 JetBrains Air，免费档至 2026-12-31 |
| [AionLabs](../providers/aion-labs/README.md) | Aion 3.5 · 3.5 Mini · 3.0 · 2.0 · RP Llama 8B | `aion-labs/aion-3.5` 等 | 15 RPM / 20,000 TPM / 每日 20,000 tokens | 注册后需 Stripe 验证支付卡（不扣费，一卡仅激活一个免费账号）；验证前 API 返回 403 `permission_error` |

## 选择建议

- **想要免费的 DeepSeek V4.1 Flash**：先试 SandBase、TokenRouter；要稳定的日额度，用 Cloudflare Workers AI。
- **国内网络**：七牛云 Conatus Free、[AMD Radeon Cloud Token Factory（中国站）](../providers/amd-radeon-cloud/README.md)、快手万擎、Z.AI。
- **接入 OpenCode**：OpenCode Console 内置免费模型；其他渠道按各自 Base URL 配置为自定义 provider。
- **敏感代码/数据**：不要发给转售、众包或会用于训练的渠道，优先选零数据留存或官方直营。

## 国内直连补充（2026-12-23 核对）

| 平台 | 模型 ID | 免费额度 | 使用条件 |
| --- | --- | --- | --- |
| [阿里云百炼](../providers/aliyun-bailian/) | `qwen4-max` | 新人 100 万 Token，90 天 | 实名，仅北京实时推理；先开启「免费额度用完即停」，否则超额计费 |
| [腾讯云 TokenHub（中国站）](../providers/tencent-tokenhub/) | `hy4-flash`、`hy4`、`glm-5.4`、`kimi-k3.1-pro`、`minimax-m4` | 新人 100 万 Token，领取后 1 年 | 实名，本期领取截至 2026-12-31；主账号共享，不开后付费则用完即停 |
| [七牛云 Conatus Free](https://www.qiniu.com/ai/free-models/conatus-2026) | `qiniu/conatus-free` | 每天 1 亿 Token，至 2026-12-31 | 实名即用；单笔充值大于 100 元可升至每天 10 亿，额度耗尽不扣费 |
| [快手万擎（Vanchin）](../providers/kuaishou-wanqing/) | 控制台接入点 ID（`ep-...`，对应 DeepSeek-V4.1-Flash 等） | 新户 ¥20 体验券（30 天，活动至 2026-12-31）；官方称免费推理额度按批次发放 | 实名认证并首次开通万擎；需创建在线推理接入点，`model` 填接入点 ID；仅抵扣在线推理 |
