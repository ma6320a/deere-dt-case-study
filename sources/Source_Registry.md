# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 10 | Full-text source in `sources/` folder |
| T2 — Partial | 0 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 1 | Cited but not in repo; unverified |
| **Total** | **11** | |

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| 1 | Pioneers of AI (Masters of Scale / WaitWhat), "John Deere's AI vision for future farms" — podcast episode, 41:22. https://mastersofscale.com/john-deeres-ai-vision-for-future-farms/ | T1 | 2026-05-06 | Jahmy Hindman (SVP & CTO, Deere); host Rana el Kaliouby | INDEPENDENT — media podcast, no sponsor read in transcript; friendly, non-adversarial format (host met Hindman at CES), so it presents Deere's view largely unchallenged | `transcripts/2026-05-06_PioneersOfAI_Hindman_transcript.md` (text + provenance notes); `…_page.html`; `…_transcript.docx` | **Processing: ASR** (publisher: "automatically generated… not fully corrected") — bracket convention required. Protagonist background (Iowa farm roots, joined Deere 1996 as test engineer, ME BS/MS/PhD, neural-net grad work); tech stack (GNSS, "plant-level management," 4 trillion US corn seeds/yr); autonomy (16-camera array, hardened Nvidia GPUs, "limited applications with customers over the last four years," labor-shortage rationale, "farmer's choice"); See & Spray (36 cameras, 9 GPUs, 120-ft boom, ~15 mph, "triple win"); Operations Center, Starlink connectivity, ~1 m² yield maps; generative AI use by growers (Pasco, WA anecdote); right-to-repair and Operations Center Pro Service; humanoids/future farm. **Does not cover subscriptions/pricing or any financial figures.** Known transcript issues listed in the .md header. |
| 2 | RDO Equipment Co., *Agriculture Technology Podcast*, "John Deere's CTO Speaks on the Future of Farming" — Hindman talk recorded live at Grand Farm Innovation Campus. https://www.rdoequipment.com/resources/podcasts/john-deere-s-cto-speaks-on-the-future-of-farming | T1 | 2025-03-31 (published; recording date not stated) | Jahmy Hindman (prepared talk with slides); host Tony Kramer (RDO) intro/outro only | INTERESTED — RDO is a John Deere dealer selling/servicing the equipment discussed; host is an RDO product manager | `transcripts/2025-03-31_RDO_AgTechPodcast_Hindman_transcript.md`; `…_page.html` | **Processing: publisher transcript, method not stated** (reads human-cleaned; quote with care). Why autonomy: population to ~10B by 2050, ~2% of US population in ag (vs. ~1.5% in #1), rural labor drain (ND, his hometown Maxwell, IA). Why now: product complexity 2009→today (4M→20M lines of code; ~25→250+ controllers; 3→10 control systems; flashcard→cellular+satellite); exponential GPU growth limits sprayer speed (12–15 mph) and weed size (¼ inch); ~600,000 connected machines; See & Spray image data not retained; Starlink/launch-cost trend; switched autonomy perception from CNN to transformer ~1.5 yrs before talk; generative AI on Operations Center data as future idea ("not there yet"); 16 stereo cameras; LiDAR used in a nut-orchard autonomy project; radar for dust. Hindman age 49 at talk. **No subscription/pricing or financial content.** |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| 3 | John Deere 2022 Annual Report (FY ended Oct 30, 2022; CEO letter by John C. May dated Dec 15, 2022) | T1 | 2022-12-15 | Annual report (CEO letter, Leap Ambitions, audited financials, MD&A, notes) | COMPANY — Deere's own report; audited statements reliable, CEO letter/marketing pages are Deere's framing | `financial/FY2022_Deere_Annual_Report.pdf` (+ `.txt` extract) | **Processing: EXTRACTED.** Record FY2022: net sales & revenues $52.58B, net income $7.13B, R&D $1.912B. **Leap Ambitions (launched 2022):** grow enterprise recurring revenue to 10% by 2030; 1.5M connected machines by 2026; 500M engaged acres (50% highly engaged) by 2026; fully autonomous battery-electric ag tractor by 2026; >$150B incremental addressable market; 20% OROS by 2030. ~330M engaged acres at end of FY2022. Autonomous 8R unveiled 2022 ("six pairs of stereo cameras"). See & Spray Ultimate: company claims >2/3 reduction in non-residual herbicide use. Acquisitions: Blue River (Sept 2017), Bear Flag Robotics (Aug 2021, $250M incl. comp), GUSS JV, Light, **InnerPlant** equity stake (FY2022). MD&A: adoption and monetization of technology "holds an elevated level of uncertainty"; right-to-repair legislation named as a risk. Hindman listed as CTO, 26 yrs service (as of 1/1/2023). |
| 4 | Deere & Company Form 10-K, FY ended Nov 2, 2025 (auditor report dated Dec 18, 2025) | T1 | 2025-12-18 | SEC annual filing | COMPANY — legally required disclosure; risk factors are Deere's own admissions | `financial/FY2025_Deere_10-K.pdf` (+ `.txt` extract) | **Processing: EXTRACTED.** FY2025 net sales & revenues $45.68B (vs $51.72B FY24, $61.25B FY23); net income $5.03B; PPA sales -17%, PPA op. profit -41%; R&D $2.311B; ~$600M direct tariff cost; ~73,100 employees. **Leap Ambitions refined Dec 2025**, emphasizing automation, autonomy, digitalization, lifecycle solutions, and **Solutions as a Service (SaaS)**. **Key tension:** SaaS revenue "did not represent a significant percentage" of 2025 revenue; risk factors cite "slower than expected customer adoption" of precision tech and SaaS subscriptions and that customers "may not understand the value proposition" of SaaS models. Legal: FTC + 5 state AGs right-to-repair antitrust suit filed Jan 15, 2025 (motion to dismiss denied; settlement talks); $95M Q4 litigation accrual on class-action repair antitrust MDL; negative publicity re: AFBF repair MOU. Hindman: SVP & CTO (2023), CTO (2020), age 50. Deferred (contract-liability) revenue $2.04B includes subscriptions + extended warranties (not separable). |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| 9 | "FTC Files Suit Against John Deere." https://nationalaglawcenter.org/ftc-files-suit-against-john-deere/ — `news/2025-09-04_NALC_FTC_suit_Deere_capture.md` (+ page) | T1 | 2025-09-04 | National Agricultural Law Center (Univ. of Arkansas System Div. of Agriculture) | Will Scobey | INDEPENDENT — academic legal explainer | **Processing: VERBATIM.** FTC + IL/MN complaint (Jan 2025): Sherman Act §2 and FTC Act §5 claims; Full-Function Service ADVISOR available only to dealers vs. less capable Customer Service ADVISOR; OE parts shipped only to dealers; Deere's stated reasons for barring embedded-software modification (safety, emissions, performance, data security, warranty, resale); June 9, 2025 ruling denied Deere's motion (NALC: judgment on the pleadings — others say motion to dismiss; verify); Colorado first state ag right-to-repair law. Pre-dates settlement. |
| 10 | "Did John Deere Build the Future or a Cage?" https://www.inc.com/howard-yu/did-john-deere-build-the-future-or-a-cage/91284831 — `news/2026-01-06_Inc_Yu_Deere_future_or_cage_NOTE.md` | **T3** | 2026-01-06 | Inc.com (expert-opinion column) | Howard Yu (IMD Business School) | INDEPENDENT of Deere; opinion, critical framing | **No verbatim text held — summary only; nothing may be quoted until the page is saved to `sources/news/`.** Farmer Jake Lieb anecdote (combine stalled Oct 2023; dealer-only software reset); "Facebook of farming" framing; See & Spray "up to 90%" herbicide claim (exceeds Deere's own figures); interoperability argument. |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| 5 | "John Deere's Road to 10% Recurring Revenue by 2030: a Free Platform and Per-Acre Fees." https://www.stratrix.com/business-model/how-deere-shifted-to-recurring-revenue | T1 | 2026-09-19 | Stratrix (strategy-analysis site; no named analyst) | INDEPENDENT of Deere, but commercial content site selling strategy products; opinion/analysis, not reporting | `reports/2026-09-19_Stratrix_Deere_recurring_revenue_capture.md`; `…_page.html` | **Processing: VERBATIM.** Business-model analysis: free Operations Center ("no cost or subscription for the connection service," per Deere page) + paid layers; See & Spray per-acre billing (secondary attribution to Emerj); no recurring-revenue line disclosed in filings; Dec 2025 Investor Day: >500M engaged acres, goal 600M by 2030, new "Unique Active Monthly Digital Users" metric (1M by 2030); Blue River ≈ $284M net vs $305M headline. **Stale financials (uses FY2024)**; treats 10% recurring-revenue goal as current — conflicts with #6. Good counter-argument framing ("roadmap is not a revenue line"). |
| 7 | Avent, Norsworthy, Nalley, Barber & Scott, "Opportunity Costs to Consider when Adopting See & Spray™ Technology," Fact Sheet FSA2225 | T1 | 2025-09 | University of Arkansas System Division of Agriculture (Extension) | INDEPENDENT (public extension) — but analyzes **field data supplied by John Deere** | `reports/2025-09_UADA_FSA2225_SeeSpray_opportunity_costs.pdf` (+ `.txt`) | **Processing: EXTRACTED.** Deere data on ~16,000 fields (Mar 2023–Jan 2025): 1.26M acres covered, 524K sprayed; mean area treated ~45% (corn 44.6%, cotton 46.9%, soy 46.1%). Fees modeled: **$5/acre not sprayed (crops), $1/acre (fallow)**. Premium retrofit $25K–$100K; Premium max 12 mph, Ultimate 15 mph. Break-even: Premium loses money below ~$11/acre herbicide cost; Ultimate below ~$16. At $20/acre herbicide, payback 13,400–20,400 acres (Premium) vs 53,300–117,000 (Ultimate). Assumed prices: base sprayer $650K, Premium $750K, Ultimate $900K. |
| 8 | McKinsey & Company, "Global Farmer Insights 2026" (Agriculture Practice) | T1 | 2026-09 | McKinsey & Company | INTERESTED — consultancy research marketing its ag practice; not Deere-specific | `reports/2026-09_McKinsey_Global_Farmer_Insights_2026.pdf` (+ `.txt`) | **Processing: EXTRACTED (charts garbled — read exhibits from PDF).** 5,500 farmers, 10 countries, fielded Apr–Jul 2026. Net spending intent down 24 pts since 2024; farm equipment = top category to fund when profits recover (36%) and among first cut; US agtech adoption up only ~2–3 pts since 2024 ("approaching saturation"); digital agronomy 31% global adoption; gen AI used by 17% (4% paid; US 11% paid); agronomists top purchase influencer (56%), sales-rep influence falling; 36% prefer online for comparing options (+14 pts). Context: early-2026 Strait of Hormuz closure raised input costs. |
| 11 | John Deere US, "Getting Started with See & Spray™ Technology" (product/pricing page) | T1 | undated (current at retrieval 2026-12-14; © 2026) | Deere & Company | COMPANY — marketing/pricing | `reports/2026_Deere_SeeSpray_getting_started_capture.md` (+ page) | **Processing: VERBATIM.** Current pricing: in-crop $5/acre **not sprayed** ("Application Savings Guarantee"); Unlimited license $28,000 fixed annual; Variable Rate license $10,000; **fallow passes free**; See & Scout™ data streaming free from 2027; Gen2 hardware standard on new 400R/600R sprayers with factory deduct (footnote says "2007 and newer" — likely typo). Claims >50% herbicide-volume reduction (internal strip trials). Fallow fee differs from #7 ($1/acre, 2025) → pricing changed. |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|
| 6 | "John Deere's Precision Agriculture and Equipment Ecosystem Strategy." https://www.markhub24.com/post/john-deere-s-precision-agriculture-and-equipment-ecosystem-strategy | T1 | 2026-11-29 | Secondary teaching case (MarkHub24 marketing-education site; no named author; **no citations**) | UNKNOWN — treat as INTERESTED; low–medium credibility | `reports/2026-11-29_MarkHub24_Deere_ecosystem_capture.md`; `…_page.html` | **Processing: VERBATIM.** Only source with **FY2026 results** (NI $4.860B; net sales $41.292B; PPA −9%) — **unverified**. Competitive context: AGCO–Trimble PTx Trimble JV ($2B, Apr 2024; mixed-fleet). See & Spray 2025: >5M acres, ~50% herbicide reduction (company-reported). >1M connected machines (vs 1.5M 2026 goal), ~500M engaged acres (Dec 2025). Dec 2025 2030 framework: SaaS a growth source, **no recurring-revenue %**. FTC suit details (Jan 2025; Commissioners Ferguson/Holyoak dissent; June 2025 motion to dismiss denied); 2023 AFBF repair MOU. Acquisitions: Hagie, Blue River, Bear Flag ($250M), Harvest Profit, Sentera, GUSS. **Is itself a teaching case with discussion questions — do not reuse its structure or questions.** |

---

## Source Credibility Notes

| Source Type | Typical Credibility | Typical Tier | Notes |
|-------------|-------------------|--------------|-------|
| SEC Filings | Highest | T1 | Legally required accuracy |
| Direct Interviews | High | T1 | First-hand accounts, verify transcript accuracy |
| Earnings Calls | High | T1-T2 | Official statements; T1 if full transcript available |
| Major Publications | Medium-High | T1-T2 | T1 if full text downloaded; T2 if paywalled |
| Company Blog/PR | Medium | T1-T2 | Self-reported; useful for quotes and dates |
| Industry Reports | Medium-High | T1-T2 | T1 if full report; T2 if excerpts only |
| Social Media | Low | T3 | Verify independently before citing |
| AI-generated claims | Unverified | T3 | Must be sourced before publication |
| Sponsored podcasts/webinars | Medium | T1-T2 | Check for a sponsor read; classify INTERESTED and name the sponsor |
| Consultancy interviews/reports | Medium-High | T1-T2 | INTERESTED when the firm summarizes its own research or sells related services |
| Vendor technical content | Medium | T2-T3 | INTERESTED by construction; useful for product facts, not for market claims |

---

*Updated by `/add-sources`. Last updated: 2026-12-14 (sources 7–11 added 12:45 PM).*
