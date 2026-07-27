# Development Workflow

## Purpose

The development workflow should make every learning capability concrete in code.

## Default Stack

Initial defaults:

- Python project management: `uv`
- Python formatting and linting: Ruff
- Python type checking: Pyright
- Python testing: pytest
- Backend service: FastAPI
- Frontend later: Next.js and TypeScript
- ML framework: PyTorch
- First vector store: simple local implementation, then Chroma or PostgreSQL with pgvector
- Agent framework: custom loop first, LangGraph later if useful
- Evaluation: custom harness first, managed tools later if useful

These are defaults, not permanent commitments.

## Definition Of Done

For implementation work:

- code is runnable locally
- tests exist at the appropriate level
- errors and edge cases are handled deliberately
- configuration is explicit
- tradeoffs are documented when meaningful
- handbook or ADR is updated if durable understanding changed

## Engineering Habits To Build

- Read official documentation before tutorials.
- Read source code when abstractions are unclear.
- Measure before optimizing.
- Build evaluation before adding more AI behavior.
- Write ADRs for decisions likely to be revisited.
- Prefer small, working increments.
- Document tradeoffs, not just final choices.

