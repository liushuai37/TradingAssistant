# TradingAssistant

个人证券市场智能操盘辅助系统。以 A 股为首要场景，通过确定性研究框架发现及跟踪机会，利用 TradingAgents 多角色研究流程补充新闻、基本面、舆情及风险分析，生成可追踪的综合报告，由主 Agent 协调研究活动，辅助用户操作市场。

独立项目，不再基于 TradingAgents 重度 Fork 二开。原 TradingAgents-Ashares 是可复用实现资产和验收样本的来源，不是新系统领域契约的权威依据。

## 项目资料

| 文档 | 职责 |
|---|---|
| [系统架构](docs/architecture.md) | 业务目标、领域概念、分层、模块职责、关键流程及边界 |
| [系统架构图](docs/diagrams/index.html) | DCDAD H5 图，克隆后浏览器直接打开 |
| [系统级验收](docs/acceptance.md) | 功能验收及报告效果验证、待实施案例 |
| [场景构造 Skill](docs/acceptance/scenario-construction/SKILL.md) | 组合模块测试数据和执行条件 |
| [项目组织与研发路线](docs/development.md) | Monorepo、HTTP/MCP、上游接入、并行开发、待确认事项 |
| [AGENTS.md](AGENTS.md) | Agent 研发入口 |

当前状态：2026-12-12，系统级设计基线 v0.1，尚未实施。详细模块契约、技术选型及部署待确认；全部业务验收场景未执行。示例行情与信号均为虚构，不构成投资建议。

研发采用 [DCDAD](https://github.com/liushuai37/Domain-Contract-Driven-Agent-Development)。人掌握业务和架构，Agent 实现，独立验收建立信任。当前不提供自动下单，实际交易由用户决策并操作。
