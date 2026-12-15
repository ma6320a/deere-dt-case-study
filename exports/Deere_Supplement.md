# Deere & Company: Technical Supplement

> **AI-Assisted Case Study:** Developed with AI assistance (Claude, with Gemini as the author's guide AI) using the Agentic AI Case Study Development methodology (4.5.0). Quotations and figures come from the public sources listed in the Additional Sources document. For classroom discussion only; not an endorsement or an illustration of effective or ineffective management.

*Background reading for the case "Deere & Company: Who Controls the Smart Tractor?" Source numbers (#) refer to the Additional Sources document (`Deere_Additional_Sources.md`). "AV" marks a fact the author verified from an outside reference listed there. Figures from Deere or its dealers are labeled **claims**: no source in the file measured them independently.*

---

## A. Industry Economics, Market Size and Trends

**Deere's size and the farm cycle.** Deere's net sales and revenues were $52.58 billion in fiscal 2022, $45.68 billion in fiscal 2025 and $47.704 billion in fiscal 2026 (#3, #4, #14). In its large-farm division, Production & Precision Agriculture, sales fell 17% in fiscal 2025 and another 9% in fiscal 2026, and its operating profit fell 41% and then 33% (#4, #14). Deere kept raising research spending through the downturn: $1.912 billion in fiscal 2022, $2.311 billion in fiscal 2025 and $2.360 billion in fiscal 2026 (#3, #4, #14). It forecast fiscal 2027 net income of $4.50–5.25 billion (#14).

**Farmers are spending carefully.** A 2026 McKinsey survey of 5,500 farmers in 10 countries found net spending intentions down 24 percentage points since 2024 (#8). On equipment, 16% of farmers would cut it first, while 36% would fund it first once profits recover (#8). Half of farmers worldwide use at least one form of agricultural technology, up 4 points, but U.S. adoption has "only grown 2 percent" since 2024. Many technologies in the U.S. and Canada "may be approaching saturation" (#8).

**Labor.** Hindman has put the share of Americans directly involved in agriculture at about 2% in a 2025 talk (#2) and about 1.5% in a 2026 podcast (#1). Deere cites labor scarcity as a reason to automate (#2), but a Purdue study found that autonomous machinery pays off only when labor costs more than $44 an hour (#22).

**Market size.** Grand View Research, a market-research firm, valued the global precision farming market at $15.1 billion in 2025 (#25, estimate). Deere expects roughly $2–3 billion of growth from software and lifecycle sales by 2030 (#13, claim). AGCO expects more than $2.0 billion in precision-agriculture revenue by 2028 (#15, company target).

**Software revenue is still small.** In 2022 Deere set a goal of earning 10% of revenue from recurring sources by 2030. In December 2025 it pushed that date beyond 2030 (#3, #13). Its fiscal 2025 annual report said software-as-a-service revenue "did not represent a significant percentage" of the total (#4). Deere reports $2.04 billion of deferred revenue, which includes subscriptions and extended warranties but does not separate them (#4).

---

## B. Competitive Landscape

**AGCO and Trimble (PTx Trimble).** In April 2024, AGCO and Trimble formed PTx Trimble, owned 85% by AGCO and 15% by Trimble (#15). Its pitch is the opposite of a single-brand system: tools that work "no matter what brands of tractors and implements they operate" (#15). Farms that run machines from several makers are called **mixed fleets**.

**Deere's claimed advantages.** Deere's defense is scale and data. It reports more than 1 million connected machines and more than 500 million engaged acres, about 30% of them "highly engaged" (#13, claims). It also reports more than 10 trillion agronomic and machine measurements in its training data (#13, claim). Its CTO argues this data is "very difficult to replicate, by anyone, ever" (#13).

**Dealers.** Deere sells and services equipment through authorized dealers (#18). The source file includes one, RDO Equipment (#2, #19). Dealers are both partners and a source of friction: the proposed FTC order lets farmers and independent repair shops buy the same repair resources dealers use (#17).

**Independent repair shops.** If the proposed order takes effect, independent repair providers become competitors for repair work that once ran mainly through dealers (#17, #18).

**Gaps.** This supplement focuses on AGCO/Trimble, the competitor covered in available sources.

---

## C. Key Technology Concepts

**Computer vision and See & Spray.** *Computer vision* means software that interprets camera images. See & Spray uses cameras along a sprayer's boom to spot weeds and spray only where they are, instead of covering the whole field (**broadcast spraying**). Hindman described a version with 36 cameras and nine GPUs (graphics processors that handle the image analysis) on a 120-foot boom traveling about 15 miles an hour (#1). The image analysis runs on the machine's own processors (#1), and Deere designs its machines to keep working without a network connection (#23).

*How much it saves is disputed.*
- **Claims:** Deere reports "nearly 50%" average herbicide savings in 2025 (#13), more than 50% in its own trials (#11), and more than two-thirds for its top model (#3). A dealer cites 60–70% (#19).
- **Study using Deere's data:** a University of Arkansas study found about 45% of each field was still sprayed. The system lost money when herbicide cost less than about $11 an acre (Premium version) or $16 (Ultimate) (#7).
- **Adoption and cost:** Deere claims three-quarters of See & Spray machines in 2025 were **retrofits**, meaning older sprayers upgraded with kits (#13). The study put a Premium retrofit kit at $25,000–$100,000 (#7).

**Autonomy.** Autonomous machines do field work without a driver in the cab. Deere's argument is that machines already steer themselves, but "we haven't replicated the greatest sensor of all, which is the human in the cab of the machine" (#1). In 2022 Deere set a goal to "Deliver a fully autonomous, battery-powered electric ag tractor to the market" by 2026 (#3). Available sources do not show whether this goal was met. Deere claims each new autonomous application can reach market about 50% faster than the one before (#13).

**Software-defined machines.** Hindman reported that a planter and tractor grew from about 4 million to 20 million lines of code, and from about 25 to more than 250 **controllers** (small onboard computers), since 2009 (#2). Fixing these machines often means updating or reprogramming software. That is why right to repair became a software question. The proposed FTC order lists 27 repair capabilities, including reprogramming controllers and resetting immobilizers (#17).

**Connectivity.** Connected machines send data to Deere's Operations Center (#13). Hindman and a Deere colleague say satellite links and machines that work offline largely solve rural coverage gaps (#23). A telecom editor argues the machines generate more data than rural networks can carry (#23).

**The platform and subscription model.** **Operations Center** is Deere's online farm-management system. One industry commentary site argues Deere gives it away to capture farm data, then charges for paid tools (#5). See & Spray shows the pricing model:
- **Per-acre fee:** $5 for each acre the machine does *not* spray (the "Application Savings Guarantee," introduced 2025) (#11, #13).
- **Unlimited license:** $28,000 a year (introduced 2026) (#11, #13).
- **Variable Rate license:** $10,000 (#11).
- **Fallow fields:** free since about May 2026, down from $1 an acre (#7, #11; AV).

Deere tracks adoption with **Unique Active Monthly Digital Users**: about 400,000 today, with a goal of 1 million by 2030 (#13, claims).

---

<!-- pagebreak -->

## D. Glossary

- **Broadcast spraying:** spraying chemicals evenly over a whole field, whether or not weeds are present.
- **Connected machine:** equipment that sends operating data over a network.
- **Engaged acres:** Deere's measure of Operations Center use—the number of unique acres with at least one operation pass documented in the Operations Center in the past 12 months (#3).
- **Fallow field:** a field left unplanted for a season, often sprayed to control weeds.
- **GPU (graphics processing unit):** a chip that processes images quickly; See & Spray uses several (#1).
- **Herbicide:** a chemical that kills weeds.
- **Independent repair provider (IRP):** a repair shop that is not an authorized Deere dealer.
- **Lifecycle sales:** revenue from parts, service and support after a machine is sold.
- **Precision agriculture:** using sensors, GPS and data to treat each part of a field differently.
- **Recurring revenue:** income that repeats, such as subscriptions or per-acre fees, rather than one-time sales.
- **Right to repair:** the principle that owners and independent shops should be able to fix equipment without the manufacturer's dealers.
- **SaaS (software as a service):** software sold by subscription or by use rather than as a one-time purchase.
- **Stipulated order:** a court order whose terms both sides agree to. The FTC–Deere order was filed July 8, 2026, and was pending court entry as of December 14, 2026 (#17; AV).

---

**About this case:** Prepared for ITEC-617, Kogod School of Business, American University, Fall 2026. AI tools: Claude; Gemini (author's guide AI). Sources traced by the author; AI checks were self-review (verify-all-2026-12-15.log). Completed December 15, 2026.
