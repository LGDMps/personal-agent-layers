# 参考实现案例：DS-Bot-PAL-Bots 绑定说明

> **定位声明**：本文档整理自 `DS-Bot-PAL-Bots` 的实现方案，**仅作为 PAL 协议在 DS-Bot（v0.4.2+，兼容 v0.4.0+）上的参考绑定**，继承 [`protocol/07-project-archive-layout.md`](../protocol/07-project-archive-layout.md) 定义的项目侧统一 `.pal/` 工作区结构。完整角色指令模板与 `Chief` 运维 Skill [`pal-ops-dsbot`](../DS-Bot-PAL-Bots/skills/pal-ops-dsbot/SKILL.md) 见 [`DS-Bot-PAL-Bots`](../DS-Bot-PAL-Bots/README.md)。

---

## 1. 平台机制映射

| PAL 协议机制 | DS-Bot 对应实现 | 说明 |
|---|---|---|
| **一层一个身份** | 每层实例建为独立普通公开 Bot（`<PROJECT>-L1` / `-L2a-*` / `-L2b` / `-L3-*` / `-L3-Heavy-*` / `-L3-Eco-*`） | `Chief` 保留为唯一 Main Bot（仅管建队、换模与变更，不参与业务）；各 Bot 拥有独立的 `instructions`、私聊 Session 链与自身记忆目录 |
| **工作区授权** | Bot 级 `workDir` + DSH `Workspace`（`workspace-write`）权限预设 + 可选 `extra_dirs`（最多 8 个） | `L1`→`.pal/L1`、`L2a`→`.pal/L2a`、`L2b`→`.pal/L2b`、`L3`/`L3-Heavy`/`L3-Eco`→`<项目根>`；DSH 对 `Workspace` 预设只限制写入边界，不限制传入绝对路径的只读；单仓 PAL 默认 `extra_dirs` 留空，跨仓 API Bot 可按需通过 `update_bot` 挂载 |
| **层间交接通道** | Call & Return 生命周期（`delegate_work` / `ask_back` / `answer_work` / `cancel_work` / `note_bot`，`coordination.sqlite` 账本） + `.pal/` 落盘文件 | 上游调用 `delegate_work` 发起 `#W…` 任务并等待；下游将报告落盘后，把回执作为本轮最终回复输出即自动关闭 `#W…` 并送回上游（阻塞请示可走 `ask_back` / `answer_work`）；严禁在群聊中跑 PAL 业务交接 |
| **档案落盘与隔离** | `<项目根>/.pal/{AGENT-LAYERS.md, templates, L1, L2a, L2b, L3}` + `.git/info/exclude` 排除 | `L3` 仅写 `.pal/L3/tasks/` 临时报告；`L2a` 验收后归档永久长文至 `.pal/L2a/tasks/`；`L1` 归档任务书与简报至 `.pal/L1/` |
| **模型路由** | 单 Bot 独立配置 `model` + `effort`（支持 `Chief` 定时排班切换） | 直接满足 `L1`/`L2a`/`L2b`/`L3`/`L3-Heavy` 的异构配档；`L3-Eco` 作为独立低成本本地组件 Bot，仅接收 `L3`/`L3-Heavy` 的子步骤委托 |
| **上下文管理** | 单连续会话 + Context Steward 自动 Checkpoint / 滚动换段 + 后台任务（`task_start`）+ `chat-index.sqlite` | v0.3.10 起回归单连续会话（无独立 `Assignment` 会话）；依赖 Steward 自动分段、并发转后台任务，并通过规程要求每单严格从 `.pal/` 落盘交接物恢复上下文 |

---

## 2. 硬拦截 vs 软约定边界

| 规范边界 | 强制方式（硬拦截 / 约定补足） | 说明 |
|---|---|---|
| **身份与私聊隔离** | 硬拦截（私聊）+ 约定补足（禁 `bot_recall`） | DS-Bot 各 Bot 私聊记录互不可见；公开 Bot 可主动调 `bot_recall` 只读其他公开 Bot 的 `MEMORY.md`，由 `instructions` 硬禁止（不可开启「隐私 Bot」，否则发消息/跨目录写入需审批且不支持 `extra_dirs`） |
| **层间交接方向** | 硬拦截（Call & Return 账本） | `delegate_work` 原生路由与自动回传；下游禁止对正在等待的上游反向调用 `delegate_work` 或 `note_bot`，强制通过本轮最终回复自动关闭 `#W…` 并回传（阻塞请示走 `ask_back` / `answer_work`） |
| **业务源码写入权** | 硬拦截（`Workspace` 预设） | `L1`、`L2a`、`L2b` 的 `workDir` 均位于 `.pal/` 子目录内且未挂业务仓为 `extra_dirs`，物理上无法修改业务源码 |
| **`L2b` 源码隔离** | 约定补足 | DSH 不拦截绝对路径读取，靠 `L2b` `instructions` 严禁读取业务源码并直接以 `BLOCKED_NEEDS_MORE` 结案退回 |
| **`L3` 不碰 `.pal/{L1,L2a,L2b,templates}`** | 约定补足 + 验收检查 | `L3` 的 `workDir` 在 `<项目根>`（且 `extra_dirs` 为纯增量追加，无子目录拒绝规则），靠 `instructions` 禁止并由 `L2a` 验收时执行 `git -C .pal status` 检查 |
| **过程文档与源码树分离** | 硬拦截（`.git/info/exclude`）+ 约定补足 | `.git/info/exclude` 排除 `.pal/`；`L2a` 验收检查业务仓 `git status` 仅含 `spec` 白名单文件 |
| **审校 / 重型档 / Eco 闸门** | 约定补足 | `L2a` 未获 `APPROVED` 不派发 `L3`；`L3-Heavy` 缺 `Heavy-Approval` 拒单；`L3-Eco` 校验调用方非 `L3`/`L3-Heavy` 即拒单 |

---

## 3. 已知能力缺口与泄漏面处置

1. **DSH 不拦截绝对路径只读、`extra_dirs` 无子目录拒绝列表**：`v0.4.0` 的 `extra_dirs` 仅在 `Workspace` 模式下对 `write`/`edit`/`apply_patch` 自动放行额外根目录，**不自动放行 Shell 命令**，且不支持本地 Agent CLI Bot 与隐私 Bot，也无子目录排除能力；因此默认继续将 `.pal/` 放在 `<项目根>` 内，靠 `instructions` 红线与 `L2a` 验收检查兜底；后续可通过 DSH / DS-Bot 插件钩子（`ctx.on('tools/execute', ...)`）按 Bot 名称升级为运行时硬拦截。
2. **普通 Bot 可调 `update_bot` 或 `working_directory`**：`v0.3.10+` 已对普通 Bot 隐藏 Main 专属管理类工具（`create_bot`、`stop_bot`、`create_group`、`delete_group`），但 `update_bot`（含 `extra_dirs`）与 `working_directory` 仍保留用于自调，因此所有角色 `instructions` 明令禁止自调 `update_bot` 与 `working_directory`（读取外部文件一律传绝对路径）。
3. **无独立 `Assignment` 会话**：依赖 Context Steward 分段与自包含交接物；不把硬规程或一次性任务状态放进会被自动整理的 `MEMORY.md`。（`v0.4.2+` 新增工具死循环/重复重试**可见暂停守卫** `TURN_PAUSED_LOOP` / `TURN_PAUSED_SWITCH_LIMIT`，可避免空烧 Token；触发后先核查是否已命中 PAL 熔断条件，勿盲目继续。）
4. **`.pal/` 不可做成指向网盘同步目录的 Junction / 符号链接**：DSH 路径校验会做 `realpath()` 穿透，穿透到 `<项目根>` 之外会导致 `L3` 写入 `.pal/L3/` 被拒绝；同步需走独立 Git remote 或离线拷贝。

---

## 4. 启动与模型策略

- **模型选用与思考强度**：DS-Bot 由人类或 `Chief` 按 Bot 显式设置 `model` 与 `effort`，并以 `<项目根>/.pal/AGENT-LAYERS.md` 作为推荐参考（启动时非阻断核对）；可通过 Feature Packs（`v0.3.10+`）关闭 `L2b`/`L3-Eco` 不需要的 MCP/Skill，并关闭不用的 Mailbox 连接器（`v0.4.1+` 卸载 `mail_*` 工具）节省上下文；`v0.4.2+` 优化了 ChatGPT 订阅档提示词缓存命中率并保留 `effort` 选项。
- **分时段模型排班（可选扩展）**：可通过 `Chief` 运维 Skill `pal-ops-dsbot`（`05-model-schedule`）维护被 `.gitignore` 忽略的 `MODEL-SCHEDULE.local.md` 与每日定时任务（`v0.3.9+` 支持暂停/恢复，`v0.4.2` 修复桌面端定时任务入口并支持 DSH 0.2.2 一键开启），按时段自动为各 Bot 切换可用模型/峰谷档位；切换仅改 `model`/`effort`，不改变角色边界与 `Heavy-Approval` 审批门槛。
- **`L3-Eco` 约束**：仅作为 `L3`/`L3-Heavy` 的执行期机械子步骤助手，严禁接收 `L2a`/`L1`/`L2b` 直接派单。
