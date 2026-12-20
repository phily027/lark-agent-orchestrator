# Lark Agent Orchestrator

> 面向飞书 / Lark 的**双 Bot 读写分轨 · 多模型路由 · 证据核实早晚报 · 全量对抗审核**本地 AI Agent 编排架构参考。

本项目**仅提供完整架构设计、交互式架构图、关键不变量、状态机说明与脱敏配置模板**，不包含任何业务源码、真实账号、私有提示词或运行凭据。你可以基于这套设计，用自己偏好的语言与 CLI 工具链从零搭建个人或团队的本地 AI 工作总控台。

> English overview: [README.en.md](README.en.md)

---

## 为什么做这套架构

日常用单一聊天 Bot 指挥 AI Agent 干活，很快会遇到四个典型痛点：

1. **消息淹没**：高频派活、追问、插话和长任务回执堆在同一个对话框，早晚报/总结报告根本找不到。
2. **早晚报失真**：只总结聊天记录而不查数据库实时证据，容易把“正在推进中”当成“失败”、把“早就结案”的旧账反复报成“待拍板”。
3. **单模型卡壳**：主力模型撞额度或测试/审核和实现用同一个模型会话，既容易停工，又容易出现同源盲区。
4. **排版侵入提示词**：为了把回复做成好看的卡片，反复往主脑 system prompt 里塞格式约束，反而挤压推理注意力并容易漂移。

**Lark Agent Orchestrator** 用五层解耦架构系统性解决这四个问题。

---

## 六条核心设计原则

1. **双 Bot 读写分轨**：指挥 Bot 只管高频派活、插话、加急提醒；总览 Bot 严格**只读**，专职早晚报与正式交付件，物理隔离噪音。
2. **单主脑 + 异步 Worker 池**：单一逻辑主会话负责理解、拆解、记忆与裁定；耗时任务全部交给带租约、退出码与收据的异步 Worker，在隔离 worktree 中续用原生会话。
3. **全量双视角对抗审核**：所有改代码任务不分档位均经过「实现 → 测试 → 独立主审核 + 只读第二视角对抗审（主视角撞额度时自动降级免费档临时顶替）」。
4. **证据核实早晚报**：先从权威数据库采集实时状态（时长、活跃任务、待唤醒点、近期用户原话、决策记录、配额恢复检测），再交给**零工具隔离的精炼模型**统一判决分栏，主卡与展开明细同源，彻底杜绝过时幽灵项。
5. **纯传输层 Card 2.0 渲染**：主脑照常输出自然 Markdown（**零提示词改动**），由传输收尾层确定性地升级为飞书 Card 2.0（标题栏、原生表格、分割线、超长日志折叠），流式吐字期间保持单块不抖动。
6. **权威状态 + 双轨检索 + 跨平台隔离**：PostgreSQL 承担强一致主账本，SQLite FTS5 承担零依赖本地知识检索；引入 S/M/L 确定性风险门禁；支持 Windows（SCM + DPAPI + Job Object + `BelowNormal`）与 macOS（`launchd` + Keychain + POSIX 进程组 + `nice(+10)`）双平台运行。

---

## 五层架构总览

打开交互式蓝图：[docs/architecture.html](docs/architecture.html)（已内置本地色值兜底，直接用 Chrome / Edge 双击即可查看五层泳道、4 条核心链路动画高亮与节点说明）。

```text
[Layer 01] 飞书 / Lark 双 Bot 读写分轨层
  ├─ Command Bot（读写：自然语言派活 · 插话 · 流式卡 · 应用内加急）
  ├─ Overview Bot（只读：早晚报 Card 2.0 · 正式交付物）
  └─ 可选本人只读桥接（查文档/背景） / 其他授权群聊（仅作背景，不自动建单）
                                │
                                ▼
[Layer 02] 五服务守护编排层（OS 服务常驻 · 自动重启 · 租约防重）
  collector（入站采集） · observer（按需语义观察） · controller（单主会话）
  runner（异步 Worker 池） · supervisor（出站回读 / 定时早晚报 / 健康哨兵 / 代重启）
                                │
                                ▼
[Layer 03] 多模型执行与对抗审核层（支持 auto 额度回落）
  ├─ 主脑 Orchestrator（挂载业务工具与调度工具，超限自动归档并从 DB 续种）
  ├─ 主干 Worker（实现 / 测试 / 独立主审核 / 只读查询）
  ├─ 第二视角对抗审（异构模型 · read-only 沙箱；缺额自动切换免费无工具档顶替）
  └─ 早晚报精炼（零 MCP 隔离会话 · 证据核实三栏判决）
                                │
                                ▼
[Layer 04] 权威状态与双轨存储层（PostgreSQL 强一致主账本 + SQLite FTS5 本地知识检索）
  PostgreSQL：inbox / delegations · jobs / wakeups · memories / commitments · output_journal · reply_streams
  SQLite FTS5：kb_search（CJK 双字 + 英文标识符加权 + BM25 + WAL 增量同步，零外部依赖）
                                │
                                ▼
[Layer 05] 轻量门禁、运维自愈与双平台分发层（Windows & macOS）
  diff_tier（S/M/L 风险分级） · health_sentinel · 异盘灾备镜像 · 6-CLI 每日自更 · Lark Hub Studio（Win/macOS）
```

---

## 文档导航

| 文档 | 内容 |
|---|---|
| [docs/architecture.html](docs/architecture.html) | **交互式五层架构蓝图**（双击浏览器打开，支持 4 条链路切换与节点详情） |
| [docs/architecture.md](docs/architecture.md) | 五层职责、服务分工、核心状态机与消息时序 |
| [docs/adversarial-review-and-fallback.md](docs/adversarial-review-and-fallback.md) | 双视角对抗审核闭环、异构沙箱与免费档缺额顶替机制 |
| [docs/evidence-verified-digest.md](docs/evidence-verified-digest.md) | 证据核实早晚报：多维证据采集、三栏判决与根治过时项 |
| [docs/card-2-transport-rendering.md](docs/card-2-transport-rendering.md) | 零提示词侵入的纯传输层 Card 2.0 渲染方案与 Schema 踩坑清单 |
| [docs/security-and-dr.md](docs/security-and-dr.md) | 最小权限边界、秘密脱敏、保守磁盘 GC 与 A 桶异盘灾备 |
| [docs/data-model.md](docs/data-model.md) | 权威数据库核心表职责与关键不变量（概念设计） |
| [docs/lightweight-gates-and-sqlite-kb.md](docs/lightweight-gates-and-sqlite-kb.md) | **双轨存储（PG + SQLite FTS5）、S/M/L 门禁、Fast Tier 与 Windows/macOS 跨平台隔离** |
| [examples/config.example.json](examples/config.example.json) | 完全脱敏的配置结构参考模板（纯占位符） |

> 想要开箱即用的双平台安装器与托盘控制台？参考配套发布仓：[Lark Hub Studio（Windows & macOS）](https://github.com/phily027/lark-hub-studio)

---

## 复现路线图（如果你想自己搭一套）

1. **先立边界**：将总控台独立部署于业务代码仓之外，并准备两个独立应用 Bot（读写指挥 + 只读总览）及独立数据库实例。
2. **搭状态层**：按 [docs/data-model.md](docs/data-model.md) 建立入站、委托、任务租约、唤醒、记忆、出站围栏与流式收据表。
3. **接常驻服务**：拆分采集、主控、执行器、守护四个最小进程（桌面语义观察按需加第五个），用 OS 服务托管与自动重启。
4. **上多模型与对抗审核**：主干流程与第二视角使用不同模型家族，第二视角强制只读沙箱 + 敏感文件排除 + 凭据脱敏，并预留免费无工具档位在缺额时顶替。
5. **加纯传输层卡片与早晚报**：按 [docs/card-2-transport-rendering.md](docs/card-2-transport-rendering.md) 与 [docs/evidence-verified-digest.md](docs/evidence-verified-digest.md) 实现无侵入 Card 2.0 渲染和证据核实早晚报。
6. **补运维闭环**：最后加上健康哨兵、保守磁盘 GC（默认 dry-run，硬保护工作区与凭据）与异盘灾备镜像（零凭据纯度门禁 + 缩水熔断 + 逐文件 SHA-256）。

---

## 开源范围声明

- 本仓库**仅分享通用架构设计与工程实践**，不含任何真实部署代码、私有凭据、聊天记录、个人路径或业务数据。
- 文中涉及的模型类别、服务角色与配置字段均为通用占位示例，使用者应自行接入合法授权的模型账号与 IM 应用。

## License

[MIT](LICENSE)
