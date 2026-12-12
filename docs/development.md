# 项目组织与研发路线

v0.1 · 2026-12-12。本次仅建立设计文档，不创建业务空壳。

## 1. 仓库与工程

独立 Monorepo，多子项目。模块领域边界、工程边界和部署边界不同。候选目录（契约确认后逐步创建）：

```text
TradingAssistant/
  AGENTS.md
  README.md
  docs/
    architecture.md
    acceptance.md
    development.md
    diagrams/
    acceptance/
  contracts/
  infrastructure/
  services/
    market-data/
    instrument-data/
    information-data/
    research-framework/
    opportunity/
    monitoring/
    research/
    report/
    portfolio/
    notification/
  frameworks/
    chanlun/
    turtle/
    market-mainline/
  agents/
    master-agent/
  mcp/
  web/
  deploy/
```

目录是候选组织方式，不机械等同于领域划分；opportunity 可含发现/管理，monitoring 可含跟踪/实例。实际模块各自维护代码、依赖、配置、架构、实现和验收知识。可共用数据库实例，不允许跨模块私有表直接读写。公共契约目录不堆放共享业务实现。语言、服务数和部署待模块设计，不强制 Java/Python/TypeScript。

## 2. HTTP 与 MCP

HTTP 暴露标准业务能力，Web、其他服务和 MCP 适配器使用同一权威接口。MCP 负责工具发现、参数描述、语义和权限，薄包装 HTTP，不复制业务逻辑。异步行情、研究完成及触发事件可用适当机制，协议、可靠投递、幂等及恢复待定。

## 3. TradingAgents 轻量接入

上游 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)。新项目只复用多角色讨论及报告相关流程。综合研究子项目维护输入/上下文适配（研究目标、范围、触发点、框架结果与 Skill）、标准信息工具接入、角色输出/评分转换、执行状态及异常证据。尽量不修改原版内部实现；是否具备全部注入扩展点需后续验证。

优先官方包或固定 Git commit 依赖；确有必要再选择隔离的小补丁。持续跟进 main 新设计，固定实际运行版本，经契约兼容及系统验收后升级，不启动时自动拉取未经验证的 main。可替换研究实现而不影响其他模块。

## 4. 原有资产

来源 [TradingAgents-Ashares](https://github.com/liushuai37/TradingAgents-Ashares)。此前检查的 develop 提交 [37be7b3](https://github.com/liushuai37/TradingAgents-Ashares/tree/37be7b38af7d78d8aa2923a95bed997b60ad728e) 已删除旧缠论结构引擎并统一结构计算核心 market_research/chan_core.py。旧项目验收文档记录测试结果，但本项目未迁移或独立重跑。

| 资产 | 处理原则 |
|---|---|
| Java 行情服务 | 按新信息契约评估复用 |
| 统一缠论引擎 | 迁移结构核心和有独立依据的样本；高层递归和实时买卖点仍待完善 |
| 海龟规则 | 按标准框架契约迁移 |
| 市场轮动 | 改造为主线框架，支持不同范围，旧算法不是定义 |
| 旧 TradingAgents 改造 | 参考经验，优先接入上游原版 |
| Web、任务、监控、持仓 | 按新领域边界选择复用 |
| 测试/文档 | 保留独立样本和真实证据，跨路径一致不等于理论正确 |

不依赖迁移旧历史研究记录；不修改旧仓库及数据。本次无代码迁移。

## 5. 研发顺序（建议）

1. 系统架构和系统级验收基线（本次）。
2. 标准信息：标的、范围、行情及关联关系。
3. 框架插件协议、结果和信号；现有框架复用。
4. 机会发现、研究结果传递、监控与跟踪。
5. TradingAgents 适配（接口确认后可与前述并行）。
6. 报告、评分图、效果验证、仓位、通知。
7. 主 Agent 协调及权限；Web 随模块建设。
8. 模块与系统集成验收。

相关契约确认后即可由不同 Agent 并行开发，用独立样本及契约测试替身；集成时核对真实调用，替身不能替代真实系统验收。跨模块契约变更需协调确认。

## 6. DCDAD 维护

各模块先确定职责、输入输出、领域对象/状态、数据流、不变量和独立预期，再实现。维护 architecture.md、implementation.md、acceptance.md（含历史案例及场景构造 Skill）。项目级文档不复制实现细节。需求后开发前明确三类文档变更及两级验收范围；完成验收、文档一致性检查、证据保存后归档。人掌握业务专业性和架构，Agent 实现。规范入口见 [AGENTS.md](../AGENTS.md)。

## 7. 待确认事项

| 主题 | 需要讨论 |
|---|---|
| 标准信息 | 标的身份、范围成员快照、时间/周期/复权、数据可用性、版本、质量与修订 |
| 框架 | 插件包协议、能力声明、请求响应、信号与证据、参数版本 |
| 主线 | 资金/换手指标、比较粒度、窗口、排名及阈值 |
| 监控 | 多标的整体框架实例粒度、数据驱动、收盘/未收盘语义、恢复和事件合并 |
| 机会 | 身份、状态、重复发现、失效、结果传递及自动/人工动作 |
| 综合研究 | 上游扩展点、角色、Skill 注入、信息工具、结构化输出 |
| 报告 | N 边形评分、颜色、缺失角色、方向/验证期限/失效条件 |
| 仓位 | 记录及报告关联、实际表现、成本口径 |
| 主 Agent | 授权、预算、会话、记忆、唤醒、人工确认点 |
| 工程 | HTTP 字段与错误、异步协议、部署、数据库、资源容量及观测 |

未确定内容不得当作已批准契约。当前无业务运行环境。
