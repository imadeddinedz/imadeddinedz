### Hi, I'm Imad Eddine (`imadeddinedz`)

I'm an Economics undergraduate (`Hassiba Benbouali University of Chlef — El Hassania Campus`) and systems/data-automation engineer based in **Chlef, Algeria (`UTC+1` · EU/US overlap)**. I build **Go developer & AI agent tooling**, **multi-branch legacy ERP → Power BI pipelines**, **storefront performance cleanups**, **idempotent workflow automations**, and **zero-flake Playwright + WCAG CI suites**.

#### Production Data Systems & Founder Engineering
- **Multi-Branch Legacy ERP → Power BI Consolidation (`Chlef, Médéa & Relizane`):** Integrated **3 separate legacy ERP databases across 3 Algerian wilayas (Chlef, Médéa, and Relizane showrooms)** into a single unified **Power BI** operational dashboard, plus connected a wholesale distribution depot's legacy ERP database directly to Power BI — automating daily staff reporting and reconciliation end-to-end.
- **OptiDZ (`optidz.com` · founder SaaS, private repo):** Built an ERP-intelligence SaaS (`Next.js 14`, `TypeScript`, `Node.js/Express`, `Prisma`, `PostgreSQL`, `AWS Bedrock`, `Electron` database connector, `Terraform`) ~90% launch-ready for legacy ERP schema discovery, messy data normalization, executive analytics, and a business-aware AI assistant.

#### Core Engineering & Fixed-Scope Sprints
- **AI Agent Tooling, MCP & Go Systems (`CGO_ENABLED=0`):** Deterministic wire capture/replay, capability firewalls, non-parametric CI regression gates, and Go backend reliability fixes.
- **Shopify & Storefront Speed Fixes:** Auditing and removing leftover uninstalled-app scripts, render-blocking `<head>` tags, CLS layout shifts, and broken JSON-LD safely on unpublished duplicate themes (`loaftap` CDP + before/after trace verification).
- **Automation & Sheets Rescue (`n8n` / `Apps Script` / `Python`):** Replacing fragile `no-cors` webhooks and 6-minute-timeout scripts with idempotent, `LockService`-safe pipelines and `Error Trigger` dead-letter alerting.
- **Playwright E2E + Accessibility CI:** Semantic Page Object Model test suites + `@axe-core/playwright` WCAG checks wired into GitHub Actions with trace retention.

#### Flagship Open-Source Tooling & Upstream Contributions
- [**wirevcr**](https://github.com/imadeddinedz/wirevcr) ([**Live Browser WASM Playground**](https://imadeddinedz.github.io/wirevcr/)) — Single-binary Go (`CGO_ENABLED=0`) wire flight recorder, Plane-A/B CoW VFS sandbox replay engine, Needleman-Wunsch trajectory differ, 6-bucket Tokenflation & prompt-cache-bust profiler, cryptographic `mcp.lock` + DLP/SQL/Shell/CUA Driver firewall, TUI, embedded UI, and `stdio` MCP server (`v0.1.0` across 6 OS/Arch targets incl. Linux, macOS, Windows & Android ARM64 + browser WASM; `100%` precision/recall across `30` security vectors, `92.0 us` median analyze, `1.8 MB` gzipped WASM engine).
- [**loaftap**](https://github.com/imadeddinedz/loaftap) — Pure-Go (`CGO_ENABLED=0`) CDP profiler for W3C Long Animation Frames (`LoAF`), Base64 VLQ source-map blame, 2-pass HAR-pinned 3P quarantine, layout-verified dead CSS pruning (`.patch`), Mann-Whitney U + Cliff's `d` CI gates (`0%` A/A false-positive rate vs `16%` naive mean across `100` trials; `3,865 B` unused CSS pruned at `0.00px` max box delta), embedded web inspector, and `stdio` MCP server (`v0.1.0` across 6 OS/Arch targets).
- **Upstream Go OSS PRs & Reviews:**
  - [**kenn-io/agentsview #3675**](https://github.com/kenn-io/agentsview/pull/3675) (`Fixes #3660`) — OpenClaw SQLite `schema_version` 43 `navigation_json` event decoding, timestamp fallback hierarchy, UTF-16 surrogate tolerance, and edit-fingerprinting parity.
  - [**StaysUp/agentbus #268**](https://github.com/StaysUp/agentbus/pull/268) (`Fixes #260`) — Authored `api: GET /sessions/{id}/context and /search answer 404 for unknown ids` (open, approved by contributor review, all 4 CI checks green incl. AppArmor network jail & macOS).
  - [**StaysUp/agentbus #287**](https://github.com/StaysUp/agentbus/pull/287) — Peer review (`APPROVED`): `api: the session events filter takes every kind POST /events stores (#286)` (all 4 CI checks green).
- [**shopify-bloat-audit**](https://github.com/imadeddinedz/shopify-bloat-audit) — Storefront HTML analyzer for leftover app tags, render-blocking `<head>` scripts, CLS risks, and JSON-LD gaps.
- [**playwright-axe-ci-starter**](https://github.com/imadeddinedz/playwright-axe-ci-starter) — Zero-flake Playwright + `@axe-core/playwright` CI template with trace retention.
- [**ops-automation-patterns**](https://github.com/imadeddinedz/ops-automation-patterns) — Production n8n `Error Trigger` watchdog, Google Apps Script `LockService` batch sync, and Python HMAC/idempotency guard.

#### Working Together
- **Live Portfolio:** [**imadeddinedz.github.io**](https://imadeddinedz.github.io/) · **WASM Playground:** [**imadeddinedz.github.io/wirevcr/**](https://imadeddinedz.github.io/wirevcr/) · **Contra Services:** [**Escrow Offerings**](https://contra.com/imad_eddine_6kio6u47/services) · **Direct Email:** `dev.imadeddine@gmail.com`
- **Engagement Model:** Preview-first fixed sprints (`$0` upfront to inspect working duplicate theme / staging fork PR diff; escrow release via [**Contra Services**](https://contra.com/imad_eddine_6kio6u47/services) or direct invoice before go-live).
- **Focus:** AI agent / MCP & Go systems engineering, funded DTC storefront speed cleanups, SMB automation rescues, and boutique agency overflow (`UTC+1` async, EU/US overlap).
