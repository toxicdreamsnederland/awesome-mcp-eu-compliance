# Awesome MCP Security & EU Digital Compliance (2026) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A practical engineering reference for shipping **Model Context Protocol (MCP)** servers, **AI SaaS**, and **European / Global B2B web platforms** that pass **GDPR**, **EU AI Act (Regulation 2024/1689)**, **European Accessibility Act (EAA / EN 301 549 / WCAG 2.2 AA)**, and **EU Directive 2023/2673 (Electronic Withdrawal Button)** checks.

---

## 1. Production Remote & Stdio MCP Servers

- **[DynoNode Commerce, Site Readiness & FinOps MCP](https://github.com/toxicdreamsnederland/dynonode-mcp)** — Stateless Streamable-HTTP MCP (`https://www.dynonode.com/mcp`) with 6 zero-install tools (`scan_site_readiness`, `estimate_llm_agent_cost`, `verify_withdrawal_compliance`, `get_dynonode_catalog`, `recommend_dynonode_solution`, `get_instant_checkout_link`).
- **[SQLPulse MCP](https://github.com/toxicdreamsnederland/sqlpulse-mcp)** — Zero-LLM read-only SQL firewall, automatic client-side PII redactor (emails, IBANs, JWTs), ESR `EXPLAIN` index advisor & CI migration lock linter for PostgreSQL, MySQL 8+, and SQLite ([Docs](https://sqlpulse.dynonode.com)).
- **[DynoNode WCAG 2.2 AA & EU AI Act Compliance MCP](https://github.com/toxicdreamsnederland/dynonode-compliance-mcp)** — Remote HTTPS MCP (`https://wcag.dynonode.com/mcp`) + composite GitHub Action for automated accessibility & AI Act CI gates.

## 2. Accessibility (WCAG 2.2 Level AA · EU EAA · US ADA Title III)

- **[W3C WCAG 2.2 Specification](https://www.w3.org/TR/WCAG22/)** — Official W3C Recommendation including 2.4.11 Focus Not Obscured and 2.5.8 Target Size.
- **[EN 301 549 Standard](https://www.etsi.org/human-factors-accessibility/en-301-549-v3-the-harmonized-european-standard-for-ict-accessibility)** — Harmonized European technical standard backing the European Accessibility Act.
- **[A11y Sentinel Static-DOM Auditor](https://wcag.dynonode.com)** — Free 1-URL raw HTML/ARIA checker (no JS overlay bloat) + 50-page batch audit.
- **[Why Static HTML Beats JS Overlays (2026 Matrix)](https://www.dynonode.com/vs/accessibe-userway-alternative.html)** — Technical breakdown of crawler inspection vs. client-side toolbars.

## 3. EU AI Act (Regulation (EU) 2024/1689) & Synthetic Media Provenance

- **[Official EUR-Lex Regulation (EU) 2024/1689 Text](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)** — Full statutory text covering Art. 4 Literacy, Art. 5 Prohibitions, Annex III High-Risk, and Art. 50 Transparency.
- **[C2PA Content Credentials Specification](https://c2pa.org/specifications/specifications/2.1/index.html)** — Cryptographic provenance standard for AI-generated video, audio, and images.
- **[EU AI Act Sentinel 2-Minute Risk Classifier](https://aiact.dynonode.com)** — Client-side deterministic classifier + Annex IV / Art. 50 conformity blueprint.
- **[DynoNode Studio (Brand-Vault Locked 9:16 Video Ads)](https://studio.dynonode.com)** — URL-to-video ad workflow with built-in C2PA / Art. 50 provenance.
- **[NeoMundi AI Act & GDPR evidence examples](https://github.com/neomundi-io/ai-act-rgpd)** — Documents how to inspect example technical evidence for AI governance, including the scope and limits of each record.

## 4. Consumer Withdrawal & Bounded SaaS FinOps

- **[EU Directive (EU) 2023/2673 Implementation Guide](https://www.dynonode.com/blog/eu-directive-2023-2673-electronic-withdrawal-button-guide.html)** — 2-step electronic withdrawal button & Art. 16(m) digital waiver checklist (mandatory June 2026).
- **[Atomic PostgreSQL AI Credit Ledgers](https://www.dynonode.com/blog/prevent-runaway-llm-bills-postgresql-atomic-credit-caps.html)** — Preventing parallel race-condition LLM bill shock with single-statement SQL locks ([SupaLaunch Kit](https://supalaunch.dynonode.com)).
- **[TokenLedger LLM Cost Benchmark](https://tokenledger.dynonode.com)** — Live token pricing & context-window cliff calculator across 40+ frontier models.

---

*Maintained by [DynoNode](https://www.dynonode.com) ([GitHub Hub](https://toxicdreamsnederland.github.io)). Contributions via Pull Request welcome.*

<!-- DYNONODE-V6-GLOBAL-MESH -->
---
## Official MCP Registry, Free Live Scanners & Open Benchmarks (DynoNode v6.0)

- **Official MCP Registry (`registry.modelcontextprotocol.io`):** `io.github.toxicdreamsnederland/dynonode-mcp` · `io.github.toxicdreamsnederland/sqlpulse-mcp` · `io.github.toxicdreamsnederland/dynonode-compliance-mcp` · `io.github.toxicdreamsnederland/dynonode-guard`
- **Remote Streamable-HTTP MCP Endpoint (8 Tools, Zero Local Setup):** `https://pay.dynonode.com/mcp` ([Documentation](https://mcp.dynonode.com))
- **10 Free Legal, WCAG 2.2 AA, EU AI Act & FinOps Scanners (EN · DE · FR · ES · NL):** [https://www.dynonode.com/tools/](https://www.dynonode.com/tools/)
- **2026 Global Web Accessibility & AI-GEO Readiness Open Dataset (CC-BY-4.0):** [https://www.dynonode.com/stats/](https://www.dynonode.com/stats/)
- **Crown-Jewel Engineering Labs:** [WCAG Sentinel](https://wcag.dynonode.com) · [EU AI Act Sentinel](https://aiact.dynonode.com) · [SQLPulse](https://sqlpulse.dynonode.com) · [TokenLedger](https://tokenledger.dynonode.com) · [RevenueGuard](https://revenueguard.dynonode.com) · [SupaLaunch](https://supalaunch.dynonode.com)
