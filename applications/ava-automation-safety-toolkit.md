# Ava Protocol Grant Proposal

- **Project Name:** Ava Automation Safety Toolkit

- **Team Name:** Endra Setiya

- **Payment Address:** 0xdA46308aeB4eE502C4eE4A1EE6F34Cb2b0e112b1 (USDC)

- **Level:** 1

## Project Overview

### Overview

Ava Automation Safety Toolkit — guardrails for scheduled onchain actions: trigger checks, spend caps, a failed-execution recovery log, and a plain-language audit trail.

Scheduled automation is powerful but a misconfigured trigger, an uncapped amount, or a silent failed execution can cost users funds or leave a workflow stuck with no record of what happened. This project builds a small, open-source TypeScript library that sits in front of Ava Protocol automation workflows and validates every planned action before it runs, then records the outcome in a structured, human-readable log.

The toolkit integrates with Ava Protocol / Turing Network automation concepts: before a scheduled task executes, the guard evaluates trigger conditions, amount caps, recipient allowlists and expiry; after execution it appends success/failure entries with reason codes so developers and users can audit, retry safely, or stop a workflow.

I am interested in building this because automation safety tooling is the missing layer between "set and forget" scheduling and responsible onchain operations, and it is reusable by every dApp that schedules actions.

### Project Details

Core components:

- **Trigger guardrails:** declarative rules (time window, price/condition bounds, max executions, cooldown) evaluated before an action is allowed to run; every rejection returns a machine-readable reason code.
- **Spend caps:** per-action, per-day and per-recipient caps in token units, with allowlist/denylist checks for recipient addresses.
- **Failed-execution recovery log:** append-only structured log (JSON) of planned, executed, rejected and failed actions, with retry guidance fields (safe-to-retry flag, suggested backoff, idempotency key) so a failed run never double-executes.
- **Audit trail:** exportable plain-language summary of the log (Markdown/JSON) that a non-technical user can read.

Technology stack: TypeScript (strict), Node.js 20+, zero runtime dependencies for the core library, Vitest for unit/integration tests, Apache 2.0 license, Dockerfile for the demo.

What this project is **not**: it does not custody funds, does not sign or submit transactions itself, does not provide financial advice, and does not replace Ava Protocol's own execution layer — it validates and records around it.

### Ecosystem Fit

- **Fit:** developer tooling for Ava Protocol / Turing Network automation users; any dApp scheduling recurring or conditional onchain actions can wrap its workflow with these guardrails.
- **Target audience:** dApp and wallet developers building scheduled automation, and power users running recurring actions who want caps and an audit trail.
- **Need met:** prevents the common automation failure modes — over-spending, wrong recipient, runaway repetition, silent failure, double execution on retry — with a small library instead of bespoke checks in every app.
- **Similar projects:** generic transaction-simulation and wallet-safety tools exist in other ecosystems, but they check single transactions at signing time; this toolkit is specific to *scheduled* automation (trigger rules, execution budgets, recovery log) and is designed around Ava Protocol workflows.

## Team

### Team members

- Endra Setiya (individual applicant, developer)

### Contact

- **Contact Name:** Endra Setiya

- **Contact Email:** endrasetiyadu09@gmail.com

- **Website:**

### Legal Structure

- **Registered Address:** N/A (individual applicant)

- **Registered Legal Entity:** N/A (individual applicant)

### Team's experience

Independent developer building open-source Web3 tooling and safety utilities, including public repositories under the GitHub account below (deadline-tracking and budget-guard tooling for onchain programs, with automated tests). This is my first Ava Protocol grant application.

### Team Code Repos

- https://github.com/Jo1192
- https://github.com/Jo1192/deadline-radar
- https://github.com/Jo1192/kite-serv-budget-guard

GitHub account of the team member:

- https://github.com/Jo1192

### Team LinkedIn Profiles (if available)

- N/A

## Development Status

Design stage: the data model, guard-rule set and log format are specified; no grant-funded code has been written yet. Prior related work is the public budget-guard and deadline tooling linked above.

## Development Roadmap

### Overview

- **Total Estimated Duration:** 3 months
- **Full-Time Equivalent (FTE):** 1 FTE
- **Total Costs:** 8,000 USD

### Milestone 1 — Core guardrail library and tests

- **Estimated duration:** 1 month
- **FTE:** 1
- **Costs:** 3,000 USD

| Number | Deliverable | Specification |
| --- | --- | --- |
| 0a. | License | Apache 2.0 |
| 0b. | Documentation | Inline documentation plus a README tutorial showing how to define guard rules and evaluate a planned action. |
| 0c. | Testing Guide | Unit tests cover every guard rule, spend-cap accounting and reason codes; guide describes how to run them. |
| 0d. | Docker | Dockerfile that runs the test suite and a small CLI demo. |
| 1. | Guard engine | TypeScript library: time window, max executions, cooldown, per-action/per-day spend caps, recipient allowlist/denylist, with reason codes. |
| 2. | Recovery log | Append-only JSON execution log with idempotency keys, safe-to-retry flags and duplicate-execution protection. |

### Milestone 2 — Ava Protocol integration demo

- **Estimated duration:** 1 month
- **FTE:** 1
- **Costs:** 3,000 USD

| Number | Deliverable | Specification |
| --- | --- | --- |
| 0a. | License | Apache 2.0 |
| 0b. | Documentation | Integration guide: wrapping an Ava Protocol scheduled workflow with the guard engine, with example configurations. |
| 0c. | Testing Guide | Integration tests with mocked workflow executions (allowed, rejected, failed, retried) plus run instructions. |
| 0d. | Docker | Dockerfile that runs the demo end to end. |
| 1. | Demo workflow | Runnable demo scheduling a recurring action through the guardrails, showing an allowed run, a cap rejection, and a failed execution recorded with retry guidance. |
| 2. | Audit export | Plain-language Markdown/JSON audit-trail export generated from the recovery log. |

### Milestone 3 — Documentation, hardening and article

- **Estimated duration:** 1 month
- **FTE:** 1
- **Costs:** 2,000 USD

| Number | Deliverable | Specification |
| --- | --- | --- |
| 0a. | License | Apache 2.0 |
| 0b. | Documentation | Full API reference, configuration cookbook and troubleshooting guide. |
| 0c. | Testing Guide | Expanded edge-case tests (boundary amounts, clock skew, log replay) with coverage report. |
| 0d. | Docker | Final Dockerfile verified from a clean checkout. |
| 0e. | Article | Published article explaining automation failure modes and how the toolkit prevents them, with demo walkthrough. |
| 1. | Release | Tagged v1.0.0 release of the library and demo, changelog included. |

## Future Plans

Short term: maintain the library, respond to issues, and add guard rules requested by Ava Protocol builders. Long term: keep the toolkit as maintained open-source infrastructure for scheduled automation safety, with versioned releases and compatibility updates for Ava Protocol changes.

## Additional Information

**How did you hear about the Grants Program?** GitHub — AvaProtocol/Grants-Program repository.

No other team has contributed financially to this project. No previous Ava Protocol / OAK grant applications.
