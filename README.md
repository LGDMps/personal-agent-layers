# Personal Agent Layers (PAL) — 面向可伸缩与可耦合场景的分层智能体协作协议

![PAL 首页横幅，分层文件板](docs/images/pal-banner.png)

**PAL（Personal Agent Layers `v0.3.0`）** 是一套**平台无关、自底向上编号、可按需伸缩与耦合**的分层智能体协作协议。它通过**PAL 架构（类比人事架构）**封装单个项目或业务域，以 **`L0` 为唯一执行锚点**向上按需展开 `L1..L_top` 管理层级（常见为 2 层 `L1–L0`、3 层 `L2–L1[⇄L1b]–L0`，或 4 层组合体系 `L3 → 异构子架构`），明确界定角色边界、标准交接物、双模 `L0` 授权、可配置审校闸门与人类直连归档规则。

> **版本提示**：`v0.3.0` 将协议从固定 3 层编号（`L1/L2a/L2b/L3`）升级为自底向上弹性体系（`L0` 锚定、主层去 `a` 后缀、支持 PAL 架构耦合与分解），变更对照见 [`docs/migration-v0.2-to-v0.3.md`](docs/migration-v0.2-to-v0.3.md)。
> 注：`implementations/DS-Bot-PAL-Bots` 已同步升级至 `v0.3.0`；`implementations/Tobs-PAL-Bots` 当前仍停留在 `v0.2.0` 基线，将在后续版本中同步更新。

---

## 1. 七条核心不变量（违反任一条，分层协作即不成立）

1. **人类是最高权限层，日常以 `L_top` 为主入口；直连须留痕**：日常正式任务经由目标 PAL 架构的 `L_top` 流转；人类随时可直连任意架构的任意层，但承接层**必须**于本层 `.pal/<layer>/direct-log.md` 归档并按需向上发 `sync-notice`。
2. **一层一个身份，严格隔离上下文**：同一个智能体身份不得兼任两个层级，层与层不共享会话上下文或工作记忆。
3. **协调靠交接物，不靠共享上下文**：邻层不可见内容必须显式写进标准交接物；涉及下层职责的任务必须向下派发，本层只接收结果（`briefing`）。
4. **`L0` 是唯一执行者且单架构归属；变更逐级、只读可直调**：外部执行（文件增删改、命令、Browser/Computer Use）仅由 `L0` 承担，且具体 `L0` 隶属唯一架构，严禁跨无谱系项目调用。子项目变更（`MUTATING` `spec`）须逐级传至紧邻 `L0` 的 `L1` 派发；无 `L1` 的顶层架构处理与任何子项目无关的简单杂务可直派自身隔离的专属 `L0`（无专属 `L0` 可申请新建或请人类协助）；零副作用只读探查（`READ_ONLY` `probe-spec`）可由合法谱系高层直调。
5. **非 `L0` 层零直接执行权，保留只读权限但非必要不亲自读**：`Lk (k ≥ 1)` 除维护自身 `.pal/<layer>/` 外无任何直接执行权；对目标仓保留被动只读权限但优先通过 `probe-spec` 委托 `L0` 探查；独立审校 `L1b` 严禁读取目标源码补证。
6. **审校闸门按策略生效且命中即不可绕过**：架构在 `.pal/topology.md` 声明 `review_policy`（`mandatory` / `risk_gated` / `none`）；命中须审条件时，仅凭 `APPROVED`（含定向复核）、独立直接上级的 `UPPER_ARBITRATED`（**须同步上报人类**）或已记录的 `HUMAN_ARBITRATED` / `HUMAN_SKIPPED` 方可派发变更型 `L0`（严禁无独立上级的 `L_top` 自裁）；`L0` 成果由派发方独立验收，不再送 `L1b`。
7. **过程文档不得进入业务仓源码树**：永久档案落在各层受控 `.pal/` 工作区并与源码版本管理隔离（如 `.git/info/exclude`）。

---

## 2. 协作拓扑与弹性组合示例

```mermaid
flowchart TD
    H["人类 (最高权限层 · 可直连任意层并须留痕)"] <-->|"日常主入口: 目标 / 拍板"| L3["L3 个人总管 (hq · 组合架构 L_top)"]
    L3 -->|"mandate / briefing"| SSR_L2["ssr:L2 (3 层研发架构 L_top)"]
    L3 -->|"mandate / briefing"| PAL_L1["pal:L1 (2 层轻量架构 L_top)"]
    L3 -->|"简单无关杂务 spec / report"| HQ_L0["hq:L0 (隔离专属 L0)"]
    L3 -.->|"READ_ONLY probe-spec (合法谱系直调)"| SSR_L0

    SSR_L2 -->|"mandate / briefing"| SSR_L1["ssr:L1 (主笔/调度/验收)"]
    SSR_L1 <-->|"review-request / review-notes"| SSR_L1b["ssr:L1b (精简与独立审校)"]
    SSR_L1 -->|"MUTATING spec / report"| SSR_L0["ssr:L0 (ssr 专属执行池)"]
    PAL_L1 -->|"spec / probe-spec / report"| PAL_L0["pal:L0 (pal 专属执行池)"]
```

[![九类标准交接物的名称、流向与主要内容，点击查看完整协议](docs/images/pal-handoffs.svg)](framework/protocol/02-artifacts-and-lifecycle.md)

---

## 3. 仓库结构导航

| 目录 / 文件 | 用途 |
|---|---|
| [`framework/protocol/00-overview-and-invariants.md`](framework/protocol/00-overview-and-invariants.md) | 定位、两类规范效力、七条不变量与 `v0.3.0` 标准术语表 |
| [`framework/protocol/01-roles-and-boundaries.md`](framework/protocol/01-roles-and-boundaries.md) | 自底向上角色职责、硬禁止、单 `L1` 调度多名 `L0`（切片）规则 |
| [`framework/protocol/02-artifacts-and-lifecycle.md`](framework/protocol/02-artifacts-and-lifecycle.md) | 九类标准交接物、可配置审校策略、三态结论、状态机与熔断规则 |
| [`framework/protocol/03-visibility-and-handoff.md`](framework/protocol/03-visibility-and-handoff.md) | 可见性矩阵、`L0` 单架构归属与双模授权、人类直连归档与档案归属 |
| [`framework/protocol/04-escalation-and-briefing.md`](framework/protocol/04-escalation-and-briefing.md) | 逐级简报停层、不得上浮的决策、禁止静默降级与核心决策口径 |
| [`framework/protocol/05-model-tiers-and-ops.md`](framework/protocol/05-model-tiers-and-ops.md) | 平台无关配档原则、本地组件路由、可移植运营纪律 |
| [`framework/protocol/06-conformance-matrix.md`](framework/protocol/06-conformance-matrix.md) | 规范要求 vs 平台强制能力对照表、8 项绑定合规自查清单 |
| [`framework/protocol/07-project-archive-layout.md`](framework/protocol/07-project-archive-layout.md) | 项目侧标准弹性 `.pal/` 工作区与档案布局规范 |
| [`framework/protocol/08-composition-and-scaling.md`](framework/protocol/08-composition-and-scaling.md) | 深度上限权衡、标准预设拓扑、纵向扩缩层与 PAL 架构耦合/分解规范 |
| [`framework/templates/frame/topology.md`](framework/templates/frame/topology.md) | 架构级模板（`topology` / `mounts` / `charter` / `roadmap` / `AGENT-LAYERS`）、`layer/direct-log.md`、`reviewer/review-log.md`、9 类交接物模板与审校指南 |
| [`implementations/README.md`](implementations/README.md) | 平台实现与绑定编写指南（`DS-Bot-PAL-Bots` 已支持 `v0.3.0`，`Tobs-PAL-Bots` 当前对应 `v0.2.0`） |
| [`docs/migration-v0.1-to-v0.2.md`](docs/migration-v0.1-to-v0.2.md) | `v0.1.x` 到 `v0.2.0` 的迁移说明 |
| [`docs/migration-v0.2-to-v0.3.md`](docs/migration-v0.2-to-v0.3.md) | `v0.2.0` 到 `v0.3.0` 的架构差异、编号对照与迁移指南 |
| [`CHANGELOG.md`](CHANGELOG.md) | 版本演进历史 |

---

## 4. 快速开始

- **克隆仓库（含各平台实现子模块）**：
  ```powershell
  git clone --recurse-submodules https://github.com/LGDMps/personal-agent-layers.git
  ```
- **理解协议**：依次阅读 [`framework/protocol/00-overview-and-invariants.md`](framework/protocol/00-overview-and-invariants.md) 至 [`framework/protocol/08-composition-and-scaling.md`](framework/protocol/08-composition-and-scaling.md)。
- **选择架构拓扑**：根据项目复杂度选用 `L1–L0`（2 层轻量）或 `L2–L1[⇄L1b]–L0`（3 层研发），按需在 `L3` 下耦合多个异构子架构。

---

## 5. 许可证

本项目基于 [MIT License](LICENSE) 开源。
