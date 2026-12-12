---
name: tradingassistant-system-scenario-construction
description: Prepare reproducible TradingAssistant system acceptance scenarios using approved domain contracts, module fixtures and real functional entry points.
---

# 系统验收场景构造

当前仅为设计阶段模板，仓库尚无运行环境或 fixture，不声称可直接执行。读取 [系统架构](../../architecture.md) 与 [系统验收手册](../../acceptance.md)，按需调用 DCDAD Skill 及各模块已落实的场景构造 Skill。

1. 确定场景 ID、业务目标、研究范围、时间、版本及独立预期。领域规则未确认则标缺口，不从被测结果反推。
2. 核实测试环境、权限、真实页面/API/工具与模块 fixture。优先复用模块构造能力，按依赖准备标的/板块/ETF 关系、冻结行情、框架配置、研究角色输出或测试模型、跟踪及通知测试对象。
3. 使用本轮唯一关联 ID，回读验证前置条件及行情截止时间。后续行情用于效果验证时与研究时点输入严格隔离。真实仓位与无仓位场景分别准备，禁止实际下单。
4. 若测试故障、重复、并发、撤回或恢复，在正确边界构造并确认命中；不直接写最终业务状态代替实际执行。
5. 输出可执行操作步骤：页面菜单与输入，或标准请求；结果页面字段及适用 API/SQL/日志/中间件查询，观察时间、通过条件、复位办法。没有真实入口则列为阻塞，不能编造 URL、SQL、日志路径或验证成功。
6. 按授权执行，区分场景准备、软件验收、市场效果验证。保存版本、命令、实际结果与证据。只将真正独立通过的案例加入历史索引，清理隔离测试数据，保留必要证据。

不重新实现模块 fixture，不默认全量回归，不自动开启无历史上下文验收。
