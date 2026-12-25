# 07. 项目侧标准 `.pal/` 工作区与档案布局规范

> 本节规定每个 PAL 架构在目标项目/工作区根目录下建立的**通用、平台无关、随活跃层级弹性展开的 `.pal/` 工作区与档案布局**。无论宿主产品是否提供独立记忆仓，均推荐以 `<架构根>/.pal/` 作为主要 PAL 工作区与项目档案承载点。

---

## 1. 设计定位（PAL 架构主权与弹性展开）

- **工作留痕属于 PAL 架构本身**：拓扑清单、章程、任务书、方案草案、审校记录、执行/探查报告、直连台账与结项简报，本质上是该项目/业务域的演进资产，不应只附着在某个具体 Bot 实例的私有记忆仓里。
- **按需建层目录**：`.pal/` 下只创建当前架构在 `topology.md` 中声明的活跃层级目录（例如 2 层架构只有 `L1/`、`L0/` 与可选 `L1b/`；3 层架构有 `L2/`、`L1/`、`L0/` 与可选 `L1b/`；4 层组合架构有 `L3/`、`L0/` 与 `mounts.md`）。

---

## 2. 标准弹性目录树

以下以通用 PAL 架构为例展示完整布局（按实际 `L_top` 裁剪或扩展）：

```text
<架构根>/.pal/
├── .gitignore                 # 忽略 AGENT-LAYERS.local.md、MODEL-SCHEDULE.local.md、*.local.md 及系统临时文件
├── topology.md                # PAL 架构拓扑声明：Arch-ID、L_top、活跃层、L0-Mode、review_policy、upstream 绑定
├── mounts.md                  # [可选] 仅存在挂载了子架构的父/组合架构中，登记子架构指针与边界
├── AGENT-LAYERS.md            # 本架构模型配档推荐表（唯一参考源）
├── templates/                 # 集中存放只读标准模板与审校指南
│   ├── mandate.md
│   ├── draft-plan.md
│   ├── review-request.md
│   ├── review-notes.md
│   ├── spec.md
│   ├── probe-spec.md
│   ├── report.md
│   ├── briefing.md
│   ├── sync-notice.md
│   ├── direct-log.md
│   └── gpt-defense-review.md
├── L<top>/                    # 顶层决策区（2 层架构中即 L1/；3 层架构中为 L2/；组合架构中为 L3/）
│   ├── charter.md
│   ├── charter-changelog.md
│   ├── roadmap.md
│   ├── direct-log.md          # 人类直连本层的必选归档台账
│   ├── probes/                # [可选] 本层直调 L0 探查的 probe-spec 与结果索引
│   └── tasks/<TASK-ID>/{mandate.md, briefing.md, sync-notices.md}
├── L1/                        # 最底管理/主笔区（若 L_top == L1，则与上方 L<top>/ 合并为同一 L1/）
│   ├── _dispatch-<L1 实例>.md
│   ├── direct-log.md
│   ├── probes/
│   └── tasks/<TASK-ID>/
│       ├── draft-plan.md
│       ├── review-request-r<n>.md
│       ├── review-notes.md
│       ├── spec-<slice>-attempt-<n>.md
│       ├── report-<slice>-attempt-<n>.md
│       └── briefing.md
├── L1b/                       # [可选] 独立审校区（仅当启用 L1b 审校模块时存在）
│   ├── review-log.md
│   ├── direct-log.md
│   └── rounds/<TASK-ID>-round-<n>.md
└── L0/                        # 本架构专属执行与探查报告落盘区
    ├── direct-log.md
    ├── tasks/<TASK-ID>/<slice>-attempt-<n>-report.md
    └── probes/<PROBE-ID>-report.md
```

---

## 3. 各层读写权限与隔离契约

| 目录 / 文件 | `L_top` / `L2+` | `L1`（最底管理层） | `L1b`（审校） | `L0` / `L0-Heavy` | `L0-Eco`（层内组件） | 合法祖先架构 `Lm` |
|---|---|---|---|---|---|---|
| `topology.md`、`AGENT-LAYERS.md`、`templates/` | 维护 `topology`/`mounts`；其余只读 | 只读 | 只读 | 只读 | 只读 | 只读 |
| `.pal/L<top>/`（若 `L_top ≥ L2`） | **读写** | 只读（`tasks/` 摘录） | 禁读（按需任务书摘录除外） | **禁止读写** | **禁止读写** | 只读（`briefing`/`sync-notice`） |
| `.pal/L1/` | 默认禁读工艺文档（仅裁决或人类追问时按指针单点只读） | **读写** | 只读（`review-request-r<n>.md`） | 只读（仅本切片 `spec`） | **禁止写入** | 默认禁读工艺文档（仅按需追溯指针） |
| `.pal/L1b/` | 禁改（仅裁决按需只读） | 只读（`rounds/`） | **读写** | **禁止读写** | **禁止读写** | 禁改 |
| `.pal/L0/` | 仅读己方直调的 `probes/`（**严禁翻阅 `tasks/`**） | 只读（`tasks/`/`probes/` 读回归档） | **禁止读写** | **仅写本切片/本探查报告及 `direct-log.md`** | **禁止写入** | 仅读己方直调的 `probes/`（**严禁翻阅 `tasks/`**） |
| 目标业务源码（`.pal/` 之外） | 被动只读，**非必要不亲自读**；**禁改** | 只读调研（非必要不亲自读大范围）；**禁改** | **严禁读取目标源码补证** | `MUTATING` 仅改 `spec` 白名单；`READ_ONLY` 零改动 | **仅改子白名单** | **禁止越过子架构直接修改**；只读探查优先派 `target:L0` |

---

## 4. 版本管理与源码树隔离

1. **业务仓完全纯净**：在 `<架构根>/.git/info/exclude` 中排除 `/.pal/`（不污染业务仓 `.gitignore`），并在 `<架构根>/.pal/` 内部独立执行 `git init`，使 PAL 档案独立留痕。
2. **历史旧仓兼容**：若已有项目此前在主仓 Git 中跟踪了 `.pal/` 下的文件（例如 `.pal/AGENT-LAYERS.md`），初始化脚本**不得**在 `.pal/` 内创建嵌套 `.git`（避免 submodule/gitlink 冲突），而应向主仓 `.git/info/exclude` 写入 `/.pal/L*/` 等未跟踪子目录；日后如需解耦，在主仓执行 `git rm --cached -r .pal` 提交后再重新初始化即可。
3. **禁止跨根符号链接**：`.pal/` 及其子目录**不得**做成指向业务仓外部（如云同步目录）的 Junction 或符号链接，以免路径穿透校验沙箱判定越界而拒绝写入。
4. **公私边界**：真实私有模型路由、本地排班表等敏感/本机配置一律写入 `*.local.md`（如 `AGENT-LAYERS.local.md`、`MODEL-SCHEDULE.local.md`），由 `.pal/.gitignore` 排除。
5. **耦合不合并**：父架构挂载子架构时，只在父 `.pal/mounts.md` 记录路径指针与契约，**严禁**把子仓 `.pal/` 复制或软链进父仓 `.pal/`。
