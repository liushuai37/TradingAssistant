# TradingAssistant Agent 研发约定

使用已安装的 `domain-contract-driven-agent-development` Skill。来源：[DCDAD](https://github.com/liushuai37/Domain-Contract-Driven-Agent-Development)，本次基线对应 [ee3ebc8](https://github.com/liushuai37/Domain-Contract-Driven-Agent-Development/tree/ee3ebc858d460e06c39e022ebef64135f8d70f74)。未安装则获取完整 Skill，不在本项目复制整套规范。

先读 [系统架构](docs/architecture.md)，按任务阅读 [研发路线](docs/development.md)、[系统验收](docs/acceptance.md) 及模块文档。按需加载，不默认扫描全库。

- 正向设计优先，逐模块与用户讨论业务语义、责任和契约；旧项目只作为实现资产，不以源码反推正确性。
- 框架基于标准行情确定性计算；新闻、财务、舆情由综合研究补充。框架不直接互调、不绕过标准信息接口。
- 机会发现、综合研究、机会跟踪可独立发起和组合。单次发现任务多框架并行；主 Agent 协调，不用 LLM 持续轮询或计算。
- HTTP 为模块业务契约，MCP 为薄工具包装；跨模块契约不可单方修改。TradingAgents 轻量接入，运行版本固定，升级须验收。
- 研究与交易标的区分，通知突出交易标的，不自动下单。
- 设计、已实现、已验证分开。未确认规则、接口、物理部署及算法不得自行定稿，不一次性展开全部模块。

需求分析后、开发前明确架构、实现、验收文档影响，以及模块级/系统级验收执行范围。各模块维护 architecture.md、implementation.md、acceptance.md（历史案例及场景构造 Skill）；系统级维护整体架构和验收。已有页面从页面发起验收，无页面走标准入口；按契约提供 SQL、日志等必要证据。预期独立于被测实现。报告生成验收与市场效果验证分别判断，不能用盈利代替软件验收。

完成验收、更新长期知识和证据后归档会话、清理临时资料；无历史上下文验收可选。按实际执行情况报告未验证项。不得为目录规范强制重构或扩大任务。
