# Lark Agent Orchestrator

> A **dual-bot read/write split, multi-model, evidence-verified** local AI Agent orchestration architecture for Lark / Feishu.

This repository publishes **architecture docs, an interactive diagram, invariants, and sanitized configuration schemas only** — no private source code, no credentials, no personal paths, and no business data.

> 中文主文档: [README.md](README.md)

## Problems Solved

1. **Notification Overload**: Splitting into a **Command Bot** (read/write, task dispatch, interrupts, urgent pings) and a **Read-Only Overview Bot** (morning/evening digests & formal deliverables) eliminates chat clutter.
2. **Stale / Hallucinated Digests**: Instead of summarizing raw chat text, the digest pipeline queries authoritative database evidence (`age_hours`, `open_jobs`, `last_job`, pending `wakeups`, recent owner decisions, and provider recovery checks) before an isolated zero-MCP model renders a unified 3-bucket classification.
3. **Single-Model Blind Spots & Quota Stalls**: Every code change goes through primary review/testing plus an independent read-only **second-perspective adversarial reviewer** from another model family, with automatic fallback to a tool-less free-tier model on quota exhaustion.
4. **Prompt Bloat for UI Formatting**: Main-brain replies stay natural Markdown (**zero system-prompt edits**). A deterministic transport-layer renderer upgrades finished streaming cards and owner notices into structured Lark Card 2.0 (headers, native root-level tables, dividers, collapsible long logs).

## Five-Layer Architecture

Open [docs/architecture.html](docs/architecture.html) in any browser to explore the five swimlanes, 4 animated data-flow highlights, and node details.

1. **Layer 01 — Dual-Bot Ingress**: Command Bot (RW) · Overview Bot (RO) · optional read-only user bridge · passive context chats.
2. **Layer 02 — Five OS Services**: `collector` · `observer` (optional) · `controller` (single native session) · `runner` (leased async worker pool) · `supervisor` (outbound readback, scheduled digests, health sentinel, watchdog restarts).
3. **Layer 03 — Multi-Model Execution & Review**: Main orchestrator · worker pool (`implement`/`test`/`review`/`query`) · read-only second-perspective reviewer with free-tier quota fallback · isolated zero-MCP digest refiner.
4. **Layer 04 — Authoritative State & Fences**: Relational DB (e.g., PostgreSQL 16) as single source of truth — `inbox/delegations`, `jobs/wakeups`, `memories/commitments`, `output_journal` (transactional idempotency fence), `reply_streams/receipts`.
5. **Layer 05 — Self-Healing & Disaster Recovery**: `health_sentinel`, logical backups → off-disk A-bucket DR mirror (zero-secret gate, shrink circuit-breaker, SHA-256 verification), conservative dry-run-first disk GC.

## Documentation

- [Interactive Architecture Diagram](docs/architecture.html)
- [Architecture Deep Dive (ZH)](docs/architecture.md)
- [Adversarial Review & Quota Fallback (ZH)](docs/adversarial-review-and-fallback.md)
- [Evidence-Verified Digest Pipeline (ZH)](docs/evidence-verified-digest.md)
- [Pure-Transport Card 2.0 Rendering (ZH)](docs/card-2-transport-rendering.md)
- [Security, GC & Disaster Recovery (ZH)](docs/security-and-dr.md)
- [Conceptual Data Model (ZH)](docs/data-model.md)
- [Sanitized Config Schema](examples/config.example.json)

## License

[MIT](LICENSE)
