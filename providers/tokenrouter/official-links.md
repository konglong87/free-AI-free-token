# Official Links

## 官方入口

- 官网：https://www.tokenrouter.com/
- 模型列表：https://www.tokenrouter.com/models
- 使用指南：https://www.tokenrouter.com/docs/tokenrouter-feature-guide/
- 状态页：https://status.tokenrouter.com
- API 接入地址：https://api.tokenrouter.com/v1

## 来源核验记录

| 日期 | 来源 | 核验内容 | 结果 |
| --- | --- | --- | --- |
| 2026-12-02 | 官网使用指南 | 统一 API key、模型页复制模型名、API Keys 创建流程 | 已核对 |
| 2026-12-02 | `GET https://api.tokenrouter.com/v1/models`（无 key） | 返回 OpenAI 风格 401，确认接口地址存在 | 已核对 |
| 2026-12-02 | 免费模型 ID | 带 `-free` 的模型 ID | 已实测通过 |
