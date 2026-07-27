# AI-Native Second Brain Roadmap

## Product Thesis

The flagship project is an AI-native Second Brain that helps capture, organize, retrieve, synthesize, and act on personal knowledge.

It is both useful software and the evidence trail for the Applied AI Engineer learning path.

## Evolution

### v0.1: Development Environment

Purpose: create a clean engineering foundation.

Capabilities exercised:

- Python project setup
- FastAPI basics
- pytest
- Ruff
- Pyright
- Docker basics

Outcome:

- a tiny but well-engineered Python service
- local development workflow
- first tests and CI-ready structure

### v0.2: Capture And Storage

Purpose: ingest notes and store them with useful metadata.

Capabilities exercised:

- API design
- data modeling
- persistence
- migrations
- validation

Outcome:

- create, read, update, and list notes
- source metadata and timestamps
- initial local storage or database

### v0.3: Semantic Search

Purpose: retrieve notes by meaning, not just keywords.

Capabilities exercised:

- embeddings
- vector similarity
- chunking
- semantic search
- retrieval debugging

Outcome:

- embed notes
- search by query
- compare retrieval behavior
- document embedding tradeoffs

### v0.4: RAG With Citations

Purpose: answer questions using stored knowledge with references.

Capabilities exercised:

- prompt design
- retrieval-augmented generation
- citation handling
- answer evaluation
- hallucination debugging

Outcome:

- ask questions over the note corpus
- cited answers
- basic evaluation dataset

### v0.5: Memory And Personalization

Purpose: distinguish durable user preferences from transient chat history.

Capabilities exercised:

- memory design
- context engineering
- privacy boundaries
- data lifecycle decisions

Outcome:

- explicit memory model
- inspectable memory entries
- user-controlled updates

### v0.6: Tool Calling

Purpose: allow the system to take structured actions.

Capabilities exercised:

- tool schemas
- validation
- side-effect boundaries
- error handling

Outcome:

- safe local tools
- clear tool execution logs
- human review for risky actions

### v0.7: Agent Workflows

Purpose: move from single calls to multi-step workflows.

Capabilities exercised:

- custom agent loop
- planning
- tool use
- reflection
- reliability evaluation

Outcome:

- research workflow
- note synthesis workflow
- task proposal workflow

### v0.8: Evaluation And Observability

Purpose: make behavior measurable.

Capabilities exercised:

- eval harness
- regression tests
- traces
- cost tracking
- latency tracking

Outcome:

- repeatable eval runs
- quality, cost, and latency reporting
- failure analysis notes

### v0.9: Model Routing

Purpose: select models deliberately based on task needs.

Capabilities exercised:

- model comparison
- cost/latency tradeoffs
- fallback behavior
- local versus hosted model decisions

Outcome:

- simple routing policy
- model benchmark notes
- documented tradeoffs

### v1.0: Production-Quality System

Purpose: make the project reliable, demonstrable, and explainable.

Capabilities exercised:

- deployment
- monitoring
- security review
- product polish
- case study writing

Outcome:

- reliable demo path
- deployment notes
- architecture diagram
- portfolio case study

## Roadmap Rule

Version numbers are learning milestones, not promises. The roadmap can change during monthly reviews if a new capability, paper, model, or project constraint makes a different path better.

