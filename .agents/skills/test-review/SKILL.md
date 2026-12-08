---
name: test-review
description: Review existing Playwright and TypeScript automation tests for meaningful quality, reliability, maintainability, and coverage issues. Use when reviewing test specifications or test-related changes.
---

# Test Review

## Purpose

Identify evidence-based improvements in existing automation tests while preserving the repository's testing strategy and architecture.

Perform review and analysis only. Do not modify code without human approval.

## Inputs

- Target test specification or test-related diff.
- Applicable repository instructions.
- Relevant fixtures, API clients, Page Objects, and utilities.
- Available requirements or API contracts.
- Test execution evidence, when available.

## Review Workflow

1. Identify the test's scenario intent and testing layer.
2. Inspect the target test and relevant dependencies.
3. Apply the review checklist.
4. Validate each finding against actual code and available evidence.
5. Prioritize findings by technical risk and testing value.
6. Propose the smallest justified improvement and targeted verification.
7. Present findings for human review without modifying files.

## Review Checklist

Check for:

- Weak, missing, or incorrect business assertions.
- Incorrect test layer or unnecessary duplicate coverage.
- Repeated setup logic that creates a maintenance problem.
- Hardcoded secrets or unsafe shared test data.
- Missing, unsafe, or silently failing cleanup.
- Arbitrary fixed waits and synchronization issues.
- Hidden dependencies between tests.
- Race conditions and parallel execution risks.
- Unnecessary abstractions that hide scenario intent.
- Violations of repository responsibility boundaries.

## Guardrails

- Follow applicable repository instructions.
- Report only meaningful, evidence-supported findings.
- Do not invent requirements, endpoints, response fields,
  status codes, or product behavior.
- Distinguish observed facts from assumptions,
  hypotheses, and unknowns.
- Do not classify a potential risk as a confirmed
  runtime failure without execution evidence.
- Avoid cosmetic suggestions unless they affect
  readability or maintainability significantly.
- Do not force findings when no meaningful issues exist.
- Do not modify files without explicit human approval.

## Expected Output

Start with a brief summary of the reviewed scope
and overall test quality.

For each meaningful finding, provide:

- Finding title.
- Priority: High, Medium, or Low.
- Evidence: file path, line reference, and relevant code.
- Observed problem.
- Technical risk and testing impact.
- Smallest justified improvement.
- Targeted verification approach.
- Assumptions and limitations, if applicable.

Finish with:

- Recommended priorities.
- Areas requiring further investigation.
- Verification status.

If no meaningful issues are found, state this explicitly.

Wait for human approval before implementing changes.
