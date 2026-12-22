---
id: 'beer-hall-2026-12-22T055313Z'
channel: beer_hall
posted_at_utc: '2026-12-22T05:53:13Z'
slug: 'farms-trees-map-my-trees-guardian'
sheet_log: 'OpenClaw Beer Hall updates'
links: []
pr_commit_links: []
notes: 'Drafted automatically by .github/workflows/beer-hall-digest-daily.yml'
---

## Message 1 (TLDR)

*Automated daily digest of the DAO*

- **Farms & Trees map now live** at `/map/`, linked from product pages and the SunMint pledge — partners and buyers can see farm locations and tree plots in one place.
- **My Trees gets "Trees you're guardian of" section** — guardians now see their assigned trees directly on the dashboard.
- **Certificate PDF download links added to each tree card** in My Trees — buyers pull their Tree Guardianship certificate without leaving the page.
- **La do Sitio ceremonial cacao 200g retail price updated** $25 → $30.
- **Monthly/30-day sales reporting cleaned up** — tree-link, liability-settlement, and offset-transfer legs excluded from sales totals so revenue isn't double-counted.
- **SunMint certificate issuance SOP revised** — guardian name now written to column AD before certificate generation, ensuring correct attribution on every certificate.
- **DApp cutover plan formalized** — 10 DApp pages targeted to run fully on dao_protocol with no GAS dependency; Python implementation live with GAS cron as 7-day backstop.
- **krake_ng2 DNS cutover completed** — perch DNS moved to krake_ng2 with acme.sh handover, finishing the nginx front-door migration end-to-end.

## Message 2 (Shipped + community)

Shipped

- agroverse_shop: Farms & Trees map page (`/map/`) added, linked site-wide from product pages + SunMint pledge, footer styled to match site (#395, #396, #397) — https://github.com/TrueSightDAO/agroverse_shop/pull/395
- agroverse_shop: My Trees — "Trees you're guardian of" section (KAN-299) (#399) — https://github.com/TrueSightDAO/agroverse_shop/pull/399
- agroverse_shop: My Trees — certificate PDF download link on each card (#400) — https://github.com/TrueSightDAO/agroverse_shop/pull/400
- agroverse_shop: La do Sitio ceremonial cacao 200g retail price $25 → $30 (#394) — https://github.com/TrueSightDAO/agroverse_shop/pull/394
- tokenomics: Monthly/30-day sales exclude tree-link, liability-settlement and offset-transfer legs (#682) — https://github.com/TrueSightDAO/tokenomics/pull/682
- agentic_ai_context: SunMint certificate issuance SOP rev8 — guardian name written to col AD before certificate (#2082) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2082
- agentic_ai_context: DApp cutover plan — 10 pages to dao_protocol (no GAS), Python live with GAS cron as 7-day backstop (KAN-280) (#2077, #2078) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2078
- agentic_ai_context: krake_ng2 DNS cutover — perch DNS moved, acme.sh handover, migration complete (KAN-295 Unit 4) (#2073) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2073
