# PAL 架构拓扑清单 (`topology.md`)

> **归属**：本 PAL 架构的 `L_top` 维护（其余层只读；跨架构校验时子架构仅查自身本文件）。
> **作用**：声明本 PAL 架构的层级深度、活跃角色、`L0` 授权模式、独立审校政策与上游绑定。

---

- **Protocol-Version**：`v0.3.0`
- **Arch-ID**：`<ARCH_ID>` <!-- 如 ssr / pal / hq -->
- **Project-Name**：`<PROJECT_NAME>`
- **L_top**：`L2` <!-- 常见：L1 (2层) | L2 (3层) | L3 (4层组合) -->
- **Active-Layers**：`L0, L1, L1b, L2` <!-- 仅列出本架构实际启用的层级 -->
- **L0-Mode**：`MUTATING_AND_PROBE` <!-- MUTATING_AND_PROBE (由本架构最底管理层派发；无 L1 的顶层架构可直管隔离的专属 L0) | READ_ONLY_ONLY -->
- **Review-Policy**：`mandatory` <!-- mandatory | risk_gated | none -->
- **Upstream**：`Human` <!-- 独立运行填 Human；耦合挂载填 <parent_arch_id>:<Lm>，须满足 m > L_top -->
- **Target-Workspace**：`<项目根路径或占位符>`
- **Mounts-Manifest**：`NONE` <!-- 若本架构挂载了子架构，填写 .pal/mounts.md -->
- **Updated-At**：`<YYYY-MM-DD>`
