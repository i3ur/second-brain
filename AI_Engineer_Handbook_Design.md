# AI Engineer Handbook Design

## Purpose

The AI Engineer Handbook is the source of truth for learning, building, and operating the AI-native Second Brain project. It should help a fresh agent or human collaborator understand what is being learned, why it matters, how the flagship project expresses it, and what to do next.

The handbook is not a passive knowledge base. It is an operating manual for turning learning into shipped capability.

## Design Goals

- Preserve the learning philosophy: learn by building, keep theory tied to project decisions, and avoid abstract curriculum detached from production work.
- Make progress adaptive: the roadmap changes as evidence accumulates from project work, gaps, blocked tasks, and repeated mistakes.
- Keep AI agents effective: every page should make context, decisions, constraints, and next actions explicit enough for an agent to continue without re-interviewing the user.
- Connect planning to delivery: Linear holds executable work, GitHub holds implementation history, and the handbook explains why the work exists.
- Favor durable concepts over tool trivia: document mental models, architecture, tradeoffs, patterns, and operational practices.

## Non-Goals

- It is not a generic AI engineering course.
- It is not a dumping ground for every note or link.
- It is not a replacement for Linear issues, GitHub PRs, or source code.
- It is not optimized for memorization; it is optimized for applied engineering judgment.

## Core Audiences

- The learner: needs a clear path from current skill to competent AI engineer.
- Future agents: need enough context to continue work without rediscovery.
- Collaborators or reviewers: need to understand goals, decisions, constraints, and system state.
- Hiring or portfolio reviewers: eventually need a polished narrative of the flagship project and engineering growth.

## Handbook Information Architecture

```text
AI Engineer Handbook
|-- 00 Start Here
|   |-- Mission
|   |-- Current State
|   |-- How To Use This Handbook
|   `-- Agent Handoff Protocol
|-- 01 Learning OS
|   |-- Learning Philosophy
|   |-- Skill Map
|   |-- Adaptive Roadmap
|   |-- Weekly Review Loop
|   `-- Evidence Ledger
|-- 02 AI-Native Second Brain
|   |-- Product Vision
|   |-- User Workflows
|   |-- System Architecture
|   |-- Data Model
|   |-- Agent Model
|   |-- Retrieval And Memory Strategy
|   |-- Evaluation Strategy
|   `-- Security And Privacy
|-- 03 Engineering Practices
|   |-- Development Workflow
|   |-- Testing Strategy
|   |-- Observability
|   |-- Prompt And Agent Design
|   |-- Code Review Standards
|   `-- Release Process
|-- 04 Decisions
|   |-- Architecture Decision Records
|   |-- Product Decisions
|   |-- Learning Decisions
|   `-- Rejected Alternatives
|-- 05 Operating System
|   |-- Linear Workflow
|   |-- GitHub Workflow
|   |-- Handbook Maintenance
|   |-- Agent Collaboration Protocol
|   `-- Metrics And Review Cadence
|-- 06 Portfolio Narrative
|   |-- Project Story
|   |-- Technical Case Studies
|   |-- Demo Script
|   `-- Resume And Interview Talking Points
`-- 99 Inbox
    |-- Raw Notes
    |-- Open Questions
    `-- Research Queue
```

## Top-Level Pages

### 00 Start Here

This is the landing page for humans and agents.

It should answer:

- What is the mission?
- What is the current project state?
- What should the next agent do first?
- Where are the active tasks?
- What context must not be lost?

Recommended sections:

- `Current Focus`
- `Active Constraints`
- `Recent Decisions`
- `Next Actions`
- `Relevant Links`
- `Handoff Notes`

### 01 Learning OS

This section defines how learning is selected, sequenced, and validated.

The learning model should be evidence-driven:

- A skill is not "learned" until it has appeared in the flagship project.
- Roadmap changes require a reason: blocked work, recurring mistakes, missed design clarity, or a new project requirement.
- Each learning topic should produce an artifact: code, test, design doc, ADR, evaluation, demo, or postmortem.

Recommended page types:

- `Skill Map`
- `Learning Track`
- `Learning Sprint`
- `Evidence Ledger`
- `Reflection`

### 02 AI-Native Second Brain

This is the flagship project section.

It should define the product and architecture well enough that implementation work can proceed in Linear and GitHub.

Initial product hypothesis:

> An AI-native Second Brain helps the user capture, organize, retrieve, synthesize, and act on personal knowledge through a combination of structured notes, agent workflows, memory, retrieval, and adaptive learning loops.

Core capabilities to design:

- Capture: ingest notes, ideas, documents, links, conversations, and project context.
- Organize: classify material into projects, domains, concepts, decisions, and tasks.
- Retrieve: answer questions with citations and memory-aware context.
- Synthesize: generate summaries, plans, learning paths, and project briefs.
- Act: turn knowledge into tasks, code changes, GitHub issues, Linear work, or handbook updates.
- Reflect: detect gaps, stale assumptions, repeated blockers, and roadmap adjustments.

### 03 Engineering Practices

This section converts learning into professional execution habits.

It should document:

- Branch and PR conventions.
- Test expectations.
- Definition of done.
- How prompts, evals, and agent workflows are versioned.
- How system behavior is observed and debugged.
- How failures become roadmap updates.

### 04 Decisions

This section prevents repeated debate.

Every meaningful decision should have:

- Context.
- Decision.
- Consequences.
- Alternatives considered.
- Date.
- Status.

Use short ADRs unless a decision requires a longer design doc.

### 05 Operating System

This section defines how tools cooperate.

Recommended responsibility boundaries:

- Handbook: source of truth for concepts, decisions, learning plan, architecture, and operating rules.
- Linear: source of truth for active and planned work.
- GitHub: source of truth for code, issues if used, PRs, commits, and review history.
- Agents: execution partners that read the handbook, work Linear/GitHub items, and leave handoff notes.

### 06 Portfolio Narrative

This section is deliberately downstream. It should be built from real artifacts after the project has substance.

It should eventually contain:

- Case studies.
- Architecture diagrams.
- Demo walkthrough.
- Technical tradeoff narratives.
- Interview-ready explanations.

### 99 Inbox

This is the only acceptable dumping ground.

Rules:

- Capture quickly.
- Process during reviews.
- Promote durable material into the right section.
- Delete or archive stale material.

## Canonical Page Templates

### Agent Handoff

```markdown
# Agent Handoff: <Date>

## Current Goal

## Current State

## Decisions Made

## Files Or Systems Changed

## Open Questions

## Next Recommended Action

## Avoid Repeating
```

### Learning Track

```markdown
# Learning Track: <Topic>

## Why This Matters

## Current Capability

## Target Capability

## Project Evidence Required

## Resources

## Exercises

## Done When
```

### Architecture Decision Record

```markdown
# ADR <Number>: <Title>

## Status

## Date

## Context

## Decision

## Consequences

## Alternatives Considered
```

### Project Capability

```markdown
# Capability: <Name>

## User Outcome

## System Behavior

## Inputs

## Outputs

## Architecture Notes

## Evaluation

## Linear Work

## GitHub References
```

### Weekly Review

```markdown
# Weekly Review: <Date>

## Shipped

## Learned

## Blocked

## Repeated Friction

## Roadmap Adjustments

## Next Week Focus
```

## Operating Loops

### Daily Work Loop

1. Read `00 Start Here`.
2. Pick the highest-priority Linear item or explicitly create one.
3. Check the relevant handbook pages.
4. Implement or design the work.
5. Update the handbook only when the work changes durable understanding.
6. Leave a short handoff note.

### Weekly Learning Loop

1. Review shipped work.
2. Identify concepts that moved from theory to evidence.
3. Identify blockers and repeated confusion.
4. Update the skill map.
5. Adjust the roadmap.
6. Create or refine Linear work.

### Decision Loop

1. Notice a decision point.
2. Write the context and options.
3. Make the smallest durable decision.
4. Record consequences.
5. Link implementation work.

## Initial Adaptive Roadmap

This roadmap should change as the project reveals actual gaps.

### Phase 1: Handbook And Operating System

Goal: create the minimum durable structure for agents and humans to coordinate.

Evidence:

- Handbook skeleton exists.
- Handoff protocol exists.
- First Linear workflow is defined.
- First GitHub workflow is defined.

### Phase 2: Product And Architecture Definition

Goal: define the first buildable slice of the AI-native Second Brain.

Evidence:

- Product vision is explicit.
- Core workflows are mapped.
- Data model draft exists.
- Agent model draft exists.
- Retrieval and memory strategy has a first decision.

### Phase 3: Walking Skeleton

Goal: ship the smallest working system that captures, stores, retrieves, and answers against user knowledge.

Evidence:

- Notes can be captured.
- Notes can be indexed.
- Questions can be answered with references.
- Basic evaluation exists.

### Phase 4: Agentic Workflows

Goal: add workflows that transform knowledge into actions.

Evidence:

- Agent can summarize and classify notes.
- Agent can propose tasks.
- Agent can update handbook artifacts with review.
- Agent can explain why it made a recommendation.

### Phase 5: Portfolio-Grade System

Goal: make the system demonstrable, maintainable, and explainable.

Evidence:

- Reliable demo path.
- Case study.
- Architecture documentation.
- Meaningful tests and evals.
- Clear tradeoff narrative.

## First Linear Backlog Draft

If Linear is used, start with these issues:

- Create handbook skeleton.
- Define agent handoff protocol.
- Define AI-native Second Brain product vision.
- Map first three user workflows.
- Draft initial system architecture.
- Draft data model for notes, sources, concepts, tasks, and decisions.
- Decide initial storage and retrieval approach.
- Define first evaluation strategy.
- Create walking-skeleton implementation plan.
- Create weekly review template.

## First GitHub Backlog Draft

If GitHub is initialized for the project:

- Add `README.md` with mission and local setup.
- Add `/docs/handbook/` structure.
- Add ADR folder.
- Add issue and PR templates.
- Add contribution notes for agents.
- Add first architecture diagram.

## Recommended Immediate Next Step

Create the actual handbook skeleton in the repository:

```text
docs/handbook/
|-- 00-start-here.md
|-- 01-learning-os/
|-- 02-ai-native-second-brain/
|-- 03-engineering-practices/
|-- 04-decisions/
|-- 05-operating-system/
|-- 06-portfolio-narrative/
`-- 99-inbox/
```

Then write `00-start-here.md` and `01-learning-os/learning-philosophy.md` first. Those two pages give future agents enough context to continue without re-running the interview.
