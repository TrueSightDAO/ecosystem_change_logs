---
id: 'beer-hall-2026-12-04T001005Z'
channel: beer_hall
posted_at_utc: '2026-12-04T00:10:05Z'
slug: 'sales-pipeline-unblocked-qr-fixes-cert-accessibility'
sheet_log: 'OpenClaw Beer Hall updates'
links: []
pr_commit_links: []
notes: 'Drafted automatically by .github/workflows/beer-hall-digest-daily.yml'
---

## Message 1 (TLDR)

*Automated daily digest of the DAO*

- **AGL4 sales unblocked** — a shadowed proxy name meant SALES_AGL4 was silently not processing; shipment URL normalization also stops sales from being silently skipped when column G contains deep-link URLs.
- **QR owner email corruption fixed** — an optional-field label leak was corrupting email addresses in QR records; regression test added to prevent recurrence.
- **Donation mint now accepts Sentinel signatures alongside Governors** — the dead ALLOW SENTINELS flag was wired through four iterations into the mint gate; Sentinel signatures are now authoritative.
- **Tree-link resolution fixed** — "Could not resolve managed ledger" errors were rejecting every link event; ledger URL normalization and sentinel acceptance at the webhook gate resolve it.
- **Certificate accessibility shipped** — invisible PDF text layer makes certificates searchable and screen-reader accessible; awardee line made pronoun-neutral; provenance chain pinned in rev6 SOP; rev7 narrows to institutional variant only per governor ruling.
- **SunMint plot popups now show expected vs counted tree counts** — contributors can see the gap between planted and verified trees directly in the field popup (KAN-21 U4).
- **108kg Oscar 2026 cacao costing breakdown report documented** — full cost analysis for the Oscar harvest lot recorded for partner and financial reference.
- **China cacao registry + GACC portal reference added** — import-portal documentation recorded; Brazil→China guide two-door split filed as followup item.
- **399 farm-media JPEGs added across 10 collections** — 261 missing site images backfilled plus 138 new farm stills from Medicilândia and Fazenda Clara, all converted to web JPEG.
- **GTIN 860010660263 propagated** across single-estate chocolate records and into subscription checkout GAS, superseding the prior GTIN.
- **Field label printer specs recorded** — SUPVAN T50M Pro confirmed unable to print 4×6 USPS/UPS shipping labels; QR payload 28-char cap now tied to the actual field printer constraint.
- **Editorial tone rule §2.6 codified** — product copy asserts, never negates; applied live to the FounderHaus cacao tea listing (EN + PT) across three copy-direction rounds.

## Message 2 (Shipped + community)

Shipped

- truesight_me: SunMint plot popups surface expected vs counted tree counts (KAN-21 U4) (#420) — https://github.com/TrueSightDAO/truesight_me/pull/420
- agentic_ai_context: 108kg Oscar 2026 cacao costing breakdown report (KAN-180) (#2022) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2022
- agentic_ai_context: Editorial tone §2.6 — product copy asserts, never negates (#2021) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2021
- agentic_ai_context: China cacao registry + GACC portal reference (#2014); Brazil→China two-door split filed (#2015) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2014
- agentic_ai_context: SUPVAN T50M Pro label printer specs + QR payload cap tied to field printer (#2010, #2011) — https://github.com/TrueSightDAO/agentic_ai_context/pull/2010
- agentic_ai_context: Certificate accessibility — invisible PDF text layer (#1999), pronoun-neutral awardee (#1998), provenance chain rev6 (#2000), SOP rev7 institutional-only (#2001) — https://github.com/TrueSightDAO/agentic_ai_context/pull/1999
- tokenomics: QR owner email corruption fix + regression test (#661) — https://github.com/TrueSightDAO/tokenomics/pull/661
- tokenomics: AGL4 sales unblocked — shadowed proxy rename (#642), shipment URL normalization (#639), idempotency guard requires non-zero amount (#645) — https://github.com/TrueSightDAO/tokenomics/pull/642
- tokenomics: Donation mint accepts Sentinel signatures alongside Governors (#648–#652) — https://github.com/TrueSightDAO/tokenomics/pull/648
- tokenomics: Tree-link resolution fixed — ledger URL normalization (#655), sentinel acceptance at webhook gate (#654) — https://github.com/TrueSightDAO/tokenomics/pull/655
- tokenomics: GTIN 860010660263 propagated into subscription checkout GAS (#653) — https://github.com/TrueSightDAO/tokenomics/pull/653
- agroverse_shop: 399 farm-media JPEGs — 261 missing across 10 collections (#373) + 138 farm stills from Medicilândia and Fazenda Clara (#372) — https://github.com/TrueSightDAO/agroverse_shop/pull/373
- agroverse_shop: GTIN 860010660263 supersedes prior GTIN across single-estate chocolate records (#371) — https://github.com/TrueSightDAO/agroverse_shop/pull/371

Community (Telegram log):

- **Sale:** 2024PAULO_20251012 — sold for 30 by Gary Teh [Pending].
- **Elizabeth Wong + Gary Teh: ~1.5 h** — working session on F5 China brand build-out and USA sales coverage. Full provision awarded.
- **Sophia Truesight: 2 h** — FounderHaus cacao tea listing review: audited live EN + PT product pages against agroverse-inventory SKUs (oscar-bahia-cacao-tea-50g) and Oscar's Farm provenance; drafted replacement EN + PT copy. Full provision awarded.
- **Gary Teh: 40 m** — FounderHaus cacao tea copy direction across three rounds: drop comparative theobromine claim, keep theobromine as plain positive fact, remove all negations, assert facts positively. Full provision awarded.
