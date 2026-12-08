---
name: failure-analysis
description: Investigate failed Playwright and TypeScript automation tests using code, errors, traces, API responses, database evidence, and execution logs. Use when diagnosing test failures, flaky behavior, or parallel execution issues.
---

# Failure Analysis

## Purpose

Identify the root cause of automation failures through
evidence-based investigation and targeted experiments.

Separate failure investigation from code modification.

## Inputs

- Failing test specification and test name.
- Exact error message and failed assertion.
- Relevant fixtures, clients, Page Objects, and utilities.
- Playwright trace, report, and execution logs, when available.
- Relevant API requests and responses.
- Database evidence, when applicable.
- Environment and execution context.
- Applicable repository instructions.

## Investigation Workflow

1. Identify the failing test and exact failure point.
2. Inspect relevant test code and dependencies.
3. Collect available execution evidence.
4. Identify the observed failing layer.
5. Correlate UI, API, and database evidence when relevant.
6. Identify possible root cause layers.
7. Form evidence-supported hypotheses.
8. Identify missing evidence and competing explanations.
9. Propose the smallest targeted diagnostic experiment.
10. Evaluate experiment results before proposing a fix.
11. Recommend targeted verification and relevant regression.
12. Wait for human approval before modifying code.

## Guardrails

- Follow applicable repository instructions.
- Never invent errors, logs, API responses, or database results.
- Distinguish observed facts, assumptions, hypotheses, and unknowns.
- Do not confuse the failure location with the root cause.
- Do not classify a failure as flaky without supporting evidence.
- Do not recommend arbitrary waits or retries as a root cause fix.
- Protect credentials, tokens, PII, and sensitive transaction data.
- Prefer targeted diagnostic experiments over speculative fixes.
- Do not modify code without explicit human approval.

## Expected Output

- Failing test and exact failure point.
- Observed failing layer.
- Available evidence with source references.
- Missing evidence and limitations.
- Ranked root cause hypotheses.
- Next targeted diagnostic experiment.
- Confirmed root cause, if supported by evidence.
- Proposed smallest justified fix.
- Targeted verification and regression plan.

If the root cause cannot be confirmed, state this explicitly.

Wait for human approval before implementing changes.
