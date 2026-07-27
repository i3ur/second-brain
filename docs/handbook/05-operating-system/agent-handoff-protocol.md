# Agent Handoff Protocol

## Purpose

Every substantial session should leave enough context for a future agent or human to continue without repeating discovery.

## When To Write A Handoff

Write or update a handoff when:

- a session changes direction or strategy
- files are created or significantly edited
- decisions are made
- work is paused before completion
- an external tool state matters
- a blocker remains

## Handoff Template

```markdown
# Agent Handoff: <YYYY-MM-DD>

## Current Goal

## Current State

## Decisions Made

## Files Changed

## Open Questions

## Next Recommended Action

## Avoid Repeating
```

## Quality Bar

A good handoff is concise but operational. It should tell the next agent:

- what matters now
- what was already decided
- where the evidence lives
- what should happen next
- what not to rediscover

## Storage

For now, keep handoffs in `docs/handbook/99-inbox/` or the relevant project directory until a more specific convention is chosen.

