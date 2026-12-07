### Hi, I'm Imad Eddine (`imadeddinedz`)

I'm an Economics undergraduate (`Hassiba Benbouali University of Chlef — El Hassania Campus`) and systems/data-automation & full-stack software engineer based in **Chlef, Algeria (`UTC+1` · CET full-day & `14:00–20:00 UTC+1` US East overlap)**.

**Live Portfolio:** [imadeddinedz.github.io](https://imadeddinedz.github.io/) · **Case Studies:** [Architecture ADRs](https://imadeddinedz.github.io/case-studies.html) · **Web CV:** [CV](https://imadeddinedz.github.io/cv.html) ([**Download PDF**](https://imadeddinedz.github.io/Imad_Eddine_CV.pdf)) · **WASM Playground:** [imadeddinedz.github.io/wirevcr/](https://imadeddinedz.github.io/wirevcr/) · **Contra Escrow:** [Services](https://contra.com/imad_eddine_6kio6u47/services) · **Email:** `dev.imadeddine@gmail.com`

---

#### Flagship Open-Source Systems
- [**wirevcr**](https://github.com/imadeddinedz/wirevcr) ([**Live WASM Playground**](https://imadeddinedz.github.io/wirevcr/)) — Single-binary Go (`CGO_ENABLED=0`) AI-agent wire flight recorder, Plane-A/B Copy-on-Write (`io/fs`) 4-rung sandbox replay, Needleman-Wunsch trajectory differ, 6-bucket Tokenflation & prompt-cache profiler, cryptographic `mcp.lock` + DLP/SQL/Shell/CUA guard, TUI, and `1.8 MB` gzipped browser WASM engine (`v0.1.0`, `18/18` Go test packages pass, `100.00%` precision/recall across `30` security vectors, `92.0 µs` median analyze).
- [**loaftap**](https://github.com/imadeddinedz/loaftap) — Pure-Go (`CGO_ENABLED=0`, raw RFC 6455 WebSocket) Chromium DevTools profiler for W3C Long Animation Frames (`LoAF`), Base64 VLQ source-map blame, 2-pass HAR-pinned 3P quarantine, layout-verified dead CSS `.patch` pruning (`3,865 B` removed at `0.00px` max box delta), Mann-Whitney U + Cliff's `d` CI gates (`0.00%` A/A FPR vs `16.00%` naive mean across `100` trials), and `stdio` MCP server (`v0.1.0`).
- [**lendloop**](https://github.com/imadeddinedz/lendloop) — Privacy-first neighborhood tool lending platform built with `Next.js 15` App Router, `Clerk` JWT auth, `Convex` RBAC/state machine mutations, Tailwind v4, and self-hosted `n8n` + Postgres workflows (`sanitizePublicTool` strict unauthenticated projection, bidirectional HMAC-SHA256 `300s` replay protection, idempotent reminder keys, `20/20` Vitest specs passing).

#### Upstream Open-Source Go Contributions & Reviews
- [**dagucloud/dagu #4694**](https://github.com/dagucloud/dagu/pull/4694) — Prevented shell command substitution of expanded variables in `eval` fields.
- [**dagucloud/dagu #4703**](https://github.com/dagucloud/dagu/pull/4703) — Shared `WEBHOOK_PAYLOAD_FILE` copies safely with isolated steps bound to run context and reset evaluated state prior to inline retries.
- [**dosco/deeporg #701**](https://github.com/dosco/deeporg/pull/701) — Persisted `gj_config apply` writes to configured stores and respected managed artifact stores.
- [**dosco/deeporg #702**](https://github.com/dosco/deeporg/pull/702) — Added version-checked compare-and-swap (CAS) configuration updates to prevent silent lost concurrent writes.
- [**kenn-io/agentsview #3675**](https://github.com/kenn-io/agentsview/pull/3675) (**Merged** · `Fixes #3660`) — OpenClaw SQLite `schema_version 43` `navigation_json` decoding, UTF-16 surrogate tolerance, archived text preservation, and edit-fingerprinting parity.
- [**StaysUp/agentbus #268**](https://github.com/StaysUp/agentbus/pull/268) (`Fixes #260`) — Unified `404` session lookup validation (`requireSession`) across context and search routes (contributor-approved, all CI checks passing), plus independent peer review approval on [**#287**](https://github.com/StaysUp/agentbus/pull/287).

#### Production Data Engineering & Client Automation Toolkits
- **Multi-Branch Legacy ERP → Power BI (`Chlef, Médéa & Relizane`):** Integrated `3` separate legacy ERP databases across `3` Algerian wilayas into one unified Power BI reporting model, plus connected a wholesale distribution depot ERP database directly to Power BI — automating cross-branch reconciliation and daily reporting end-to-end.
- **OptiDZ (`optidz.com` · founder SaaS, private repo):** Built an Electron DB bridge, schema auto-discovery & messy-data normalization backend (`Node.js`, `Express`, `Prisma`, `PostgreSQL`), analytics UI (`Next.js 14`, `TypeScript`), `AWS Bedrock` business AI assistant, and `Terraform` IaC (`~90%` launch-ready prior to AWS account access loss).
- **Client Starters:** [**shopify-bloat-audit**](https://github.com/imadeddinedz/shopify-bloat-audit) · [**playwright-axe-ci-starter**](https://github.com/imadeddinedz/playwright-axe-ci-starter) · [**ops-automation-patterns**](https://github.com/imadeddinedz/ops-automation-patterns)
