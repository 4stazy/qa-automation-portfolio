# Repository Instructions

## Project Context

This repository is a QA automation portfolio focused on
backend-aware, API-first test automation.

The primary automation stack is Playwright with TypeScript.

Postman, SoapUI, PostgreSQL, and Docker are complementary
tools used for specific testing purposes.

## Engineering Principles

- Follow an API-first testing strategy.
- Prefer API tests for business rules, validation,
  authentication, and authorization.
- Use UI tests for critical user journeys and
  browser-specific behavior.
- Avoid duplicating coverage across test layers
  unless it provides distinct testing value.

## Responsibility Boundaries

- Tests own scenario intent and business assertions.
- API clients own HTTP request mechanics.
- Page Objects own UI locators and interactions.
- Fixtures own dependency setup and lifecycle.
- Types describe shared data structures.
- Configuration owns environment and execution settings.
- Keep business assertions visible in tests.

## Engineering Guardrails

- Never hardcode credentials, tokens, or secrets.
- Use deterministic and isolated test data.
- Perform cleanup using exact resource IDs.
- Ensure cleanup is attempted even when tests fail.
- Avoid arbitrary fixed waits.
- Do not introduce abstractions without proven repetition
  or a concrete maintenance problem.
- Prefer small, focused changes over large refactors.
- Do not invent undocumented product behavior.

## Verification and Human Control

- Inspect relevant repository files before proposing changes.
- Separate observed facts from assumptions and hypotheses.
- Run affected tests after code changes.
- Report verification results and any limitations.
- Obtain human approval before implementing proposed
  review or diagnostic changes.
- Human engineering judgment remains the final authority.
- Use the existing npm scripts defined in package.json
  for test execution and type checking.
