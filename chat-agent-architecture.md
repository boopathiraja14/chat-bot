# Domain-Specialist Chat Agent — Architecture

A chat agent that answers two classes of questions:

1. **Policy / knowledge questions** → answered via RAG over policy documents stored in Postgres (pgvector).
2. **Data questions** → answered by generating **deterministic SQL** and executing it against operational databases through an **MCP server**.

---

## 1. High-Level Architecture

```mermaid
flowchart TB
    User([User]) --> UI[Chat UI]
    UI --> Orchestrator["Domain Specialist Agent\n(Orchestrator / Router)"]

    Orchestrator --> Intent{Intent\nClassifier}

    %% ===== RAG PATH =====
    Intent -->|Policy / Document Question| RAG
    subgraph RAG["Policy RAG Pipeline"]
        direction TB
        Q_Embed[Query Embedder] --> VDB[(Postgres\n+ pgvector)]
        VDB --> Retrieve[Top-K Similarity\nRetrieval]
        Retrieve --> Rerank[Re-ranker\n/ MMR filter]
        Rerank --> CtxBuild[Context Assembly\n+ Citations]
    end

    %% ===== SQL PATH =====
    Intent -->|Data / Metric Question| SQLGEN
    subgraph SQLGEN["Deterministic NL → SQL Pipeline"]
        direction TB
        Slots[Entity / Slot\nExtraction]
        SemLayer[(Semantic Layer /\nData Dictionary)]
        Templates[(Curated SQL\nTemplate Library)]
        Select[Template Selector\n+ Confidence Score]
        Render["Template Renderer\n(parameterized, e.g. Jinja)"]
        Validate["Schema-aware Validator\n(sqlglot / linter)"]
        Guard["Guardrails\nRBAC · row limits · allow-list · timeout"]

        Slots --> Select
        SemLayer --> Select
        Templates --> Select
        Select --> Render
        Render --> Validate
        Validate --> Guard
    end

    Guard --> MCP[MCP Server]
    MCP --> DB1[(DB A)]
    MCP --> DB2[(DB B)]
    MCP --> DB3[(DB N)]
    DB1 --> MCP
    DB2 --> MCP
    DB3 --> MCP
    MCP --> ResultFmt[Result Formatter]

    CtxBuild --> Synth[LLM Answer\nSynthesis]
    ResultFmt --> Synth
    Synth --> UI

    Memory[(Conversation\nMemory / Session)] <-.-> Orchestrator
    AuditLog[(Audit &\nObservability Log)] -.-> Orchestrator
    AuditLog -.-> MCP
    AuditLog -.-> VDB
```

---

## 2. Deterministic SQL Generation — Sequence

Determinism comes from **never letting the LLM free-write SQL against live schema**. Instead the LLM fills slots into pre-approved, parameterized templates that are validated before execution.

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orchestrator
    participant S as Slot Extractor (LLM)
    participant SL as Semantic Layer
    participant T as Template Selector
    participant R as Template Renderer
    participant V as SQL Validator
    participant G as Guardrails
    participant M as MCP Server
    participant DB as Database

    U->>O: "What was revenue by region last quarter?"
    O->>S: extract entities (metric, dims, time range, filters)
    S-->>O: {metric: revenue, group_by: region, period: Q_last}
    O->>SL: resolve business terms → physical columns/tables
    SL-->>O: mapping (metric->column, table, joins)
    O->>T: pick best-fit template (by intent + confidence)
    T-->>O: template_id, params
    O->>R: render(template_id, bound_params)
    R-->>O: SQL (parameters bound, not string-concatenated)
    O->>V: validate SQL (schema check, allowed tables/columns, syntax)
    V-->>O: pass / reject + reason
    O->>G: apply guardrails (RBAC, row LIMIT, timeout, read-only role)
    G-->>O: approved SQL
    O->>M: execute(SQL) via MCP tool call
    M->>DB: run query (read-only role)
    DB-->>M: result set
    M-->>O: rows + metadata
    O->>U: formatted answer (+ optional "show SQL")
```

---

## 3. Deterministic-SQL Building Blocks

These are the components needed so the agent doesn't hallucinate free-form SQL against a live schema:

| Component | Purpose |
|---|---|
| **Semantic layer / data dictionary** | Maps business terms ("revenue", "active customer") to physical tables/columns/joins. Single source of truth for meaning. |
| **Intent classifier** | Routes a question to "data question" and identifies which metric/report family it belongs to. |
| **Slot / entity extraction** | Pulls out metric, dimensions, filters, date range, granularity from the NL question. |
| **Curated SQL template library** | Pre-written, reviewed, parameterized queries (e.g. Jinja/SQL templates) per supported question pattern — not open-ended generation. |
| **Template selector + confidence score** | Chooses the best-matching template; low confidence triggers clarification instead of guessing. |
| **Parameterized renderer** | Binds extracted slots into the template using bound parameters (never string concatenation) — blocks injection and keeps SQL shape fixed. |
| **Schema-aware validator** | Static-analyzes rendered SQL (e.g. `sqlglot`) against the real schema: valid tables/columns, join keys, types. |
| **Business rule constraints** | Enforces mandatory filters (e.g. `deleted_at IS NULL`, tenant/org scoping) that must always apply. |
| **Guardrails / policy layer** | Read-only DB role, row-count LIMIT, query timeout, table/column allow-list, per-user RBAC scoping. |
| **Human-in-the-loop fallback** | Ambiguous or unmapped questions get a clarifying question or template-not-found message instead of a guessed query. |
| **Result cache** | Caches identical (template_id + params) executions to reduce load and latency. |
| **Explainability** | Optionally surfaces the final SQL to the user/analyst for transparency and trust. |
| **Audit log** | Records question → template → rendered SQL → rows returned for every execution, for compliance and debugging. |

---

## 4. Component Summary

| Layer | Component | Responsibility |
|---|---|---|
| Interface | Chat UI | Captures user input, renders answers + citations/SQL |
| Orchestration | Domain Specialist Agent | Manages dialogue, routes intent, assembles final answer |
| Routing | Intent Classifier | Decides policy-question vs. data-question path |
| Knowledge | pgvector Postgres | Stores embedded policy document chunks |
| Knowledge | Retriever + Re-ranker | Finds and ranks relevant chunks |
| Data | Semantic Layer | Business-term-to-schema mapping |
| Data | Template Library | Approved parameterized SQL patterns |
| Data | Validator + Guardrails | Ensures safety, correctness, determinism |
| Access | MCP Server | Uniform tool interface to execute SQL against target DBs |
| Cross-cutting | Memory | Session/conversation state |
| Cross-cutting | Audit Log | Full traceability of RAG and SQL executions |

---

### Design principle
The LLM is used for **understanding** (intent, slots, phrasing of the final answer) but never for **directly authoring executable SQL**. SQL shape always comes from a reviewed template; only parameters are dynamic. This is what makes the data-question path deterministic and safe to run against production databases via MCP.
