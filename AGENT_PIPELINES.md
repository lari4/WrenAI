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

## 2. Follow-up SQL Pipeline

**Service:** `AskService` (follow-up mode)
**Location:** `wren-ai-service/src/web/v1/services/ask.py`

Handles follow-up questions in a conversation, building on previous SQL queries.

### Pipeline Diagram

```
                         Follow-up Question
                         + Conversation History
                                  |
                                  v
+------------------------------------------------------------------+
|                    CONTEXT PREPARATION                            |
+------------------------------------------------------------------+
|                                                                   |
|  Previous Questions:                                              |
|  +-----------------------------------------------------------+   |
|  | Q1: "What is total revenue?"                               |   |
|  | SQL1: SELECT SUM(amount) FROM revenue                      |   |
|  +-----------------------------------------------------------+   |
|  | Q2: "Break it down by month"                               |   |
|  | SQL2: SELECT month, SUM(amount) FROM revenue GROUP BY ...  |   |
|  +-----------------------------------------------------------+   |
|                                                                   |
|  Current Question: "Now show only the top 3 months"              |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    PARALLEL RETRIEVAL                             |
+------------------------------------------------------------------+
|   +------------------------+    +------------------------+        |
|   | DB Schema Retrieval    |    | SQL Pairs Retrieval    |        |
|   +------------------------+    +------------------------+        |
|   +------------------------+    +------------------------+        |
|   | Instructions           |    | SQL Functions          |        |
|   +------------------------+    +------------------------+        |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    REASONING PHASE                                |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | Follow-up SQL Generation Reasoning                        |   |
|   | (followup_sql_generation_reasoning)                       |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Input includes:                                                 |
|   - Database schema                                               |
|   - User's query history (previous Q&A pairs)                    |
|   - SQL samples and instructions                                 |
|   - Current question                                              |
|                                                                   |
|   Output: Reasoning plan that considers conversation context     |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    GENERATION PHASE                               |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | Follow-up SQL Generation                                  |   |
|   | (followup_sql_generation)                                 |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   System prompt includes conversation history messages            |
|   User prompt includes reasoning plan                             |
+------------------------------------------------------------------+
                                  |
                                  v
                    SQL Validation & Correction
                    (same as Ask Pipeline)
                                  |
                                  v
                          Final SQL Result
```

### Data Flow Details

#### Input to Follow-up Reasoning

**Prompt:** SQL Generation Reasoning System Prompt (Section 1.8)
**Template:** Follow-up SQL Generation Reasoning User Prompt (Section 7.3)

```python
{
    "query": "Now show only the top 3 months",
    "documents": ["CREATE TABLE revenue (...)"],
    "histories": [
        {
            "question": "What is total revenue?",
            "sql": "SELECT SUM(amount) FROM revenue"
        },
        {
            "question": "Break it down by month",
            "sql": "SELECT month, SUM(amount) FROM revenue GROUP BY month"
        }
    ],
    "sql_samples": [...],
    "instructions": [...],
    "language": "English",
    "current_time": "2024-01-15 10:30:00"
}
```

#### Input to Follow-up SQL Generation

**Prompt:** SQL Generation System Prompt (Section 1.1)
**Template:** Follow-up SQL Generation User Prompt (Section 7.1)

```python
{
    "query": "Now show only the top 3 months",
    "documents": ["CREATE TABLE revenue (...)"],
    "sql_generation_reasoning": "<reasoning from previous step>",
    "sql_samples": [{"summary": "...", "sql": "..."}],
    "instructions": [...],
    # History is passed as conversation messages to the LLM
}
```

**Output:**
```python
{
    "sql": "SELECT month, SUM(amount) as total FROM revenue GROUP BY month ORDER BY total DESC LIMIT 3"
}
```

---

## 3. Chart Generation Pipeline

**Service:** `ChartService`
**Location:** `wren-ai-service/src/web/v1/services/chart.py`

Generates Vega-Lite chart configurations from SQL query results.

### Pipeline Diagram

```
                         Chart Request
                         (query_id, question, sql)
                                  |
                                  v
+------------------------------------------------------------------+
|                    SQL EXECUTION                                  |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | SQL Executor                                              |   |
|   | (sql_executor.run)                                        |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Executes SQL and retrieves result data                         |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    DATA PREPARATION                               |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | Sample Data Extraction                                    |   |
|   | - Take first N rows as sample                            |   |
|   | - Extract unique values per column                        |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   sample_data: [{"Region": "North", "Sales": 100}, ...]         |
|   sample_column_values: {"Region": ["North", "South", ...]}     |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    CHART GENERATION                               |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | Chart Generation Pipeline                                 |   |
|   | (chart_generation.run)                                    |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Prompts used:                                                   |
|   - Chart Generation System Prompt (Section 4.1)                 |
|   - Chart Generation Instructions (Section 4.5)                  |
|   - Chart Generation User Prompt (Section 4.2)                   |
+------------------------------------------------------------------+
                                  |
                                  v
                         Chart Configuration
                         (Vega-Lite JSON)
```

### Data Flow Details

#### Chart Generation Input

**Prompt:** Chart Generation System Prompt (Section 4.1)

```python
{
    "query": "What are sales by region?",
    "sql": "SELECT region, SUM(sales) as total FROM orders GROUP BY region",
    "sample_data": [
        {"region": "North", "total": 1500},
        {"region": "South", "total": 2300},
        {"region": "East", "total": 1800}
    ],
    "sample_column_values": {
        "region": ["North", "South", "East", "West"],
        "total": [1500, 2300, 1800, 2100]
    },
    "language": "English",
    "custom_instruction": ""
}
```

#### Chart Generation Output

```python
{
    "reasoning": "A bar chart is suitable for comparing sales across different regions, as it clearly shows the relative magnitude of each region's sales.",
    "chart_type": "bar",
    "chart_schema": {
        "title": "Sales by Region",
        "mark": {"type": "bar"},
        "encoding": {
            "x": {"field": "region", "type": "nominal", "title": "Region"},
            "y": {"field": "total", "type": "quantitative", "title": "Total Sales"},
            "color": {"field": "region", "type": "nominal", "title": "Region"}
        }
    }
}
```

---

## 4. Chart Adjustment Pipeline

**Service:** `ChartAdjustmentService`
**Location:** `wren-ai-service/src/web/v1/services/chart_adjustment.py`

Adjusts existing chart configurations based on user preferences.

### Pipeline Diagram

```
                    Chart Adjustment Request
                    (original chart + adjustment options)
                                  |
                                  v
+------------------------------------------------------------------+
|                    SQL EXECUTION                                  |
+------------------------------------------------------------------+
|                                                                   |
|   Re-execute SQL to get fresh data                               |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    CHART ADJUSTMENT                               |
+------------------------------------------------------------------+
|                                                                   |
|   Input:                                                          |
|   +----------------------------------------------------------+   |
|   | Original Question: "Sales by region"                      |   |
|   | Original SQL: SELECT region, sales FROM ...               |   |
|   | Original Chart Schema: {...}                              |   |
|   | Sample Data: [...]                                        |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Adjustment Options:                                             |
|   +----------------------------------------------------------+   |
|   | chart_type: "pie"                                         |   |
|   | x_axis: null (not applicable for pie)                     |   |
|   | y_axis: null (not applicable for pie)                     |   |
|   | theta: "total"                                            |   |
|   | color: "region"                                           |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Prompts used:                                                   |
|   - Chart Adjustment System Prompt (Section 4.3)                 |
|   - Chart Generation Instructions (Section 4.5)                  |
|   - Chart Adjustment User Prompt (Section 4.4)                   |
+------------------------------------------------------------------+
                                  |
                                  v
                    Adjusted Chart Configuration
```

### Adjustment Options

| Chart Type   | Available Adjustments                    |
|--------------|------------------------------------------|
| `bar`        | x_axis, y_axis, color                    |
| `line`       | x_axis, y_axis                           |
| `multi_line` | x_axis, y_axis, color                    |
| `area`       | x_axis, y_axis                           |
| `pie`        | theta, color                             |
| `stacked_bar`| x_axis, y_axis, color                    |
| `grouped_bar`| x_axis, y_axis, x_offset, color          |

---

## 5. SQL Answer Pipeline

**Service:** `SqlAnswerService`
**Location:** `wren-ai-service/src/web/v1/services/sql_answer.py`

Converts SQL query results into natural language answers.

### Pipeline Diagram

```
                         Answer Request
                         (query, sql, result data)
                                  |
                                  v
+------------------------------------------------------------------+
|                    DATA PREPROCESSING                             |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | Preprocess SQL Data                                       |   |
|   | (preprocess_sql_data.run)                                 |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   - Format columns and data for presentation                     |
|   - Handle large datasets (truncation if needed)                 |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    ANSWER GENERATION                              |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | SQL Answer Pipeline                                       |   |
|   | (sql_answer.run)                                          |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Prompts used:                                                   |
|   - SQL Answer System Prompt (Section 2.10)                      |
|   - SQL Answer User Prompt (Section 2.11)                        |
|                                                                   |
|   Supports streaming response via SSE                            |
+------------------------------------------------------------------+
                                  |
                                  v
                    Natural Language Answer
                    (Markdown formatted, streaming)
```

### Data Flow Details

#### SQL Answer Input

```python
{
    "query": "What are the top 3 products by revenue?",
    "sql": "SELECT product_name, SUM(revenue) as total FROM sales GROUP BY product_name ORDER BY total DESC LIMIT 3",
    "sql_data": {
        "columns": ["product_name", "total"],
        "data": [
            ["Widget Pro", 125000],
            ["Gadget Plus", 98000],
            ["Smart Device", 87500]
        ]
    },
    "language": "English",
    "current_time": "2024-01-15 10:30:00",
    "custom_instruction": ""
}
```

#### SQL Answer Output (Streaming)

```markdown
Based on your data, here are the top 3 products by revenue:

1. **Widget Pro** - $125,000 in total revenue
2. **Gadget Plus** - $98,000 in total revenue
3. **Smart Device** - $87,500 in total revenue

Widget Pro leads with the highest revenue, followed by Gadget Plus and Smart Device.
```

---

## 6. SQL Correction Pipeline

**Service:** `SqlCorrectionService`
**Location:** `wren-ai-service/src/web/v1/services/sql_corrections.py`

Corrects invalid SQL queries based on error messages.

### Pipeline Diagram

```
                    SQL Correction Request
                    (invalid_sql, error_message)
                                  |
                                  v
+------------------------------------------------------------------+
|                    TABLE EXTRACTION                               |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | SQL Tables Extraction                                     |   |
|   | (sql_tables_extraction.run)                               |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Extract table names referenced in the invalid SQL              |
|   Output: ["customers", "orders"]                                |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    SCHEMA RETRIEVAL                               |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | DB Schema Retrieval                                       |   |
|   | (db_schema_retrieval.run)                                 |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Retrieve schemas for the extracted tables                      |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    SQL CORRECTION                                 |
+------------------------------------------------------------------+
|                                                                   |
|   +----------------------------------------------------------+   |
|   | SQL Correction Pipeline                                   |   |
|   | (sql_correction.run)                                      |   |
|   +----------------------------------------------------------+   |
|                                                                   |
|   Prompts used:                                                   |
|   - SQL Correction System Prompt (Section 2.1)                   |
|   - SQL Correction User Prompt (Section 2.2)                     |
+------------------------------------------------------------------+
                                  |
                                  v
+------------------------------------------------------------------+
|                    VALIDATION                                     |
+------------------------------------------------------------------+
|                                                                   |
|   Execute corrected SQL to validate it works                     |
|   If still fails -> Return error with diagnosis                  |
+------------------------------------------------------------------+
                                  |
                                  v
                         Corrected SQL
```

### Data Flow Details

#### SQL Correction Input

```python
{
    "documents": [
        "CREATE TABLE customers (id INT, name VARCHAR, email VARCHAR)",
        "CREATE TABLE orders (id INT, customer_id INT, amount DECIMAL)"
    ],
    "sql_functions": ["SUM", "AVG", "COUNT", ...],
    "instructions": ["Use lowercase for table names"],
    "invalid_generation_result": {
        "sql": "SELECT name, total_amount FROM customers JOIN orders ON customer_id = id",
        "error": "Column 'total_amount' does not exist"
    }
}
```

#### SQL Correction Output

```python
{
    "sql": "SELECT c.name, SUM(o.amount) as total_amount FROM customers c JOIN orders o ON o.customer_id = c.id GROUP BY c.name"
}
```

---

