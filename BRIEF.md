# Tech & AI Due Diligence War Room — Build Brief (Lite)

**Owner:** Raj Aware
**Format:** Half-day build (~3–4 focused hours) + packaging
**Default demo case:** Adobe (acquirer) + Figma (target)
**Positioning:** A strategy + tech consulting due-diligence tool — not a chatbot demo. Built for resume, portfolio, and GitHub.
**Scope note:** Toned down from the original full-platform brief on 2026-12-17 (Raj's call). Substance kept, surface cut. Antigravity added back the same day as the final design-polish pass only.

---

## 1. Product vision

**Decision question:** Should Adobe acquire Figma — and can their tech, data, and AI actually integrate?

Three analyst agents read both companies' SEC filings and argue the deal from three sides; a Chair weighs the arguments against a fixed scorecard and issues a cited go/no-go verdict with a short integration outlook.

**Agents:**
1. **Bull** — deal thesis, strategic fit, revenue/cost synergies, AI/product upside
2. **Bear** — overpayment risk, regulatory/antitrust, churn, culture, execution risk
3. **Tech Integration** — product overlap, platform/data/AI stack fit, migration cost, security/compliance
4. **Chair** — scores the rubric, issues GO / NO-GO / GO WITH CONDITIONS, writes the investment-committee memo

Financials are not an agent: they come straight from SEC EDGAR structured data into a compare table. No invented numbers, ever.

**Non-negotiables:**
- Every factual claim links to a filing excerpt in an **evidence ledger** (source document, section, excerpt, URL)
- Financial numbers come from EDGAR, never from LLM memory
- Hypothetical analysis tool — clearly labeled "not investment advice"
- Demo works offline from a cached Adobe/Figma snapshot (no API key required to view)
- Code structured so another acquirer/target pair could be swapped in later (not a v1 feature)

**Scorecard rubric** (Raj approves weights before agent code):
Strategic Fit 25% · Tech Integration 25% · Financial Logic 20% · Regulatory Risk 15% · Synergy Potential 15%

---

## 2. The dashboard

Dark command-center look, kept simple: near-black navy background, off-white text, one electric accent, Adobe-red and Figma-color accents used sparingly. Clean sans typography, generous spacing. No generic purple gradients, no stock imagery.

**Three views (single-page app, tabbed):**
1. **Verdict** — verdict banner (GO / NO-GO / CONDITIONS) with confidence, five score bars, key financials side-by-side
2. **War Room** — Bull vs Bear vs Tech Integration argument cards; each claim has citation chips that open the evidence excerpt
3. **Memo & Evidence** — one-page investment-committee memo with citation markers, plus the searchable evidence ledger table with filing links

That's it. No charts view, no integration-plan view (the 100-day outlook lives as a section inside the memo), no activity feed, no PDF export (browser print is fine).

---

## 3. Architecture

- **Frontend + backend:** Next.js (TypeScript) + Tailwind, API routes in the same app. One deployable.
- **Data:** SEC EDGAR APIs via an ingestion script; Adobe/Figma snapshot cached as JSON in the repo
- **LLM:** provider-agnostic adapter (OpenAI/Gemini/Claude via env var), structured JSON outputs validated against schemas; cached agent outputs for the default demo so it runs keyless
- **Storage:** JSON files for evidence ledger and run output (no auth, no accounts)
- **Quality:** a validation test (financials match EDGAR) + citation-coverage check. No Docker, no elaborate CI — GitHub Actions running the tests is enough.
- **Deploy:** Vercel, live demo link in README

**Explicit non-goals:** user accounts, payments, live arbitrary-ticker analysis, DCF/valuation modeling, PDF export, demo video (optional later, only if Raj wants it).

---

## 4. Division of labor

| Who | Owns |
|---|---|
| **Muse (PM)** | Manages everything: the plan, sequencing, writing/handing off prompts, checkpoint reviews (numbers vs filings, memo quality, citation coverage), all GitHub work, deploy + portfolio packaging support. Raj never has to track where things stand — Muse does. |
| **Codex (development)** | All development: scaffold, EDGAR ingestion, agents, evidence ledger, dashboard, tests. Sequential phases, commit between each. |
| **Antigravity (design)** | Final pass only, after the app works end to end: visual design polish to make it look awesome — typography, spacing, motion, micro-interactions — plus browser verification with screenshots. UI/styling only, never data logic. |
| **Raj** | Decisions and checkpoints only: rubric approval, API key in `.env`, reviewing each checkpoint, README narrative, LinkedIn post. Must be able to explain every architectural choice in an interview. |

**Rule:** Codex and Antigravity never edit the same files at the same time. Codex finishes and commits before Antigravity starts.

---

## 5. Build checklist

### Phase 0 — Setup (20 min, Raj + Muse)
- [x] Create GitHub repo `ai-acquisition-war-room` (name picked by Raj, 2026-12-17) — live at https://github.com/rajaware26/ai-acquisition-war-room (public, empty)
- [x] Drop this brief into the repo as `BRIEF.md` — done 2026-12-17, first commit "Add build brief (lite scope)"
- [x] Pick LLM provider — **OpenAI** (Raj, 2026-12-17); API key into `.env` (never committed, never pasted in chat)
- [ ] Raj approves scorecard weights

### Phase 1 — Data engine (60 min, Codex)
- [ ] EDGAR ingestion: company facts + latest 10-K/10-Q for Adobe & Figma
- [ ] Extract revenue, growth, margins, R&D, segment data, risk factors, AI/tech excerpts
- [ ] Cache snapshot JSON in repo; demo reads cache by default
- [ ] Validation test: extracted financials match EDGAR values
- [ ] **Checkpoint: Raj eyeballs the numbers against the actual filings**

### Phase 2 — Agents + evidence (60 min, Codex)
- [ ] Evidence ledger schema (claim, excerpt, document, section, URL, agent, confidence)
- [ ] Bull / Bear / Tech Integration agents, structured JSON; a claim with no evidence IDs is invalid
- [ ] Chair: rubric scoring with justification, verdict, memo with citation markers, short 100-day outlook section
- [ ] Citation-coverage check — target ≥90%
- [ ] Cache the full Adobe+Figma run for the keyless demo
- [ ] **Checkpoint: Raj reads the memo. Consultant or chatbot? Fix prompts until consultant.**

### Phase 3 — Dashboard (60 min, Codex)
- [ ] Three views wired to cached data: Verdict, War Room, Memo & Evidence
- [ ] Citation chips opening evidence excerpts; score bars; financials table
- [ ] Basic loading/empty states; responsive down to mobile
- [ ] **Checkpoint: full click-through works end to end**

### Phase 4 — Design pass (45–60 min, Antigravity)
- [ ] Visual polish per Section 2: dark command center, typography hierarchy, spacing, card design, subtle motion
- [ ] Citation chips + evidence excerpts polished; score bars animated; verdict banner emphasis
- [ ] Browser verification: click through all 3 views, desktop + mobile widths, screenshots of each
- [ ] **Checkpoint: Raj screenshots it. Would you post this on LinkedIn? If not, one more polish pass.**

### Phase 5 — Ship + package (45 min, Codex + Raj)
- [ ] Tests green; one-command local run documented
- [ ] Deploy to Vercel; live demo works keyless
- [ ] README: problem → screenshots → architecture → evidence/citation design → scorecard → sample memo → limitations → "at client scale"
- [ ] Resume bullet with measured numbers; LinkedIn post draft; pin repo

**If behind schedule, cut in this order:** evidence search/filter → score bars polish → memo print styling. **Never cut:** evidence ledger, citations, verdict + memo, cached demo.

---

## 6. Copy-paste prompts

### Codex Prompt 1 — Scaffold + data engine
```text
Read BRIEF.md in this repo. Build Phase 0–1 only: scaffold and the SEC EDGAR data engine.

Deliver:
1. Next.js TypeScript app with Tailwind. Structure: /app, /components, /lib, /data, /scripts, /tests.
2. Ingestion script pulling Adobe (ADBE) and Figma (FIG) from SEC EDGAR: company facts (revenue, gross profit, operating income, R&D expense, net income — last 3 fiscal years + latest quarter), latest 10-K/10-Q metadata, risk-factor and business-section excerpts, AI/technology excerpts.
3. Cache as versioned JSON in /data (adobe.json, figma.json, meta.json with retrieval dates and source URLs). App runs fully from cache, no API keys.
4. TypeScript types for all data shapes. Validation test asserting extracted financials match EDGAR company-facts values.
5. .env.example, .gitignore (keys never committed), README stub with run instructions.

Constraints: no invented financial numbers — every value traceable to an EDGAR source URL stored alongside it. Stop after Phase 1, run tests, summarize what you built and any data gaps.
```

### Codex Prompt 2 — Agents + evidence + dashboard
```text
Read BRIEF.md. Build Phase 2–3: agents, evidence ledger, and the three-view dashboard, on top of the cached data from Phase 1.

Deliver:
1. Evidence ledger: schema + store. Each entry: id, claim, verbatim excerpt, document type/date, section, source URL, agent, topic tags, confidence.
2. Bull, Bear, Tech Integration agents as structured-output LLM calls behind a provider-agnostic adapter (env-var selected). JSON output: arguments[] with claim, reasoning, evidence_ids[], confidence. An argument with no evidence_ids is invalid and must be rejected/regenerated.
3. Chair agent: scores the 5 rubric dimensions in BRIEF.md with written justification, issues GO / NO-GO / GO WITH CONDITIONS, writes a one-page memo (markdown) where every factual claim carries a citation marker resolving to the ledger, including a short 100-day integration outlook section.
4. Citation-coverage script: % of claims with valid citations.
5. Cache the full Adobe+Figma run in /data so the demo works keyless.
6. Dashboard: single-page Next.js app, three tabbed views — Verdict (banner, confidence, 5 score bars, side-by-side financials), War Room (argument cards, citation chips opening evidence excerpts), Memo & Evidence (rendered memo + searchable evidence table with filing links). Dark command-center theme per BRIEF.md. Responsive to mobile. Basic loading/empty states.

Constraints: agents may only use facts in the cached filing data — missing evidence gets stated, never invented. Tone: senior strategy consultant, specific and quantified, no AI filler. Stop after Phase 3, run tests + coverage, show me the memo and confirm every view renders from cache.
```

### Antigravity Prompt — Design pass + browser verification
```text
Read BRIEF.md Section 2 (dashboard design). This Next.js app is functionally complete; your job is the final design pass: make it look like a premium consulting command center and verify it in a real browser.

Do:
1. Visual polish: near-black navy background, off-white text, one electric accent, Adobe/Figma accent colors used sparingly. Typography hierarchy, spacing, card design, subtle transitions. Animated score bars. Citation chips and evidence excerpts polished. No generic purple gradients, no stock imagery.
2. Micro-interactions: tab transitions, hover states, verdict banner emphasis.
3. Browser verification: click through all three views (Verdict, War Room, Memo & Evidence), check desktop and mobile widths, capture screenshots of each view, fix any layout/console issues.
4. Report back with screenshots and a list of visual changes made.

Do not change data logic, agent code, or API routes. UI and styling only.
```

### Final review prompt
```text
Audit this repo against BRIEF.md: demo runs keyless from cache, every memo claim cited, financials match EDGAR, tests green, README complete with screenshots/architecture/limitations, deploy works. List gaps with severity, fix the critical ones, and give me the measured numbers for my resume (citation coverage %, excerpts analyzed, tests count).
```

---

## 7. Acceptance criteria (definition of done)

- [ ] Live demo link opens and works with no API key
- [ ] Verdict + scorecard + memo generated from cached Adobe/Figma run
- [ ] ≥90% of factual claims carry citations resolving to filing excerpts
- [ ] Financials validated against EDGAR source values
- [ ] All 3 views render, responsive, no console errors
- [ ] Tests green; one-command local run; README with screenshots, architecture, limitations
- [ ] Raj can explain: architecture, agent design, evidence/citation approach, rubric, limitations — without reading the code

---

## 8. Portfolio packaging

**Resume bullet template (fill with measured numbers):**
"Built Tech & AI Due Diligence War Room, a multi-agent M&A analysis tool (Next.js, TypeScript, SEC EDGAR) where bull/bear/tech-integration agents argue an acquirer/target deal from filing evidence and a chair agent issues a cited go/no-go memo; [X]% claim-to-evidence citation coverage across [N] filing excerpts, live demo + tested codebase."

**LinkedIn angle:** the build story — directing an AI coding agent like a consulting team, what the Adobe/Figma analysis surfaced, why evidence/citations separate decision-grade AI from AI theater.

**Interview defense prep:** Why agents vs one prompt? How do you prevent hallucinated financials? How is the rubric weighted and why? What breaks with a private target? What would EY/Deloitte need to trust this with a client?
