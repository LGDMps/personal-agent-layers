# 07. 项目侧标准 `.pal/` 工作区与档案布局规范

> 本节规定采用 PAL 协议的项目在业务主仓内建立的**通用、平台无关的 `.pal/` 工作区与项目级档案布局**。无论宿主产品自身是否提供独立记忆仓或会话归档，均推荐以项目主仓内的 `.pal/` 作为主要 PAL 工作区与项目档案承载点，从而实现不同 Bot 产品间的通用化接入与平滑迁移。

---

## 1. 设计定位（项目主权，而非 Bot 私产）

- **工作留痕属于项目本身**：需求任务书、方案草案、审校记录、执行契约、执行报告与结项简报，本质上是项目演进资产，不应只附着在某个具体 Bot 实例的私有记忆仓里。
- **平台无关、可叠加**：
  - 对于无独立档案仓的平台（如 DS-Bot），`<项目根>/.pal/` 即完整的标准 PAL 交接与归档工作区；
  - 对于自带 Bot 记忆仓的平台（如 Tobs），各 Bot 记忆仓内的留痕与 Git 历史作为**不冲突的纯增量**继续保留，项目侧仍同步维护标准 `.pal/`。

---

## 2. 标准目录树

```text
<项目根>/.pal/
├── .gitignore                 # 忽略 AGENT-LAYERS.local.md、MODEL-SCHEDULE.local.md、*.local.md 及系统临时文件
├── AGENT-LAYERS.md            # 项目模型配档推荐表（各平台共用唯一参考源）
├── templates/                 # 集中存放只读标准模板与审校指南（替代分散的平台公共模板）
│   ├── mandate.md
│   ├── draft-plan.md
│   ├── review-request.md
│   ├── review-notes.md
│   ├── spec.md
│   ├── report.md
│   ├── briefing.md
│   └── gpt-defense-review.md
├── L1/                        # L1 专属写区
│   ├── charter.md
│   ├── charter-changelog.md
│   ├── roadmap.md
│   └── tasks/<TASK-ID>/{mandate.md, briefing.md}
├── L2a/                       # L2a 专属写区（完整工艺长文永久档案）
│   ├── _dispatch-<L2a 实例>.md
│   └── tasks/<TASK-ID>/
│       ├── draft-plan.md
│       ├── review-request-r<n>.md
│       ├── review-notes.md
│       ├── spec-<slice>-attempt-<n>.md
│       ├── report-<slice>-attempt-<n>.md
│       └── briefing.md
├── L2b/                       # L2b 专属写区
│   ├── review-log.md
│   └── rounds/<TASK-ID>-round-<n>.md
└── L3/                        # L3 / L3-Heavy 专属报告落盘区
    └── tasks/<TASK-ID>/<slice>-attempt-<n>-report.md
```

---

## 3. 各层读写权限与隔离契约

| 目录 / 文件 | `L1` | `L2a` | `L2b` | `L3` / `L3-Heavy` | `L3-Eco`（可选本地组件） |
|---|---|---|---|---|---|
| `AGENT-LAYERS.md` & `templates/` | 只读 | 只读 | 只读 | 只读 | 只读 |
| `.pal/L1/` | **读写** | 只读（`tasks/`） | 禁读（按需只读任务书摘录除外） | **禁止读写** | **禁止读写** |
| `.pal/L2a/` | 只读（`briefing.md` 等按需） | **读写** | 只读（`review-request-r<n>.md`） | 只读（仅本切片 `spec`） | **禁止写入** |
| `.pal/L2b/` | 禁改 | 只读（`rounds/`） | **读写** | **禁止读写** | **禁止读写** |
| `.pal/L3/` | 禁改 | 只读（`tasks/` 读回归档） | **禁止读写** | **仅写本切片本次报告** | **禁止写入** |
| 业务源码树（`.pal/` 之外） | 极有限只读 | 只读调研，**禁改** | **严禁读取业务源码补证** | **仅改 `spec` 白名单** | **仅改子白名单** |

---

## 4. 版本管理与源码树隔离

1. **业务仓完全纯净**：在 `<项目根>/.git/info/exclude` 中排除 `/.pal/`（不污染业务仓 `.gitignore`），并在 `<项目根>/.pal/` 内部独立执行 `git init`，使 PAL 档案独立留痕。
2. **历史旧仓兼容**：若已有项目此前在主仓 Git 中跟踪了 `.pal/` 下的文件（例如 `.pal/AGENT-LAYERS.md`），初始化脚本**不得**在 `.pal/` 内创建嵌套 `.git`（避免 submodule/gitlink 冲突），而应向主仓 `.git/info/exclude` 写入 `/.pal/L1/`、`/.pal/L2a/`、`/.pal/L2b/`、`/.pal/L3/` 等未跟踪子目录；日后如需解耦，在主仓执行 `git rm --cached -r .pal` 提交后再重新初始化即可。
3. **禁止跨根符号链接**：`.pal/` 及其子目录**不得**做成指向业务仓外部（如云同步目录）的 Junction 或符号链接，以免支持路径穿透校验的沙箱判定路径越出 `<项目根>` 而拒绝写入。
4. **公私边界**：真实私有模型路由、本地排班表等敏感/本机配置一律写入 `*.local.md`（如 `AGENT-LAYERS.local.md`、`MODEL-SCHEDULE.local.md`），由 `.pal/.gitignore` 排除。
