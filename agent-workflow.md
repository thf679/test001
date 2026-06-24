# Agent Workflow: DoctorSearch Multi-Agent RAG System

> **Last Updated**: April 24, 2026  
> **Version**: 3.0 (with Response Validation Agent)

---

## Overview

The DoctorSearch system uses a **5-agent pipel              ine** to transform natural language patient queries into conversational answers:

1. **Planner Agent** - Query classification and language detection
2. **Intent Analysis Agent** - Knowledge base retrieval and entity extraction
3. **SQL Generation Agent** - SQL query construction
4. **Patient Service Agent** - Natural language response generation
5. **Response Validation Agent** - Hallucination detection and response correction

---

## High-Level Workflow Diagram

```mermaid
flowchart TB
    Start([Patient Query])
    Start --> Planner

    Planner["🤖 Planner Agent\nqwen-flash"]
    Planner -->|"Language · Complexity · Intent"| Intent

    Intent["🔍 Intent Analysis Agent\nqwen-plus"]
    Intent -->|"Hybrid Search: top-20 chunks · Semantic Rerank: top-10 · Entities & Views"| SQL

    SQL["💾 SQL Generation Agent\nqwen3-max"]
    SQL -->|"SQL Query"| DB

    DB[("🗄️ PostgreSQL\npgvector · PostGIS")]
    DB -->|"Query Results"| Service

    Service["💬 Patient Service Agent\nqwen-plus"]
    Service -->|"Draft Answer"| Validation

    Validation["🛡️ Response Validation Agent\nqwen-flash"]
    Validation --> Answer(["✅ Validated Answer"])

    style Start fill:#e1f5ff,stroke:#4a90d9
    style Answer fill:#d4edda,stroke:#4aad72
    style Planner fill:#fff3cd,stroke:#e6b800
    style Intent fill:#f8d7da,stroke:#d9534f
    style SQL fill:#d1ecf1,stroke:#31b0d5
    style DB fill:#e2e3e5,stroke:#888
    style Service fill:#d4edda,stroke:#4aad72
    style Validation fill:#e8d5f5,stroke:#9b59b6
```

### Agent Function Reference

| # | Agent | Model | Key Functions | Output Type |
|---|-------|-------|---------------|-------------|
| 1 | 🤖 **Planner Agent** | `qwen-flash` | `execute()` → language detection (EN/zh-TW/zh-CN), complexity analysis (simple/complex), intent classification (location/service/hours), result limit determination | `PlannerOutput` |
| 2 | 🔍 **Intent Analysis Agent** | `qwen-plus` | `_generate_embedding()` — vector search<br>`hybrid_search()` — BM25 + vector top-20<br>`_semantic_rerank()` — LLM rescore top-10<br>`_extract_entities()` — district & services<br>`_aggregate_metadata()` — views needed | `IntentAnalysisOutput` |
| 3 | 💾 **SQL Generation Agent** | `qwen3-max` | `_generate_from_template()` — KB SQL templates<br>`_generate_from_llm()` — LLM SQL synthesis<br>`_validate_sql_syntax()` — syntax check<br>`_fix_column_quoting()` — schema correction<br>`_validate_and_fix_coordinates()` — spatial QA | `SQLGenerationOutput` |
| DB | 🗄️ **PostgreSQL** | pgvector · PostGIS | `ChunkRepository.hybrid_search()`<br>`cursor.execute(parameterized query)`<br>EPPPS views · knowledge_base schema | `List[Dict]` |
| 4 | 💬 **Patient Service Agent** | `qwen-plus` | `_generate_successful_response()`<br>`_format_results()` — structure data<br>`_build_user_prompt()` — language-aware prompt<br>`_generate_no_results_response()`<br>`_generate_summary()` | `PatientServiceOutput` |
| 5 | 🛡️ **Response Validation Agent** | `qwen-flash` | `_check_service_hallucinations()`<br>`_check_distance_hallucinations()`<br>`_check_name_translations()`<br>`_correct_response_with_llm()` | `ValidationResult` |

---

## Detailed Agent Pipeline

### 1. Planner Agent

**Purpose**: Query classification and routing decision

**Input**:
```json
{
  "patient_question": "中環有邊啲診所提供針灸服務？"
}
```

**Processing**:
- Language detection (EN, zh-TW, zh-CN)
- Complexity analysis (simple, complex)
- Intent classification (location, service, hours, price)
- Result limit determination

**Output**:
```json
{
  "language": "zh-TW",
  "complexity": "simple",
  "intents": ["location", "service"],
  "result_limit": 20,
  "remarks": "Location-based service query"
}
```

**Model**: `qwen-turbo-0624` (fast, low-cost)  
**Latency**: ~100-200ms  
**Cost**: ~100 tokens

---

### 2. Intent Analysis Agent

**Purpose**: Retrieve relevant knowledge base chunks and extract entities

**Input**:
```json
{
  "patient_question": "中環有邊啲診所提供針灸服務？",
  "planner_output": {
    "language": "zh-TW",
    "complexity": "simple",
    "intents": ["location", "service"]
  }
}
```

**Processing**:
- **Step 1: Hybrid Search** - BM25 + vector similarity on knowledge base (retrieve top 20 candidates)
- **Step 2: Semantic Reranking** - LLM-based relevance scoring (rerank to top 10)
- **Step 3: Entity Extraction** - District code (CW), service type (Acupuncture)
- **Step 4: View Selection** - Determine which database views to query

**Output**:
```json
{
  "district_code": "CW",
  "district_name": "Central",
  "services": ["Acupuncture"],
  "views_needed": ["generalContacts", "services"],
  "chunks": [
    {
      "chunk_id": "services_chunk_12",
      "content": "Acupuncture services available...",
      "hybrid_score": 0.75,
      "rerank_score": 0.92,
      "combined_score": 0.87,
      "metadata": {
        "file_type": "services",
        "section_h2": "2. SERVICE-TYPE SEARCH INTENTS",
        "section_h3": "2.3 Search by Specific Medical Service",
        "section_number": "2.3",
        "has_sql_examples": true,
        "sql_example_count": 2,
        "sql_templates": [
          {
            "tables": ["EPPPS.v_practice_services_summary"],
            "has_join": false,
            "has_where": true,
            "estimated_complexity": "simple",
            "sql_text": "SELECT practice_name, services FROM..."
          }
        ],
        "intent_category": "service",
        "complexity": "medium",
        "keywords": ["acupuncture", "中醫", "针灸"],
        "languages_supported": ["en", "zh-TW", "zh-CN"]
      }
    }
  ],
  "metadata": {
    "initial_chunks": 20,
    "reranked_chunks": 10,
    "avg_rerank_score": 0.85,
    "sql_templates_available": 8,
    "primary_file_types": ["services", "generalContacts"]
  },
  "remarks": "Found 10 reranked chunks with SQL templates"
}
```

**Metadata Usage in Entity Extraction**:
- **`file_type`** → Determines which database views to query
- **`keywords[]`** → Validates entity extraction (e.g., "acupuncture" confirms service type)
- **`intent_category`** → Confirms query intent matches retrieved chunks
- **`sql_templates[]`** → Provides SQL structure hints to SQL Generation Agent
- **`section_h2/h3`** → Provides hierarchical context for better understanding
- **`complexity`** → Influences SQL generation approach (simple vs complex joins)
- **`languages_supported`** → Validates multilingual query support

**Model**: `qwen-max-latest` (high accuracy for reranking)  
**Latency**: ~400-700ms (includes DB search + reranking)  
**Cost**: ~800 tokens (hybrid search + reranking) + DB query

---

### 2.5. Semantic Reranking (NEW)

**Purpose**: Improve chunk retrieval precision using LLM-based relevance scoring

**When**: After hybrid search, before entity extraction (within Intent Analysis Agent)

**Process**:
1. **Initial Retrieval**: Hybrid search returns 20 candidate chunks
2. **LLM Scoring**: Each chunk scored 0.0-1.0 for relevance to patient question
3. **Score Combination**: `combined_score = 0.3 × hybrid_score + 0.7 × rerank_score`
4. **Reranking**: Sort by combined score, return top 10

**Example Reranking**:

**Before Reranking** (hybrid search, top 5):
```json
[
  {"chunk_id": "C1", "content": "General district info...", "hybrid_score": 0.82},
  {"chunk_id": "C2", "content": "Acupuncture pricing...", "hybrid_score": 0.79},
  {"chunk_id": "C3", "content": "District boundaries...", "hybrid_score": 0.77},
  {"chunk_id": "C4", "content": "Central practices with acupuncture...", "hybrid_score": 0.75},
  {"chunk_id": "C5", "content": "MTR station list...", "hybrid_score": 0.73}
]
```

**After Reranking** (LLM relevance, top 5):
```json
[
  {"chunk_id": "C4", "hybrid": 0.75, "rerank": 0.95, "combined": 0.89, "content": "Central practices with acupuncture..."},
  {"chunk_id": "C2", "hybrid": 0.79, "rerank": 0.88, "combined": 0.85, "content": "Acupuncture pricing..."},
  {"chunk_id": "C1", "hybrid": 0.82, "rerank": 0.70, "combined": 0.74, "content": "General district info..."},
  {"chunk_id": "C6", "hybrid": 0.68, "rerank": 0.82, "combined": 0.78, "content": "Acupuncture services details..."},
  {"chunk_id": "C3", "hybrid": 0.77, "rerank": 0.40, "combined": 0.51, "content": "District boundaries..."}
]
```

**Key Improvements**:
- C4 moved from #4 to #1 (most relevant to "acupuncture in Central")
- C6 moved into top 5 (wasn't in initial top 5, but highly relevant)
- C3 and C5 demoted (lexically similar but not semantically relevant)

**Benefits**:
- **Precision**: LLM understands semantic relevance better than keyword/vector matching
- **Context-Aware**: Scores chunks based on actual question intent
- **Flexible**: Can be disabled via configuration for A/B testing

**Trade-offs**:
- **Latency**: +100-200ms per query
- **Cost**: +$0.001 per query (LLM API call)

**Model**: `qwen-turbo-0624` (fast, cheap for scoring)  
**Latency**: ~100-200ms  
**Cost**: ~300 tokens

---

### 3. SQL Generation Agent

**Purpose**: Generate executable SQL query from intent analysis

**Input**:
```json
{
  "patient_question": "中環有邊啲診所提供針灸服務？",
  "intent_output": {
    "district_code": "CW",
    "services": ["Acupuncture"],
    "views_needed": ["generalContacts", "services"]
  }
}
```

**Processing**:
- **View Selection**: Choose appropriate database views
- **JOIN Construction**: Build multi-view joins if needed
- **WHERE Clauses**: Apply filters (district, service, hours)
- **Terminal Proximity**: Add distance calculations if MTR proximity needed

**Output**:
```json
{
  "status": "SUCCESS",
  "sql_query": "SELECT p.practice_code, p.practice_name_chi, p.address, s.service_name FROM v_practice_generalcontacts_summary p JOIN v_practice_services_summary s ON p.practice_code = s.practice_code WHERE p.district_code = 'CW' AND s.service_name LIKE '%Acupuncture%' LIMIT 20",
  "views_used": ["generalContacts", "services"],
  "explanation": "Joining generalContacts and services to filter by district and service type"
}
```

**Model**: `qwen-max-latest` (complex reasoning)  
**Latency**: ~400-600ms  
**Cost**: ~1000 tokens

---

### 4. Database Execution

**Purpose**: Execute SQL query against PostgreSQL

**Input**: SQL query from SQL Generation Agent

**Processing**:
- Execute parameterized query (prevent SQL injection)
- Fetch results as JSON objects
- Handle errors gracefully

**Output**:
```json
[
  {
    "practice_code": "P001",
    "practice_name_chi": "陳醫生中醫診所",
    "address": "中環德輔道中123號",
    "phone": "2345-6789",
    "services": ["針灸", "中藥"]
  },
  {
    "practice_code": "P002",
    "practice_name_chi": "中環康健中醫",
    "address": "中環皇后大道中456號",
    "phone": "2345-1234",
    "services": ["針灸", "推拿"]
  }
]
```

**Technology**: PostgreSQL 14+ with pgvector  
**Latency**: ~50-150ms  
**Views Used**:
- `v_practice_generalcontacts_summary` (practice info)
- `v_practice_services_summary` (services)
- `v_practice_fullOpenHours_summary` (hours)

---

### 5. Patient Service Agent (NEW)

**Purpose**: Generate natural language response from SQL results

**Input**:
```json
{
  "patient_question": "中環有邊啲診所提供針灸服務？",
  "language": "zh-TW",
  "sql_query": "SELECT ...",
  "query_results": [
    {
      "practice_name_chi": "陳醫生中醫診所",
      "address": "中環德輔道中123號",
      "phone": "2345-6789",
      "services": ["針灸", "中藥"]
    }
  ],
  "metadata": {
    "complexity": "simple",
    "views_used": ["generalContacts", "services"]
  }
}
```

**Processing**:
- **Result Formatting**: Structure data for readability
- **Language Matching**: Generate response in query language
- **Context Generation**: Add helpful summaries
- **Error Handling**: Graceful fallbacks for empty/error results

**Output**:
```json
{
  "status": "success",
  "answer": "我在中環搵到2間提供針灸服務嘅診所：\n\n1. 陳醫生中醫診所\n   地址：中環德輔道中123號\n   電話：2345-6789\n   服務：針灸、中藥\n\n2. 中環康健中醫\n   地址：中環皇后大道中456號\n   電話：2345-1234\n   服務：針灸、推拿\n\n你可以直接致電預約，或者去診所睇下係咪有walk-in服務。",
  "result_count": 2,
  "summary": "找到2間診所",
  "formatted_results": [
    {
      "practice_name": "陳醫生中醫診所",
      "address": "中環德輔道中123號",
      "district": "Central",
      "phone": "2345-6789",
      "services": ["針灸", "中藥"]
    }
  ]
}
```

**Model**: `qwen-max-latest` (natural language generation)  
**Latency**: ~300-500ms  
**Cost**: ~800 tokens

---

## Chunk Metadata Structure & Usage

Each knowledge base chunk contains rich metadata that flows through the agent pipeline to improve query processing.

### Metadata Schema

```json
{
  // Structural Metadata
  "file_type": "generalContacts | services | openingHours | combined_intents | district_reference",
  "section_h2": "High-level section heading",
  "section_h3": "Sub-section heading",
  "section_h4": "Detail-level heading",
  "section_number": "1.2",
  "source_file": "KB_patient_intents_generalContacts.md",
  
  // SQL Template Metadata
  "has_sql_examples": true,
  "sql_example_count": 2,
  "sql_templates": [
    {
      "example_number": 1,
      "sql_text": "SELECT ... FROM ... WHERE ...",
      "sql_type": "SELECT",
      "tables": ["EPPPS.v_practice_generalContacts_summary"],
      "has_join": false,
      "has_where": true,
      "has_limit": false,
      "has_order_by": true,
      "estimated_complexity": "simple | medium | complex",
      "is_valid": true,
      "placeholders": ["[DISTRICT]", "[SERVICE_TYPE]"]
    }
  ],
  "sql_complexity": "simple | medium | complex",
  
  // Intent & Classification Metadata
  "intent_category": "location | service | hours | general | contact",
  "complexity": "simple | medium | complex",
  "keywords": ["practice", "clinic", "acupuncture", "district_code"],
  "languages_supported": ["en", "zh-TW", "zh-CN"]
}
```

### Metadata Flow Through Agent Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│ Planner Agent                                                   │
│ ❌ No metadata used (pure classification)                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ Intent Analysis Agent                                           │
│ ✅ Metadata Retrieved & Analyzed                                │
│                                                                 │
│ Uses:                                                           │
│ • file_type → Determine which views to query                   │
│ • keywords[] → Validate entity extraction                      │
│ • intent_category → Confirm query intent match                 │
│ • languages_supported → Verify multilingual support            │
│ • section_h2/h3 → Provide context for entity extraction        │
│                                                                 │
│ Passes to SQL Agent:                                            │
│ • All chunks with full metadata                                │
│ • Aggregated: primary_file_types, sql_templates_available      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ SQL Generation Agent                                            │
│ ✅ Metadata Heavily Used                                        │
│                                                                 │
│ Uses:                                                           │
│ • sql_templates[] → Extract SQL structure patterns             │
│ • tables[] → Determine which tables/views to query             │
│ • has_join → Decide if JOIN is needed                          │
│ • estimated_complexity → Choose simple/complex query approach  │
│ • placeholders[] → Identify template variables to fill         │
│ • file_type → Map to database view names                       │
│                                                                 │
│ Example:                                                        │
│ If chunk metadata shows:                                        │
│   file_type: "services"                                         │
│   tables: ["v_practice_services_summary"]                      │
│   has_join: false                                               │
│ → SQL Agent generates simple SELECT from services view          │
│                                                                 │
│ If multiple chunks have different file_types:                   │
│   ["generalContacts", "services"]                               │
│ → SQL Agent generates JOIN between views                        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ Patient Service Agent                                           │
│ ⚠️  Minimal metadata usage (focuses on results)                │
│                                                                 │
│ Uses:                                                           │
│ • complexity → Adjust response detail level                     │
│ • intent_category → Contextualize response                     │
└─────────────────────────────────────────────────────────────────┘
```

### Metadata Usage Examples

#### Example 1: Simple Location Query

**Query**: "doctors in Central"

**Chunks Retrieved** (Intent Analysis Agent):
```json
[
  {
    "chunk_id": "GC_1.1",
    "content": "Search by District Name...",
    "metadata": {
      "file_type": "generalContacts",
      "intent_category": "location",
      "complexity": "simple",
      "sql_templates": [
        {
          "tables": ["EPPPS.v_practice_generalContacts_summary"],
          "has_join": false,
          "has_where": true,
          "estimated_complexity": "simple"
        }
      ]
    }
  }
]
```

**SQL Agent Decision** (using metadata):
- ✅ `file_type: "generalContacts"` → Use `v_practice_generalContacts_summary` view
- ✅ `has_join: false` → No JOIN needed (single view)
- ✅ `estimated_complexity: "simple"` → Generate straightforward WHERE clause
- ✅ `tables[]` → Confirms table name

**Generated SQL**:
```sql
SELECT practice_name_eng, address_eng, telephone
FROM "EPPPS".v_practice_generalContacts_summary
WHERE district_code = 'CW'
  AND practice_status = 'A';
```

---

#### Example 2: Complex Multi-Criteria Query

**Query**: "acupuncture clinics in Tsim Sha Tsui open on weekends"

**Chunks Retrieved** (Intent Analysis Agent):
```json
[
  {
    "chunk_id": "GC_1.2",
    "metadata": {
      "file_type": "generalContacts",
      "intent_category": "location",
      "sql_templates": [{"tables": ["v_practice_generalContacts_summary"]}]
    }
  },
  {
    "chunk_id": "SV_2.3",
    "metadata": {
      "file_type": "services",
      "intent_category": "service",
      "sql_templates": [{"tables": ["v_practice_services_summary"]}]
    }
  },
  {
    "chunk_id": "OH_3.1",
    "metadata": {
      "file_type": "openingHours",
      "intent_category": "hours",
      "sql_templates": [{"tables": ["v_practice_fullOpenHours_summary"], "has_join": true}]
    }
  }
]
```

**SQL Agent Decision** (using metadata):
- ✅ Multiple `file_type` values → Need JOIN across 3 views
- ✅ `has_join: true` in one chunk → Confirms JOIN is needed
- ✅ `tables[]` from all chunks → `[generalContacts, services, openingHours]`
- ✅ `estimated_complexity` → Aggregate shows "complex" query needed

**Generated SQL**:
```sql
SELECT 
    gc.practice_name_eng,
    gc.address_eng,
    gc.telephone,
    s.service_name,
    oh.opening_hours
FROM "EPPPS".v_practice_generalContacts_summary gc
JOIN "EPPPS".v_practice_services_summary s
    ON gc."PRACTICE_ID" = s."PRACTICE_ID"
JOIN "EPPPS".v_practice_fullOpenHours_summary oh
    ON gc."PRACTICE_ID" = oh."PRACTICE_ID"
WHERE gc.district_code = 'YTM'
  AND s.service_name LIKE '%Acupuncture%'
  AND oh.day_of_week IN ('Saturday', 'Sunday')
  AND gc.practice_status = 'A';
```

---

#### Example 3: Metadata-Driven SQL Template Reuse

**Chunk Metadata with SQL Template**:
```json
{
  "chunk_id": "GC_10.1",
  "metadata": {
    "file_type": "generalContacts",
    "section_h2": "10. ADVANCED FILTERING COMBINATIONS",
    "section_h3": "10.1 Comprehensive Practice Filter",
    "sql_templates": [
      {
        "sql_text": "SELECT ... WHERE district_name_eng ILIKE '%[DISTRICT]%' AND practice_name_eng ILIKE '%[NAME_KEYWORD]%' ...",
        "placeholders": ["[DISTRICT]", "[NAME_KEYWORD]", "[PRACTICE_TYPE]"],
        "has_where": true,
        "estimated_complexity": "medium"
      }
    ]
  }
}
```

**SQL Agent Usage**:
1. Extract `sql_text` as template
2. Identify `placeholders`: `[DISTRICT]`, `[NAME_KEYWORD]`, `[PRACTICE_TYPE]`
3. Fill placeholders with extracted entities:
   - `[DISTRICT]` → "Central"
   - `[NAME_KEYWORD]` → "clinic"
   - `[PRACTICE_TYPE]` → "GP"
4. Generate final SQL based on template structure

**Benefits**:
- Faster SQL generation (template reuse)
- Consistent SQL structure
- Proven query patterns from knowledge base

---

### Metadata Aggregation in Intent Analysis Output

The Intent Analysis Agent aggregates metadata across all retrieved chunks:

```json
{
  "chunks": [...],  // Individual chunks with metadata
  "metadata": {
    // Aggregated from all chunks
    "initial_chunks": 20,
    "reranked_chunks": 10,
    "avg_rerank_score": 0.85,
    
    // NEW: Metadata aggregation
    "sql_templates_available": 8,           // Total SQL templates across chunks
    "primary_file_types": ["services", "generalContacts", "openingHours"],
    "intent_categories": ["service", "location", "hours"],
    "complexity_distribution": {
      "simple": 3,
      "medium": 5,
      "complex": 2
    },
    "joins_required": true,                 // Based on file_type diversity
    "has_sql_examples": true,
    "multilingual_support": true            // All chunks support zh-TW, zh-CN, en
  }
}
```

This aggregated metadata helps the SQL Generation Agent make informed decisions:
- **`joins_required`** → Determines if JOIN is necessary
- **`complexity_distribution`** → Chooses appropriate SQL generation strategy
- **`sql_templates_available`** → Decides whether to use template or generate from scratch
- **`primary_file_types`** → Maps to database view names

---

### Benefits of Metadata-Driven Approach

1. **Faster SQL Generation**: Reuse proven SQL templates from metadata
2. **Better Accuracy**: Metadata validates entity extraction and intent classification
3. **Complexity Handling**: Metadata guides simple vs complex query decisions
4. **Template Filling**: Placeholders in SQL templates reduce hallucination
5. **Multi-View Intelligence**: `file_type` metadata drives JOIN decisions
6. **Quality Assurance**: `is_valid` flag ensures only tested SQL patterns are used

---

## Complete Data Flow Example

### Example Query: "acupuncture clinics near Tsim Sha Tsui MTR open on weekends"

```mermaid
sequenceDiagram
    participant User
    participant Planner
    participant Intent
    participant SQL
    participant DB
    participant Service
    
    User->>Planner: "acupuncture clinics near TST MTR open on weekends"
    
    Planner->>Planner: Detect language: EN<br/>Complexity: complex<br/>Intents: location, service, hours
    Planner-->>Intent: language=EN, complexity=complex
    
    Intent->>Intent: Hybrid search KB<br/>Extract: district=YTM, service=Acupuncture<br/>Terminal: Tsim Sha Tsui
    Intent->>DB: hybrid_search("acupuncture tsim sha tsui", top_k=20)
    DB-->>Intent: [20 chunks with metadata]
    Intent->>Intent: Rerank to top 10<br/>Analyze metadata: file_types, sql_templates<br/>Aggregate: joins_required=true
    Intent-->>SQL: district=YTM, services=[Acupuncture], terminal=TST, hours=weekend<br/>+ 10 chunks with metadata<br/>+ aggregated: file_types=[generalContacts,services,openingHours]
    
    SQL->>SQL: Extract SQL templates from metadata<br/>Detect 3 file_types → JOIN needed<br/>Generate multi-view SQL with placeholders filled
    SQL-->>DB: Execute SQL
    
    DB->>DB: Run query with JOINs and filters
    DB-->>Service: [3 practices with full details]
    
    Service->>Service: Format results in English<br/>Generate conversational answer<br/>Highlight weekend hours
    Service-->>User: "I found 3 acupuncture clinics near Tsim Sha Tsui MTR...<br/>All are open on Saturdays from 9:00-17:00..."
```

**Total Latency**: ~1200-2000ms  
**Total Cost**: ~2500 tokens (~$0.01 USD)

---

## Agent Interface Contracts

### BaseAgent Abstract Class

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Generic, TypeVar

InputT = TypeVar('InputT')
OutputT = TypeVar('OutputT')

class BaseAgent(ABC, Generic[InputT, OutputT]):
    """
    Base agent class with A2A-compatible interface.
    All agents extend this class.
    """
    
    @abstractmethod
    async def execute(self, input: InputT) -> OutputT:
        """Execute agent logic."""
        pass
    
    @property
    @abstractmethod
    def name(self) -> str:
        """Agent identifier."""
        pass
```

### Agent Inputs/Outputs

| Agent | Input Type | Output Type |
|-------|-----------|-------------|
| Planner | `PlannerInput` | `PlannerOutput` |
| Intent Analysis | `IntentAnalysisInput` | `IntentAnalysisOutput` |
| SQL Generation | `SQLGenerationInput` | `SQLGenerationOutput` |
| Patient Service | `PatientServiceInput` | `PatientServiceOutput` |

---

## Error Handling Flow

```mermaid
flowchart TB
    Query[Patient Query] --> Planner
    
    Planner --> |Success| Intent
    Planner --> |Error| ErrorResponse[Error Response:<br/>"Please try again"]
    
    Intent --> |Success| SQL
    Intent --> |No Chunks| NoResults[No Results Response:<br/>"No matching practices"]
    
    SQL --> |Success| DB
    SQL --> |Error| ErrorResponse
    
    DB --> |Success| Service
    DB --> |Empty Results| NoResults
    DB --> |SQL Error| ErrorResponse
    
    Service --> |Success| Answer[Natural Language Answer]
    Service --> |Error| ErrorResponse
    
    style Answer fill:#d4edda
    style ErrorResponse fill:#f8d7da
    style NoResults fill:#fff3cd
```

---

## Performance Benchmarks

| Query Type | Agent Pipeline Latency | Database Query | Total Latency | Reranking Overhead |
|-----------|------------------------|----------------|---------------|-------------------|
| Simple (location only) | 900-1400ms | 50-100ms | 950-1500ms | +100-200ms |
| Medium (location + service) | 1100-1700ms | 100-200ms | 1200-1900ms | +100-200ms |
| Complex (multi-criteria) | 1400-2200ms | 200-400ms | 1600-2600ms | +200-300ms |

**Target**: <500ms p95 for simple queries, <2000ms p95 for complex queries

**Reranking Impact**:
- **Latency**: +100-300ms per query (depending on complexity)
- **Precision**: +15-25% improvement in precision@10
- **Cost**: +$0.001 per query (LLM API call for scoring)
- **Quality**: Better chunk selection → Better SQL generation → Better final results

---

## Future: A2A Migration (Phase 3)

In Phase 3, agents will be deployed as **independent microservices** using the Google ADK A2A protocol:

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Planner    │      │    Intent    │      │     SQL      │      │   Patient    │
│   Service    │ A2A  │   Analysis   │ A2A  │  Generation  │ A2A  │   Service    │
│   :8001      │─────▶│   Service    │─────▶│   Service    │─────▶│   Service    │
│              │      │   :8002      │      │   :8003      │      │   :8004      │
└──────────────┘      └──────────────┘      └──────────────┘      └──────────────┘
```

**Benefits**:
- Independent scaling per agent
- Language-agnostic (Python, TypeScript, Go)
- Different teams can own different agents
- Fault isolation and circuit breaking

---

## References

- **Design Document**: `/openspec/changes/poc-to-production-conversion/design.md`
- **Tasks Checklist**: `/openspec/changes/poc-to-production-conversion/tasks.md`
- **Agent Code**: `/src/core/agents/`
- **Knowledge Base**: `/knowledge-base/patient-intents/`

---

**Document Status**: ✅ Ready for Implementation  
**Last Review**: January 28, 2026  
**Next Review**: After Phase 1-2 Completion
