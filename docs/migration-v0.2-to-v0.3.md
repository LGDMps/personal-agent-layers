# 从 v0.2.0 迁移到 v0.3.0 的对照与说明

> `v0.3.0` 将 PAL 从“固定 3 层单项目协议”升级为**自底向上编号（`L0` 锚定）、层级可伸缩、多 PAL 架构可耦合/分解**的通用分层智能体协议。

---

## 1. 核心架构变化对照

| 维度 | `v0.2.0`（固定三层四角色） | `v0.3.0`（弹性与可耦合协议内核） |
|---|---|---|
| **层级编号方向** | 自顶向下写死：`L1`（决策）→ `L2a`（主笔）⇄ `L2b`（审校）→ `L3`（执行） | **自底向上锚定 `L0`**：`L0`（执行）← `L1`（主笔/调度）[⇄ `L1b`（审校）] ← `L2`（决策）← `L3`（组合总管） |
| **角色后缀规则** | `L2a` 与 `L2b` 成对带 `a`/`b` 后缀 | **主序列去除 `a` 后缀**（`L1`、`L2`、`L3`、`Lk`）；仅保留 `L1` 所配可选独立审校 **`L1b`** 的 `b` 后缀 |
| **执行层分档命名** | `L3` / `L3-Heavy` / `L3-Eco` | `L0-Standard` / `L0-Heavy` / `L0-Eco` |
| **层级伸缩与上限** | 固定 3 层（单项目常过重，多项目又缺顶层） | 单项目推荐 **2–3 层**（`L1–L0` 或 `L2–L1–L0`）；跨项目组合软上限 **`L_max ≤ L3`**（4 层含 `L0`） |
| **审校闸门** | 全局强制 `L2b` 审校 | 在 `.pal/topology.md` 按 PAL 架构配置 **`review_policy`**（`mandatory` / `risk_gated` / `none`）；命中时仅凭 `APPROVED`、独立上级 `UPPER_ARBITRATED`（须上报人类）或人类裁决/跳过放行 |
| **`L0` 归属与双模授权** | 仅 `L2a → L3` 单一 `spec` 路径 | **`L0` 单架构归属**（严禁无谱系跨项目调用）；区分 **`MUTATING` `spec`**（子项目逐级下传；无 `L1` 顶层可直管专属 `L0` 处理无关杂务）与 **`READ_ONLY` `probe-spec`**（合法谱系高层可直调） |
| **非执行层源码读取** | `L2a` 只读调研，`L1` 可不授或极有限只读 | `Lk (k ≥ 1)` 保留被动只读权限但**非必要不亲自读**，优先派发 `probe-spec` 给 `L0`；`L1b` 仍严格物理隔离 |
| **人类定位与直连** | 入口限定 `Human ↔ L1`，另附非规范 `ADHOC Bypass` | **人类是最高权限层**，日常走 `L_top`，随时可直连任意层；任何层与人类直连产生决策/产出**必须**写 `direct-log.md` 并按需向上发 `sync-notice` |
| **多项目组合** | 不支持协议级多项目耦合 | 引入 **PAL 架构**、`.pal/topology.md` 与 `.pal/mounts.md`，支持不等深子架构挂载与零损解耦 |

---

## 2. 既有 `v0.2.0` 角色与目录映射表

对于正在运行 `v0.2.0` 3 层架构的项目（如 `ssr`），核心结构完全同构，仅做编号与目录对齐：

| `v0.2.0` 标识 / 目录 | `v0.3.0` 对应标识 / 目录 | 迁移说明 |
|---|---|---|
| `L1` / `.pal/L1/` | `L2` / `.pal/L2/` | 职责不变（`L_top`：章程、路线图、`mandate`、内裁、`briefing` 归档） |
| `L2a` / `.pal/L2a/` | `L1` / `.pal/L1/` | 职责不变（草案、送审、定稿 `spec`、调度/验收 `L0`、长文归档） |
| `L2b` / `.pal/L2b/` | `L1b` / `.pal/L1b/` | 职责不变（独立审校、不进源码、不写 `spec`、不验收 `L0`） |
| `L3` / `.pal/L3/` | `L0` / `.pal/L0/` | 职责不变；新增 `.pal/L0/probes/` 存放直调 `probe-spec` 报告 |
| `BLOCKED_NEEDS_L1` | `BLOCKED_NEEDS_UPPER` | 统一为泛化流程状态，指代向直接上级申请内裁 |
| `AWAITING_L1_HEAVY_APPROVAL` | `AWAITING_UPPER_HEAVY_APPROVAL` | 同上 |
| `AWAITING_L1_ARCHIVE` | `AWAITING_UPPER_ARCHIVE` | 同上 |

---

## 3. 存量项目迁移步骤建议

1. **新增 `.pal/topology.md`**：按当前项目复杂度声明 `L_top`（原 3 层填 `L2`，轻量化改造为 2 层则填 `L1`）、`Active-Layers`、`L0-Mode`、`Review-Policy` 与 `Upstream: Human`（或父架构）。
2. **按无冲突顺序重命名分层档案目录**（须先将旧 `L1` 移至 `L2` 腾出目录名，再迁移 `L2a`，避免 `git mv` 将 `L2a` 嵌入旧 `L1`）：
   ```powershell
   git mv .pal/L1 .pal/L2
   git mv .pal/L2a .pal/L1
   git mv .pal/L2b .pal/L1b
   git mv .pal/L3 .pal/L0
   ```
3. **补齐新模板**：从 `framework/templates/handoffs/` 与 `framework/templates/layer/` 同步 `probe-spec.md`、`sync-notice.md` 与 `direct-log.md` 至 `.pal/templates/`。
4. **更新子模块绑定时再切换**：若项目依赖 `implementations/DS-Bot-PAL-Bots` 或 `implementations/Tobs-PAL-Bots` 的自动化脚本与 Bot 提示词，请待对应子模块升级至 `v0.3.0` 后再统一执行迁移。
