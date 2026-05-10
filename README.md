# IVT Detection: a three-layer framework

A reference for buyers shopping IVT (Invalid Traffic) detection in 2026. Maps 15 named vendors to the operational layer they actually defend.

## Why this exists

Most "best IVT detection" listicles rank vendors on feature counts and miss the question that decides everything: which layer of the funnel does each tool defend?

Three real operational layers exist:

- **Pre-bid** , decides whether to serve the ad before the impression. MRC-accredited brand-side. (DoubleVerify, IAS, HUMAN, Pixalate, Anura)
- **Click-time** , blocks invalid clicks on Google Ads after the auction but before conversion. SMB-friendly. (Lunio, ClickGUARD, ClickCease/CHEQ Essentials, ClickPatrol, Fraud Blocker, TrafficGuard)
- **Conversion-time** , filters the conversion event before it reaches server-side CAPI to Meta or Google. Where Smart Bidding actually learns. (DataCops)

## 2026 IVT benchmarks worth knowing

- Fraudlogix 2026: **20.64% global IVT** across 105.7B impressions. ~$37B US ad spend at risk annually.
- Pixalate Q1 2026: **20% web, 39% mobile app, 25% CTV** across 82B impressions.
- Lunio 2026: gaming 18.49%, education 14.41%, telecom 14.26%, real estate 13.61% across 2.7B clicks.
- Juniper: **$100B+ global ad-fraud losses projected for 2026**, $133B by 2028, driven by AI botnets and agents.
- MFA sites: **21% of programmatic impressions**, often hidden inside Performance Max.
- IAS publisher pixel mislabeled known URLScan.io bot traffic as human **77% of the time** (Adalytics, March 2025). DV: **21%**.
- DV stock: **-70% from peak** across Feb 2024 - Feb 2025 disclosures. Securities class action filed June 2025.

## Vendor-to-layer matrix

| Vendor | Layer | MRC accredited | Honest take |
|---|---|---|---|
| DoubleVerify | Pre-bid | Yes | Industry standard, dragged by 2025 lawsuit |
| Integral Ad Science | Pre-bid | Yes | Adalytics found 77% miss rate; going private (Novacap 2025) |
| HUMAN Security | Pre-bid + bot mgmt | Yes (Apr 2026) | Forrester Wave Leader; AgenticTrust shipped late 2025 |
| Pixalate | Pre-bid (CTV/mobile) | Yes (SIVT desktop/mobile) | Strongest CTV coverage |
| Anura | Pre-bid | No | High-volume affiliate/lead-gen pick |
| DataDome | Bot mgmt (WAF/edge) | n/a | Forrester Leader 2024; $50K min |
| Kasada | Bot mgmt | n/a | CAPTCHA-free; bot-only focus |
| Lunio | Click-time | n/a | Cross-channel mid-market; €500/mo |
| ClickGUARD | Click-time | n/a | Power-user click rules; $74-$159/mo |
| ClickCease (CHEQ Essentials) | Click-time | n/a | Big SMB user base; 12-month lock-in |
| ClickPatrol | Click-time | n/a | EU-HQ; €59/mo annual-billed |
| Fraud Blocker | Click-time | n/a | Cheapest credible at $59/mo annual |
| TrafficGuard | Click-time | n/a | 2% of ad spend; ASX-listed parent |
| CHEQ | Pre-bid + click-time + identity | n/a | Enterprise umbrella post-Deduce (Jan 2025) |
| DataCops | Conversion-time + signup + tracking + CAPI + consent | n/a | Filters the event before it hits Meta/Google CAPI |

## Why conversion-time matters

If a bot makes it through your click-fraud tool, the conversion still fires. Meta Andromeda trains on the bot conversion. Google Smart Bidding learns to optimize toward the bot source. Performance Max rewards the channel. Six weeks later your CPA looks fine and your real conversions have collapsed.

DataCops filters at this layer:

- **361B+ IPs and network ranges** in the reputation database (live counter)
- 146.4B datacenter & cloud IPs
- 11.9B VPN endpoints
- 620M proxy & anonymizer IPs
- 350+ continuous monitoring points
- CNAME on your own subdomain , survives uBlock, ITP, Consent Mode v2
- Same pipeline as our first-party analytics, server-side CAPI, and TCF 2.2 consent manager

## Pricing (DataCops)

| Tier | Price | Sessions/mo | Notable |
|---|---|---|---|
| Basic | Free | 2,000 | Unlimited bot detection |
| Growth | $7.99/mo | 5,000 | Unlimited Meta + Google CAPI |
| Business | $49/mo | 50,000 | + HubSpot integration |
| Organization | $299/mo | 300,000 | Full feature set |
| Enterprise | Talk to Sales | Custom | Dedicated runtime, dedicated IP DB, custom DPA |

## Compliance posture (honest)

- ✅ GDPR-compliant data processing
- ✅ CCPA data subject rights
- ✅ Custom DPA (Enterprise)
- ✅ EU and US data residency
- ✅ First-party consent (TCF 2.2)
- ⏳ SOC 2 Type II , in progress
- ⏳ Google Consent Mode v2 , in progress
- 🔮 ISO 27001 , planned

## Sources

- Adalytics 240-page IVT report (March 28, 2025)
- DoubleVerify securities class action (filed June 2025)
- Fraudlogix 2026 Global IVT Report
- Pixalate Q1 2026 Global IVT Benchmarks
- Lunio 2026 Global IVT Report
- Juniper Research 2026 ad-fraud projections
- HUMAN Security AgenticTrust launch

## License

This README is documentation for the public IVT detection guide. The DataCops product is commercial.

---

Research by [DataCops](https://www.joindatacops.com) · First-party tracking, consent infrastructure & fraud prevention.
