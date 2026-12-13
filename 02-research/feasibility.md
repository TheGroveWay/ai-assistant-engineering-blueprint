# Research and feasibility plan

## Concepts to investigate
| Concept | Design relevance | Open question / evidence needed |
|---|---|---|
| Tokenization and context windows | Budget history and source excerpts | Actual context limit and latency per candidate |
| Embeddings | Semantic retrieval | Recall@5 compared with keyword baseline |
| RAG | Source-grounded answers | Chunk size, overlap and abstention threshold |
| Tool calling | Structured, validated actions | Schema adherence and malformed-call recovery |
| Agent orchestration | State transitions and bounded retries | Explicit state machine vs LangGraph complexity |
| Memory | Persistence and context selection | Retention, summarization drift and deletion |
| Evaluation | Repeatable quality measurement | Human rubric inter-rater agreement |

## Proposed comparison
Run mock adapter first to test contracts. Then compare two lightweight locally available instruction models on the same frozen dataset, temperature, max tokens and device. Record model tag, model license, quantization, RAM, CPU/GPU and prompt version. Evaluate grounding, abstention, tool schema accuracy, median/p95 latency and peak RAM. Do not infer quality from model size alone.

## Free software plan
Ollama for local inference, Python/FastAPI for backend, SQLite for metadata, Chroma for vector retrieval, React/TypeScript frontend, Pytest for evaluation. LangGraph optional when branching complexity warrants it. No paid cloud services; downloadable weights may have separate license conditions.

## Reading list (starting points, not claimed completed)
- https://docs.python.org/3/
- https://fastapi.tiangolo.com/
- https://docs.ollama.com/
- https://docs.trychroma.com/
- https://langchain-ai.github.io/langgraph/
- https://owasp.org/www-project-top-10-for-large-language-model-applications/
- https://www.sqlite.org/docs.html

Before implementation verify current versions, compatibility, licenses and resource usage. No benchmarks have been run.
