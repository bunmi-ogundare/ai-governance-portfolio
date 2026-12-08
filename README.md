# AI Governance Portfolio — HireFlow AI

**Read it as plain text here: [hireflow-ai-portfolio.txt](01-hireflow-ai-nist-rmf-case/hireflow-ai-portfolio.txt) — the full portfolio, Govern, Map, Measure and Manage, written out in plain text. The PDF version is also in this repo.**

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

Start with the plain-text version: `01-hireflow-ai-nist-rmf-case/hireflow-ai-portfolio.txt` — the full 19-page portfolio, written out in plain text so you can read it straight through on GitHub.

The PDF version is also here: `01-hireflow-ai-nist-rmf-case/ai-governance-nist-rmf-portfolio-hireflow.pdf` (19 pages).

It ends with a traceability chain — risk → metric → test → result → decision → monitoring — for three risks, plus a skills coverage map and interview talking points.

## Repository structure

Files are organised by portfolio piece, in numbered folders:

- `01-hireflow-ai-nist-rmf-case/` — HireFlow AI: the full NIST AI RMF case study
- `02-shopassist-risk-tiering/` — ShopAssist AI: risk tiering and the 12 generative AI risk areas
- `03-eu-ai-act-four-scenarios/` — Applying the EU AI Act: four real-life scenarios
- `04-governance-templates/` — AI governance templates (20 documents, each in .docx, .pdf and .txt)
- `05-uk-ai-regulation/` — AI regulation in the UK
- `06-first-90-days-plan/` — My first 90 days as Data and AI Governance and Compliance Manager
- `07-ai-evaluation-testing-report/` — AI evaluation and testing report: Ashgrove Assist
- `08-internal-assistant-rollout/` — Governing the rollout of an enterprise AI assistant
- `09-gpai-due-diligence-pack/` — GPAI due diligence pack
- `10-post-market-monitoring-report/` — Post-market monitoring report: HomeLine
- `11-building-ai-governance-function/` — Building an AI governance function from zero

## My background

I am a Data and AI Governance and Compliance Manager, with a background in QA and system testing. That grounding is what this fictional portfolio builds on.

## Second portfolio piece — Risk Tiering: The 12 Generative AI Risk Areas

**Read it as plain text here: [risk-tiering-12-areas.txt](02-shopassist-risk-tiering/risk-tiering-12-areas.txt) — the full risk tiering document, written out in plain text. The PDF version is also in this repo: `02-shopassist-risk-tiering/ai-governance-risk-tiering-12-areas.pdf`.**

A second fictional worked example, using one real-world scenario throughout: **ShopAssist AI**, a generative AI shopping assistant at a fictional UK online retailer, Northgate Retail. It answers customer questions, recommends products, explains returns and delivery, and drafts replies for staff.

It tiers all **12 generative AI risk areas in the NIST Generative AI Profile (NIST AI 600-1)** — CBRN, confabulation, dangerous or violent recommendations, data privacy, environmental impact, human-AI configuration, information integrity, information security, intellectual property, obscenity and toxicity, over-reliance, and the value chain — by combining **severity** and **likelihood** into a tier: Critical, High, Medium or Low.

It then maps each area to controls — policy, human oversight, testing, monitoring, vendor management and incident handling — and gives a proportionate response for each tier.

**Headline result: 6 High, 4 Medium, 2 Low, and none Critical.** The six High risks are confabulation, data privacy, information integrity, information security, intellectual property, and over-reliance.

## Third portfolio piece — Applying the EU AI Act: Four Real-Life Scenarios
**Read it as plain text here: [eu-ai-act-four-scenarios.txt](03-eu-ai-act-four-scenarios/eu-ai-act-four-scenarios.txt) — the full EU AI Act scenarios document, written out in plain text. The PDF version is also in this repo: `03-eu-ai-act-four-scenarios/applying-the-eu-ai-act-four-scenarios.pdf` (22 pages).**
Four fictional worked examples applying the EU AI Act in practice: (1) a high-risk CV-screening tool; (2) a transparency case for a recruitment chatbot; (3) a GPAI model evaluation; and (4) a post-market monitoring scenario. Each scenario covers classification, obligations, evidence and sign-off.

## Fourth portfolio piece — AI Governance Templates: Intake Form, Inventory Record, Initial Risk Assessment
**Read them as plain text here: [ai-intake-form.txt](04-governance-templates/ai-intake-form.txt), [ai-inventory-record.txt](04-governance-templates/ai-inventory-record.txt), and [initial-risk-assessment.txt](04-governance-templates/initial-risk-assessment.txt) — the three templates that matter most at the start of any AI project. PDF and Word versions are also in this repo: `04-governance-templates/ai-intake-form.pdf`, `04-governance-templates/ai-inventory-record.pdf`, `04-governance-templates/initial-risk-assessment.pdf`, `04-governance-templates/ai-intake-form.docx`, `04-governance-templates/ai-inventory-record.docx`, and `04-governance-templates/initial-risk-assessment.docx`.**
Three professional, ready-to-use governance documents: an AI Intake Form (for a full system review), an AI Inventory Record (for a quick inventory entry), and an Initial Risk Assessment (for a full risk assessment).

## Fifth portfolio piece — AI Governance Templates: 17 More Documents
**Read them as plain text here: [dpia-data-protection-impact-assessment.txt](04-governance-templates/dpia-data-protection-impact-assessment.txt), [fria-fundamental-rights-impact-assessment.txt](04-governance-templates/fria-fundamental-rights-impact-assessment.txt), [vendor-ai-due-diligence-questionnaire.txt](04-governance-templates/vendor-ai-due-diligence-questionnaire.txt), [ai-policy-acceptable-use.txt](04-governance-templates/ai-policy-acceptable-use.txt), [ai-governance-framework-operating-model.txt](04-governance-templates/ai-governance-framework-operating-model.txt), [data-governance-policy.txt](04-governance-templates/data-governance-policy.txt), [ai-contract-checklist.txt](04-governance-templates/ai-contract-checklist.txt), [post-market-monitoring-plan.txt](04-governance-templates/post-market-monitoring-plan.txt), [ai-incident-response-plan.txt](04-governance-templates/ai-incident-response-plan.txt), [human-oversight-procedure.txt](04-governance-templates/human-oversight-procedure.txt), [eu-ai-act-articles-9-15-checklist.txt](04-governance-templates/eu-ai-act-articles-9-15-checklist.txt), [ai-risk-register.txt](04-governance-templates/ai-risk-register.txt), [ai-audit-assurance-report.txt](04-governance-templates/ai-audit-assurance-report.txt), [ai-transparency-notice.txt](04-governance-templates/ai-transparency-notice.txt), [data-flow-map.txt](04-governance-templates/data-flow-map.txt), [ai-impact-assessment.txt](04-governance-templates/ai-impact-assessment.txt), and [ropa-extract-for-ai.txt](04-governance-templates/ropa-extract-for-ai.txt) — every template in plain text, with PDF and Word versions also in this repo.**

Seventeen professional, ready-to-use governance documents that build on the three templates in the Fourth portfolio piece: DPIA, FRIA, vendor due diligence, acceptable use, governance framework and operating model, data governance, contract checklist, post-market monitoring, incident response, human oversight, EU AI Act Articles 9–15 checklist, risk register, audit and assurance, transparency notice, data flow map, impact assessment, and RoPA extract.

1. `04-governance-templates/dpia-data-protection-impact-assessment` (14 pages)
2. `04-governance-templates/fria-fundamental-rights-impact-assessment` (19 pages)
3. `04-governance-templates/vendor-ai-due-diligence-questionnaire` (13 pages)
4. `04-governance-templates/ai-policy-acceptable-use` (9 pages)
5. `04-governance-templates/ai-governance-framework-operating-model` (11 pages)
6. `04-governance-templates/data-governance-policy` (10 pages)
7. `04-governance-templates/ai-contract-checklist` (15 pages)
8. `04-governance-templates/post-market-monitoring-plan` (9 pages)
9. `04-governance-templates/ai-incident-response-plan` (14 pages)
10. `04-governance-templates/human-oversight-procedure` (11 pages)
11. `04-governance-templates/eu-ai-act-articles-9-15-checklist` (16 pages)
12. `04-governance-templates/ai-risk-register` (14 pages)
13. `04-governance-templates/ai-audit-assurance-report` (10 pages)
14. `04-governance-templates/ai-transparency-notice` (8 pages)
15. `04-governance-templates/data-flow-map` (11 pages)
16. `04-governance-templates/ai-impact-assessment` (19 pages)
17. `04-governance-templates/ropa-extract-for-ai` (13 pages)

## Sixth portfolio piece — ShopAssist AI: A Full Case Study of a Retail AI System

**Read it as plain text here: [shopassist-ai-portfolio.txt](02-shopassist-risk-tiering/shopassist-ai-portfolio.txt) — the full case study, written out in plain text. The PDF version is also in this repo: `02-shopassist-risk-tiering/shopassist-ai-portfolio.pdf` (22 pages). The Word version is also in this repo: `02-shopassist-risk-tiering/shopassist-ai-portfolio.docx`.**

A second fictional worked example, using one real-world scenario throughout: **ShopAssist AI**, a generative AI shopping assistant at a fictional UK online retailer, Northgate Retail. It covers all **12 generative AI risk areas in the NIST Generative AI Profile (NIST AI 600-1)** — CBRN, confabulation, dangerous or violent recommendations, data privacy, environmental impact, human-AI configuration, information integrity, information security, intellectual property, obscenity and toxicity, over-reliance, and the value chain.

**Headline result: 6 High, 4 Medium, 2 Low, and none Critical.** The six High risks are confabulation, data privacy, information integrity, information security, intellectual property, and over-reliance.

## Seventh portfolio piece — AI Regulation in the UK: A Briefing

**Read it as plain text here: [uk-ai-regulation.txt](05-uk-ai-regulation/uk-ai-regulation.txt) — the full UK regulation briefing, written out in plain text. The PDF version is also in this repo: `05-uk-ai-regulation/uk-ai-regulation.pdf` (20 pages). The Word version is also in this repo: `05-uk-ai-regulation/uk-ai-regulation.docx`.**

The UK counterpart to the EU AI Act piece: a briefing on how the UK regulates AI, covering the sectoral approach, the AI Safety Institute, and what it means for a governance team.

## Eighth portfolio piece — My First 90 Days as a Data and AI Governance and Compliance Manager

**Read it as plain text here: [first-90-days-plan.txt](06-first-90-days-plan/first-90-days-plan.txt) — the full 90-day plan, written out in plain text. The PDF version is also in this repo: `06-first-90-days-plan/first-90-days-plan.pdf` (10 pages). The Word version is also in this repo: `06-first-90-days-plan/first-90-days-plan.docx`.**

My plan for my first 90 days in the role, covering what I would do in the first 30, 60 and 90 days, and what success would look like.

## Ninth portfolio piece — AI Evaluation and Testing Report

**Read it as plain text here: [ai-evaluation-testing-report.txt](07-ai-evaluation-testing-report/ai-evaluation-testing-report.txt) — the full evaluation and testing report, written out in plain text. The PDF version is also in this repo: `07-ai-evaluation-testing-report/ai-evaluation-testing-report.pdf` (15 pages). The Word version is also in this repo: `07-ai-evaluation-testing-report/ai-evaluation-testing-report.docx`.**

A standalone evaluation and testing report for a fictional AI system, **Ashgrove Assist**, covering accuracy, fairness, robustness, safety, explainability and human factors.

## Tenth portfolio piece — Governing the Rollout of an Enterprise AI Assistant

**Read it as plain text here: [internal-assistant-rollout.txt](08-internal-assistant-rollout/internal-assistant-rollout.txt) — the full rollout document, written out in plain text. The PDF version is also in this repo: `08-internal-assistant-rollout/internal-assistant-rollout.pdf` (12 pages). The Word version is also in this repo: `08-internal-assistant-rollout/internal-assistant-rollout.docx`.**

A fictional worked example on how to govern the rollout of an enterprise AI assistant, covering the business case, the risk assessment, the pilot, and the full rollout.

## Eleventh portfolio piece — GPAI Due Diligence Pack

**Read it as plain text here: [gpai-due-diligence-pack.txt](09-gpai-due-diligence-pack/gpai-due-diligence-pack.txt) — the full due diligence pack, written out in plain text. The PDF version is also in this repo: `09-gpai-due-diligence-pack/gpai-due-diligence-pack.pdf` (12 pages). The Word version is also in this repo: `09-gpai-due-diligence-pack/gpai-due-diligence-pack.docx`.**

Due diligence for a general-purpose AI model, covering the model card, the data, the testing, the risks, and the controls.

## Twelfth portfolio piece — Post-Market Monitoring Report

**Read it as plain text here: [post-market-monitoring-report.txt](10-post-market-monitoring-report/post-market-monitoring-report.txt) — the full post-market monitoring report, written out in plain text. The PDF version is also in this repo: `10-post-market-monitoring-report/post-market-monitoring-report.pdf` (10 pages). The Word version is also in this repo: `10-post-market-monitoring-report/post-market-monitoring-report.docx`.**

Not a plan, but a report: what happened in the first quarter after an AI system went live, what went wrong, and what changed as a result.

## Thirteenth portfolio piece — Building an AI Governance Function from Zero

**Read it as plain text here: [building-ai-governance-function.txt](11-building-ai-governance-function/building-ai-governance-function.txt) — the full governance function document, written out in plain text. The PDF version is also in this repo: `11-building-ai-governance-function/building-ai-governance-function.pdf` (10 pages). The Word version is also in this repo: `11-building-ai-governance-function/building-ai-governance-function.docx`.**

The senior-level piece: how to build an AI governance function from zero, covering the team, the processes, the tools, and the reporting.
