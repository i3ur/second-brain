# Learning Philosophy

## Core Principle

This is an apprenticeship, not a course list.

The learner should become the kind of engineer who can continuously learn AI as the field changes. The plan therefore separates stable capabilities from replaceable tools and short-lived experiments.

## Learning Mix

Use a rough allocation:

- 20% focused learning: books, papers, documentation, lectures, source reading.
- 70% building: code, tests, systems, evaluations, integrations.
- 10% reflection: notes, ADRs, reviews, postmortems, roadmap updates.

This ratio is a guide, not a quota.

## First Principles Before Frameworks

Build each important AI engineering pattern manually once before adopting a framework.

Examples:

- Build a simple RAG pipeline before using LangChain or LlamaIndex.
- Build an agent loop before using LangGraph.
- Build a small evaluation harness before using hosted evaluation tools.
- Serve a model or model-backed API directly before adopting heavier inference infrastructure.

Frameworks are productivity tools. They should not hide the mechanism before the mechanism is understood.

## Competency-Based Progression

Do not advance because a week ended. Advance when the capability is demonstrated.

A competency is considered real only when the learner can:

- explain the concept in plain language
- implement a working version
- test or evaluate it
- debug common failures
- describe tradeoffs and alternatives
- connect it to the Second Brain project

## Evidence Requirement

Every major capability must leave evidence in at least one form:

- production-quality code
- tests
- evaluation results
- design document
- ADR
- paper summary with implementation notes
- demo script
- postmortem

## Adaptive Roadmap

The roadmap adapts by separating three layers.

### Layer 1: Stable Fundamentals

These should rarely change:

- Python
- SQL and data modeling
- Git
- HTTP and APIs
- embeddings
- transformers
- retrieval
- evaluation
- software architecture
- observability

### Layer 2: Replaceable Best Practices

These change every 6-18 months:

- agent frameworks
- vector databases
- inference servers
- model providers
- embedding models
- observability products
- deployment patterns

The handbook should record current defaults, but capabilities should not depend on a single vendor or library.

### Layer 3: Experiments

These change monthly:

- new papers
- new models
- new prompting techniques
- MCP ecosystem changes
- emerging tools

Experiments enter through monthly reviews and become roadmap changes only after they affect capability, cost, reliability, or project direction.

## Knowledge Debt

Knowledge debt is a known gap that is not blocking current work but will compound if ignored.

Examples:

- async Python remains fuzzy
- attention math is hand-wavy
- vector index tradeoffs are unclear
- evaluation metrics are being copied without understanding
- GPU memory behavior is unclear

Track knowledge debt explicitly in Linear and review it monthly.

