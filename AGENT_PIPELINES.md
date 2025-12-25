# WrenAI Agent Pipelines Documentation

This document describes all agent pipelines in the WrenAI application, including workflow diagrams, data flow between prompts, and the sequence of operations.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Ask Pipeline (Main Question-to-SQL Flow)](#1-ask-pipeline-main-question-to-sql-flow)
3. [Follow-up SQL Pipeline](#2-follow-up-sql-pipeline)
4. [Chart Generation Pipeline](#3-chart-generation-pipeline)
5. [Chart Adjustment Pipeline](#4-chart-adjustment-pipeline)
6. [SQL Answer Pipeline](#5-sql-answer-pipeline)
7. [SQL Correction Pipeline](#6-sql-correction-pipeline)
8. [Question Recommendation Pipeline](#7-question-recommendation-pipeline)
9. [Semantics Preparation Pipeline](#8-semantics-preparation-pipeline)
10. [Relationship Recommendation Pipeline](#9-relationship-recommendation-pipeline)
11. [Semantics Description Pipeline](#10-semantics-description-pipeline)

---

## Architecture Overview

WrenAI uses a **three-layer orchestration architecture**:

```
+----------------------------------------------------------+
|                    HTTP Layer (FastAPI)                   |
|  Routers: ask, chart, sql_answers, semantics, etc.       |
+----------------------------------------------------------+
                            |
                            v
+----------------------------------------------------------+
|                   Service Layer                           |
|  Orchestrators: AskService, ChartService, etc.           |
|  - Coordinates multiple pipelines                        |
|  - Handles async execution and caching                   |
+----------------------------------------------------------+
                            |
                            v
+----------------------------------------------------------+
|                   Pipeline Layer                          |
|  Generation: SQLGeneration, ChartGeneration, etc.        |
|  Retrieval: DbSchemaRetrieval, SqlPairsRetrieval, etc.  |
|  Indexing: DBSchema, HistoricalQuestion, etc.            |
+----------------------------------------------------------+
                            |
                            v
+----------------------------------------------------------+
|                   Provider Layer                          |
|  LLM: LiteLLM (OpenAI, Claude, etc.)                    |
|  Embedder: LiteLLM Embeddings                            |
|  DocumentStore: Qdrant                                   |
|  Engine: Wren Engine (SQL Execution)                     |
+----------------------------------------------------------+
```

### Key Concepts

- **Services**: Orchestrate multiple pipelines, manage state, handle caching
- **Pipelines**: Single-purpose LLM operations (generation, retrieval, indexing)
- **Prompts**: Templates used by pipelines to interact with LLMs
- **Providers**: Abstraction layer for external services (LLM, vector store, etc.)

---

## 1. Ask Pipeline (Main Question-to-SQL Flow)

**Service:** `AskService`
**Location:** `wren-ai-service/src/web/v1/services/ask.py`

This is the primary pipeline that converts natural language questions into SQL queries.

### Pipeline Diagram

```
                                    User Question
                                          |
                                          v
+-------------------------------------------------------------------------+
|                         PARALLEL RETRIEVAL PHASE                         |
+-------------------------------------------------------------------------+
|                                    |                                     |
|   +---------------------------+    |    +---------------------------+    |
|   | Historical Question       |    |    | SQL Pairs Retrieval      |    |
|   | Retrieval                 |    |    | (sql_pairs_retrieval)    |    |
|   | (historical_question)     |    |    +---------------------------+    |
|   +---------------------------+    |                                     |
|                                    |    +---------------------------+    |
|                                    |    | Instructions Retrieval   |    |
|                                    |    | (instructions_retrieval) |    |
|                                    |    +---------------------------+    |
+-------------------------------------------------------------------------+
                                          |
                  +----------------------+----------------------+
                  |                                             |
                  v (Cache Hit)                                 v (Cache Miss)
        +-------------------+                     +---------------------------+
        | Return Cached     |                     | Intent Classification     |
        | SQL Result        |                     | (intent_classification)   |
        +-------------------+                     +---------------------------+
                                                              |
                    +----------------------------------------+----------------------------------------+
                    |                    |                    |                    |
                    v                    v                    v                    v
            MISLEADING_QUERY        GENERAL              USER_GUIDE          TEXT_TO_SQL
                    |                    |                    |                    |
                    v                    v                    v                    |
        +------------------+  +------------------+  +------------------+           |
        | Misleading       |  | Data Assistance  |  | User Guide       |           |
        | Assistance       |  | (data_assistance)|  | Assistance       |           |
        | (misleading_     |  +------------------+  | (user_guide_     |           |
        | assistance)      |                        | assistance)      |           |
        +------------------+                        +------------------+           |
                                                                                   |
                                                                                   v
                                                  +----------------------------------+
                                                  |       RETRIEVAL PHASE            |
                                                  +----------------------------------+
                                                  |                                  |
                                                  |  +----------------------------+  |
                                                  |  | DB Schema Retrieval        |  |
                                                  |  | (db_schema_retrieval)      |  |
                                                  |  | + Column Pruning (optional)|  |
                                                  |  +----------------------------+  |
                                                  |                                  |
                                                  |  +----------------------------+  |
                                                  |  | SQL Functions Retrieval    |  |
                                                  |  | (sql_functions_retrieval)  |  |
                                                  |  +----------------------------+  |
                                                  |                                  |
                                                  |  +----------------------------+  |
                                                  |  | SQL Knowledge Retrieval    |  |
                                                  |  | (sql_knowledge_retrieval)  |  |
                                                  |  +----------------------------+  |
                                                  +----------------------------------+
                                                                                   |
                                                                                   v
                                                  +----------------------------------+
                                                  |      REASONING PHASE             |
                                                  +----------------------------------+
                                                  |                                  |
                                                  |  +----------------------------+  |
                                                  |  | SQL Generation Reasoning   |  |
                                                  |  | (sql_generation_reasoning) |  |
                                                  |  +----------------------------+  |
                                                  |                                  |
                                                  |  Output: Step-by-step plan       |
                                                  +----------------------------------+
                                                                                   |
                                                                                   v
                                                  +----------------------------------+
                                                  |      GENERATION PHASE            |
                                                  +----------------------------------+
                                                  |                                  |
                                                  |  +----------------------------+  |
                                                  |  | SQL Generation             |  |
                                                  |  | (sql_generation)           |  |
                                                  |  +----------------------------+  |
                                                  |                                  |
                                                  |  Output: SQL Query               |
                                                  +----------------------------------+
                                                                                   |
                                                                                   v
                                                  +----------------------------------+
                                                  |      VALIDATION LOOP             |
                                                  |      (up to 3 iterations)        |
                                                  +----------------------------------+
                                                  |                                  |
                                                  |  +----------------------------+  |
                                                  |  | SQL Execution              |  |
                                                  |  | (engine.execute)           |  |
                                                  |  +----------------------------+  |
                                                  |              |                   |
                                                  |    +---------+---------+         |
                                                  |    |                   |         |
                                                  |    v (Error)           v (OK)    |
                                                  |  +---------------+  +----------+ |
                                                  |  | SQL Diagnosis |  | Return   | |
                                                  |  | + Correction  |  | Results  | |
                                                  |  +---------------+  +----------+ |
                                                  +----------------------------------+
                                                                                   |
                                                                                   v
                                                              Final SQL Result
```

### Data Flow Details

#### Step 1: Parallel Retrieval Phase

**Pipelines executed in parallel:**
- `historical_question`: Retrieves similar past questions
- `sql_pairs_retrieval`: Retrieves example SQL queries
- `instructions_retrieval`: Retrieves user instructions

**Input:**
```python
{
    "query": "What is the total revenue by customer?",
    "project_id": "project_123"
}
```

**Output from Historical Question:**
```python
{
    "results": [
        {"question": "Total sales by customer", "sql": "SELECT ..."}
    ]
}
```

#### Step 2: Intent Classification

**Prompt:** Intent Classification System Prompt (Section 3.1)

**Input:**
```python
{
    "query": "User's question",
    "db_schemas": ["CREATE TABLE ..."],
    "sql_samples": [{"question": "...", "sql": "..."}],
    "instructions": ["..."],
    "histories": [{"question": "...", "sql": "..."}],
    "language": "English"
}
```

**Output:**
```python
{
    "rephrased_question": "What is the total revenue for each customer?",
    "reasoning": "Question refers to revenue and customer tables in schema",
    "results": "TEXT_TO_SQL"  # or GENERAL, USER_GUIDE, MISLEADING_QUERY
}
```

#### Step 3: DB Schema Retrieval

**Pipeline:** `db_schema_retrieval`

**Input:**
```python
{
    "query": "What is the total revenue by customer?",
    "project_id": "project_123",
    "enable_column_pruning": True
}
```

**Output:**
```python
{
    "documents": [
        "CREATE TABLE customers (...)",
        "CREATE TABLE orders (...)",
        "CREATE TABLE revenue (...)"
    ]
}
```

#### Step 4: SQL Generation Reasoning (Optional)

**Prompt:** SQL Generation Reasoning System Prompt (Section 1.8)

**Input:**
```python
{
    "query": "What is the total revenue by customer?",
    "documents": ["CREATE TABLE ..."],
    "sql_samples": [{"question": "...", "sql": "..."}],
    "instructions": ["..."],
    "language": "English",
    "current_time": "2024-01-15 10:30:00"
}
```

**Output (Reasoning Plan):**
```markdown
1. **Identify relevant tables**: Use `table: customers` and `table: revenue`
2. **Join strategy**: Join on `column: customers.id` = `column: revenue.customer_id`
3. **Aggregation**: Use SUM on `column: revenue.amount` grouped by customer
4. **Final selection**: Select customer name and total revenue
```

#### Step 5: SQL Generation

**Prompt:** SQL Generation System Prompt (Section 1.1) + User Prompt (Section 1.2)

**Input:**
```python
{
    "query": "What is the total revenue by customer?",
    "documents": ["CREATE TABLE ..."],
    "sql_generation_reasoning": "<reasoning plan from step 4>",
    "sql_samples": [{"question": "...", "sql": "..."}],
    "instructions": ["..."],
    "calculated_field_instructions": "...",
    "metric_instructions": "...",
    "sql_functions": ["..."]
}
```

**Output:**
```python
{
    "sql": "SELECT c.name, SUM(r.amount) as total_revenue FROM customers c JOIN revenue r ON c.id = r.customer_id GROUP BY c.name"
}
```

#### Step 6: SQL Validation and Correction Loop

**If SQL execution fails:**

**Prompt:** SQL Correction System Prompt (Section 2.1)

**Input:**
```python
{
    "documents": ["CREATE TABLE ..."],
    "sql_functions": ["..."],
    "instructions": ["..."],
    "invalid_generation_result": {
        "sql": "<failed SQL>",
        "error": "Column 'amount' not found"
    }
}
```

**Output:**
```python
{
    "sql": "<corrected SQL>"
}
```

---

