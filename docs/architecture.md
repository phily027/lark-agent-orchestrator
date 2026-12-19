# 五层架构深度说明

## 1. 分层职责总览

| 层级 | 组件 | 核心职责 | 关键约束 |
|---|---|---|---|
| **Layer 01：双 Bot 读写分轨** | Command Bot（读写）、Overview Bot（只读）、可选用户只读桥接、其他授权群聊 | 隔离开高频指令与低频总览；区分“明确委托”与“被动背景” | 只有负责人私聊或群内 `@Command Bot` 可新建委托；Overview Bot 永不接指令 |
| **Layer 02：五服务守护编排** | `collector`、`observer`（按需）、`controller`、`runner`、`supervisor` | 解耦入站采集、主脑推理、异步执行、出站投递与哨兵巡检 | 独立 OS 服务托管、开机自启、故障自动重启、租约防双跑 |
| **Layer 03：多模型执行与容错** | 主脑 Orchestrator、主干 Worker、只读第二视角对抗审、零 MCP 早晚报精炼 | 按角色分工；跨模型家族消除盲区；撞额度自动降级 | 所有改代码任务必走双视角对抗审核；第二视角强制只读沙箱 |
| **Layer 04：权威状态与围栏** | 关系型数据库（如 PostgreSQL 16） | 存储消息、委托、任务、唤醒、记忆、出站围栏、流式收据 | 数据库是唯一真源；缓存可重建；未知外发先对账不盲重放 |
| **Layer 05：自愈、灾备与治理** | `health_sentinel`、逻辑备份、A 桶异盘镜像、保守磁盘 GC | 水位监控、异常代重启、防单盘损毁、无误删清理 | 异盘镜像经零凭据门禁与缩水熔断；GC 默认仅演练 |

## 2. 为什么拆成 5 个服务而不是 1 个大脚本

- **故障隔离**：采集断网或某个长任务 Worker 卡死，不会拖垮出站投递与早晚报定时器。
- **平滑重载**：切换 Worker 模型档位或升级卡片渲染层时，只需重载 `controller` / `supervisor`，正在跑的长任务不受影响。
- **清晰租约**：`runner` 通过数据库行级租约拉单，同一工作目录的非只读任务严格串行，只读查询走独立名额不排在开发任务后面。
- **可观测恢复**：进程重启后所有游标、待唤醒点、未确认回执与流式卡片状态均从数据库恢复。

## 3. 核心时序：派活 → 执行 → 双视角审 → 回写

```mermaid
sequenceDiagram
    participant U as 负责人
    participant CB as Command Bot
    participant Col as collector
    participant DB as Database (唯一真源)
    participant Ctr as controller (单主脑)
    participant Run as runner (Worker池)
    participant R2 as 第二视角 (read-only)
    participant Sup as supervisor

    U->>CB: 发送委托（或回合中插话）
    CB->>Col: 入站事件 + 身份校验
    Col->>DB: 幂等写入 inbox
    Ctr->>DB: 读取 inbox / 记忆 / 未完承诺
    Ctr->>Run: 派发 implement（隔离 worktree）
    Run->>DB: 写入退出码 / 提交记录 / 收据
    Ctr->>Run: 派发 test + 独立主审核 review
    Ctr->>R2: 启动异构模型只读 diff 对抗审（缺额切免费档）
    R2-->>Ctr: JSON findings（仅作输入）
    Ctr->>Sup: 产出最终结论 Markdown
    Sup->>CB: 流式输出，收尾升级 Card 2.0
    CB-->>U: 呈现结构化卡片回复
```

## 4. 会话续用与上下文溢出保护

- **单逻辑主会话**：同一委托与任务优先续用原原生会话 ID（SID），避免丢失上下文。
- **超限自动续种**：当原生会话转录文件超出阈值（如 `48 MB`）或发生上下文溢出时，宿主以 CAS 方式归档旧 SID，并从数据库种子（有效决策、未完承诺、活跃委托摘要）开启新会话——历史记录与任务状态永不清空。
- **额度挂起与恢复**：主力模型撞额度时保留断点并定时探测（新负责人消息可提前触发探测）；切换备用主脑仅在备用模型真实响应后才记为接管。
