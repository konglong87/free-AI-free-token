# Claude Code 接入 AMD Radeon Cloud

当前状态：待核验。官方提供 Anthropic Messages 端点，可将 Anthropic Base URL 指向 `https://developer.amd.com.cn/radeon/api`，使用 `rc-...` API Key；具体客户端变量与模型名未实测。

注意：[官方 Messages 文档](https://amd-aim.github.io/radeon-cloud-docs/api/messages/)说明，Claude Code 默认发送的 `thinking`（带 `budget_tokens`）会被当前提供的模型以 400 拒绝，需关闭 thinking 或改用 `effort`。
