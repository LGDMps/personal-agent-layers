# Changelog

## [v0.2.0] - 2026-11-26 (Breaking Rewrite)

### Breaking Changes
- 将仓库从 `v0.1.x` 的单宿主 Skill 脚手架（`AGENTS.md`、`DEPLOY.md`、`.agents/skills/`、`.agent-layers/`）全面重构为**平台无关的 PAL 抽象协议内核**（`protocol/00..06`）、**标准文档模板**（`templates/`）与**平台绑定规范**（`bindings/`）。
- **职责收口**：`L2b` 收口为纯粹的独立方案审校（不写契约、不验收 `L3`、不进源码补证）；`L2a` 成为主笔、契约定稿、1..N 名 `L3` 调度、独立验收、简报编写与完整长文归档方。
- **禁止人传话**：将「层间交接不得依赖人类复制转接卡」提升为协议规范要求。
- **过程文档离开源码树**：废除将过程文档提交进业务仓源码树的旧做法，同步废除 `L1-Maintenance-Exemption`。

### Added
- 新增 `protocol/00-overview-and-invariants.md` ~ `06-conformance-matrix.md`，明确区分「规范要求」与「取决于平台能否强制」两类效力。
- 新增单 `L2a` 调度多名 `L3`（并行/串行切片）、`Slice-ID` 四元组状态匹配与集成失败处置规则。
- 新增 `review-request` 标准交接物模板，补齐 `L2a → L2b` 自包含送审契约。
- 新增 `bindings/README.md` 与 `bindings/tobs-pal-bots.md` 参考实现案例。
- 新增 `docs/migration-v0.1-to-v0.2.md` 迁移对照指南。

---

## [v0.1.1] - 2026-11-13 (Preserved at Git Tag `v0.1.1`)

- 发布声明式部署与非破坏性升级指南（`DEPLOY.md`）、`L3-Standard / L3-Heavy` 升档门禁、主从历史文档分离、显式流转状态机与同角色 Session 复用策略（G1~G6）。

## [v0.1.0] - 2026-11-11

- 初始发布 Personal Agent Layers（三层模型服务 + 四区文档隔离体系）基线。
