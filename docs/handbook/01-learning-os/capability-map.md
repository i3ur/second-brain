# Capability Map

This map defines what progress means. It is not a weekly curriculum. Each capability should eventually become one or more Linear issues with acceptance criteria and evidence links.

Status values:

- Not started
- Learning
- Can build independently
- Can teach/debug

## Level 1: Python AI Engineer

1. Write idiomatic, typed Python for production services.
2. Manage Python projects with `uv`.
3. Format and lint Python with Ruff.
4. Type-check Python with Pyright.
5. Write focused unit and integration tests with pytest.
6. Structure Python packages cleanly.
7. Use virtual environments and dependency locking.
8. Build FastAPI services with clear route, schema, and dependency boundaries.
9. Use async Python for IO-bound workflows.
10. Handle configuration, secrets, and environment-specific settings.
11. Model data with Pydantic.
12. Use SQL effectively from Python.
13. Write database migrations.
14. Build CLI tools for local workflows.
15. Containerize a Python service with Docker.

## Level 2: ML Foundations

16. Explain the difference between classical ML, deep learning, and LLM systems.
17. Use NumPy for vector and matrix operations.
18. Explain vectors, matrices, dot products, norms, and cosine similarity.
19. Explain probability concepts needed for model outputs and evaluation.
20. Explain train, validation, and test splits.
21. Explain overfitting, underfitting, bias, and variance.
22. Train and evaluate a simple classical ML model.
23. Explain gradient descent intuitively.
24. Build a small neural network with PyTorch.
25. Understand tensors, autograd, modules, losses, and optimizers.
26. Explain embeddings as learned representations.
27. Visualize embedding similarity.
28. Explain attention at an implementation level.
29. Implement simplified self-attention.
30. Explain transformer architecture at a practical level.

## Level 3: LLM Engineer

31. Build a basic LLM-backed chat application.
32. Design prompts with clear roles, constraints, and output contracts.
33. Use structured outputs reliably.
34. Handle model errors, retries, timeouts, and rate limits.
35. Track token usage, latency, and cost.
36. Generate embeddings with hosted and local models.
37. Build semantic search from scratch.
38. Compare chunking strategies.
39. Build a RAG pipeline from ingestion to cited answer.
40. Evaluate retrieval quality.
41. Evaluate answer quality.
42. Debug hallucinations and missing context.
43. Compare vector search, keyword search, and hybrid search.
44. Use metadata filtering in retrieval.
45. Implement tool calling without an agent framework.
46. Design context windows and memory boundaries.
47. Explain when not to use RAG.

## Level 4: AI Systems Engineer

48. Design an agent loop from first principles.
49. Implement tool execution with validation and error handling.
50. Add memory to an AI workflow deliberately.
51. Evaluate agent reliability.
52. Build observability around prompts, traces, retrieval, tools, and cost.
53. Add guardrails appropriate to product risk.
54. Design human-in-the-loop review points.
55. Route between models based on task, cost, latency, and quality.
56. Serve an AI service behind a stable API.
57. Build background jobs for ingestion and indexing.
58. Design resilient queues or async workflows where needed.
59. Deploy a small AI application.
60. Monitor production behavior and regressions.
61. Write postmortems for AI failures.

## Level 5: Senior Applied AI Engineer

62. Make architectural tradeoffs across retrieval, memory, agents, and long-context models.
63. Read an AI paper and extract implementable ideas.
64. Implement a practical idea from a paper.
65. Compare managed models with open-source models.
66. Serve an open-source model locally.
67. Understand inference constraints: batching, latency, throughput, memory, and quantization.
68. Fine-tune or adapt a model when the use case justifies it.
69. Design an evaluation suite that protects product behavior over time.
70. Explain system design choices clearly to another engineer.
71. Produce a portfolio-grade technical case study.
72. Lead an AI feature from problem framing to production review.

## Evidence Format

Each capability should eventually link to:

- handbook page or note
- Linear issue
- GitHub PR or commit
- tests or eval results
- Second Brain feature or experiment

