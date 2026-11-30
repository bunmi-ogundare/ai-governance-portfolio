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
