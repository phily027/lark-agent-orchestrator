# 轻量工程门禁、SQLite FTS5 本地知识库与跨平台隔离

在五层编排架构稳定运行后，v2.x 吸收了多项“**零 LLM 开销优先**”的工程实践，在不牺牲高风险改动安全底线的前提下，显著降低 Token 消耗、构建延迟与宿主机前台卡顿。

---

## 1. 双轨存储：PostgreSQL 主账本 + SQLite FTS5 本地知识检索

| 存储引擎 | 角色定位 | 为什么不用另一方替代 |
| --- | --- | --- |
| **PostgreSQL** | 强一致事务主账本（`inbox` / `outbox` / `delegations` / `jobs` / `wakeups` / `operations` / `journal` / `reply_streams`） | 需支撑 5 个常驻守护服务与 8 路并发 Worker 的高并发写、`FOR UPDATE SKIP LOCKED` 队列抢占、Leader Epoch 租约锁与精确一次外发收据 |
| **SQLite FTS5** | 零依赖本地 Markdown 知识库全文检索（`kb_search.py`） | 纯 Python 标准库 `sqlite3` + `FTS5`，无需额外部署向量库或外部检索服务；针对中英混排记忆文档做毫秒级本地召回，大幅减少主脑/Worker 全文通读开销 |

### SQLite FTS5 索引设计要点
- **中英混排分词**：CJK 双字（bigram）切词 + 常见中文停用词过滤 + 英文标识符/单据号/路径片段精确提权；
- **结构加权**：按约 1,800 字符语义分块，对标题与二级章节实施 BM25 权重加成；
- **增量同步与防锁**：以 `(canonical_path, mtime_ns, size)` 为指纹增量更新；开启 `WAL` 与 `busy_timeout`，异常锁冲突时支持原地安全重建；
- **回归评测门禁**：内置固定 query/expected-doc 评测集（`eval --spec`），防止调词法规则导致召回退化。

---

## 2. S / M / L 确定性风险分级门禁（`diff_tier.py`）

传统全量对抗审核在改一行文案、调一条日志时过于重型。引入纯 Python 标准库、零 LLM 调用的 `diff_tier.py`：

- **S 档（低风险 / 纯文档 / 小改动）**：跳过冗余全量测试与跨模型双审，快速完成交付；
- **M 档（常规业务逻辑）**：触发定向单测 + 独立主审核；
- **L 档（高风险 / 大改动）**：命中资金/支付、鉴权/权限、数据库 Schema/迁移、生产配置、跨仓库改动、或超大 diff 时，**强制触发完整单测 + 跨模型只读第二视角对抗审查**。
- 路径匹配采用段/词边界锚定，避免误伤无关文档（如 `feedback.md` 不会误触发 `fee` 规则）。

---

## 3. 服务加速、应用内强提醒与防卡顿隔离

1. **Fast Service Tier 透传**：当底层 CLI 支持 `service_tier="fast"`（及对应特性开关）时，宿主在隔离的 `--ignore-user-config` 模式下显式透传，保证主脑兜底、测试与只读第二视角审查同样享受低延迟加速。
2. **P0/P1 应用内加急提醒（`urgency="app"`）**：后台回合发现 P0 生产/资金/安全事故或 P1 高危阻塞时，在消息经 Bot 回读确认送达后，自动追加免费的 Lark 应用内加急（弹窗+响铃），并基于 `outbox_id` 严格去重，失败不影响正文送达。
3. **跨平台 Worker 低优先级与进程树围栏**：
   - **Windows 10/11**：5 大核心服务由 Windows SCM 托管；Worker 及派生的编译/测试进程树全部置于 Windows Job Object 中，并以 `BELOW_NORMAL_PRIORITY_CLASS` 运行；凭据经 DPAPI 本地加密。
   - **macOS 13+（Apple Silicon & Intel）**：5 大核心服务由当前用户 `launchd` LaunchAgents（`~/Library/LaunchAgents/*.plist`）托管，原生共享 macOS Keychain（省去跨会话桥接层）；Worker 以 POSIX 独立进程组（`start_new_session=True` + `os.killpg`）和 `os.nice(10)` 运行，确保后台高并发编译时前台桌面依然流畅。
