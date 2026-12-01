# AI Governance Portfolio — HireFlow AI

**Read it as plain text here: [hireflow-ai-portfolio.txt](hireflow-ai-portfolio.txt) — the full portfolio, Govern, Map, Measure and Manage, written out in plain text. The PDF version is also in this repo.**

**By Bunmi Ogundare, QA and System Test Engineer moving into AI governance and compliance**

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

I am a QA and System Test Engineer. This portfolio shows how I transfer that testing mindset — test strategy, edge cases, traceability and release gates — into AI governance: evaluation plans, risk assessments and obligation-to-control work.

## Second portfolio piece — Risk Tiering: The 12 Generative AI Risk Areas

**Read it as plain text here: [risk-tiering-12-areas.txt](risk-tiering-12-areas.txt) — the full risk tiering portfolio, written out in plain text. The PDF version is also in this repo: `ai-governance-risk-tiering-12-areas.pdf` (20 pages).**

A second fictional worked example, using one real-world scenario throughout: **ShopAssist AI**, a generative AI customer assistant at **Northgate Retail Ltd**, a fictional UK retailer with 120 stores plus an online shop. It answers shoppers' questions, drafts replies for agents to check and send, summarises customer reviews, and helps staff as a copilot.

It tiers all **12 generative AI risk areas in the NIST Generative AI Profile (NIST AI 600-1)** — CBRN, confabulation, dangerous / violent / hateful content, data privacy, environmental impacts, harmful bias and homogenisation, human-AI configuration, information integrity, information security, intellectual property, obscene / degrading / abusive content, and value chain and component integration — each with what it is, how it shows up in ShopAssist AI, a concrete example, likelihood and impact, its tier and why, controls, residual tier, and testing and monitoring.

**Headline result: 6 High, 4 Medium, 2 Low, and none Critical.** The six High risks are confabulation, data privacy, harmful bias, human-AI configuration, information integrity, and information security. The system is Limited risk under the EU AI Act (Article 50 transparency duties), but High internally for the customer-facing uses — so the decision is a **conditional GO**, with six evidenced conditions, release-gate tests, monitoring and stop rules.

**This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.

## Third portfolio piece — Applying the EU AI Act: Four Real-Life Scenarios
**Read it as plain text here: [eu-ai-act-four-scenarios.txt](eu-ai-act-four-scenarios.txt) — the full four-scenario portfolio, written out in plain text. The PDF version is also in this repo: `applying-the-eu-ai-act-four-scenarios.pdf` (22 pages).**
Four fictional worked examples applying the EU AI Act in practice: (1) a CV screener used for EU hiring — high risk, Annex III employment, Conditional GO; (2) a retail chatbot that starts deciding refunds — limited risk tipping toward high risk, Article 50 and GPAI duties, chatbot Conditional GO with refund automation paused; (3) workplace emotion-inference cameras and a tenant "trust score" — Article 5 prohibited practices, documented NO-GO; (4) a credit/affordability AI — high risk, Annex III essential services, Conditional GO. Each scenario covers classification, provider vs deployer roles, Articles 9–15 duties, controls and evidence, the decision, and an interview-ready takeaway. **This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.


## Fourth portfolio piece — AI Governance Templates: Intake Form, Inventory Record, Initial Risk Assessment
**Read them as plain text here: [ai-intake-form.txt](ai-intake-form.txt), [ai-inventory-record.txt](ai-inventory-record.txt), [initial-risk-assessment.txt](initial-risk-assessment.txt) — the full templates, written out in plain text. PDF versions are also in this repo: `ai-intake-form.pdf`, `ai-inventory-record.pdf`, `initial-risk-assessment.pdf`.**
Three professional, company-ready AI governance documents I built for use in any organisation: (1) an AI Use Case Intake Form — to propose, classify and triage a new AI use before it is built; (2) an AI Inventory Record — a register of every AI system, its owner, data, risk tier and review date; (3) an Initial Risk Assessment — a first assessment of harms, likelihood and impact, controls and a go / conditional go / no-go decision. Each document includes a blank template plus a completed fictional worked example (HireFlow CV screener and ShopAssist chatbot). **This is portfolio work, not work done for a real employer.** All companies, people, figures and results are fictional. It is not legal advice.
