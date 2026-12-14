# AI Usage Log — John Deere DT Case Study

Running log of AI tool usage, key prompts, where AI helped, and where output had to be corrected or verified. Maintained by Claude at the student's request; reviewed by the student.

---

## Session 1 — Monday, December 14, 2026, 12:05 PM ET

**Tool:** Claude (desktop app, connected to local repo folder `~/Case Study/deere-dt-case-study`)

**Where we left off:** First session — no prior work; repository freshly cloned from the starter kit template (v4.5.0), unconfigured, no sources.

**Plan for today:**
- Orient Claude to the repo (README.md, CLAUDE.md, AGENTS.md) and the assignment instructions
- Start this AI usage log
- Run setup-case for John Deere, applying the assignment's word counts and making the Teaching Note optional
- Next: read READING_A_CASE.md, begin gathering sources

### Actions

- **12:00** — Prompt: *"Please read README.md and CLAUDE.md so you understand the project structure and your role. Then help me get started."* Claude read README.md, CLAUDE.md, AGENTS.md, the Assignment Instructions PDF (12/12/2026), and the "Read these in order" sheet. Summarized project state and next steps.
  - **Helpful:** Claude identified that the Assignment PDF overrides the starter kit on two points (Teaching Note optional; different word counts) and flagged both before setup.
  - **Verified/corrected:** Claude found two copies of the repo on my computer (`~/deere-dt-case-study` and `~/Case Study/deere-dt-case-study`) and asked which to use rather than guessing. Chose `~/Case Study/deere-dt-case-study`. To do: confirm GitHub Desktop tracks this copy.
- **12:05** — Prompt: running-log prompt (from Assignment PDF p. 7). Claude created this file.
- **12:05** — Prompt: *"Yes, John Deere is my company. Please run setup-case. Use the word counts in my assignment: Main Case 1,500 to 3,000 words, Technical Supplement 500 to 1,500, Additional Sources 3,000 to 5,000."* Setup in progress.
- **12:07** — Answered setup questions: initiative = turning a tractor maker into a "smart farming" tech company (self-driving tractors, See & Spray, subscription software); confirmed group project company is Dominion Energy, so no conflict. Prompt: *"Please set documents.required in case-config.yaml to additional_sources, main_case and supplement only."*
  - Claude wrote `case-config.yaml`: Deere & Company / Deere; topic; ITEC-617, Kogod, Fall 2026; business case; required docs = additional_sources, main_case, supplement (Teaching Note optional); word counts set to assignment ranges (targets at midpoints).
  - **Verified:** Claude ran a web search to check current Deere leadership before proposing protagonists (CEO John May; SVP & CTO Jahmy Hindman; Deanna Kovar, president of Production & Precision Ag from Nov 2025) instead of relying on memory. Protagonist still TBD — to confirm against available interviews.
- **12:09** — Chose protagonist: **Jahmy Hindman, SVP & Chief Technology Officer** (my reasoning: he is most directly in charge of the technology the case covers). Claude had suggested CEO John May as a fit for the subscription/business-model angle; I chose Hindman instead. Claude updated `case-config.yaml` — setup complete.
  - **Verified:** Claude ran a quick web search to confirm on-the-record material exists for Hindman: a Feb 2022 Farm Progress interview identifies him as Deere's *first* CTO and covers autonomy. Most See & Spray interviews found so far are with Blue River Technology engineers rather than Hindman — a gap to watch when gathering sources.
