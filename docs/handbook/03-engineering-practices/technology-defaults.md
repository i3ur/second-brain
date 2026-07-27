# Technology Defaults

Defaults reduce decision fatigue. They are intentionally replaceable.

## Current Defaults

| Area | Default | Rationale |
| --- | --- | --- |
| Python package manager | `uv` | Fast, modern project and dependency workflow. |
| Formatting and linting | Ruff | One fast tool for many Python style checks. |
| Type checking | Pyright | Strong static analysis and editor support. |
| Tests | pytest | Mature default for Python testing. |
| Backend | FastAPI | Practical API framework with typing and OpenAPI support. |
| Data validation | Pydantic | Natural fit with FastAPI and structured AI outputs. |
| ML framework | PyTorch | Standard deep learning framework for learning and production work. |
| First vector search | Manual/local implementation | Forces understanding before using a database abstraction. |
| Later vector store | Chroma, then PostgreSQL + pgvector or Qdrant | Start simple, then compare production tradeoffs. |
| Agent framework | Custom loop first | Build the mechanism before adopting a framework. |
| Later agent framework | LangGraph | Current useful default after first-principles implementation. |
| Evaluation | Custom harness first | Evaluation concepts matter more than vendor tooling. |
| Local inference | Ollama first | Simple entry point for local models. |
| Later inference | vLLM | Useful for serving open-source models at higher throughput. |
| Frontend | Next.js + TypeScript | Leverages existing user strength. |

## Change Rule

A default should change only when there is evidence that another choice materially improves:

- learning value
- implementation speed
- system reliability
- cost
- latency
- deployment simplicity
- long-term maintainability

Record significant changes as ADRs.

