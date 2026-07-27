# GitHub Workflow

## Purpose

GitHub is the evidence layer for the AI Engineer Operating System.

It stores:

- Second Brain source code
- tests and evaluation code
- implementation history
- pull requests
- ADRs
- architecture docs
- issue references where useful

## Repository Responsibilities

The repository should eventually contain:

- `README.md` with project mission and local setup
- `docs/handbook/` for durable learning and operating docs
- `docs/adr/` or `docs/handbook/04-decisions/adr/` for architecture decisions
- application source code
- tests
- evaluation datasets and harnesses
- demo scripts

## Pull Request Expectations

Each meaningful change should explain:

- what changed
- why it changed
- how it was tested
- what capability it supports
- which Linear issue it closes or advances
- whether handbook or ADR updates were needed

## Commit And PR Hygiene

- Keep changes scoped to one capability or feature when possible.
- Link code changes back to capability evidence.
- Prefer small, reviewable increments.
- Avoid silent architecture decisions in code only.
- Add ADRs for decisions likely to be questioned later.

