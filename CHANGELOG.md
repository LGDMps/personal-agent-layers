# Changelog

## [v0.3.0] - 2026-12-06 (Breaking Architecture Upgrade)

### Breaking Changes
- **自底向上弹性编号**：执行层锚定为 `L0`（`L0-Standard` / `L0-Heavy` / `L0-Eco`），向上按需展开 `L1..L_top`；主序列去除 `a` 后缀（原 `L1/L2a/L2b/L3` 映射为 `L2/L1/L1b/L0`），仅保留 `L1` 所配可选独立审校 `L1b` 的 `b` 后缀。
- **层级上限与扩缩层**：明确单项目推荐 2–3 层、跨项目组合全局软上限 `L_max ≤ L3`（4 层含 `L0`），并定义不重编号的纵向扩缩层规范。
- **`L0` 单架构归属与双模授权**：规定每个具体 `L0` 仅隶属单个 PAL 架构，严禁无谱系跨项目调用；将 `L0` 调用拆分为 **`MUTATING` `spec`**（子项目逐级下传；无 `L1` 顶层可直管专属 `L0` 处理无关杂务并支持按需新建）与 **`READ_ONLY` `probe-spec`**（合法谱系高层可直调且免审）。
- **人类最高权限层与直连留痕**：取消原非规范 `ADHOC Bypass`，正式确立人类可直连任意 PAL 架构任意层的最高权限；要求任何层与人类直连后必须落盘 `.pal/<layer>/direct-log.md` 并按需向上发送 `sync-notice`。
- **审校闸门与裁决出口硬化**：明确 `BLOCKED_NEEDS_UPPER` 四项裁决出口（`TERMINATE` / `RESCOPE` / `REVISE_AND_RECHECK` / `UPPER_ARBITRATED`），其中独立上级 `UPPER_ARBITRATED` 放行须同步上报人类，严禁无独立上级的 `L_top` 自裁；明确各查各表跨架构校验（Fail-Closed）、安全解耦顺序与在途请求处置；将 `READ_ONLY` 探查改为“工作区基线不变性”并明示报告路径写例外。
- **模板目录泛化**：新增 `framework/templates/frame/`、`layer/`、`reviewer/`，将原 `framework/templates/L1/` 与 `L2b/` 标记为 `v0.3.0` 弃用过渡。

### Added
- 新增协议章节 [`framework/protocol/08-composition-and-scaling.md`](framework/protocol/08-composition-and-scaling.md)，规范深度权衡、标准预设、扩缩层及 PAL 架构耦合（`mounts.md`）与分解协议。
- 新增模板 `topology.md`、`mounts.md`、`direct-log.md`、`probe-spec.md`、`sync-notice.md`，更新 `AGENT-LAYERS.md` 与 `gpt-defense-review.md`。
- 新增迁移指南 [`docs/migration-v0.2-to-v0.3.md`](docs/migration-v0.2-to-v0.3.md)，更新九类交接物图表 [`docs/images/pal-handoffs.svg`](docs/images/pal-handoffs.svg)。

---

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
