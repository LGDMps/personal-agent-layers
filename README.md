# Personal Agent Layers (PAL) — 面向单项目的分层智能体协作协议

**PAL（Personal Agent Layers）** 是一套**平台无关**的单项目分层协作协议。它规定人类与四层智能体（`L1` / `L2a` / `L2b` / `L3`）之间的职责边界、七类标准交接物、可见范围、简报停层规则与升级门槛，使人类停留在**项目管理者**视角：对齐目标、底线与总预算，审阅条件、路线与结果，而不必充当层间信使，也不必审阅工艺细节。

> **版本提示**：`v0.2.0` 起，本仓库升级为纯粹的**协议内核与标准模板（`framework/`）+ 平台参考实现子模块（`implementations/`）**。旧版 `v0.1.1` 的 Skill 脚手架与声明式部署体系已归档保留在 Git 标签 `v0.1.1` 中，变更对照见 [`docs/migration-v0.1-to-v0.2.md`](docs/migration-v0.1-to-v0.2.md)。

---

## 1. 核心不变量（违反任一条，分层协作即不成立）

1. **人是项目管理者，不是执行链上的一环**：日常入口是人类与 `L1`，人类不承担例行跨层传话，也不被当作工艺审批窗口。
2. **一层一个身份**：同一个智能体身份不得兼任两个层级，层与层不共享会话上下文或工作记忆。
3. **协调靠交接物，不靠共享上下文**：邻层不可见内容必须显式写进标准交接物。
4. **业务源码写入权只在 `L3`**：且严格限定在单切片执行契约（`spec`）的白名单内。
5. **方案未经独立审校（或已记录的人类跳过）不得派执行**：`L3` 成果由 `L2a` 独立验收，不再送 `L2b`。
6. **过程文档不得进入业务仓源码树**：永久档案落在各层受控文档区；临时中转必须与源码版本管理隔离。

---

## 2. 协作拓扑与主路径

```mermaid
flowchart LR
    H["人类 (项目管理者)"] <-->|"目标 / 底线 / 总预算 / 四类拍板"| L1["L1 决策"]
    L1 -->|"mandate (含授权边界)"| L2a["L2a 主笔 / 调度 / 验收 / 归档"]
    L2a <-->|"review-request / review-notes (自包含, 禁进源码)"| L2b["L2b 独立方案审校"]
    L2a -->|"spec (1..N 切片, 零歧义)"| L3["L3 执行 (仅白名单读写)"]
    L3 -->|"report (真实命令输出与退出码)"| L2a
    L2a -->|"briefing (停在路线可行性与结果)"| L1
```

---

## 3. 仓库结构导航

| 目录 / 文件 | 用途 |
|---|---|
| [`framework/protocol/00-overview-and-invariants.md`](framework/protocol/00-overview-and-invariants.md) | 定位、两类规范效力、六条不变量与标准术语表 |
| [`framework/protocol/01-roles-and-boundaries.md`](framework/protocol/01-roles-and-boundaries.md) | 角色职责、硬禁止、单 `L2a` 调度多名 `L3`（切片）规则 |
| [`framework/protocol/02-artifacts-and-lifecycle.md`](framework/protocol/02-artifacts-and-lifecycle.md) | 七类标准交接物、审校三态、状态机、切片四元组与熔断规则 |
| [`framework/protocol/03-visibility-and-handoff.md`](framework/protocol/03-visibility-and-handoff.md) | 可见性矩阵、授权原则、禁止人传话、上下文隔离与档案归属 |
| [`framework/protocol/04-escalation-and-briefing.md`](framework/protocol/04-escalation-and-briefing.md) | 简报停层、不得上浮的决策、禁止静默降级与核心决策口径 |
| [`framework/protocol/05-model-tiers-and-ops.md`](framework/protocol/05-model-tiers-and-ops.md) | 平台无关配档原则、本地组件路由、可移植运营纪律与可选扩展 |
| [`framework/protocol/06-conformance-matrix.md`](framework/protocol/06-conformance-matrix.md) | 规范要求 vs 平台强制能力对照表、绑定合规自查清单 |
| [`framework/protocol/07-project-archive-layout.md`](framework/protocol/07-project-archive-layout.md) | 项目侧标准 `.pal/` 工作区与档案布局规范（各平台共用） |
| [`framework/templates/`](framework/templates/L1/charter.md) | `L1`/`L2a`/`L2b` 基础文档、审校指南与 7 类跨层交接物模板 |
| [`implementations/README.md`](implementations/README.md) | 平台实现与绑定编写指南（汇总各 Bot 产品的官方参考实现） |
| [`implementations/DS-Bot-PAL-Bots/`](implementations/DS-Bot-PAL-Bots/README.md) | 官方参考实现子模块：DS-Bot（`v0.4.2+`）角色指令模板、`.pal/` 初始化脚本与 `pal-ops-dsbot` Skill |
| [`implementations/Tobs-PAL-Bots/`](implementations/Tobs-PAL-Bots/README.md) | 官方参考实现子模块：Tobs 角色记忆仓模板、同步脚本与 `pal-ops-tobs` Skill |
| [`docs/migration-v0.1-to-v0.2.md`](docs/migration-v0.1-to-v0.2.md) | `v0.1.x` 到 `v0.2.0` 的架构差异与迁移说明 |
| [`CHANGELOG.md`](CHANGELOG.md) | 版本演进历史 |

---

## 4. 快速开始

- **克隆仓库（含各平台实现子模块）**：
  ```powershell
  git clone --recurse-submodules https://github.com/LGDMps/personal-agent-layers.git
  ```
- **理解协议**：依次阅读 [`framework/protocol/00-overview-and-invariants.md`](framework/protocol/00-overview-and-invariants.md) 至 [`framework/protocol/07-project-archive-layout.md`](framework/protocol/07-project-archive-layout.md)。
- **在具体平台落地**：直接选用 [`implementations/DS-Bot-PAL-Bots/`](implementations/DS-Bot-PAL-Bots/README.md) 或 [`implementations/Tobs-PAL-Bots/`](implementations/Tobs-PAL-Bots/README.md)，或阅读 [`implementations/README.md`](implementations/README.md) 为新平台编写绑定。

---

## 5. 许可证

本项目基于 [MIT License](LICENSE) 开源。
