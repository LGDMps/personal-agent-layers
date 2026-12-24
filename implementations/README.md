# PAL 平台实现与绑定编写指南 (`implementations/README.md`)

> 本目录存放将 [PAL 抽象协议内核](../framework/protocol/00-overview-and-invariants.md) 落到具体 Bot 产品的**参考实现子模块**与绑定编写规范。
> 协议内核本身不绑定任何平台；每个实现目录需自包含绑定说明（回答「该平台如何落实协议规范，以及哪些边界无法由运行时强制」）。

---

## 1. 编写一条 PAL 实现/绑定的基本原则

1. **不得反向修改协议硬要求**：平台不具备某项隔离或路由能力时，只能把「能力缺口」与「约定补足方式」写进该实现的绑定文档，不得降低协议规范。
2. **明确区分硬拦截与软约定**：参考 [`framework/protocol/06-conformance-matrix.md`](../framework/protocol/06-conformance-matrix.md)，逐项说明平台能在运行时拦住什么、哪些仅靠角色规程与验收检查维持。
3. **不搬运私有配置**：绑定文档中不得包含本机绝对路径、个人用户名、私有模型名或真实本地路由。

---

## 2. 绑定合规与缺口声明模板

任何新平台绑定应包含以下章节：

```markdown
## 1. 平台机制映射
（说明身份隔离、工作区授权、层间交接通道、档案落盘、模型路由如何对应 PAL 规范）

## 2. 硬拦截 vs 软约定边界
| 规范边界 | 强制方式（硬拦截 / 约定补足） | 说明 |
|---|---|---|

## 3. 已知能力缺口与泄漏面处置
（例如：Shell 旁路读取、调度与执行共享写权限、无独立工作会话等，以及对应的弥补纪律）

## 4. 启动与模型不符策略
（说明采用「运行时路由约束 + 非阻断提示」还是「人工选模型 + 启动硬拦截」）
```

---

## 3. 现有参考实现

> **版本对齐说明**：本仓库协议内核已升级至 **`v0.3.0`**（自底向上 `L0` 锚定、弹性层级与 PAL 架构耦合/分解）。其中 [`DS-Bot-PAL-Bots/`](DS-Bot-PAL-Bots/README.md) 已同步升级至 **`v0.3.0`**；[`Tobs-PAL-Bots/`](Tobs-PAL-Bots/README.md) 目前仍基于 **`v0.2.0`**（固定 `L1/L2a/L2b/L3`）编写，将在后续版本中按 `v0.3.0` 协议内核同步演进。

- [`DS-Bot-PAL-Bots/`](DS-Bot-PAL-Bots/README.md)：基于 DS-Bot（`v0.4.7+`）的参考实现（绑定说明见 [`FRAMEWORK-BINDING.md`](DS-Bot-PAL-Bots/FRAMEWORK-BINDING.md)，`Chief` 运维 Skill 见 [`pal-ops-dsbot`](DS-Bot-PAL-Bots/skills/pal-ops-dsbot/SKILL.md)）。
- [`DS-Bot-Orca-PAL-Bots/`](DS-Bot-Orca-PAL-Bots/README.md)：**DS-Bot（`L2`/可选 `L3`）+ Orca（`L1`/Worktree `L0`/盲审 `L1b`）** 跨 Harness 异构协作参考实现（绑定说明见 [`FRAMEWORK-BINDING.md`](DS-Bot-Orca-PAL-Bots/FRAMEWORK-BINDING.md)，实验手册见 [`experiment-mvp-walkthrough.md`](DS-Bot-Orca-PAL-Bots/docs/experiment-mvp-walkthrough.md)）。
- [`Tobs-PAL-Bots/`](Tobs-PAL-Bots/README.md)：基于 Tobs（PersonaBot 插件层）的参考实现（绑定与设计说明见 [`FRAMEWORK.md`](Tobs-PAL-Bots/FRAMEWORK.md)，`Tob` 运维 Skill 见 [`pal-ops-tobs`](Tobs-PAL-Bots/skills/pal-ops-tobs/SKILL.md)）。
