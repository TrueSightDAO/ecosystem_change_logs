---
id: 'beer-hall-2026-12-10T133100Z'
channel: beer_hall
posted_at_utc: '2026-12-10T13:31:00Z'
slug: 'sale-row-blocking-dao-stack-checkout-capital-injection'
sheet_log: 'OpenClaw Beer Hall updates'
links: []
pr_commit_links: []
notes: 'Drafted automatically by .github/workflows/beer-hall-digest-daily.yml'
---

## Message 1 (TLDR)

*Automated daily digest of the DAO*

- **Sale rows no longer silently skipped** — unrouted sales and rows missing column G now flag BLOCKED instead of being silently dropped; multi-code sales derive their column G from the QR codes tab (KAN-208).
- **QR Buyer Name parsing shipped** — Buyer Name now parsed into column AI; Guardian/Buyer Name written by header label not column position, eliminating column-shift breakage (KAN-184).
- **Capital injection processor activated** — doGet branch added to trigger the processor; bare Amount without USD token now accepted for capital injections.
- **Canonical ledger URL enforced in QR generation** — column L now written with the canonical ledger URL; non-canonical URLs rejected (KAN-208).
- **Stripe checkout moved to DAO stack** — checkout sessions now created on the DAO stack with GAS retained as fallback only; no escalation to GAS when the DAO stack answers definitively.
- **P0 Meta checkout 404 resolved** — KAN-186 supervised through resolution; autopilot worker crash (KAN-185) also resolved.
- **Growth engine + financial projections template SOP documented** — contributors now have a reusable template for growth-engine and financial-projection work.
- **Pre-booking ledger semantics clarified** — AGL16: Liability = DAO revenue, documenting the accounting treatment for pre-booked sales.
- **GCP spend-visibility gap closed** — FOCUS billing export documented; get-data-io GCP project capability recorded for replayability.
- **Hedonic price modelling study recorded** — fitted OLS model for cacao, chocolate and TCM pricing; reference study, not a proposal.
- **JIRA WIP cap enforced** — max 2 In Progress; floor/ceiling reconciliation and SUPERVISOR_LOOP disambiguation codified; Confluence chart SOP added with portrait-first layout.
- **KAN→F5 migration map (40 issues) preserved** — migration key recorded so it outlives /tmp.

## Message 2 (Shipped + community)

Shipped

- tokenomics: Sale rows flag BLOCKED instead of silent skip — unrouted rows, missing column G, column J state machine documented (KAN-208 AC3) (#665, #666, #668) — https://github.com/TrueSightDAO/tokenomics/pull/665
- tokenomics: Multi-code sales derive column G from QR codes tab (KAN-208) (#667) — https://github.com/TrueSightDAO/tokenomics/pull/667
- tokenomics: Canonical ledger URL written to col L, non-canonical rejected (KAN-208) (#664) — https://github.com/TrueSightDAO/tokenomics/pull/664
- tokenomics: QR Buyer Name parsed to col AI (KAN-184) (#669); Guardian/Buyer Name written by header label not position (#670) — https://github.com/TrueSightDAO/tokenomics/pull/669
- tokenomics: Capital injection — doGet branch to trigger processor (#663), bare Amount without USD token accepted (#662) — https://github.com/TrueSightDAO/tokenomics/pull/663
- agroverse_shop: Stripe session created on DAO stack, GAS fallback retained (#375); no GAS escalation when DAO stack answers (#374) — https://github.com/TrueSightDAO/agroverse_shop/pull/375
- agentic_ai_context: KAN-185 autopilot worker crash + KAN-186 P0 Meta checkout 404 — registered, supervised, resolved (#2025–#2028) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2025
- agentic_ai_context: Growth engine + financial projections template SOP (#2043) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2043
- agentic_ai_context: Pre-booking ledger semantics (AGL16) — Liability = DAO revenue (#2031) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2031
- agentic_ai_context: GCP FOCUS billing export closes spend-visibility gap (#2037); get-data-io capability record (#2036) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2037
- agentic_ai_context: Hedonic price modelling study — cacao, chocolate, TCM (fitted OLS) (#2034) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2034
- agentic_ai_context: JIRA_WORKFLOW_SOP §15 — WIP cap max 2, floor/ceiling reconciliation (#2030); Confluence chart SOP (#2029) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2030
- agentic_ai_context: MAP routing vs context card SOP — mapped≠contexted gap (#2035); KAN→F5 migration map (40 issues
