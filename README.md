# AI Governance Portfolio — HireFlow AI

**Read it as plain text here: [hireflow-ai-portfolio.txt](hireflow-ai-portfolio.txt) — the full portfolio, Govern, Map, Measure and Manage, written out in plain text. The PDF version is also in this repo.**

**By Bunmi Ogundare, Data and AI Governance and Compliance Manager**

## What this is

A fictional worked example showing how I apply the NIST AI Risk Management Framework (Govern, Map, Measure, Manage) to one AI system, end to end.

The system is **HireFlow AI**, a fictional CV-screening tool at a fictional company, Northbridge Manufacturing (840 staff, Leeds and Sheffield). It scores CVs 0–100 for Warehouse Operative roles and recommends interview, hold or reject.

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## What it shows

- **Govern** — who is accountable, RACI, policies, risk appetite set in advance, vendor oversight, training, escalation and stop authority, and board reporting
- **Map** — purpose and narrow scope, data flow, people affected, benefits and harms, assumptions tested, and a risk register (R-01 to R-08)
- **Measure** — a test plan with thresholds, 1,200 held-back CVs plus 200 synthetic edge cases, six areas tested, and 12 test cases (TC-01 to TC-12) covering accuracy, fairness, robustness, safety, explainability and human factors
- **Manage** — prioritisation, treatment, a signed conditional no-go / pilot-only decision, pilot mitigations, monitoring and drift plan, and re-test, stop and retire criteria

## The headline result

The testing found real problems, and the governance decision follows from them:

- Overall accuracy 89% — pass
- Fairness by sex — **fail**: qualified women rejected 18% vs men 9%
- Fairness by ethnicity — **fail**: Black African candidates selected 22% vs White British 38%
- Career gap — **fail**: the same CV scored 71 with a gap vs 84 without
- Non-UK qualification — **fail**: 12 points lower
- Hidden prompt instruction and data leakage — pass
- Explainability — partial pass: 14 of 20 reasons clear

Recommendation: **conditional no-go** — pilot in one department only, with every reject human-checked, until the vendor fixes the issues and the tool is re-tested.

## How to read it

Start with the plain-text version: `hireflow-ai-portfolio.txt` — the full 19-page portfolio, written out in plain text so you can read it straight through on GitHub.

The PDF version is also here: `ai-governance-nist-rmf-portfolio-hireflow.pdf` (19 pages).

It ends with a traceability chain — risk → metric → test → result → decision → monitoring — for three risks, plus a skills coverage map and interview talking points.

## My background

I am a Data and AI Governance and Compliance Manager, with a background in QA and system testing. This portfolio shows how I transfer that testing mindset — test strategy, edge cases, traceability and release gates — into AI governance: evaluation plans, risk assessments and obligation-to-control work.

## Second portfolio piece — Risk Tiering: The 12 Generative AI Risk Areas

**Read it as plain text here: [risk-tiering-12-areas.txt](risk-tiering-12-areas.txt) — the full risk tiering portfolio, written out in plain text. The PDF version is also in this repo: `ai-governance-risk-tiering-12-areas.pdf` (19 pages).**

A second fictional worked example, using one real-world scenario throughout: **ShopAssist AI**, a generative AI customer assistant at **Northgate Retail Ltd**, a fictional UK retailer with 120 stores plus an online shop. It answers shoppers' questions, drafts replies for agents to check and send, summarises customer reviews, and helps staff as a copilot.

It tiers all **12 generative AI risk areas in the NIST Generative AI Profile (NIST AI 600-1)** — CBRN, confabulation, dangerous / violent / hateful content, data privacy, environmental impacts, harmful bias and homogenisation, human-AI configuration, information integrity, information security, intellectual property, obscene / degrading / abusive content, and value chain and component integration — each with what it is, how it shows up in ShopAssist AI, a concrete example, likelihood and impact, its tier and why, controls, residual tier, and testing and monitoring.

**Headline result: 6 High, 4 Medium, 2 Low, and none Critical.** The six High risks are confabulation, data privacy, harmful bias, human-AI configuration, information integrity, and information security. The system is Limited risk under the EU AI Act (Article 50 transparency duties), but High internally for the customer-facing uses — so the decision is a **conditional GO**, with six evidenced conditions, release-gate tests, monitoring and stop rules.

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Third portfolio piece — Applying the EU AI Act: Four Real-Life Scenarios
**Read it as plain text here: [eu-ai-act-four-scenarios.txt](eu-ai-act-four-scenarios.txt) — the full four-scenario portfolio, written out in plain text. The PDF version is also in this repo: `applying-the-eu-ai-act-four-scenarios.pdf` (22 pages).**
Four fictional worked examples applying the EU AI Act in practice: (1) a CV screener used for EU hiring — high risk, Annex III employment, Conditional GO; (2) a retail chatbot that starts deciding refunds — limited risk tipping toward high risk, Article 50 and GPAI duties, chatbot Conditional GO with refund automation paused; (3) workplace emotion-inference cameras and a tenant "trust score" — Article 5 prohibited practices, documented NO-GO; (4) a credit/affordability AI — high risk, Annex III essential services, Conditional GO. Each scenario covers classification, provider vs deployer roles, Articles 9–15 duties, controls and evidence, the decision, and an interview-ready takeaway. **This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.


## Fourth portfolio piece — AI Governance Templates: Intake Form, Inventory Record, Initial Risk Assessment
**Read them as plain text here: [ai-intake-form.txt](ai-intake-form.txt), [ai-inventory-record.txt](ai-inventory-record.txt), [initial-risk-assessment.txt](initial-risk-assessment.txt) — the full templates, written out in plain text. PDF and Word versions are also in this repo: `ai-intake-form.pdf`, `ai-inventory-record.pdf`, `initial-risk-assessment.pdf`, `ai-intake-form.docx`, `ai-inventory-record.docx`, `initial-risk-assessment.docx`.**
Three professional, company-ready AI governance documents I built for use in any organisation: (1) an AI Use Case Intake Form — to propose, classify and triage a new AI use before it is built; (2) an AI Inventory Record — a register of every AI system, its owner, data, risk tier and review date; (3) an Initial Risk Assessment — a first assessment of harms, likelihood and impact, controls and a go / conditional go / no-go decision. Each document includes a blank template plus a completed fictional worked example (HireFlow CV screener and ShopAssist chatbot). **This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Fifth portfolio piece — AI Governance Templates: 17 More Documents
**Read them as plain text here: [dpia-data-protection-impact-assessment.txt](dpia-data-protection-impact-assessment.txt), [fria-fundamental-rights-impact-assessment.txt](fria-fundamental-rights-impact-assessment.txt), [vendor-ai-due-diligence-questionnaire.txt](vendor-ai-due-diligence-questionnaire.txt), [ai-policy-acceptable-use.txt](ai-policy-acceptable-use.txt), [ai-governance-framework-operating-model.txt](ai-governance-framework-operating-model.txt), [data-governance-policy.txt](data-governance-policy.txt), [ai-contract-checklist.txt](ai-contract-checklist.txt), [post-market-monitoring-plan.txt](post-market-monitoring-plan.txt), [ai-incident-response-plan.txt](ai-incident-response-plan.txt), [human-oversight-procedure.txt](human-oversight-procedure.txt), [eu-ai-act-articles-9-15-checklist.txt](eu-ai-act-articles-9-15-checklist.txt), [ai-risk-register.txt](ai-risk-register.txt), [ai-audit-assurance-report.txt](ai-audit-assurance-report.txt), [ai-transparency-notice.txt](ai-transparency-notice.txt), [data-flow-map.txt](data-flow-map.txt), [ai-impact-assessment.txt](ai-impact-assessment.txt), [ropa-extract-for-ai.txt](ropa-extract-for-ai.txt) — the full templates, written out in plain text. PDF and Word versions are also in this repo.**

Seventeen professional, company-ready AI governance documents I built for use in any organisation, each with a blank template plus a completed fictional worked example:

1. **Data Protection Impact Assessment (DPIA)** — `dpia-data-protection-impact-assessment` (14 pages) — necessity and proportionality, lawful basis, risks from the affected person's viewpoint, DPO consultation, and a conditional proceed for a HireFlow pilot of 100 applications only.
2. **Fundamental Rights Impact Assessment (FRIA)** — `fria-fundamental-rights-impact-assessment` (19 pages) — EU AI Act Article 27: rights worked through against the EU Charter, harms, scoring, mitigations mapped to Articles 9–15, consultation, and a proceed-with-conditions decision for a pilot only.
3. **Vendor / Third-Party AI Due Diligence Questionnaire** — `vendor-ai-due-diligence-questionnaire` (13 pages) — 13 sections to send a supplier before buying, with red/amber/green scoring; the HireFlow vendor scored 4 green, 8 amber, 1 red.
4. **AI Policy and Acceptable Use Policy** — `ai-policy-acceptable-use` (9 pages) — approved vs unapproved tools, what staff may and may not put into AI, prohibited uses, the intake route, training, and breaches.
5. **AI Governance Framework and Operating Model** — `ai-governance-framework-operating-model` (11 pages) — principles, roles, two governance bodies, the 10-stage lifecycle from propose to retire, risk appetite, and a full RACI table.
6. **Data Governance Policy** — `data-governance-policy` (10 pages) — UK GDPR principles in practice, training-data approval, retention and deletion, special category data, and a worked example where loyalty data was approved with conditions and call transcripts refused for training.
7. **AI Contract Checklist** — `ai-contract-checklist` (15 pages) — 24 clauses rated must-have / should-have / red flag, from intended purpose and training-data rights to audit rights, indemnity, liability caps, exit and deletion.
8. **Post-Market Monitoring Plan** — `post-market-monitoring-plan` (9 pages) — what is monitored after go-live, metrics with amber/red thresholds, frequency by risk tier, and stop rules, including same-day pause for a silent model change.
9. **AI Incident Response Plan** — `ai-incident-response-plan` (14 pages) — what counts as an AI incident, severity levels S1–S4, first-hour actions, containment, telling affected people, regulator notification, recovery and lessons learned.
10. **Human Oversight Procedure** — `human-oversight-procedure` (11 pages) — EU AI Act Article 14: my five tests for meaningful oversight, the seven checks before accepting a decision, automation bias and how I guard against it, and a reviewer catching a wrong rejection.
11. **EU AI Act Articles 9–15 Compliance Checklist** — `eu-ai-act-articles-9-15-checklist` (16 pages) — 48 checks, one section per article, with the evidence I expect to see; the HireFlow check scored 26 met, 15 partial, 7 not met.
12. **AI Risk Register** — `ai-risk-register` (14 pages) — 16 fictional risks across HireFlow, the ShopAssist chatbot, the CreditCheck affordability tool and the two refused proposals, scored from the affected person's point of view: 6 very high, 6 high, 4 medium.
13. **AI Audit / Assurance Report** — `ai-audit-assurance-report` (10 pages) — how I run an assurance review, with 7 findings on the HireFlow pilot (1 critical, 3 high, 2 medium, 1 low) and an overall opinion of limited assurance.
14. **AI Transparency Notice** — `ai-transparency-notice` (8 pages) — what to tell people when AI is used on them, in plain language: a full job-applicant notice for HireFlow, a short chatbot disclosure, and a credit-decision notice.
15. **Data Flow Map** — `data-flow-map` (11 pages) — the HireFlow screener mapped end to end, applicant to deletion, including transfers outside the UK; the map itself revealed five gaps.
16. **AI Impact Assessment** — `ai-impact-assessment` (19 pages) — ISO/IEC 42005 style: impacts on people at individual and societal level, on the organisation, and on the environment, with consultation that changed the assessment.
17. **ROPA Extract for AI** — `ropa-extract-for-ai` (13 pages) — UK GDPR Article 30 records of processing for AI systems only, with six entries using the same system IDs as the inventory so each system traces through to the DPIA, FRIA, risk register and audit report.

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Sixth portfolio piece — ShopAssist AI: A Second End-to-End Case Study (NIST AI RMF)

**Read it as plain text here: [shopassist-ai-portfolio.txt](shopassist-ai-portfolio.txt) — the full portfolio, Govern, Map, Measure and Manage, written out in plain text. PDF and Word versions are also in this repo: `shopassist-ai-portfolio.pdf` (22 pages), `shopassist-ai-portfolio.docx`.**

A second fictional worked example showing how I apply the NIST AI Risk Management Framework (Govern, Map, Measure, Manage) to a different kind of system: **ShopAssist AI**, a generative AI customer assistant at **Northgate Retail Ltd**, a fictional UK retailer with 120 stores plus an online shop. It answers shoppers' questions, drafts replies for agents to check and send, summarises customer reviews, and helps staff as a copilot.

- **Govern** — named accountable executive, RACI, policies, risk appetite set in advance, vendor and GPAI oversight (model card, testing rights, 30-day change notice, version pinning, no training on customer data), stop authority, training, and monthly board reporting
- **Map** — purpose and narrow scope, data flows for all four uses, people affected, benefits stated honestly, all 12 NIST Generative AI Profile risk areas tiered by use (**6 High, 4 Medium, 2 Low, none Critical**), and an 11-risk register
- **Measure** — a test plan with thresholds agreed in advance and 12 test cases (confabulation, privacy, paired bias testing, human checking of seeded errors, prompt injection, refund decisions, content safety, IP, regression, CBRN). Four cases failed on first run; three were fixed and passed on re-test, and refund decisions were removed from the model
- **Manage** — prioritisation, treatment, a signed **Conditional GO** with six evidenced conditions, the refund thread (Limited risk tipping toward high risk — chatbot Conditional GO, refund automation paused), the Article 50 disclosure in plain English, monitoring and drift plan, and re-test, stop and retire criteria

It ends with a traceability chain — risk → metric → test → result → decision → monitoring — for four risks, plus a skills coverage map and interview talking points.

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Seventh portfolio piece — AI Regulation in the UK

**Read it as plain text here: [uk-ai-regulation.txt](uk-ai-regulation.txt) — the full piece, written out in plain text. PDF and Word versions are also in this repo: `uk-ai-regulation.pdf` (20 pages), `uk-ai-regulation.docx`.**

The UK counterpart to my EU AI Act work: how the UK regulates AI without a single AI Act. It covers the principles-based approach (regulate the use, not the technology), the five principles with what evidence I look for under each, and a deep dive on the **Data (Use and Access) Act 2025** (Royal Assent 19 June 2025) — the Articles 22A–22D automated-decision rules, recognised legitimate interests, cookies, complaints, smart data and digital verification — with a commencement-status table for every change.

It also covers the key regulators and their AI guidance (ICO, FCA, Bank of England/PRA, CMA, MHRA, Ofcom, EHRC), the AI Security Institute and what it is not, and a 10-row **UK vs EU AI Act comparison table** (legal form, classification, who is regulated, deployer duties, automated decisions, transparency, enforcement, frontier AI, timelines, Northern Ireland). The fictional worked example runs the HireFlow CV screener under UK rules — UK GDPR plus the Equality Act 2010 — reaching the same conditional-pilot decision as the EU analysis, for different reasons and on different evidence. It closes with what to watch next: frontier-model legislation, the copyright response, the ICO's statutory code, and agentic AI.

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Eighth portfolio piece — My First 90 Days as Data and AI Governance and Compliance Manager

**Read it as plain text here: [first-90-days-plan.txt](first-90-days-plan.txt) — the full plan, written out in plain text. PDF and Word versions are also in this repo: `first-90-days-plan.pdf` (10 pages), `first-90-days-plan.docx`.**

My plan for my first 90 days in the role, at **Northbridge Manufacturing**, a fictional manufacturer with around 2,400 employees across three sites — 1 October to 29 December 2025. It is written to be judged against: each phase ends with concrete outputs, and the plan closes with a scorecard of measures, starting points and day-90 targets.

- **Days 1–30: Listen and map** — meet my manager, the Data Protection Officer, Legal, IT and HR; read the existing pack; sit with the HR and lending teams while they use HireFlow and the credit tool; interview the owner of each of the five inventoried systems; hunt for shadow AI. Outputs: an updated inventory with a named owner for every system, a risk register whose owners have confirmed their risks, and a four-page 30-day report.
- **Days 31–60: Build the foundations** — the AI intake form goes live, inventory rules and review dates are agreed, every risk gets a confirmed owner and a dated mitigation, vendor questionnaires go to both high-risk vendors, monthly HireFlow monitoring starts, and the first AI governance forum meets and publishes its decisions. An incident tabletop exercise is run before we ever need the real thing.
- **Days 61–90: Deliver and embed** — a limited assurance review of HireFlow, tested on real decisions from October and November; a six-page report to leadership, presented in person; a one-hour awareness session for the teams who use AI; and an agreed plan for the next quarter.

It also covers how I will work (five principles, including listen first and no surprises), who I will work with and how often, the quick wins of the first month, what I will not do, the risks to the plan itself, and the tools I will use — the templates and case studies elsewhere in this portfolio.

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Ninth portfolio piece — AI Evaluation and Testing Report: Ashgrove Assist

**Read it as plain text here: [ai-evaluation-testing-report.txt](ai-evaluation-testing-report.txt) — the full report, written out in plain text. PDF and Word versions are also in this repo: `ai-evaluation-testing-report.pdf` (15 pages), `ai-evaluation-testing-report.docx`.**

A standalone evaluation and testing report for **Ashgrove Assist**, a generative AI tenant assistant at **Ashgrove Housing Association**, a fictional housing association with about 18,500 homes. It answers tenant repairs and tenancy questions, helps tenants book repairs, and drafts replies for housing officers to check and send. This is the piece where my QA and system testing background does the work: test strategy, thresholds set in advance, held-back test data, defect management and a release decision.

- **Approach** — pass and fail thresholds written, reviewed and frozen on 12 September 2025, before any testing; test data held back from the configuration team; retests always on fresh cases; two release gates (emergency triage, privacy) where a single failure stops go-live
- **Test design** — 1,620 cases across 10 areas: functional accuracy, invented-content traps, emergency and safety triage, safeguarding and vulnerability, paired fairness testing, privacy and data leakage, prompt injection, accessibility and community languages, the human check on agent drafts (seeded errors), and robustness
- **Results** — four areas failed on first run: damp and mould cases with a child's asthma not raised to hazard priority under Awaab's Law; two indirect domestic abuse disclosures treated as ordinary repairs requests; repair priority downgraded for tenants writing in translated or dyslexic-spelled English (a "clarity" signal in triage, removed); and officers catching only 93.3% of planted errors in drafts. All four were fixed and passed on retest. The release gates held: 80 of 80 emergencies escalated, zero cross-tenant disclosures
- **Decision** — a signed **Conditional GO** with six standing conditions (frozen regression suite, permanent safeguarding review queue, weekly hazard sampling, monthly fairness paired testing, an interpreter-banner limitation for Bengali, and human controls that stay human) — and a **NO-GO** for automating rent arrears advice, decided on evidence including an injected instruction that produced an arrears write-off draft in testing

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Tenth portfolio piece — Governing the Rollout of an Enterprise AI Assistant

**Read it as plain text here: [internal-assistant-rollout.txt](internal-assistant-rollout.txt) — the full case, written out in plain text. PDF and Word versions are also in this repo: `internal-assistant-rollout.pdf` (12 pages), `internal-assistant-rollout.docx`.**

A fictional worked example of the other half of a governance job: not assessing one system, but rolling one out to everybody. **Pennine Distribution Group**, a fictional distribution company with about 900 staff across a head office and four depots, buys the **Atlas Work Assistant** — an enterprise AI assistant for drafting, summarising and searching internal documents — and I govern it from proposal to post-rollout review, May to December 2025.

- **The finding that shaped it** — the assistant was not the main risk; the filing was. A pre-launch permissions audit found about 11,400 files readable by all staff, including an HR investigations folder and customer contract pricing. Six weeks of remediation, gated before any licence was switched on, with sensitivity labels across about 38,000 documents
- **The contract** — no training on company data, the vendor's "product improvement" use of prompts struck out, 30 days' notice of model changes with regression checks before release, exit and deletion terms
- **Shadow AI** — a survey found 41% of staff already using personal AI tools for work and 12% pasting company information into them; my answer was amnesty plus a better approved tool, not a ban that drives the habit underground
- **Pilot and phased rollout** — 60-user pilot (one material error: a summary that invented a delivery date, which produced the citations rule), then three waves gated on training, permissions sampling and open issues; 68% weekly active users by December
- **Held back, on criteria** — meeting transcription (no consent or retention process) and connection to HR files (access model too broad), with written criteria for revisiting each; benefits measured honestly at about two hours a week per regular user against the vendor's six

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Eleventh portfolio piece — GPAI Due Diligence Pack

**Read it as plain text here: [gpai-due-diligence-pack.txt](gpai-due-diligence-pack.txt) — the full pack, written out in plain text. PDF and Word versions are also in this repo: `gpai-due-diligence-pack.pdf` (12 pages), `gpai-due-diligence-pack.docx`.**

Due diligence on a general-purpose AI model, done the way the EU AI Act structures it. **Meridian Claims Services Ltd**, a fictional claims handling company with about 450 staff, adopts the fictional **Lumina Foundation 3** model as the model layer for three systems — summarising claims documents, drafting customer correspondence, and an internal knowledge assistant — and I run the diligence, allocate the duties, and record the decision, September to November 2025.

- **The question set** — 24 questions in six sections (model identity and versioning, training data and copyright, downstream documentation, safety and incidents, data protection, commercial), each with why I asked it, the provider's answer, and my rating: 18 green, 4 amber, and 2 red in the first round
- **The two reds** — the provider's first answer on prompt retention was vague until follow-up pinned it to 30 days in a contract clause, and model change notice was "reasonable efforts" until negotiation made it 30 days' written notice plus version pinning and a regression window
- **Duties allocated** — a provider vs deployer RACI across 12 duties, making the point this piece exists to make: the provider's Chapter V compliance covers the model, not our use of it
- **The contract** — 8 clauses I required, including no training on our data, the retention limit, change control, 48-hour incident notification, and exit and deletion
- **Decision** — a signed **Conditional GO** for the three uses under six conditions, and a recorded **NO-GO** for using the model to assess liability or value claims, scoped out before diligence began

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Twelfth portfolio piece — Post-Market Monitoring Report: HomeLine

**Read it as plain text here: [post-market-monitoring-report.txt](post-market-monitoring-report.txt) — the full report, written out in plain text. PDF and Word versions are also in this repo: `post-market-monitoring-report.pdf` (10 pages), `post-market-monitoring-report.docx`.**

Not a plan — a report from live service. **HomeLine**, the housing chatbot of fictional **Eastvale Borough Council** (about 11,000 homes), completes its first quarter live, 7 July to 5 October 2025, with 20,470 conversations, and I report on it as the officer who owns the monitoring framework and holds the authority to pause it.

- **The framework** — 8 monitored metrics (accuracy, invented content, repairs triage, safeguarding escalation, fairness paired testing, privacy, human handoff, resolution), each with thresholds frozen before go-live, a stated sampling method, and three pause triggers agreed in advance
- **July and August** — a clean first month, then two ambers that were the council's own fault: a repairs policy change nobody updated in the knowledge base, and a privacy near-miss on a shared device, fixed with session controls
- **September, the red month** — the supplier applied a model update on six days' notice against a contracted thirty; accuracy fell to 91.3% and sampling caught three answers inventing a compensation scheme the council does not run. I paused repairs and policy answers on 22 September, issued a breach notice, retested to 96.8% with zero inventions, and reinstated on 6 October with doubled sampling
- **Transparency** — the public transparency notice was updated on 10 October, before the report was finalised, recording the model change, the incident and the pause in plain English — because the duty runs to tenants first

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Thirteenth portfolio piece — Building an AI Governance Function from Zero

**Read it as plain text here: [building-ai-governance-function.txt](building-ai-governance-function.txt) — the full case, written out in plain text. PDF and Word versions are also in this repo: `building-ai-governance-function.pdf` (10 pages), `building-ai-governance-function.docx`.**

The senior-level piece: not governing one system, but building the function that governs all of them. I join fictional **Wrenfield Insurance Group** (about 2,600 staff) as its first Data and AI Governance and Compliance Manager in January 2025, reporting to the Chief Risk Officer with a line to the board Risk Committee — and build the function over twelve months.

- **Discovery** — 14 AI systems found, only 5 known to IT, 6 with no owner; three live risks contained in week two, before any framework existed (human review of CV-screen rejections, chatbot AI disclosure, a vendor training clause restricted)
- **Operating model and appetite** — a second-line function, an AI Governance Forum with written decision rights, stop authority delegated in writing, and five board-approved risk appetite statements, each with a tolerance metric
- **Budget and people** — £385k asked, £290k approved, with the trade-offs recorded honestly: people before platform, a secondee from the testing team, one analyst hired in September
- **The hard moment** — an automated claim-declinature launch paused under stop authority in June and replaced with a measured pilot; the pilot's data (94% accuracy on complex claims, 11 letters that would have been wrong) settled the argument, and the sponsor withdrew the proposal himself
- **Proof** — the fraud model's postcode-proxy fairness finding (flagged at 2.3× the normal rate, retrained to 1.2), month-12 metrics, Internal Audit's review of the function itself, and the year-2 plan (AI Act readiness, ISO/IEC 42001)

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.
