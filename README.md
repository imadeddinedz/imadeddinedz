### Hi, I'm Imad Eddine Kouadri (`imadeddinedz`)

Systems, backend, data-automation & full-stack engineer based in **Chlef, Algeria (`UTC+1` · full CET overlap & `14:00-20:00 UTC+1` US East overlap)**. 1st-year Commerce & Business Sciences undergraduate at Hassiba Benbouali University of Chlef (El Hassania Campus).

**Portfolio:** [imadeddinedz.github.io](https://imadeddinedz.github.io/) · **Case Studies:** [Architecture ADRs](https://imadeddinedz.github.io/case-studies.html) · **CV:** [Web](https://imadeddinedz.github.io/cv.html) / [**PDF (1 Page)**](https://imadeddinedz.github.io/Imad_Eddine_CV.pdf) · **Live SaaS:** [FolioClose](https://folioclose.imad-api.workers.dev) · **Email:** `dev.imadeddine@gmail.com`

---

#### Upstream Open-Source Go Contributions (8 Merged, 1 Open)
- **dagucloud/dagu** (`4.8k+` stars, **4 merged**): [**#4694**](https://github.com/dagucloud/dagu/pull/4694) (blocked shell command substitution in `eval` fields), [**#4703**](https://github.com/dagucloud/dagu/pull/4703) (safe webhook payload isolation + retry state reset), [**#4738**](https://github.com/dagucloud/dagu/pull/4738) (scheduler lock lease renewal + cancel `Init` on `Stop`), [**#4740**](https://github.com/dagucloud/dagu/pull/4740) (serialized GitSync writes under `DAGRepository.WithWriteLock`).
- **kenn-io/agentsview** (`6.7k+` stars, **1 merged**): [**#3675**](https://github.com/kenn-io/agentsview/pull/3675) (OpenClaw SQLite `schema_version 43` `navigation_json` decoding, UTF-16 surrogate tolerance, edit-fingerprinting parity).
- **dosco/deeporg** (`3.2k+` stars, **2 merged**): [**#701**](https://github.com/dosco/deeporg/pull/701) (persist `gj_config apply` writes to artifact stores), [**#702**](https://github.com/dosco/deeporg/pull/702) (version-checked CAS config updates).
- **StaysUp/agentbus** (`783` stars, **1 merged**): [**#268**](https://github.com/StaysUp/agentbus/pull/268) (unified `404` session validation across context/search routes), plus peer review on [**#287**](https://github.com/StaysUp/agentbus/pull/287).
- **wundergraph/graphql-go-tools** (`842` stars, **open**): [**#1812**](https://github.com/wundergraph/graphql-go-tools/pull/1812) (flatten arbitrarily nested lists in GraphQL federation `selectItems` with zero-alloc 1D fast path).
- **Awesome-List Inclusions (3 merged):** `TensorBlock/awesome-mcp-servers` ([**#8222**](https://github.com/TensorBlock/awesome-mcp-servers/pull/8222) WireVCR, [**#8223**](https://github.com/TensorBlock/awesome-mcp-servers/pull/8223) LoafTap), `Jenqyang/Awesome-AI-Agents` ([**#946**](https://github.com/Jenqyang/Awesome-AI-Agents/pull/946) WireVCR).

#### Flagship Projects
- [**wirevcr**](https://github.com/imadeddinedz/wirevcr) ([**WASM Playground**](https://imadeddinedz.github.io/wirevcr/)) - Single-binary pure-Go (`CGO_ENABLED=0`) HTTP/SSE/MCP flight recorder, copy-on-write `io/fs` replay sandbox, Needleman-Wunsch differ, token/cache profiler, DLP/SQL/shell guard, and `1.8 MB` WASM build (`18/18` Go test packages passing, `100%` P/R across `30` security vectors, `92.0 us` median analyze).
- [**pkgwall**](https://github.com/imadeddinedz/pkgwall) ([**WASM Workbench**](https://imadeddinedz.github.io/pkgwall/)) - Zero-dependency Go AST and lifecycle scanner for npm, PyPI, and Go with deobfuscation, env-to-network taint tracking, BFS CVE reachability, stdio MCP server, and live WASM tarball/OSV auditor (`11/11` Go packages passing, `100%` P/R across `32` fixtures, `42`-file monorepo scanned in `62.96 ms`).
- [**loaftap**](https://github.com/imadeddinedz/loaftap) - Pure-Go raw RFC 6455 WebSocket Chromium DevTools profiler for W3C LoAF attribution, VLQ source-map blame, 2-pass HAR 3P quarantine, layout-verified CSS pruning (`3,865 B` removed at `0.00px` max box delta), and Mann-Whitney U + Cliff's `d` CI gates.
- [**FolioClose**](https://folioclose.imad-api.workers.dev) - Live edge STR owner-statement SaaS on Cloudflare Workers, Hono, D1 SQLite, Preact/TypeScript, OAuth2 PKCE (4 providers), RFC 5545 iCal sync on 6h cron, encrypted secrets vault, Whop Standard Webhooks billing, and `67/67` Vitest tests passing.
- [**lendloop**](https://github.com/imadeddinedz/lendloop) - Next.js 15, Clerk auth, Convex backend, self-hosted `n8n` + Postgres with HMAC-SHA256 webhooks (`300s` replay guard) and `20/20` Vitest specs.

#### Production Data & Operations Experience
- **Vision / LG Distributor (Chlef, Algeria · 2026 - Present):** Connected 3 showroom ERP databases (Chlef, Medea, Relizane) plus a wholesale depot ERP into a unified 5-page Power BI model, automating daily reconciliation and replacing a full-time manual reporting workload (freeing staff for higher-value operations); supported digital marketing, pricing analysis, product specification prep, and international supplier coordination.
- **OptiDZ (`optidz.com` · 2026, Paused):** Built an Electron local DB bridge, schema auto-discovery API (Node.js, Express, Prisma, PostgreSQL), Next.js 14 dashboard, AWS Bedrock Q&A assistant, and Terraform IaC (~`90%` ready before AWS account access loss).
- **Automation Starters:** [**shopify-bloat-audit**](https://github.com/imadeddinedz/shopify-bloat-audit) · [**playwright-axe-ci-starter**](https://github.com/imadeddinedz/playwright-axe-ci-starter) · [**ops-automation-patterns**](https://github.com/imadeddinedz/ops-automation-patterns)
