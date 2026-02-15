# System Design Document: Hindsight — AI-Powered Institutional Memory System

## 1. Document Information

| Field | Value |
|-------|-------|
| Document Title | System Design Document - Hindsight |
| Version | 1.0 |
| Date | February 15, 2026 |
| Status | Draft for Review |
| Author | Software Architecture Team |
| Project Phase | Design & Planning |
| Classification | Internal |

## 2. System Overview

### 2.1 Purpose

Hindsight is an AI-powered institutional memory platform designed to capture, index, and surface historical knowledge from software development teams. The system addresses the critical problem of knowledge loss in scaling development organizations by mining Git repositories, pull requests, and issue discussions to build an intelligent, searchable knowledge base.

The platform operates in two primary modes:

1. **Proactive Mode**: Surfaces relevant historical solutions during active development through semantic code search
2. **Preventive Mode**: Detects code patterns matching historical bugs during code review processes

### 2.2 Architectural Approach

Hindsight follows a microservices-inspired architecture with clear separation of concerns:

- **Event-driven ingestion pipeline** for processing repository data asynchronously
- **Hybrid storage architecture** combining relational databases for structured metadata and vector databases for semantic embeddings
- **RESTful API layer** providing unified access to all system capabilities
- **Pluggable AI/ML components** allowing model upgrades without system redesign
- **Stateless service design** enabling horizontal scalability
- **Incremental processing** to minimize computational overhead and maintain freshness

The architecture prioritizes modularity, scalability, and maintainability while supporting rapid iteration during the MVP phase.

## 3. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │
│  │   Web UI     │  │  IDE Plugin  │  │  CLI Tool    │                 │
│  │  (React)     │  │  (VS Code)   │  │              │                 │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                 │
└─────────┼──────────────────┼──────────────────┼──────────────────────────┘
          │                  │                  │
          └──────────────────┼──────────────────┘
                             │
                    ┌────────▼────────┐
                    │   API GATEWAY   │
                    │    (FastAPI)    │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌────────▼────────┐  ┌───────▼────────┐
│   Repository   │  │   Semantic      │  │   Preventive   │
│   Ingestion    │  │   Search        │  │   Analysis     │
│   Service      │  │   Service       │  │   Engine       │
└───────┬────────┘  └────────┬────────┘  └───────┬────────┘
        │                    │                    │
        │           ┌────────▼────────┐           │
        │           │   Embedding &   │           │
        └──────────►│   Processing    │◄──────────┘
                    │   Pipeline      │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌────────▼────────┐  ┌───────▼────────┐
│   PostgreSQL   │  │   Vector DB     │  │   Redis        │
│   (Metadata)   │  │   (FAISS/       │  │   (Cache)      │
│                │  │   Pinecone)     │  │                │
└────────────────┘  └─────────────────┘  └────────────────┘
                             │
                    ┌────────▼────────┐
                    │   Object Store  │
                    │   (S3/GCS)      │
                    │   (Raw Data)    │
                    └─────────────────┘
```


## 4. Architecture Components

### 4.1 Client Layer

**Web Dashboard (React/Next.js)**
- Primary interface for browsing institutional knowledge
- Semantic search interface with autocomplete and filters
- Repository management and configuration
- Analytics dashboard showing knowledge metrics
- User authentication and profile management

**IDE Plugin (VS Code Extension)**
- Real-time proactive suggestions during coding
- Inline display of similar historical solutions
- Quick access to semantic search from editor
- Code review integration for preventive alerts

**CLI Tool**
- Repository ingestion triggers
- Batch operations and administrative tasks
- CI/CD pipeline integration
- Automated testing and validation

### 4.2 API Gateway (FastAPI)

Central entry point for all client requests with the following responsibilities:

- **Request routing** to appropriate backend services
- **Authentication and authorization** using JWT tokens
- **Rate limiting** to prevent abuse (100 requests/minute per user)
- **Request validation** using Pydantic models
- **Response caching** for frequently accessed data
- **API versioning** (v1, v2) for backward compatibility
- **OpenAPI documentation** auto-generated from FastAPI schemas
- **CORS handling** for web client access
- **Request logging** and distributed tracing

Technology: FastAPI with Uvicorn ASGI server, running on Python 3.10+

### 4.3 Repository Ingestion Service

Responsible for extracting data from version control systems and issue trackers.

**Key Responsibilities:**
- Connect to Git repositories via GitHub/GitLab/Bitbucket APIs
- Clone repositories and extract commit history
- Parse code diffs and extract changed files
- Fetch pull request metadata, reviews, and comments
- Retrieve issue discussions and resolutions
- Handle incremental updates (only new data since last sync)
- Manage API rate limits with exponential backoff
- Store raw data in object storage for reprocessing

**Processing Pipeline:**
1. Repository registration and credential validation
2. Initial full clone or incremental fetch
3. Commit-by-commit traversal with metadata extraction
4. Code parsing using Tree-sitter for AST generation
5. Diff analysis to identify changed code blocks
6. Enqueue extracted data for embedding generation

**Technology Stack:**
- Python with GitPython, PyGithub, python-gitlab libraries
- Tree-sitter for multi-language code parsing
- Celery for asynchronous task processing
- RabbitMQ or Redis as message broker

### 4.4 Embedding & Processing Layer

Core AI/ML pipeline for transforming raw code and text into searchable embeddings.

**Embedding Pipeline:**
- **Input**: Code snippets, commit messages, PR descriptions, issue text
- **Preprocessing**: Code normalization, comment removal, tokenization
- **Embedding Generation**: Using OpenAI text-embedding-3-small (1536 dimensions)
- **Batch Processing**: Process 100 snippets per batch for efficiency
- **Storage**: Write embeddings to vector database with metadata references

**Clustering Pipeline:**
- **Bug Pattern Extraction**: Identify commits that fix bugs (keywords: "fix", "bug", "issue")
- **Feature Engineering**: Extract code metrics (complexity, LOC, file type)
- **Dimensionality Reduction**: Apply UMAP or PCA for visualization
- **Clustering**: Use DBSCAN or K-Means to group similar bug patterns
- **Pattern Labeling**: Use LLM (GPT-4o) to generate human-readable cluster descriptions
- **Storage**: Save cluster assignments and centroids to PostgreSQL

**Incremental Indexing:**
- Track last processed commit SHA per repository
- Process only new commits since last sync
- Update existing embeddings if code snippets are modified
- Recompute cluster assignments periodically (weekly)
- Maintain version history of embeddings for rollback

**Technology Stack:**
- LangChain for LLM orchestration
- OpenAI API for embeddings and reasoning
- Scikit-learn for clustering algorithms
- NumPy and Pandas for data manipulation
- FAISS or Pinecone for vector storage and similarity search

### 4.5 Knowledge Base / Vector Store

Hybrid storage architecture optimizing for different data access patterns.

**Vector Database (FAISS or Pinecone):**
- Stores code embeddings (1536-dimensional vectors)
- Supports approximate nearest neighbor (ANN) search
- Indexed using HNSW (Hierarchical Navigable Small World) algorithm
- Partitioned by repository for access control
- Typical query latency: <100ms for top-10 results

**Configuration:**
- FAISS: Self-hosted, GPU-accelerated, suitable for MVP
- Pinecone: Managed service, better for production scale
- Index type: HNSW with M=16, efConstruction=200
- Distance metric: Cosine similarity

### 4.6 Preventive Analysis Engine

Real-time code review analysis service detecting risky patterns.

**Pattern Detection Logic:**
1. Receive pull request diff from webhook or API call
2. Extract changed code blocks using Tree-sitter
3. Generate embeddings for each changed function/class
4. Query vector database for similar historical bug patterns
5. Filter results by similarity threshold (>0.85 cosine similarity)
6. Rank matches by recency, severity, and team relevance
7. Generate natural language explanations using LLM
8. Return structured alerts with confidence scores

**Risk Scoring Algorithm:**
```
risk_score = (similarity * 0.4) + (recency_weight * 0.3) + 
             (severity * 0.2) + (frequency * 0.1)

where:
- similarity: cosine similarity (0-1)
- recency_weight: 1.0 if <6 months, 0.5 if <1 year, 0.2 otherwise
- severity: bug impact (critical=1.0, high=0.7, medium=0.4, low=0.2)
- frequency: number of times pattern occurred / 10 (capped at 1.0)
```

**Alert Generation:**
- Threshold: risk_score > 0.6 triggers alert
- Include: similar code snippet, bug description, fix applied, PR link
- Actionable: Suggest specific code changes based on historical fix

### 4.7 Data Layer

**PostgreSQL (Relational Database):**
- Stores structured metadata (repositories, commits, users, patterns)
- Handles transactional operations (user management, access control)
- Maintains referential integrity across entities
- Supports full-text search on commit messages and descriptions

**Redis (Cache Layer):**
- Caches frequently accessed search results (TTL: 1 hour)
- Stores user session data
- Rate limiting counters
- Real-time analytics aggregations

**Object Storage (S3/GCS):**
- Raw repository data (cloned repos, large files)
- Backup of embeddings for disaster recovery
- Audit logs and system metrics
- Model artifacts and checkpoints

### 4.8 Dashboard & Analytics

**Developer Dashboard Features:**
- **Search Interface**: Semantic search with filters (date, author, repo, language)
- **Knowledge Browser**: Navigate by project, time period, or topic
- **Snippet Viewer**: Display code with syntax highlighting and version history
- **Pattern Explorer**: Visualize bug pattern clusters with interactive charts
- **Personal Insights**: Show user's contribution to knowledge base
- **Team Analytics**: Knowledge coverage, search trends, prevented bugs

**Technology:**
- React with TypeScript for type safety
- TanStack Query for data fetching and caching
- Recharts for data visualization
- Monaco Editor for code display
- Tailwind CSS for styling


## 5. API Design

### 5.1 Core API Endpoints

#### Repository Management

**POST /api/v1/repositories/ingest**
```json
Request:
{
  "repo_url": "https://github.com/org/repo",
  "access_token": "ghp_xxxxx",
  "branch": "main",
  "include_issues": true,
  "include_prs": true
}

Response:
{
  "job_id": "uuid-1234",
  "status": "queued",
  "estimated_time_minutes": 45,
  "repository_id": "repo-5678"
}
```

**GET /api/v1/repositories/{repo_id}/status**
```json
Response:
{
  "repository_id": "repo-5678",
  "status": "processing",
  "progress": 67,
  "commits_processed": 3420,
  "total_commits": 5100,
  "last_sync": "2026-02-15T10:30:00Z"
}
```

#### Semantic Search

**POST /api/v1/search/semantic**
```json
Request:
{
  "query": "how to handle database connection pooling",
  "query_type": "natural_language",
  "filters": {
    "repositories": ["repo-5678"],
    "languages": ["python", "javascript"],
    "date_range": {
      "start": "2025-01-01",
      "end": "2026-02-15"
    }
  },
  "limit": 10
}

Response:
{
  "results": [
    {
      "snippet_id": "snip-9012",
      "code": "def create_pool():\n    return psycopg2.pool.SimpleConnectionPool(...)",
      "similarity_score": 0.92,
      "context": {
        "file_path": "src/db/connection.py",
        "commit_sha": "abc123",
        "author": "jane.doe",
        "timestamp": "2025-11-20T14:22:00Z",
        "commit_message": "Add connection pooling for better performance"
      },
      "related_discussions": [
        {
          "type": "pull_request",
          "url": "https://github.com/org/repo/pull/234",
          "title": "Implement connection pooling"
        }
      ]
    }
  ],
  "total_results": 47,
  "query_time_ms": 156
}
```

**POST /api/v1/search/code**
```json
Request:
{
  "code_snippet": "async def fetch_user(user_id: int):\n    ...",
  "language": "python",
  "search_type": "similar_implementations",
  "limit": 5
}

Response:
{
  "results": [...],
  "suggestions": [
    "Consider adding error handling for database timeouts",
    "Similar pattern used in auth_service.py with caching"
  ]
}
```

#### Pull Request Analysis

**POST /api/v1/analyze-pr**
```json
Request:
{
  "pr_url": "https://github.com/org/repo/pull/456",
  "diff": "diff --git a/src/api.py...",
  "analysis_mode": "preventive"
}

Response:
{
  "analysis_id": "analysis-7890",
  "risk_score": 0.73,
  "alerts": [
    {
      "severity": "high",
      "confidence": 0.87,
      "pattern_id": "pattern-3456",
      "message": "Similar code pattern caused memory leak in commit abc123",
      "affected_files": ["src/api.py"],
      "line_numbers": [45, 67],
      "historical_context": {
        "bug_commit": "abc123",
        "bug_description": "Memory leak due to unclosed connections",
        "fix_commit": "def456",
        "fix_description": "Added context manager for connection handling"
      },
      "recommendation": "Use context manager (with statement) to ensure connections are closed",
      "example_fix": "with get_connection() as conn:\n    conn.execute(...)"
    }
  ],
  "safe_patterns": 12,
  "total_patterns_checked": 15
}
```

#### Knowledge Insights

**GET /api/v1/insights/repository/{repo_id}**
```json
Response:
{
  "repository_id": "repo-5678",
  "knowledge_metrics": {
    "total_snippets": 8420,
    "bug_patterns_identified": 127,
    "most_common_issues": [
      {
        "pattern_name": "Unclosed database connections",
        "occurrences": 23,
        "last_seen": "2025-09-12"
      }
    ],
    "top_contributors": [
      {"author": "jane.doe", "snippets": 1240},
      {"author": "john.smith", "snippets": 980}
    ]
  },
  "recent_activity": {
    "commits_last_week": 45,
    "prs_analyzed": 12,
    "bugs_prevented": 3
  }
}
```

**GET /api/v1/insights/developer/{user_id}**
```json
Response:
{
  "user_id": "user-1234",
  "personal_metrics": {
    "searches_performed": 156,
    "snippets_contributed": 340,
    "bugs_prevented": 8,
    "knowledge_reuse_rate": 0.42
  },
  "recommended_knowledge": [
    {
      "topic": "async/await patterns",
      "reason": "Based on your recent work in async_handler.py"
    }
  ]
}
```

#### Proactive Suggestions

**POST /api/v1/suggest/context**
```json
Request:
{
  "current_code": "def process_payment(amount, user_id):\n    # TODO: implement",
  "file_path": "src/payments/processor.py",
  "cursor_position": {"line": 2, "column": 4},
  "repository_id": "repo-5678"
}

Response:
{
  "suggestions": [
    {
      "type": "similar_implementation",
      "relevance_score": 0.89,
      "snippet": {
        "code": "def process_payment(amount, user_id):\n    validate_amount(amount)\n    user = get_user(user_id)\n    transaction = create_transaction(user, amount)\n    return charge_card(transaction)",
        "source": "src/billing/payment.py",
        "author": "jane.doe",
        "commit_sha": "xyz789"
      },
      "explanation": "Similar payment processing logic from billing module"
    },
    {
      "type": "best_practice",
      "relevance_score": 0.76,
      "message": "Consider adding idempotency key to prevent duplicate charges",
      "reference_pr": "https://github.com/org/repo/pull/123"
    }
  ]
}
```

### 5.2 Authentication Endpoints

**POST /api/v1/auth/login**
```json
Request:
{
  "email": "user@example.com",
  "password": "hashed_password"
}

Response:
{
  "access_token": "jwt_token",
  "refresh_token": "refresh_jwt",
  "expires_in": 3600,
  "user": {
    "id": "user-1234",
    "email": "user@example.com",
    "role": "developer"
  }
}
```

**POST /api/v1/auth/refresh**
```json
Request:
{
  "refresh_token": "refresh_jwt"
}

Response:
{
  "access_token": "new_jwt_token",
  "expires_in": 3600
}
```

### 5.3 Webhook Endpoints

**POST /api/v1/webhooks/github**
- Receives GitHub webhook events (push, pull_request, issues)
- Validates webhook signature
- Triggers incremental ingestion for new commits
- Initiates PR analysis for code review integration

**POST /api/v1/webhooks/gitlab**
- Similar to GitHub webhook handler
- Supports GitLab-specific event types


## 6. Processing Layer Details

### 6.1 Embedding Pipeline

**Architecture:**
```
Raw Code → Preprocessing → Chunking → Embedding → Vector DB
    ↓           ↓             ↓           ↓           ↓
Metadata → Normalization → Context → API Call → Index
```

**Step-by-Step Process:**

1. **Code Preprocessing**
   - Remove comments and docstrings (optional, configurable)
   - Normalize whitespace and indentation
   - Extract function/class signatures
   - Preserve semantic structure using AST

2. **Intelligent Chunking**
   - Function-level chunking: Each function becomes a snippet
   - Class-level chunking: Classes with <200 LOC kept together
   - File-level chunking: Small files (<100 LOC) embedded as whole
   - Context preservation: Include function signature + body

3. **Metadata Enrichment**
   - Attach commit SHA, author, timestamp
   - Extract file path, language, framework
   - Link to related PRs and issues
   - Calculate code complexity metrics (cyclomatic complexity)

4. **Embedding Generation**
   - Model: OpenAI text-embedding-3-small (1536 dimensions)
   - Batch size: 100 snippets per API call
   - Rate limiting: 3000 requests/minute (OpenAI tier 2)
   - Retry logic: Exponential backoff on failures
   - Cost optimization: Cache embeddings, avoid re-embedding unchanged code

5. **Vector Storage**
   - Store embedding vector with snippet_id as key
   - Create HNSW index for fast similarity search
   - Partition by repository for access control
   - Maintain metadata mapping in PostgreSQL

**Performance Characteristics:**
- Throughput: 10,000 snippets/hour (with batching)
- Latency: 200ms per batch (100 snippets)
- Cost: ~$0.02 per 1M tokens (~$0.10 per 10K snippets)

### 6.2 Clustering Pipeline

**Objective:** Group similar bug patterns to identify recurring issues.

**Pipeline Stages:**

1. **Bug Commit Identification**
   - Scan commit messages for keywords: "fix", "bug", "issue", "resolve"
   - Parse issue references (e.g., "fixes #123")
   - Filter commits that modify <10 files (focused fixes)
   - Extract before/after code diffs

2. **Feature Extraction**
   ```python
   features = {
       'embedding': code_embedding,  # 1536-dim vector
       'complexity': cyclomatic_complexity,
       'loc_changed': lines_of_code_changed,
       'file_type': one_hot_encode(file_extension),
       'error_type': extract_error_from_message(commit_msg)
   }
   ```

3. **Dimensionality Reduction**
   - Apply UMAP to reduce 1536-dim embeddings to 50-dim
   - Preserve local structure for clustering
   - Visualize in 2D/3D for human inspection

4. **Clustering Algorithm**
   - Primary: DBSCAN (density-based, handles noise)
   - Parameters: eps=0.3, min_samples=3
   - Alternative: K-Means for known number of patterns
   - Hierarchical clustering for pattern taxonomy

5. **Cluster Labeling**
   - Extract representative snippets from each cluster
   - Use GPT-4o to generate human-readable labels
   - Prompt: "Analyze these bug fixes and describe the common pattern"
   - Store cluster centroids for new pattern matching

6. **Pattern Validation**
   - Manual review of top 20 clusters
   - Feedback loop: Users can merge/split clusters
   - Periodic re-clustering (weekly) as new data arrives

**Output:**
- Cluster ID → Pattern description mapping
- Cluster centroids for similarity matching
- Pattern frequency and severity scores
- Visualization data for dashboard

### 6.3 Incremental Indexing

**Challenge:** Avoid reprocessing entire repository on each update.

**Solution: Checkpoint-based Incremental Processing**

1. **State Tracking**
   ```sql
   CREATE TABLE ingestion_checkpoints (
       repository_id UUID,
       last_commit_sha VARCHAR(40),
       last_sync_timestamp TIMESTAMP,
       commits_processed INTEGER,
       status VARCHAR(20)
   );
   ```

2. **Incremental Fetch**
   - Query Git API: `GET /repos/{owner}/{repo}/commits?since={last_sync}`
   - Fetch only new commits since last checkpoint
   - Process commits in chronological order
   - Update checkpoint after each batch (100 commits)

3. **Change Detection**
   - Compare file hashes to detect modifications
   - Re-embed only changed functions/classes
   - Update vector index incrementally (FAISS supports add/update)
   - Maintain version history of embeddings

4. **Consistency Guarantees**
   - Atomic checkpoint updates (transaction boundary)
   - Rollback on processing failures
   - Idempotent processing (safe to retry)

5. **Optimization Strategies**
   - Parallel processing of independent commits
   - Batch embedding generation across multiple commits
   - Lazy deletion: Mark old embeddings as stale, clean up periodically
   - Differential indexing: Only update affected index partitions

**Performance:**
- Initial ingestion: 1000 commits/hour
- Incremental update: 5000 commits/hour (less overhead)
- Typical daily update: <5 minutes for active repo

### 6.4 Similarity Scoring

**Multi-factor Similarity Algorithm:**

```python
def calculate_similarity(query_embedding, candidate_embedding, metadata):
    # Semantic similarity (primary signal)
    cosine_sim = cosine_similarity(query_embedding, candidate_embedding)
    
    # Recency boost (prefer recent solutions)
    days_old = (now - metadata['timestamp']).days
    recency_score = 1.0 / (1.0 + days_old / 180)  # Decay over 6 months
    
    # Popularity signal (frequently referenced)
    popularity_score = min(metadata['reference_count'] / 10, 1.0)
    
    # Context match (same repository/language)
    context_bonus = 0.1 if metadata['repo_id'] == query_repo else 0.0
    
    # Combined score
    final_score = (
        cosine_sim * 0.6 +
        recency_score * 0.2 +
        popularity_score * 0.1 +
        context_bonus * 0.1
    )
    
    return final_score
```

**Ranking Strategy:**
1. Retrieve top-100 candidates by cosine similarity (fast ANN search)
2. Re-rank using multi-factor scoring
3. Apply diversity: Avoid showing 10 snippets from same file
4. Return top-10 results with explanations


## 7. Data Flow

### 7.1 End-to-End Developer Journey

**Scenario 1: Proactive Mode - Developer Writing Code**

```
1. Developer opens file in IDE (payments/processor.py)
   ↓
2. IDE plugin detects context: function signature, imports, file path
   ↓
3. Plugin sends context to API: POST /api/v1/suggest/context
   ↓
4. API generates embedding for current code context
   ↓
5. Query vector DB for similar historical implementations
   ↓
6. Retrieve top-5 matches with metadata from PostgreSQL
   ↓
7. LLM generates natural language explanation
   ↓
8. IDE displays inline suggestions with code snippets
   ↓
9. Developer clicks suggestion → Full context shown (PR, discussion)
   ↓
10. Developer adapts solution → Knowledge reuse tracked
```

**Scenario 2: Preventive Mode - Code Review**

```
1. Developer creates pull request on GitHub
   ↓
2. GitHub webhook triggers: POST /api/v1/webhooks/github
   ↓
3. System fetches PR diff and metadata
   ↓
4. Extract changed code blocks using Tree-sitter
   ↓
5. Generate embeddings for each changed function
   ↓
6. Query vector DB for similar historical bug patterns
   ↓
7. Filter matches by similarity threshold (>0.85)
   ↓
8. Calculate risk scores for each match
   ↓
9. LLM generates explanations and recommendations
   ↓
10. Post comment on PR with alerts (via GitHub API)
   ↓
11. Developer reviews alerts → Modifies code or dismisses
   ↓
12. Feedback recorded for model improvement
```

### 7.2 Repository Ingestion Pipeline

**Detailed Step-by-Step Flow:**

```
┌─────────────────────────────────────────────────────────────┐
│ 1. User Initiates Ingestion                                │
│    POST /api/v1/repositories/ingest                         │
│    {repo_url, access_token, options}                        │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. Validation & Job Creation                                │
│    - Validate access token                                  │
│    - Check repository accessibility                         │
│    - Create ingestion job in database                       │
│    - Return job_id to user                                  │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. Async Task Queued (Celery)                              │
│    - Task: ingest_repository(repo_url, job_id)             │
│    - Priority: Normal                                       │
│    - Retry: 3 attempts with exponential backoff            │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. Repository Cloning                                       │
│    - Clone to temporary directory                           │
│    - Fetch all branches (configurable)                      │
│    - Extract commit history: git log --all --pretty=format │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 5. Commit Processing (Parallel)                            │
│    For each commit:                                         │
│    - Extract metadata (author, date, message, SHA)         │
│    - Parse diff to identify changed files                   │
│    - Filter by file type (code files only)                 │
│    - Store commit record in PostgreSQL                      │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 6. Code Parsing (Tree-sitter)                              │
│    For each changed file:                                   │
│    - Detect language from extension                         │
│    - Parse AST using Tree-sitter                            │
│    - Extract functions, classes, methods                    │
│    - Generate code snippets with context                    │
│    - Store snippets in PostgreSQL                           │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 7. Embedding Generation (Batched)                          │
│    - Batch snippets (100 per batch)                         │
│    - Call OpenAI API: text-embedding-3-small               │
│    - Handle rate limits and retries                         │
│    - Store embeddings in vector DB (FAISS)                 │
│    - Link embedding_id to snippet_id                        │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 8. Pull Request & Issue Ingestion                          │
│    - Fetch PRs via GitHub API                               │
│    - Extract PR metadata, reviews, comments                 │
│    - Fetch linked issues                                    │
│    - Store in PostgreSQL with relationships                 │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 9. Bug Pattern Clustering                                   │
│    - Identify bug-fix commits                               │
│    - Extract features and embeddings                        │
│    - Run DBSCAN clustering                                  │
│    - Generate pattern labels with LLM                       │
│    - Store patterns in bug_patterns table                   │
└────────────────────┬────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────────────┐
│ 10. Indexing & Finalization                                │
│     - Build FAISS index for fast search                     │
│     - Update repository status: "completed"                 │
│     - Generate ingestion report                             │
│     - Send notification to user                             │
│     - Clean up temporary files                              │
└─────────────────────────────────────────────────────────────┘
```

**Error Handling:**
- Network failures: Retry with exponential backoff (1s, 2s, 4s)
- API rate limits: Queue requests and throttle
- Parsing errors: Log and skip problematic files
- Embedding failures: Mark for retry, continue with rest
- Critical failures: Rollback transaction, mark job as failed

**Progress Tracking:**
- Update job status every 100 commits processed
- Expose progress via GET /api/v1/repositories/{repo_id}/status
- WebSocket support for real-time progress updates


## 8. Database Schema

### 8.1 PostgreSQL Schema

**Table: repositories**
```sql
CREATE TABLE repositories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    url TEXT NOT NULL UNIQUE,
    provider VARCHAR(50) NOT NULL, -- 'github', 'gitlab', 'bitbucket'
    owner_id UUID REFERENCES users(id),
    access_token_encrypted TEXT,
    default_branch VARCHAR(100) DEFAULT 'main',
    status VARCHAR(50) DEFAULT 'pending', -- 'pending', 'processing', 'completed', 'failed'
    last_sync_at TIMESTAMP,
    last_commit_sha VARCHAR(40),
    total_commits INTEGER DEFAULT 0,
    total_snippets INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    metadata JSONB -- Additional config and stats
);

CREATE INDEX idx_repositories_owner ON repositories(owner_id);
CREATE INDEX idx_repositories_status ON repositories(status);
```

**Table: commits**
```sql
CREATE TABLE commits (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id UUID REFERENCES repositories(id) ON DELETE CASCADE,
    sha VARCHAR(40) NOT NULL,
    author_name VARCHAR(255),
    author_email VARCHAR(255),
    committer_name VARCHAR(255),
    committer_email VARCHAR(255),
    message TEXT,
    committed_at TIMESTAMP NOT NULL,
    parent_shas TEXT[], -- Array of parent commit SHAs
    is_merge BOOLEAN DEFAULT FALSE,
    is_bug_fix BOOLEAN DEFAULT FALSE, -- Detected from message
    files_changed INTEGER,
    insertions INTEGER,
    deletions INTEGER,
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(repository_id, sha)
);

CREATE INDEX idx_commits_repo_sha ON commits(repository_id, sha);
CREATE INDEX idx_commits_repo_date ON commits(repository_id, committed_at DESC);
CREATE INDEX idx_commits_bug_fix ON commits(is_bug_fix) WHERE is_bug_fix = TRUE;
CREATE INDEX idx_commits_message_fts ON commits USING gin(to_tsvector('english', message));
```

**Table: code_snippets**
```sql
CREATE TABLE code_snippets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id UUID REFERENCES repositories(id) ON DELETE CASCADE,
    commit_id UUID REFERENCES commits(id) ON DELETE CASCADE,
    file_path TEXT NOT NULL,
    language VARCHAR(50),
    snippet_type VARCHAR(50), -- 'function', 'class', 'method', 'file'
    name VARCHAR(255), -- Function/class name
    code TEXT NOT NULL,
    start_line INTEGER,
    end_line INTEGER,
    complexity_score FLOAT, -- Cyclomatic complexity
    loc INTEGER, -- Lines of code
    embedding_id UUID, -- Reference to vector DB
    version INTEGER DEFAULT 1, -- Track snippet evolution
    previous_version_id UUID REFERENCES code_snippets(id),
    created_at TIMESTAMP DEFAULT NOW(),
    metadata JSONB -- AST info, dependencies, etc.
);

CREATE INDEX idx_snippets_repo ON code_snippets(repository_id);
CREATE INDEX idx_snippets_commit ON code_snippets(commit_id);
CREATE INDEX idx_snippets_file ON code_snippets(file_path);
CREATE INDEX idx_snippets_language ON code_snippets(language);
CREATE INDEX idx_snippets_type ON code_snippets(snippet_type);
CREATE INDEX idx_snippets_embedding ON code_snippets(embedding_id);
```

**Table: embeddings**
```sql
CREATE TABLE embeddings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    snippet_id UUID REFERENCES code_snippets(id) ON DELETE CASCADE,
    vector_db_key VARCHAR(255) NOT NULL UNIQUE, -- Key in FAISS/Pinecone
    model_name VARCHAR(100) DEFAULT 'text-embedding-3-small',
    dimensions INTEGER DEFAULT 1536,
    created_at TIMESTAMP DEFAULT NOW(),
    metadata JSONB -- Model version, parameters
);

CREATE INDEX idx_embeddings_snippet ON embeddings(snippet_id);
CREATE INDEX idx_embeddings_vector_key ON embeddings(vector_db_key);
```

**Table: bug_patterns**
```sql
CREATE TABLE bug_patterns (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id UUID REFERENCES repositories(id),
    cluster_id INTEGER NOT NULL,
    pattern_name VARCHAR(255) NOT NULL,
    description TEXT,
    severity VARCHAR(20) DEFAULT 'medium', -- 'low', 'medium', 'high', 'critical'
    frequency INTEGER DEFAULT 1, -- Number of occurrences
    first_seen_at TIMESTAMP,
    last_seen_at TIMESTAMP,
    centroid_embedding_id UUID, -- Representative embedding
    example_commit_ids UUID[], -- Array of example commit IDs
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    metadata JSONB -- Clustering params, confidence scores
);

CREATE INDEX idx_bug_patterns_repo ON bug_patterns(repository_id);
CREATE INDEX idx_bug_patterns_cluster ON bug_patterns(cluster_id);
CREATE INDEX idx_bug_patterns_severity ON bug_patterns(severity);
```

**Table: pull_requests**
```sql
CREATE TABLE pull_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id UUID REFERENCES repositories(id) ON DELETE CASCADE,
    pr_number INTEGER NOT NULL,
    title TEXT NOT NULL,
    description TEXT,
    author_name VARCHAR(255),
    state VARCHAR(20), -- 'open', 'closed', 'merged'
    base_branch VARCHAR(100),
    head_branch VARCHAR(100),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    merged_at TIMESTAMP,
    url TEXT,
    diff_url TEXT,
    commits_count INTEGER,
    files_changed INTEGER,
    UNIQUE(repository_id, pr_number)
);

CREATE INDEX idx_prs_repo ON pull_requests(repository_id);
CREATE INDEX idx_prs_state ON pull_requests(state);
CREATE INDEX idx_prs_merged ON pull_requests(merged_at) WHERE merged_at IS NOT NULL;
```

**Table: pr_analyses**
```sql
CREATE TABLE pr_analyses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pr_id UUID REFERENCES pull_requests(id) ON DELETE CASCADE,
    analysis_type VARCHAR(50) DEFAULT 'preventive',
    risk_score FLOAT,
    alerts_count INTEGER DEFAULT 0,
    safe_patterns_count INTEGER DEFAULT 0,
    analyzed_at TIMESTAMP DEFAULT NOW(),
    analysis_duration_ms INTEGER,
    metadata JSONB -- Detailed results
);

CREATE INDEX idx_pr_analyses_pr ON pr_analyses(pr_id);
CREATE INDEX idx_pr_analyses_risk ON pr_analyses(risk_score DESC);
```

**Table: alerts**
```sql
CREATE TABLE alerts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pr_analysis_id UUID REFERENCES pr_analyses(id) ON DELETE CASCADE,
    pattern_id UUID REFERENCES bug_patterns(id),
    severity VARCHAR(20) NOT NULL,
    confidence FLOAT NOT NULL,
    message TEXT NOT NULL,
    affected_files TEXT[],
    line_numbers INTEGER[],
    recommendation TEXT,
    example_fix TEXT,
    dismissed BOOLEAN DEFAULT FALSE,
    dismissed_by UUID REFERENCES users(id),
    dismissed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_alerts_pr_analysis ON alerts(pr_analysis_id);
CREATE INDEX idx_alerts_pattern ON alerts(pattern_id);
CREATE INDEX idx_alerts_severity ON alerts(severity);
```

**Table: users**
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    full_name VARCHAR(255),
    role VARCHAR(50) DEFAULT 'developer', -- 'admin', 'developer', 'viewer'
    github_username VARCHAR(255),
    gitlab_username VARCHAR(255),
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    preferences JSONB -- UI settings, notification preferences
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

**Table: search_history**
```sql
CREATE TABLE search_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    query TEXT NOT NULL,
    query_type VARCHAR(50), -- 'natural_language', 'code', 'semantic'
    results_count INTEGER,
    clicked_result_ids UUID[],
    search_time_ms INTEGER,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_search_history_user ON search_history(user_id);
CREATE INDEX idx_search_history_created ON search_history(created_at DESC);
```

**Table: knowledge_reuse**
```sql
CREATE TABLE knowledge_reuse (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    snippet_id UUID REFERENCES code_snippets(id),
    reuse_type VARCHAR(50), -- 'copied', 'adapted', 'referenced'
    context TEXT, -- Where/how it was reused
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_knowledge_reuse_user ON knowledge_reuse(user_id);
CREATE INDEX idx_knowledge_reuse_snippet ON knowledge_reuse(snippet_id);
```

### 8.2 Vector Database Schema (FAISS/Pinecone)

**FAISS Index Structure:**
```python
# Index configuration
index_config = {
    'dimension': 1536,  # text-embedding-3-small
    'index_type': 'HNSW',  # Hierarchical Navigable Small World
    'metric': 'cosine',  # Cosine similarity
    'M': 16,  # Number of connections per layer
    'efConstruction': 200,  # Construction time accuracy
    'efSearch': 100  # Search time accuracy
}

# Metadata stored alongside vectors
metadata_schema = {
    'snippet_id': 'uuid',
    'repository_id': 'uuid',
    'language': 'string',
    'snippet_type': 'string',
    'timestamp': 'datetime',
    'file_path': 'string'
}
```

**Pinecone Index Structure (Alternative):**
```python
# Pinecone index configuration
pinecone_config = {
    'name': 'hindsight-embeddings',
    'dimension': 1536,
    'metric': 'cosine',
    'pods': 1,  # Start with 1 pod, scale as needed
    'pod_type': 'p1.x1',  # Performance tier
    'metadata_config': {
        'indexed': ['repository_id', 'language', 'snippet_type']
    }
}
```

### 8.3 Redis Cache Schema

**Key Patterns:**
```
# Search result cache
search:{query_hash}:results → JSON (TTL: 1 hour)

# User session
session:{user_id}:{session_id} → JSON (TTL: 24 hours)

# Rate limiting
ratelimit:{user_id}:{endpoint} → Counter (TTL: 1 minute)

# Repository ingestion status
repo:{repo_id}:status → JSON (TTL: until completion)

# Hot snippets (frequently accessed)
snippet:{snippet_id}:data → JSON (TTL: 6 hours)
```


## 9. Preventive Mode Design

### 9.1 Pattern Detection Logic

**Objective:** Identify code changes in pull requests that match historical bug patterns.

**Detection Pipeline:**

```
PR Diff → Code Extraction → Embedding → Similarity Search → Risk Assessment → Alert Generation
```

**Step 1: Code Extraction**
```python
def extract_changed_code(pr_diff):
    """Extract meaningful code blocks from PR diff."""
    changed_blocks = []
    
    for file_diff in parse_diff(pr_diff):
        if not is_code_file(file_diff.path):
            continue
            
        # Parse added/modified lines
        ast = parse_with_tree_sitter(file_diff.new_content, file_diff.language)
        
        # Extract functions/classes that were modified
        for node in ast.root_node.children:
            if node.type in ['function_definition', 'class_definition', 'method_definition']:
                if overlaps_with_changes(node, file_diff.changed_lines):
                    changed_blocks.append({
                        'code': node.text,
                        'type': node.type,
                        'file_path': file_diff.path,
                        'line_start': node.start_point[0],
                        'line_end': node.end_point[0],
                        'language': file_diff.language
                    })
    
    return changed_blocks
```

**Step 2: Similarity Search**
```python
def find_similar_bug_patterns(code_block, repository_id):
    """Find historical bug patterns similar to current code."""
    
    # Generate embedding for code block
    embedding = generate_embedding(code_block['code'])
    
    # Query vector DB for similar bug patterns
    # Filter: only bug-fix commits from same repo or similar projects
    results = vector_db.search(
        embedding=embedding,
        filter={
            'repository_id': repository_id,
            'is_bug_fix': True
        },
        top_k=20,
        threshold=0.80  # Minimum similarity
    )
    
    # Enrich with metadata from PostgreSQL
    patterns = []
    for result in results:
        pattern = db.query("""
            SELECT bp.*, cs.code, c.message, c.committed_at
            FROM bug_patterns bp
            JOIN code_snippets cs ON cs.id = bp.centroid_embedding_id
            JOIN commits c ON c.id = cs.commit_id
            WHERE bp.id = %s
        """, result.snippet_id)
        
        patterns.append({
            'pattern': pattern,
            'similarity': result.score,
            'snippet_id': result.snippet_id
        })
    
    return patterns
```

**Step 3: Risk Assessment**
```python
def calculate_risk_score(code_block, similar_patterns):
    """Calculate risk score for code block based on similar patterns."""
    
    if not similar_patterns:
        return 0.0
    
    risk_factors = []
    
    for pattern in similar_patterns:
        # Similarity factor (0-1)
        similarity = pattern['similarity']
        
        # Recency factor (more recent bugs are more relevant)
        days_since = (datetime.now() - pattern['pattern'].last_seen_at).days
        recency = 1.0 / (1.0 + days_since / 180)  # Decay over 6 months
        
        # Severity factor
        severity_map = {'low': 0.2, 'medium': 0.5, 'high': 0.8, 'critical': 1.0}
        severity = severity_map.get(pattern['pattern'].severity, 0.5)
        
        # Frequency factor (how often this pattern occurred)
        frequency = min(pattern['pattern'].frequency / 10, 1.0)
        
        # Combined risk for this pattern
        pattern_risk = (
            similarity * 0.4 +
            recency * 0.3 +
            severity * 0.2 +
            frequency * 0.1
        )
        
        risk_factors.append(pattern_risk)
    
    # Overall risk: weighted average of top 3 patterns
    top_risks = sorted(risk_factors, reverse=True)[:3]
    overall_risk = sum(top_risks) / len(top_risks) if top_risks else 0.0
    
    return overall_risk
```

### 9.2 Alert Generation

**Alert Structure:**
```python
@dataclass
class Alert:
    severity: str  # 'low', 'medium', 'high', 'critical'
    confidence: float  # 0.0 - 1.0
    message: str
    affected_files: List[str]
    line_numbers: List[int]
    historical_context: HistoricalContext
    recommendation: str
    example_fix: Optional[str]
    references: List[str]  # URLs to PRs, commits, issues
```

**Alert Generation Logic:**
```python
def generate_alert(code_block, pattern, risk_score):
    """Generate human-readable alert with LLM assistance."""
    
    # Prepare context for LLM
    prompt = f"""
    Analyze this code change and historical bug pattern:
    
    Current Code:
    ```{code_block['language']}
    {code_block['code']}
    ```
    
    Historical Bug Pattern:
    - Pattern: {pattern['pattern'].pattern_name}
    - Description: {pattern['pattern'].description}
    - Previous Bug: {pattern['pattern'].example_commit_message}
    - Fix Applied: {pattern['fix_description']}
    
    Generate:
    1. A clear warning message explaining the risk
    2. Specific recommendation to avoid the issue
    3. Example code fix if applicable
    """
    
    llm_response = llm.generate(prompt)
    
    alert = Alert(
        severity=determine_severity(risk_score),
        confidence=pattern['similarity'],
        message=llm_response['warning'],
        affected_files=[code_block['file_path']],
        line_numbers=range(code_block['line_start'], code_block['line_end']),
        historical_context=HistoricalContext(
            bug_commit=pattern['bug_commit'],
            fix_commit=pattern['fix_commit'],
            description=pattern['pattern'].description
        ),
        recommendation=llm_response['recommendation'],
        example_fix=llm_response.get('example_fix'),
        references=[
            pattern['bug_pr_url'],
            pattern['fix_pr_url']
        ]
    )
    
    return alert

def determine_severity(risk_score):
    """Map risk score to severity level."""
    if risk_score >= 0.8:
        return 'critical'
    elif risk_score >= 0.65:
        return 'high'
    elif risk_score >= 0.45:
        return 'medium'
    else:
        return 'low'
```

### 9.3 Integration with Code Review Platforms

**GitHub Integration:**
```python
async def post_pr_review_comment(pr_url, alerts):
    """Post review comments on GitHub PR."""
    
    # Group alerts by file
    alerts_by_file = defaultdict(list)
    for alert in alerts:
        for file_path in alert.affected_files:
            alerts_by_file[file_path].append(alert)
    
    # Post review comments
    for file_path, file_alerts in alerts_by_file.items():
        for alert in file_alerts:
            comment_body = format_alert_comment(alert)
            
            await github_client.create_review_comment(
                pr_url=pr_url,
                path=file_path,
                line=alert.line_numbers[0],
                body=comment_body
            )
    
    # Post summary comment
    summary = generate_pr_summary(alerts)
    await github_client.create_issue_comment(
        pr_url=pr_url,
        body=summary
    )

def format_alert_comment(alert):
    """Format alert as GitHub comment with markdown."""
    return f"""
## ⚠️ Potential Issue Detected

**Severity:** {alert.severity.upper()} | **Confidence:** {alert.confidence:.0%}

{alert.message}

### Historical Context
This code pattern is similar to a bug that occurred in:
- Commit: [{alert.historical_context.bug_commit[:7]}]({alert.references[0]})
- Issue: {alert.historical_context.description}

### Recommendation
{alert.recommendation}

{f"### Suggested Fix\\n```\\n{alert.example_fix}\\n```" if alert.example_fix else ""}

---
*Powered by Hindsight - [Learn more](https://hindsight.dev) | [Dismiss](javascript:void(0))*
"""
```

### 9.4 False Positive Reduction

**Strategies:**

1. **Confidence Thresholding**
   - Only alert if confidence > 0.75
   - Adjust threshold based on user feedback

2. **Context Awareness**
   - Check if similar code exists elsewhere in codebase without issues
   - Consider file context (test files vs production code)

3. **Temporal Filtering**
   - Prioritize recent patterns (last 12 months)
   - Deprecate old patterns that haven't recurred

4. **User Feedback Loop**
   ```python
   def record_alert_feedback(alert_id, user_id, feedback):
       """Record whether alert was helpful or false positive."""
       db.execute("""
           INSERT INTO alert_feedback (alert_id, user_id, is_helpful, comment)
           VALUES (%s, %s, %s, %s)
       """, alert_id, user_id, feedback['is_helpful'], feedback.get('comment'))
       
       # Adjust pattern confidence based on feedback
       if not feedback['is_helpful']:
           adjust_pattern_confidence(alert.pattern_id, -0.05)
   ```

5. **Ensemble Scoring**
   - Combine multiple signals: similarity, recency, severity, frequency
   - Require minimum threshold on multiple factors, not just one


## 10. Proactive Mode Design

### 10.1 Context Detection

**Objective:** Understand what the developer is working on to surface relevant knowledge.

**Context Signals:**

1. **Current Code Context**
   - Function signature being written
   - Imported modules and dependencies
   - Variable names and types
   - Comments and docstrings

2. **File Context**
   - File path and name
   - Programming language
   - Related files in same directory
   - Recent changes in file history

3. **Project Context**
   - Repository name and structure
   - Active branch
   - Recent commits by user
   - Open issues and PRs

4. **User Context**
   - User's coding patterns and preferences
   - Previously viewed snippets
   - Search history
   - Team membership

**Context Extraction:**
```python
def extract_coding_context(editor_state):
    """Extract context from IDE editor state."""
    
    context = {
        'current_code': editor_state.get_text(),
        'cursor_position': editor_state.cursor,
        'file_path': editor_state.file_path,
        'language': detect_language(editor_state.file_path),
        'imports': extract_imports(editor_state.get_text()),
        'surrounding_code': get_surrounding_functions(editor_state),
        'recent_edits': editor_state.get_recent_changes(minutes=5),
        'repository_id': get_repository_id(editor_state.workspace_path)
    }
    
    # Parse AST to understand structure
    ast = parse_with_tree_sitter(context['current_code'], context['language'])
    context['current_function'] = get_function_at_cursor(ast, context['cursor_position'])
    
    return context
```

### 10.2 Semantic Retrieval

**Query Construction:**
```python
def build_proactive_query(context):
    """Build semantic query from coding context."""
    
    # Prioritize current function being edited
    if context['current_function']:
        query_text = f"{context['current_function']['signature']}\n{context['current_function']['body']}"
    else:
        # Fall back to surrounding code
        query_text = context['surrounding_code']
    
    # Add context from imports and file path
    context_hints = f"File: {context['file_path']}\nImports: {', '.join(context['imports'])}"
    
    # Generate embedding
    query_embedding = generate_embedding(query_text)
    
    return {
        'embedding': query_embedding,
        'text': query_text,
        'context_hints': context_hints,
        'filters': {
            'repository_id': context['repository_id'],
            'language': context['language']
        }
    }
```

**Retrieval Strategy:**
```python
async def retrieve_proactive_suggestions(query, context):
    """Retrieve relevant historical solutions."""
    
    # Stage 1: Fast vector search (top-50)
    candidates = await vector_db.search(
        embedding=query['embedding'],
        filter=query['filters'],
        top_k=50,
        threshold=0.70
    )
    
    # Stage 2: Re-rank with context
    ranked_results = []
    for candidate in candidates:
        # Fetch full metadata
        snippet = await db.get_snippet(candidate.snippet_id)
        
        # Calculate contextual relevance
        relevance_score = calculate_contextual_relevance(
            snippet=snippet,
            context=context,
            base_similarity=candidate.score
        )
        
        ranked_results.append({
            'snippet': snippet,
            'score': relevance_score
        })
    
    # Sort by relevance and apply diversity
    ranked_results.sort(key=lambda x: x['score'], reverse=True)
    diverse_results = apply_diversity_filter(ranked_results, max_per_file=2)
    
    # Stage 3: Generate explanations for top-5
    top_results = diverse_results[:5]
    for result in top_results:
        result['explanation'] = await generate_explanation(
            query_context=context,
            retrieved_snippet=result['snippet']
        )
    
    return top_results
```

### 10.3 Result Ranking

**Multi-Factor Ranking Algorithm:**
```python
def calculate_contextual_relevance(snippet, context, base_similarity):
    """Calculate relevance score considering multiple factors."""
    
    factors = {}
    
    # 1. Semantic similarity (base signal)
    factors['similarity'] = base_similarity
    
    # 2. Language match
    factors['language_match'] = 1.0 if snippet.language == context['language'] else 0.5
    
    # 3. Recency (prefer recent solutions)
    days_old = (datetime.now() - snippet.created_at).days
    factors['recency'] = 1.0 / (1.0 + days_old / 365)
    
    # 4. Popularity (frequently referenced)
    factors['popularity'] = min(snippet.reference_count / 20, 1.0)
    
    # 5. Author relevance (same team or user)
    if snippet.author_email == context.get('user_email'):
        factors['author_relevance'] = 1.0
    elif snippet.author_email in context.get('team_members', []):
        factors['author_relevance'] = 0.7
    else:
        factors['author_relevance'] = 0.3
    
    # 6. File path similarity (same module/package)
    factors['path_similarity'] = calculate_path_similarity(
        snippet.file_path,
        context['file_path']
    )
    
    # 7. Import overlap (uses similar libraries)
    snippet_imports = extract_imports(snippet.code)
    context_imports = context['imports']
    factors['import_overlap'] = len(set(snippet_imports) & set(context_imports)) / max(len(context_imports), 1)
    
    # Weighted combination
    weights = {
        'similarity': 0.35,
        'language_match': 0.15,
        'recency': 0.15,
        'popularity': 0.10,
        'author_relevance': 0.10,
        'path_similarity': 0.10,
        'import_overlap': 0.05
    }
    
    final_score = sum(factors[k] * weights[k] for k in weights)
    
    return final_score

def calculate_path_similarity(path1, path2):
    """Calculate similarity between file paths."""
    parts1 = path1.split('/')
    parts2 = path2.split('/')
    
    # Count matching path components
    matches = sum(1 for p1, p2 in zip(parts1, parts2) if p1 == p2)
    max_depth = max(len(parts1), len(parts2))
    
    return matches / max_depth if max_depth > 0 else 0.0
```

**Diversity Filter:**
```python
def apply_diversity_filter(results, max_per_file=2, max_per_author=3):
    """Ensure diversity in results to avoid redundancy."""
    
    diverse_results = []
    file_counts = defaultdict(int)
    author_counts = defaultdict(int)
    
    for result in results:
        snippet = result['snippet']
        
        # Check diversity constraints
        if file_counts[snippet.file_path] >= max_per_file:
            continue
        if author_counts[snippet.author_email] >= max_per_author:
            continue
        
        diverse_results.append(result)
        file_counts[snippet.file_path] += 1
        author_counts[snippet.author_email] += 1
        
        # Stop when we have enough diverse results
        if len(diverse_results) >= 10:
            break
    
    return diverse_results
```

### 10.4 Explanation Generation

**LLM-Powered Explanations:**
```python
async def generate_explanation(query_context, retrieved_snippet):
    """Generate natural language explanation for why snippet is relevant."""
    
    prompt = f"""
    You are helping a developer understand why a historical code snippet is relevant to their current work.
    
    Current Context:
    - File: {query_context['file_path']}
    - Function: {query_context.get('current_function', {}).get('signature', 'N/A')}
    - Language: {query_context['language']}
    
    Retrieved Snippet:
    - File: {retrieved_snippet.file_path}
    - Author: {retrieved_snippet.author_name}
    - Date: {retrieved_snippet.created_at.strftime('%Y-%m-%d')}
    - Code:
    ```{retrieved_snippet.language}
    {retrieved_snippet.code}
    ```
    - Commit Message: {retrieved_snippet.commit_message}
    
    Generate a concise explanation (2-3 sentences) of:
    1. Why this snippet is relevant to the current work
    2. What problem it solves or pattern it demonstrates
    3. Any important considerations or caveats
    
    Keep it practical and actionable.
    """
    
    explanation = await llm.generate(
        prompt=prompt,
        max_tokens=150,
        temperature=0.3  # Lower temperature for consistency
    )
    
    return explanation.strip()
```

### 10.5 IDE Integration

**VS Code Extension Architecture:**
```typescript
// Extension activation
export function activate(context: vscode.ExtensionContext) {
    // Register completion provider for proactive suggestions
    const completionProvider = vscode.languages.registerCompletionItemProvider(
        ['python', 'javascript', 'typescript', 'java', 'go'],
        new HindsightCompletionProvider(),
        '.' // Trigger on dot
    );
    
    // Register code lens provider for inline suggestions
    const codeLensProvider = vscode.languages.registerCodeLensProvider(
        ['python', 'javascript', 'typescript', 'java', 'go'],
        new HindsightCodeLensProvider()
    );
    
    // Register hover provider for quick info
    const hoverProvider = vscode.languages.registerHoverProvider(
        ['python', 'javascript', 'typescript', 'java', 'go'],
        new HindsightHoverProvider()
    );
    
    context.subscriptions.push(
        completionProvider,
        codeLensProvider,
        hoverProvider
    );
}

// Completion provider implementation
class HindsightCompletionProvider implements vscode.CompletionItemProvider {
    async provideCompletionItems(
        document: vscode.TextDocument,
        position: vscode.Position
    ): Promise<vscode.CompletionItem[]> {
        // Extract context
        const context = extractContext(document, position);
        
        // Call Hindsight API
        const suggestions = await hindsightClient.getProactiveSuggestions(context);
        
        // Convert to completion items
        return suggestions.map(suggestion => {
            const item = new vscode.CompletionItem(
                suggestion.snippet.name,
                vscode.CompletionItemKind.Snippet
            );
            
            item.detail = `From ${suggestion.snippet.file_path}`;
            item.documentation = new vscode.MarkdownString(
                `${suggestion.explanation}\n\n\`\`\`${suggestion.snippet.language}\n${suggestion.snippet.code}\n\`\`\``
            );
            item.insertText = new vscode.SnippetString(suggestion.snippet.code);
            item.sortText = `0${suggestion.score}`; // Higher score = earlier in list
            
            return item;
        });
    }
}
```

**Real-Time Suggestion Display:**
```typescript
// Show suggestions in sidebar panel
class HindsightSidebarProvider implements vscode.WebviewViewProvider {
    resolveWebviewView(webviewView: vscode.WebviewView) {
        webviewView.webview.html = this.getHtmlContent();
        
        // Listen for active editor changes
        vscode.window.onDidChangeActiveTextEditor(async editor => {
            if (editor) {
                const context = extractContext(editor.document, editor.selection.active);
                const suggestions = await hindsightClient.getProactiveSuggestions(context);
                
                // Update webview with suggestions
                webviewView.webview.postMessage({
                    type: 'updateSuggestions',
                    suggestions: suggestions
                });
            }
        });
    }
}
```


## 11. Security Considerations

### 11.1 Repository Access Security

**Access Control Model:**

1. **OAuth-Based Authentication**
   - Use OAuth 2.0 for GitHub/GitLab/Bitbucket integration
   - Request minimal scopes: `repo:read`, `pull_request:read`
   - Never request write access unless explicitly needed
   - Store OAuth tokens encrypted at rest

2. **Token Management**
   ```python
   # Encrypt tokens before storage
   def encrypt_token(token: str, user_id: str) -> str:
       key = derive_key(user_id, settings.MASTER_KEY)
       cipher = Fernet(key)
       encrypted = cipher.encrypt(token.encode())
       return base64.b64encode(encrypted).decode()
   
   # Decrypt for API calls
   def decrypt_token(encrypted_token: str, user_id: str) -> str:
       key = derive_key(user_id, settings.MASTER_KEY)
       cipher = Fernet(key)
       decrypted = cipher.decrypt(base64.b64decode(encrypted_token))
       return decrypted.decode()
   ```

3. **Repository Permission Inheritance**
   - Users can only access knowledge from repositories they have access to
   - Verify repository access on every API call
   - Cache permission checks (TTL: 5 minutes)
   - Implement row-level security in PostgreSQL

   ```sql
   -- Row-level security policy
   CREATE POLICY user_repository_access ON code_snippets
   FOR SELECT
   USING (
       repository_id IN (
           SELECT r.id FROM repositories r
           JOIN user_repository_access ura ON ura.repository_id = r.id
           WHERE ura.user_id = current_user_id()
       )
   );
   ```

### 11.2 Data Encryption

**Encryption at Rest:**
- Database: PostgreSQL with transparent data encryption (TDE)
- Object Storage: S3 server-side encryption (SSE-S3 or SSE-KMS)
- Secrets: AWS Secrets Manager or HashiCorp Vault
- Backups: Encrypted with AES-256

**Encryption in Transit:**
- All API communication over TLS 1.3
- Certificate pinning for mobile clients
- HSTS headers enforced
- Mutual TLS for service-to-service communication

**Key Management:**
```python
# Key hierarchy
MASTER_KEY (stored in KMS)
    ↓
USER_KEYS (derived per user)
    ↓
DATA_ENCRYPTION_KEYS (per-resource encryption)

# Key rotation policy
- Master key: Rotate annually
- User keys: Rotate on password change
- Data keys: Rotate quarterly
```

### 11.3 Authentication & Authorization

**JWT-Based Authentication:**
```python
# Token structure
{
    "sub": "user-uuid",
    "email": "user@example.com",
    "role": "developer",
    "permissions": ["read:repos", "write:search"],
    "iat": 1708012800,
    "exp": 1708016400,  # 1 hour expiration
    "jti": "token-uuid"  # For revocation
}

# Token validation
def validate_token(token: str) -> Dict:
    try:
        payload = jwt.decode(
            token,
            settings.JWT_SECRET,
            algorithms=["HS256"],
            options={"verify_exp": True}
        )
        
        # Check if token is revoked
        if is_token_revoked(payload["jti"]):
            raise AuthenticationError("Token revoked")
        
        return payload
    except jwt.ExpiredSignatureError:
        raise AuthenticationError("Token expired")
    except jwt.InvalidTokenError:
        raise AuthenticationError("Invalid token")
```

**Role-Based Access Control (RBAC):**
```python
ROLES = {
    'admin': [
        'read:*', 'write:*', 'delete:*',
        'manage:users', 'manage:repositories'
    ],
    'developer': [
        'read:repos', 'read:snippets', 'read:patterns',
        'write:search', 'write:feedback'
    ],
    'viewer': [
        'read:repos', 'read:snippets'
    ]
}

def check_permission(user: User, permission: str) -> bool:
    user_permissions = ROLES.get(user.role, [])
    
    # Check exact match
    if permission in user_permissions:
        return True
    
    # Check wildcard match
    for perm in user_permissions:
        if perm.endswith(':*') and permission.startswith(perm[:-1]):
            return True
    
    return False

# Decorator for endpoint protection
def require_permission(permission: str):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            user = get_current_user()
            if not check_permission(user, permission):
                raise PermissionDeniedError()
            return await func(*args, **kwargs)
        return wrapper
    return decorator
```

### 11.4 API Security

**Rate Limiting:**
```python
# Redis-based rate limiter
class RateLimiter:
    def __init__(self, redis_client):
        self.redis = redis_client
    
    async def check_rate_limit(self, user_id: str, endpoint: str) -> bool:
        key = f"ratelimit:{user_id}:{endpoint}"
        
        # Sliding window rate limit
        current = await self.redis.incr(key)
        
        if current == 1:
            await self.redis.expire(key, 60)  # 1 minute window
        
        # Limits by endpoint
        limits = {
            '/api/v1/search/*': 100,  # 100 searches per minute
            '/api/v1/repositories/ingest': 5,  # 5 ingestions per minute
            '/api/v1/*': 200  # 200 requests per minute (default)
        }
        
        limit = get_matching_limit(endpoint, limits)
        
        if current > limit:
            raise RateLimitExceededError(f"Rate limit exceeded: {limit} requests per minute")
        
        return True
```

**Input Validation:**
```python
# Pydantic models for request validation
class RepositoryIngestRequest(BaseModel):
    repo_url: HttpUrl  # Validates URL format
    access_token: SecretStr  # Prevents logging
    branch: str = Field(default="main", max_length=100)
    include_issues: bool = True
    include_prs: bool = True
    
    @validator('repo_url')
    def validate_repo_url(cls, v):
        # Only allow known Git providers
        allowed_domains = ['github.com', 'gitlab.com', 'bitbucket.org']
        if not any(domain in str(v) for domain in allowed_domains):
            raise ValueError('Repository must be from GitHub, GitLab, or Bitbucket')
        return v

# SQL injection prevention
# Always use parameterized queries
def get_snippet_by_id(snippet_id: UUID):
    # SAFE: Parameterized query
    result = db.execute(
        "SELECT * FROM code_snippets WHERE id = %s",
        (snippet_id,)
    )
    
    # UNSAFE: String interpolation (NEVER DO THIS)
    # result = db.execute(f"SELECT * FROM code_snippets WHERE id = '{snippet_id}'")
```

**CORS Configuration:**
```python
# Restrict CORS to known origins
ALLOWED_ORIGINS = [
    "https://app.hindsight.dev",
    "https://staging.hindsight.dev",
    "http://localhost:3000",  # Development only
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=3600
)
```

### 11.5 Audit Logging

**Comprehensive Audit Trail:**
```python
# Audit log structure
@dataclass
class AuditLog:
    id: UUID
    timestamp: datetime
    user_id: UUID
    action: str  # 'read', 'write', 'delete', 'access'
    resource_type: str  # 'repository', 'snippet', 'user'
    resource_id: UUID
    ip_address: str
    user_agent: str
    status: str  # 'success', 'failure'
    details: Dict[str, Any]

# Log all sensitive operations
async def log_audit_event(event: AuditLog):
    await db.execute("""
        INSERT INTO audit_logs 
        (id, timestamp, user_id, action, resource_type, resource_id, 
         ip_address, user_agent, status, details)
        VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
    """, (
        event.id, event.timestamp, event.user_id, event.action,
        event.resource_type, event.resource_id, event.ip_address,
        event.user_agent, event.status, json.dumps(event.details)
    ))

# Middleware for automatic audit logging
@app.middleware("http")
async def audit_middleware(request: Request, call_next):
    start_time = time.time()
    
    response = await call_next(request)
    
    # Log sensitive endpoints
    if should_audit(request.url.path):
        await log_audit_event(AuditLog(
            id=uuid4(),
            timestamp=datetime.now(),
            user_id=get_user_id_from_request(request),
            action=request.method,
            resource_type=extract_resource_type(request.url.path),
            resource_id=extract_resource_id(request.url.path),
            ip_address=request.client.host,
            user_agent=request.headers.get("user-agent"),
            status="success" if response.status_code < 400 else "failure",
            details={"duration_ms": (time.time() - start_time) * 1000}
        ))
    
    return response
```

### 11.6 Vulnerability Management

**Security Practices:**

1. **Dependency Scanning**
   - Use Dependabot or Snyk for automated vulnerability detection
   - Regular updates of dependencies (weekly)
   - Pin versions in production

2. **Code Security**
   - Static analysis with Bandit (Python) and ESLint security plugins
   - Regular security audits
   - Penetration testing (quarterly)

3. **Secrets Management**
   - Never commit secrets to Git
   - Use environment variables or secret managers
   - Rotate secrets regularly
   - Scan commits for leaked secrets (git-secrets, truffleHog)

4. **Container Security**
   - Use minimal base images (Alpine, Distroless)
   - Scan images with Trivy or Clair
   - Run containers as non-root user
   - Implement resource limits


## 12. Scalability Plan

### 12.1 MVP Scale (Target: 10 teams, 100 developers)

**Infrastructure:**
- Single application server (4 vCPU, 16GB RAM)
- PostgreSQL (8GB RAM, 100GB SSD)
- FAISS in-memory (self-hosted)
- Redis (2GB RAM)
- S3 for object storage

**Expected Load:**
- 50 repositories
- 500K commits
- 2M code snippets
- 3M embeddings
- 1K searches/day
- 50 PR analyses/day

**Cost Estimate (AWS):**
- EC2 (t3.xlarge): $120/month
- RDS PostgreSQL (db.t3.large): $150/month
- ElastiCache Redis: $50/month
- S3 storage (100GB): $3/month
- OpenAI API: $50/month
- Total: ~$400/month

### 12.2 Growth Scale (Target: 100 teams, 1000 developers)

**Horizontal Scaling Strategy:**

```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    │   (ALB/NGINX)   │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌────────▼────────┐  ┌───────▼────────┐
│  API Server 1  │  │  API Server 2   │  │  API Server 3  │
│   (Stateless)  │  │   (Stateless)   │  │   (Stateless)  │
└───────┬────────┘  └────────┬────────┘  └───────┬────────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌────────▼────────┐  ┌───────▼────────┐
│  Worker Pool   │  │  PostgreSQL     │  │  Redis Cluster │
│  (Celery)      │  │  (Read Replica) │  │  (Sharded)     │
└────────────────┘  └─────────────────┘  └────────────────┘
        │
┌───────▼────────┐
│  Pinecone      │
│  (Managed)     │
└────────────────┘
```

**Scaling Dimensions:**

1. **API Layer (Stateless)**
   - Add more API servers behind load balancer
   - Auto-scaling based on CPU/memory (target: 70% utilization)
   - Session state in Redis (shared across servers)

2. **Database Layer**
   - PostgreSQL read replicas for search queries
   - Connection pooling (PgBouncer)
   - Partition large tables by repository_id
   - Archive old data (>2 years) to cold storage

3. **Vector Database**
   - Migrate from FAISS to Pinecone (managed, scalable)
   - Or: Shard FAISS indices by repository
   - Implement caching layer for hot queries

4. **Worker Layer**
   - Scale Celery workers horizontally
   - Separate queues by priority (high: PR analysis, low: batch ingestion)
   - Use dedicated workers for embedding generation (GPU instances)

5. **Caching Strategy**
   - Redis cluster with sharding
   - Multi-level cache: L1 (in-memory), L2 (Redis), L3 (DB)
   - Cache search results, user sessions, repository metadata

**Performance Optimizations:**

```python
# Database query optimization
# Before: N+1 query problem
for snippet in snippets:
    commit = db.get_commit(snippet.commit_id)  # N queries
    
# After: Eager loading
snippets = db.query("""
    SELECT s.*, c.* 
    FROM code_snippets s
    JOIN commits c ON c.id = s.commit_id
    WHERE s.repository_id = %s
""", repo_id)  # 1 query

# Batch embedding generation
# Before: 1 API call per snippet
for snippet in snippets:
    embedding = openai.embed(snippet.code)  # Slow
    
# After: Batch processing
embeddings = openai.embed_batch([s.code for s in snippets])  # Fast

# Connection pooling
from sqlalchemy.pool import QueuePool

engine = create_engine(
    DATABASE_URL,
    poolclass=QueuePool,
    pool_size=20,
    max_overflow=10,
    pool_pre_ping=True  # Verify connections
)
```

### 12.3 Enterprise Scale (Target: 1000+ teams, 10K+ developers)

**Microservices Architecture:**

```
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway (Kong)                     │
└────────┬────────────────────────────────────┬───────────────┘
         │                                    │
┌────────▼────────┐                  ┌────────▼────────┐
│  Auth Service   │                  │  Search Service │
│  (User/Token)   │                  │  (Semantic)     │
└─────────────────┘                  └────────┬────────┘
                                              │
         ┌────────────────────────────────────┼────────────────┐
         │                                    │                │
┌────────▼────────┐  ┌────────────────┐  ┌───▼──────────┐  ┌─▼──────────┐
│  Ingestion      │  │  Embedding     │  │  Analysis    │  │  Insights  │
│  Service        │  │  Service       │  │  Service     │  │  Service   │
└────────┬────────┘  └────────┬───────┘  └───┬──────────┘  └─┬──────────┘
         │                    │              │                │
         └────────────────────┼──────────────┼────────────────┘
                              │              │
                    ┌─────────▼──────────────▼─────┐
                    │   Message Queue (Kafka)      │
                    └──────────────────────────────┘
```

**Service Responsibilities:**

1. **Auth Service**
   - User authentication and authorization
   - Token management and validation
   - RBAC enforcement

2. **Ingestion Service**
   - Repository cloning and parsing
   - Incremental updates
   - Webhook handling

3. **Embedding Service**
   - Code embedding generation
   - Batch processing
   - Model management

4. **Search Service**
   - Semantic search
   - Result ranking
   - Query optimization

5. **Analysis Service**
   - PR analysis
   - Pattern detection
   - Risk scoring

6. **Insights Service**
   - Analytics and reporting
   - Knowledge metrics
   - Recommendations

**Data Partitioning:**

```sql
-- Partition commits table by date
CREATE TABLE commits_2026_q1 PARTITION OF commits
FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');

CREATE TABLE commits_2026_q2 PARTITION OF commits
FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');

-- Partition code_snippets by repository_id
CREATE TABLE code_snippets_shard_0 PARTITION OF code_snippets
FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE code_snippets_shard_1 PARTITION OF code_snippets
FOR VALUES WITH (MODULUS 4, REMAINDER 1);
```

**Caching Architecture:**

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
┌──────▼──────────────────────────────────────┐
│  CDN (CloudFront) - Static Assets           │
└──────┬──────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────┐
│  API Gateway Cache - Response Cache (1min)  │
└──────┬──────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────┐
│  Redis Cluster - Session & Query Cache      │
└──────┬──────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────┐
│  Application Cache - In-Memory (LRU)        │
└──────┬──────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────┐
│  Database - Source of Truth                 │
└─────────────────────────────────────────────┘
```

**Cost Estimate (Enterprise Scale):**
- Kubernetes cluster (EKS): $1,500/month
- RDS PostgreSQL (multi-AZ): $800/month
- ElastiCache Redis cluster: $400/month
- Pinecone (10M vectors): $500/month
- S3 storage (1TB): $25/month
- OpenAI API: $2,000/month
- Monitoring & logging: $300/month
- Total: ~$5,500/month

### 12.4 Performance Benchmarks

**Target SLAs:**

| Metric | MVP | Growth | Enterprise |
|--------|-----|--------|------------|
| Search latency (p95) | <2s | <1s | <500ms |
| PR analysis time | <5min | <3min | <1min |
| Ingestion throughput | 1K commits/hr | 10K commits/hr | 100K commits/hr |
| Concurrent users | 100 | 1,000 | 10,000 |
| API uptime | 99% | 99.5% | 99.9% |
| Data freshness | <1hr | <15min | <5min |


## 13. Risk Analysis and Mitigation

### 13.1 Technical Risks

**Risk 1: Embedding Quality and Relevance**

| Aspect | Details |
|--------|---------|
| Description | Generated embeddings may not capture semantic meaning accurately, leading to poor search results |
| Probability | Medium |
| Impact | High |
| Mitigation | - Use proven embedding models (OpenAI, Cohere)<br>- Implement A/B testing for model comparison<br>- Collect user feedback on result relevance<br>- Fine-tune embeddings on domain-specific data<br>- Implement hybrid search (semantic + keyword) |
| Contingency | Fall back to traditional keyword search if semantic search fails |

**Risk 2: False Positives in Bug Detection**

| Aspect | Details |
|--------|---------|
| Description | Preventive mode may flag safe code as risky, causing alert fatigue |
| Probability | High |
| Impact | Medium |
| Mitigation | - Set high confidence thresholds (>0.75)<br>- Implement user feedback loop<br>- Use ensemble scoring with multiple signals<br>- Allow users to dismiss and train system<br>- Provide clear explanations for alerts |
| Contingency | Make preventive mode opt-in rather than mandatory |

**Risk 3: Scalability Bottlenecks**

| Aspect | Details |
|--------|---------|
| Description | Vector search and embedding generation may not scale to millions of snippets |
| Probability | Medium |
| Impact | High |
| Mitigation | - Use managed vector DB (Pinecone) for production<br>- Implement aggressive caching<br>- Partition data by repository<br>- Use GPU acceleration for embeddings<br>- Implement query optimization |
| Contingency | Limit free tier to smaller repositories, charge for scale |

**Risk 4: API Rate Limits**

| Aspect | Details |
|--------|---------|
| Description | OpenAI/GitHub API rate limits may block ingestion and analysis |
| Probability | High |
| Impact | Medium |
| Mitigation | - Implement exponential backoff and retry logic<br>- Use batch APIs where available<br>- Cache embeddings aggressively<br>- Queue requests during rate limit periods<br>- Consider self-hosted embedding models |
| Contingency | Upgrade to higher API tiers, implement request prioritization |

**Risk 5: Data Privacy and Compliance**

| Aspect | Details |
|--------|---------|
| Description | Storing code and embeddings may violate data privacy regulations or company policies |
| Probability | Medium |
| Impact | Critical |
| Mitigation | - Implement strict access controls (RBAC)<br>- Encrypt data at rest and in transit<br>- Provide self-hosted deployment option<br>- Allow data deletion on request<br>- Comply with GDPR, CCPA<br>- Regular security audits |
| Contingency | Offer on-premise deployment for sensitive organizations |

### 13.2 Business Risks

**Risk 6: Low User Adoption**

| Aspect | Details |
|--------|---------|
| Description | Developers may not trust or use AI-powered suggestions |
| Probability | Medium |
| Impact | High |
| Mitigation | - Focus on UX and non-intrusive integration<br>- Provide clear value demonstrations<br>- Start with proactive mode (less disruptive)<br>- Collect and showcase success metrics<br>- Offer free trial period |
| Contingency | Pivot to pure search tool without proactive features |

**Risk 7: Competition from Existing Tools**

| Aspect | Details |
|--------|---------|
| Description | GitHub Copilot, Sourcegraph, or similar tools may offer overlapping features |
| Probability | High |
| Impact | Medium |
| Mitigation | - Focus on institutional memory (unique angle)<br>- Emphasize team-specific knowledge<br>- Integrate with existing tools rather than replace<br>- Build strong community and network effects<br>- Offer superior preventive mode |
| Contingency | Partner with or integrate into existing platforms |

**Risk 8: High Operational Costs**

| Aspect | Details |
|--------|---------|
| Description | OpenAI API costs and infrastructure may exceed revenue |
| Probability | Medium |
| Impact | High |
| Mitigation | - Implement aggressive caching<br>- Use batch processing to reduce API calls<br>- Consider self-hosted models for embeddings<br>- Tiered pricing based on usage<br>- Optimize embedding generation |
| Contingency | Increase pricing, reduce free tier limits |

### 13.3 Operational Risks

**Risk 9: Data Loss or Corruption**

| Aspect | Details |
|--------|---------|
| Description | Database failure or bug could lose institutional knowledge |
| Probability | Low |
| Impact | Critical |
| Mitigation | - Automated daily backups with point-in-time recovery<br>- Multi-region replication<br>- Immutable audit logs<br>- Regular backup testing<br>- Version control for embeddings |
| Contingency | Restore from backups, re-ingest from Git repositories |

**Risk 10: Service Downtime**

| Aspect | Details |
|--------|---------|
| Description | Infrastructure failures could make system unavailable |
| Probability | Medium |
| Impact | Medium |
| Mitigation | - Multi-AZ deployment<br>- Automated failover<br>- Health checks and monitoring<br>- Graceful degradation<br>- Status page for transparency |
| Contingency | Manual failover, communicate with users |

### 13.4 Risk Monitoring

**Key Risk Indicators (KRIs):**

```python
# Monitor these metrics to detect risks early
risk_indicators = {
    'search_relevance': {
        'metric': 'avg_user_rating',
        'threshold': 3.5,  # Out of 5
        'action': 'Review embedding model'
    },
    'false_positive_rate': {
        'metric': 'dismissed_alerts / total_alerts',
        'threshold': 0.20,  # 20%
        'action': 'Adjust confidence thresholds'
    },
    'api_error_rate': {
        'metric': 'failed_requests / total_requests',
        'threshold': 0.05,  # 5%
        'action': 'Check API rate limits'
    },
    'ingestion_lag': {
        'metric': 'time_since_last_commit',
        'threshold': 3600,  # 1 hour
        'action': 'Scale worker pool'
    },
    'user_churn': {
        'metric': 'inactive_users_30d / total_users',
        'threshold': 0.30,  # 30%
        'action': 'Improve UX, gather feedback'
    }
}
```


## 14. Future Roadmap

### 14.1 Phase 1: MVP (Months 1-3)

**Core Features:**
- Repository ingestion (GitHub only)
- Basic semantic search
- Web dashboard (Streamlit)
- PostgreSQL + FAISS
- Manual repository addition
- Simple authentication

**Success Criteria:**
- 5 pilot teams onboarded
- 1000+ code snippets indexed
- 50+ searches per week
- Positive user feedback

### 14.2 Phase 2: Preventive Mode (Months 4-6)

**New Features:**
- Bug pattern clustering
- PR analysis and alerts
- GitHub webhook integration
- Risk scoring algorithm
- Alert feedback loop
- GitLab support

**Success Criteria:**
- 10+ bugs prevented
- <15% false positive rate
- 20+ teams using preventive mode
- Integration with 3+ repositories per team

### 14.3 Phase 3: Proactive Mode (Months 7-9)

**New Features:**
- VS Code extension
- Real-time code suggestions
- Context-aware retrieval
- Snippet versioning
- Auto-generated documentation
- Incremental indexing

**Success Criteria:**
- 50% of developers install IDE plugin
- 10+ suggestions used per developer per week
- <500ms suggestion latency
- 80% relevance rating

### 14.4 Phase 4: Scale & Polish (Months 10-12)

**Improvements:**
- Migrate to Pinecone for vector DB
- React/Next.js dashboard
- Advanced analytics
- Team collaboration features
- API for third-party integrations
- Self-hosted deployment option

**Success Criteria:**
- 100+ teams
- 1000+ developers
- 99.5% uptime
- Positive ROI demonstrated

### 14.5 Future Enhancements (Year 2+)

**Advanced AI Features:**
- Fine-tuned models on customer codebases
- Multi-modal search (code + diagrams + docs)
- Automated root cause analysis
- Predictive issue detection
- Natural language query interface
- Code generation from historical patterns

**Platform Expansion:**
- JetBrains IDE plugins
- Slack/Teams integration
- Mobile apps
- Bitbucket support
- Jira integration
- Confluence integration

**Enterprise Features:**
- SSO (SAML, LDAP)
- Advanced RBAC
- Audit logging dashboard
- Custom deployment options
- SLA guarantees
- Dedicated support

**Community Features:**
- Public knowledge sharing
- Best practice libraries
- Pattern marketplace
- Gamification and badges
- Developer expertise profiles
- Cross-organization learning (opt-in)


## 15. Deployment Architecture

### 15.1 Development Environment

**Local Development Setup:**

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/hindsight_dev
      - REDIS_URL=redis://redis:6379/0
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    volumes:
      - ./backend:/app
    depends_on:
      - db
      - redis
    command: uvicorn main:app --reload --host 0.0.0.0

  worker:
    build: ./backend
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/hindsight_dev
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - db
      - redis
    command: celery -A tasks worker --loglevel=info

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=hindsight_dev
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      - REACT_APP_API_URL=http://localhost:8000
    command: npm start

volumes:
  postgres_data:
```

**Development Workflow:**
```bash
# Start all services
docker-compose up -d

# Run migrations
docker-compose exec api alembic upgrade head

# Run tests
docker-compose exec api pytest

# View logs
docker-compose logs -f api

# Stop services
docker-compose down
```

### 15.2 Staging Environment

**Infrastructure (AWS):**

```
┌─────────────────────────────────────────────────────────┐
│                    Route 53 (DNS)                       │
│              staging.hindsight.dev                      │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│          Application Load Balancer (ALB)                │
│              SSL/TLS Termination                        │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                  ECS Cluster                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  API Task    │  │  API Task    │  │ Worker Task  │ │
│  │  (Fargate)   │  │  (Fargate)   │  │  (Fargate)   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
┌───────▼──────┐ ┌──▼─────────┐ ┌▼──────────┐
│ RDS          │ │ ElastiCache│ │ S3        │
│ PostgreSQL   │ │ Redis      │ │ (Storage) │
│ (db.t3.med)  │ │ (t3.small) │ │           │
└──────────────┘ └────────────┘ └───────────┘
```

**Terraform Configuration:**

```hcl
# staging/main.tf
module "vpc" {
  source = "../modules/vpc"
  environment = "staging"
  cidr_block = "10.1.0.0/16"
}

module "ecs_cluster" {
  source = "../modules/ecs"
  cluster_name = "hindsight-staging"
  vpc_id = module.vpc.vpc_id
  subnets = module.vpc.private_subnets
}

module "rds" {
  source = "../modules/rds"
  identifier = "hindsight-staging"
  instance_class = "db.t3.medium"
  allocated_storage = 100
  multi_az = false
  backup_retention_period = 7
}

module "elasticache" {
  source = "../modules/elasticache"
  cluster_id = "hindsight-staging"
  node_type = "cache.t3.small"
  num_cache_nodes = 1
}

module "alb" {
  source = "../modules/alb"
  name = "hindsight-staging"
  vpc_id = module.vpc.vpc_id
  subnets = module.vpc.public_subnets
  certificate_arn = var.ssl_certificate_arn
}
```

**CI/CD Pipeline (GitHub Actions):**

```yaml
# .github/workflows/staging.yml
name: Deploy to Staging

on:
  push:
    branches: [develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: |
          docker-compose -f docker-compose.test.yml up --abort-on-container-exit
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Login to ECR
        run: aws ecr get-login-password | docker login --username AWS --password-stdin ${{ secrets.ECR_REGISTRY }}
      
      - name: Build and push API image
        run: |
          docker build -t hindsight-api:${{ github.sha }} ./backend
          docker tag hindsight-api:${{ github.sha }} ${{ secrets.ECR_REGISTRY }}/hindsight-api:staging
          docker push ${{ secrets.ECR_REGISTRY }}/hindsight-api:staging

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster hindsight-staging \
            --service api \
            --force-new-deployment
```

### 15.3 Production Environment

**Infrastructure (AWS Multi-AZ):**

```
┌─────────────────────────────────────────────────────────┐
│              CloudFront (CDN) + WAF                     │
│                app.hindsight.dev                        │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│          Application Load Balancer (ALB)                │
│              Multi-AZ, SSL/TLS                          │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              ECS Cluster (Multi-AZ)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  API Task    │  │  API Task    │  │  API Task    │ │
│  │  (us-east-1a)│  │  (us-east-1b)│  │  (us-east-1c)│ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐                   │
│  │ Worker Task  │  │ Worker Task  │                   │
│  │  (us-east-1a)│  │  (us-east-1b)│                   │
│  └──────────────┘  └──────────────┘                   │
└─────────────────────────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
┌───────▼──────┐ ┌──▼─────────┐ ┌▼──────────┐
│ RDS          │ │ ElastiCache│ │ S3        │
│ PostgreSQL   │ │ Redis      │ │ (Storage) │
│ Multi-AZ     │ │ Cluster    │ │ Versioned │
│ + Replica    │ │ (Sharded)  │ │           │
└──────────────┘ └────────────┘ └───────────┘
        │
┌───────▼──────┐
│  Pinecone    │
│  (Managed)   │
└──────────────┘
```

**Production Configuration:**

```hcl
# production/main.tf
module "ecs_cluster" {
  source = "../modules/ecs"
  cluster_name = "hindsight-production"
  
  api_task_count = 3
  api_cpu = 2048
  api_memory = 4096
  
  worker_task_count = 2
  worker_cpu = 4096
  worker_memory = 8192
  
  autoscaling_enabled = true
  autoscaling_min_capacity = 3
  autoscaling_max_capacity = 10
  autoscaling_target_cpu = 70
}

module "rds" {
  source = "../modules/rds"
  identifier = "hindsight-production"
  instance_class = "db.r5.xlarge"
  allocated_storage = 500
  multi_az = true
  backup_retention_period = 30
  
  read_replica_count = 2
  read_replica_instance_class = "db.r5.large"
}

module "elasticache" {
  source = "../modules/elasticache"
  cluster_id = "hindsight-production"
  node_type = "cache.r5.large"
  num_cache_nodes = 3
  automatic_failover_enabled = true
}
```

**Deployment Strategy (Blue-Green):**

```yaml
# .github/workflows/production.yml
name: Deploy to Production

on:
  push:
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Create new task definition
        run: |
          # Register new task definition with new image
          NEW_TASK_DEF=$(aws ecs register-task-definition \
            --cli-input-json file://task-definition.json \
            --query 'taskDefinition.taskDefinitionArn' \
            --output text)
      
      - name: Create blue-green deployment
        run: |
          # Update service with new task definition
          aws ecs update-service \
            --cluster hindsight-production \
            --service api \
            --task-definition $NEW_TASK_DEF \
            --deployment-configuration "maximumPercent=200,minimumHealthyPercent=100"
      
      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster hindsight-production \
            --services api
      
      - name: Run smoke tests
        run: |
          ./scripts/smoke-tests.sh https://app.hindsight.dev
      
      - name: Rollback on failure
        if: failure()
        run: |
          aws ecs update-service \
            --cluster hindsight-production \
            --service api \
            --task-definition $PREVIOUS_TASK_DEF \
            --force-new-deployment
```

### 15.4 Disaster Recovery

**Backup Strategy:**

```python
# Automated backup script
import boto3
from datetime import datetime

def backup_database():
    """Create RDS snapshot."""
    rds = boto3.client('rds')
    snapshot_id = f"hindsight-{datetime.now().strftime('%Y%m%d-%H%M%S')}"
    
    rds.create_db_snapshot(
        DBSnapshotIdentifier=snapshot_id,
        DBInstanceIdentifier='hindsight-production'
    )
    
    # Retain snapshots for 30 days
    cleanup_old_snapshots(days=30)

def backup_vector_db():
    """Export FAISS index to S3."""
    import faiss
    
    index = faiss.read_index('/data/embeddings.index')
    faiss.write_index(index, '/tmp/embeddings.index')
    
    s3 = boto3.client('s3')
    s3.upload_file(
        '/tmp/embeddings.index',
        'hindsight-backups',
        f"embeddings/{datetime.now().strftime('%Y%m%d')}/embeddings.index"
    )

# Schedule: Daily at 2 AM UTC
# Cron: 0 2 * * * /usr/bin/python /scripts/backup.py
```

**Recovery Procedures:**

1. **Database Recovery**
   ```bash
   # Restore from snapshot
   aws rds restore-db-instance-from-db-snapshot \
     --db-instance-identifier hindsight-production-restored \
     --db-snapshot-identifier hindsight-20260215-020000
   ```

2. **Vector DB Recovery**
   ```bash
   # Download from S3
   aws s3 cp s3://hindsight-backups/embeddings/20260215/embeddings.index /data/
   
   # Load index
   python -c "import faiss; index = faiss.read_index('/data/embeddings.index')"
   ```

3. **Full System Recovery**
   - RTO (Recovery Time Objective): 1 hour
   - RPO (Recovery Point Objective): 24 hours
   - Automated failover to standby region if primary fails


## 16. Monitoring and Observability

### 16.1 Metrics Collection

**Application Metrics (Prometheus):**

```python
# metrics.py
from prometheus_client import Counter, Histogram, Gauge, Info

# Request metrics
http_requests_total = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

http_request_duration_seconds = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint']
)

# Business metrics
searches_total = Counter(
    'searches_total',
    'Total searches performed',
    ['query_type', 'user_id']
)

search_results_count = Histogram(
    'search_results_count',
    'Number of search results returned',
    buckets=[0, 1, 5, 10, 20, 50, 100]
)

pr_analyses_total = Counter(
    'pr_analyses_total',
    'Total PR analyses performed',
    ['repository_id', 'status']
)

alerts_generated = Counter(
    'alerts_generated',
    'Alerts generated by preventive mode',
    ['severity', 'repository_id']
)

# System metrics
active_users = Gauge(
    'active_users',
    'Number of active users',
    ['time_window']
)

embeddings_generated = Counter(
    'embeddings_generated_total',
    'Total embeddings generated'
)

vector_db_size = Gauge(
    'vector_db_size_bytes',
    'Size of vector database in bytes'
)

# Middleware for automatic instrumentation
@app.middleware("http")
async def metrics_middleware(request: Request, call_next):
    start_time = time.time()
    
    response = await call_next(request)
    
    duration = time.time() - start_time
    
    http_requests_total.labels(
        method=request.method,
        endpoint=request.url.path,
        status=response.status_code
    ).inc()
    
    http_request_duration_seconds.labels(
        method=request.method,
        endpoint=request.url.path
    ).observe(duration)
    
    return response
```

**Infrastructure Metrics:**

```yaml
# CloudWatch metrics
- CPU Utilization (ECS tasks)
- Memory Utilization (ECS tasks)
- Network In/Out
- Disk I/O (RDS)
- Database Connections (RDS)
- Cache Hit Rate (Redis)
- Queue Depth (Celery)
- Lambda Invocations
- API Gateway Latency
```

### 16.2 Logging Strategy

**Structured Logging:**

```python
# logging_config.py
import structlog
import logging

def configure_logging():
    structlog.configure(
        processors=[
            structlog.stdlib.filter_by_level,
            structlog.stdlib.add_logger_name,
            structlog.stdlib.add_log_level,
            structlog.stdlib.PositionalArgumentsFormatter(),
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.processors.UnicodeDecoder(),
            structlog.processors.JSONRenderer()
        ],
        context_class=dict,
        logger_factory=structlog.stdlib.LoggerFactory(),
        cache_logger_on_first_use=True,
    )

# Usage
logger = structlog.get_logger()

logger.info(
    "search_performed",
    user_id=user.id,
    query=query,
    results_count=len(results),
    duration_ms=duration * 1000,
    query_type="semantic"
)

logger.error(
    "embedding_generation_failed",
    snippet_id=snippet.id,
    error=str(e),
    retry_count=retry_count
)
```

**Log Aggregation (ELK Stack):**

```yaml
# filebeat.yml
filebeat.inputs:
  - type: container
    paths:
      - '/var/lib/docker/containers/*/*.log'
    processors:
      - add_docker_metadata:
          host: "unix:///var/run/docker.sock"

output.elasticsearch:
  hosts: ["elasticsearch:9200"]
  index: "hindsight-logs-%{+yyyy.MM.dd}"

# Kibana dashboards
- Application Logs
- Error Tracking
- Performance Metrics
- User Activity
```

### 16.3 Distributed Tracing

**OpenTelemetry Integration:**

```python
# tracing.py
from opentelemetry import trace
from opentelemetry.exporter.jaeger.thrift import JaegerExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.sqlalchemy import SQLAlchemyInstrumentor

def configure_tracing(app):
    # Set up tracer provider
    trace.set_tracer_provider(TracerProvider())
    tracer = trace.get_tracer(__name__)
    
    # Configure Jaeger exporter
    jaeger_exporter = JaegerExporter(
        agent_host_name="jaeger",
        agent_port=6831,
    )
    
    span_processor = BatchSpanProcessor(jaeger_exporter)
    trace.get_tracer_provider().add_span_processor(span_processor)
    
    # Auto-instrument FastAPI
    FastAPIInstrumentor.instrument_app(app)
    
    # Auto-instrument SQLAlchemy
    SQLAlchemyInstrumentor().instrument(engine=engine)

# Manual tracing
@tracer.start_as_current_span("semantic_search")
async def semantic_search(query: str):
    with tracer.start_as_current_span("generate_embedding"):
        embedding = await generate_embedding(query)
    
    with tracer.start_as_current_span("vector_search"):
        results = await vector_db.search(embedding)
    
    with tracer.start_as_current_span("enrich_results"):
        enriched = await enrich_with_metadata(results)
    
    return enriched
```

### 16.4 Alerting Rules

**Prometheus Alerting:**

```yaml
# alerts.yml
groups:
  - name: hindsight_alerts
    interval: 30s
    rules:
      # High error rate
      - alert: HighErrorRate
        expr: |
          rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} (threshold: 0.05)"
      
      # Slow API responses
      - alert: SlowAPIResponses
        expr: |
          histogram_quantile(0.95, 
            rate(http_request_duration_seconds_bucket[5m])
          ) > 2.0
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "API responses are slow"
          description: "P95 latency is {{ $value }}s (threshold: 2s)"
      
      # Database connection pool exhausted
      - alert: DatabaseConnectionPoolExhausted
        expr: |
          pg_stat_database_numbackends / pg_settings_max_connections > 0.8
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Database connection pool nearly exhausted"
      
      # High false positive rate
      - alert: HighFalsePositiveRate
        expr: |
          rate(alerts_dismissed_total[1h]) / rate(alerts_generated_total[1h]) > 0.20
        for: 30m
        labels:
          severity: warning
        annotations:
          summary: "High false positive rate in preventive mode"
      
      # Embedding generation failures
      - alert: EmbeddingGenerationFailures
        expr: |
          rate(embeddings_failed_total[10m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High rate of embedding generation failures"
      
      # Low search relevance
      - alert: LowSearchRelevance
        expr: |
          avg_over_time(search_relevance_score[1h]) < 3.5
        for: 1h
        labels:
          severity: warning
        annotations:
          summary: "Search relevance score is low"
```

**PagerDuty Integration:**

```python
# alerting.py
import requests

def send_pagerduty_alert(severity: str, message: str, details: dict):
    """Send alert to PagerDuty."""
    payload = {
        "routing_key": settings.PAGERDUTY_ROUTING_KEY,
        "event_action": "trigger",
        "payload": {
            "summary": message,
            "severity": severity,
            "source": "hindsight-api",
            "custom_details": details
        }
    }
    
    response = requests.post(
        "https://events.pagerduty.com/v2/enqueue",
        json=payload
    )
    
    return response.json()
```

### 16.5 Dashboards

**Grafana Dashboards:**

1. **System Health Dashboard**
   - API request rate and latency
   - Error rate by endpoint
   - Database performance metrics
   - Cache hit rate
   - Worker queue depth

2. **Business Metrics Dashboard**
   - Active users (daily, weekly, monthly)
   - Searches performed
   - PR analyses completed
   - Alerts generated and dismissed
   - Knowledge reuse rate

3. **Cost Monitoring Dashboard**
   - OpenAI API usage and cost
   - AWS infrastructure cost
   - Cost per user
   - Cost per search

4. **User Experience Dashboard**
   - Search relevance scores
   - False positive rate
   - Average time to find solution
   - IDE plugin usage

**Example Grafana Panel:**

```json
{
  "title": "Search Performance",
  "targets": [
    {
      "expr": "histogram_quantile(0.95, rate(search_duration_seconds_bucket[5m]))",
      "legendFormat": "P95 Latency"
    },
    {
      "expr": "histogram_quantile(0.50, rate(search_duration_seconds_bucket[5m]))",
      "legendFormat": "P50 Latency"
    }
  ],
  "yAxes": [
    {
      "format": "s",
      "label": "Duration"
    }
  ]
}
```

### 16.6 Health Checks

**Endpoint Health Checks:**

```python
# health.py
from fastapi import APIRouter, status
from typing import Dict

router = APIRouter()

@router.get("/health", status_code=status.HTTP_200_OK)
async def health_check() -> Dict[str, str]:
    """Basic health check."""
    return {"status": "healthy"}

@router.get("/health/ready", status_code=status.HTTP_200_OK)
async def readiness_check() -> Dict[str, any]:
    """Detailed readiness check."""
    checks = {
        "database": await check_database(),
        "redis": await check_redis(),
        "vector_db": await check_vector_db(),
        "openai_api": await check_openai_api()
    }
    
    all_healthy = all(check["status"] == "healthy" for check in checks.values())
    
    return {
        "status": "healthy" if all_healthy else "unhealthy",
        "checks": checks
    }

async def check_database() -> Dict[str, str]:
    """Check database connectivity."""
    try:
        await db.execute("SELECT 1")
        return {"status": "healthy"}
    except Exception as e:
        return {"status": "unhealthy", "error": str(e)}

async def check_redis() -> Dict[str, str]:
    """Check Redis connectivity."""
    try:
        await redis.ping()
        return {"status": "healthy"}
    except Exception as e:
        return {"status": "unhealthy", "error": str(e)}
```


## 17. Testing Strategy

### 17.1 Unit Testing

**Backend Unit Tests (pytest):**

```python
# tests/test_embedding_service.py
import pytest
from unittest.mock import Mock, patch
from services.embedding_service import EmbeddingService

@pytest.fixture
def embedding_service():
    return EmbeddingService(api_key="test_key")

@pytest.fixture
def sample_code():
    return """
    def calculate_sum(a: int, b: int) -> int:
        return a + b
    """

class TestEmbeddingService:
    def test_generate_embedding_success(self, embedding_service, sample_code):
        """Test successful embedding generation."""
        with patch('openai.Embedding.create') as mock_create:
            mock_create.return_value = {
                'data': [{'embedding': [0.1] * 1536}]
            }
            
            embedding = embedding_service.generate_embedding(sample_code)
            
            assert len(embedding) == 1536
            assert all(isinstance(x, float) for x in embedding)
            mock_create.assert_called_once()
    
    def test_generate_embedding_batch(self, embedding_service):
        """Test batch embedding generation."""
        snippets = ["code1", "code2", "code3"]
        
        with patch('openai.Embedding.create') as mock_create:
            mock_create.return_value = {
                'data': [{'embedding': [0.1] * 1536} for _ in snippets]
            }
            
            embeddings = embedding_service.generate_embeddings_batch(snippets)
            
            assert len(embeddings) == 3
            assert all(len(emb) == 1536 for emb in embeddings)
    
    def test_generate_embedding_api_error(self, embedding_service, sample_code):
        """Test handling of API errors."""
        with patch('openai.Embedding.create') as mock_create:
            mock_create.side_effect = Exception("API Error")
            
            with pytest.raises(Exception):
                embedding_service.generate_embedding(sample_code)

# tests/test_similarity_scoring.py
class TestSimilarityScoring:
    def test_calculate_similarity_score(self):
        """Test similarity score calculation."""
        query_embedding = [0.5] * 1536
        candidate_embedding = [0.5] * 1536
        metadata = {
            'timestamp': datetime.now() - timedelta(days=30),
            'reference_count': 5,
            'repo_id': 'repo-123'
        }
        
        score = calculate_similarity(
            query_embedding,
            candidate_embedding,
            metadata,
            query_repo='repo-123'
        )
        
        assert 0.0 <= score <= 1.0
        assert score > 0.8  # High similarity expected
    
    def test_recency_decay(self):
        """Test that older results get lower scores."""
        recent_score = calculate_recency_score(days_old=10)
        old_score = calculate_recency_score(days_old=365)
        
        assert recent_score > old_score
```

**Frontend Unit Tests (Jest + React Testing Library):**

```typescript
// tests/SearchBar.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { SearchBar } from '../components/SearchBar';

describe('SearchBar', () => {
  it('renders search input', () => {
    render(<SearchBar onSearch={jest.fn()} />);
    expect(screen.getByPlaceholderText(/search/i)).toBeInTheDocument();
  });
  
  it('calls onSearch when form is submitted', async () => {
    const mockOnSearch = jest.fn();
    render(<SearchBar onSearch={mockOnSearch} />);
    
    const input = screen.getByPlaceholderText(/search/i);
    fireEvent.change(input, { target: { value: 'test query' } });
    fireEvent.submit(input.closest('form')!);
    
    await waitFor(() => {
      expect(mockOnSearch).toHaveBeenCalledWith('test query');
    });
  });
  
  it('shows autocomplete suggestions', async () => {
    render(<SearchBar onSearch={jest.fn()} />);
    
    const input = screen.getByPlaceholderText(/search/i);
    fireEvent.change(input, { target: { value: 'auth' } });
    
    await waitFor(() => {
      expect(screen.getByText(/authentication/i)).toBeInTheDocument();
    });
  });
});
```

### 17.2 Integration Testing

**API Integration Tests:**

```python
# tests/integration/test_search_api.py
import pytest
from httpx import AsyncClient
from main import app

@pytest.mark.asyncio
class TestSearchAPI:
    async def test_semantic_search_flow(self, client: AsyncClient, auth_token: str):
        """Test complete semantic search flow."""
        # 1. Authenticate
        headers = {"Authorization": f"Bearer {auth_token}"}
        
        # 2. Perform search
        response = await client.post(
            "/api/v1/search/semantic",
            json={
                "query": "database connection pooling",
                "filters": {"languages": ["python"]},
                "limit": 10
            },
            headers=headers
        )
        
        assert response.status_code == 200
        data = response.json()
        
        # 3. Verify response structure
        assert "results" in data
        assert "total_results" in data
        assert "query_time_ms" in data
        
        # 4. Verify results
        assert len(data["results"]) <= 10
        for result in data["results"]:
            assert "snippet_id" in result
            assert "code" in result
            assert "similarity_score" in result
            assert 0.0 <= result["similarity_score"] <= 1.0
    
    async def test_pr_analysis_flow(self, client: AsyncClient, auth_token: str):
        """Test PR analysis flow."""
        headers = {"Authorization": f"Bearer {auth_token}"}
        
        # Submit PR for analysis
        response = await client.post(
            "/api/v1/analyze-pr",
            json={
                "pr_url": "https://github.com/test/repo/pull/123",
                "diff": "diff --git a/test.py...",
                "analysis_mode": "preventive"
            },
            headers=headers
        )
        
        assert response.status_code == 200
        data = response.json()
        
        assert "analysis_id" in data
        assert "risk_score" in data
        assert "alerts" in data
        assert isinstance(data["alerts"], list)

# tests/integration/test_ingestion_pipeline.py
@pytest.mark.asyncio
class TestIngestionPipeline:
    async def test_repository_ingestion(self, db_session, mock_github_api):
        """Test complete repository ingestion pipeline."""
        # 1. Trigger ingestion
        job = await ingestion_service.ingest_repository(
            repo_url="https://github.com/test/repo",
            access_token="test_token"
        )
        
        assert job.status == "queued"
        
        # 2. Wait for completion (with timeout)
        await wait_for_job_completion(job.id, timeout=300)
        
        # 3. Verify data was ingested
        commits = await db_session.execute(
            "SELECT COUNT(*) FROM commits WHERE repository_id = %s",
            job.repository_id
        )
        assert commits.scalar() > 0
        
        snippets = await db_session.execute(
            "SELECT COUNT(*) FROM code_snippets WHERE repository_id = %s",
            job.repository_id
        )
        assert snippets.scalar() > 0
        
        # 4. Verify embeddings were generated
        embeddings = await db_session.execute(
            "SELECT COUNT(*) FROM embeddings WHERE snippet_id IN "
            "(SELECT id FROM code_snippets WHERE repository_id = %s)",
            job.repository_id
        )
        assert embeddings.scalar() > 0
```

### 17.3 End-to-End Testing

**E2E Tests (Playwright):**

```typescript
// tests/e2e/search.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Search Flow', () => {
  test.beforeEach(async ({ page }) => {
    // Login
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/dashboard');
  });
  
  test('user can perform semantic search', async ({ page }) => {
    // Navigate to search
    await page.goto('/search');
    
    // Enter query
    await page.fill('[data-testid="search-input"]', 'authentication middleware');
    await page.click('[data-testid="search-button"]');
    
    // Wait for results
    await page.waitForSelector('[data-testid="search-results"]');
    
    // Verify results are displayed
    const results = await page.locator('[data-testid="search-result"]').count();
    expect(results).toBeGreaterThan(0);
    
    // Click on first result
    await page.click('[data-testid="search-result"]:first-child');
    
    // Verify detail view
    await expect(page.locator('[data-testid="code-viewer"]')).toBeVisible();
    await expect(page.locator('[data-testid="commit-info"]')).toBeVisible();
  });
  
  test('user can view PR analysis', async ({ page }) => {
    await page.goto('/repositories/repo-123/pull-requests');
    
    // Click on analyzed PR
    await page.click('[data-testid="pr-item"]:first-child');
    
    // Verify analysis is displayed
    await expect(page.locator('[data-testid="risk-score"]')).toBeVisible();
    await expect(page.locator('[data-testid="alerts-list"]')).toBeVisible();
    
    // Dismiss an alert
    await page.click('[data-testid="dismiss-alert"]:first-child');
    await page.fill('[data-testid="dismiss-reason"]', 'False positive');
    await page.click('[data-testid="confirm-dismiss"]');
    
    // Verify alert is dismissed
    await expect(page.locator('[data-testid="alert-dismissed"]')).toBeVisible();
  });
});
```

### 17.4 Performance Testing

**Load Testing (Locust):**

```python
# tests/performance/locustfile.py
from locust import HttpUser, task, between

class HindsightUser(HttpUser):
    wait_time = between(1, 3)
    
    def on_start(self):
        """Login before starting tasks."""
        response = self.client.post("/api/v1/auth/login", json={
            "email": "test@example.com",
            "password": "password123"
        })
        self.token = response.json()["access_token"]
        self.headers = {"Authorization": f"Bearer {self.token}"}
    
    @task(3)
    def search_semantic(self):
        """Perform semantic search (most common operation)."""
        self.client.post(
            "/api/v1/search/semantic",
            json={
                "query": "database connection",
                "limit": 10
            },
            headers=self.headers
        )
    
    @task(1)
    def analyze_pr(self):
        """Analyze pull request."""
        self.client.post(
            "/api/v1/analyze-pr",
            json={
                "pr_url": "https://github.com/test/repo/pull/123",
                "diff": "diff --git a/test.py...",
                "analysis_mode": "preventive"
            },
            headers=self.headers
        )
    
    @task(2)
    def get_insights(self):
        """Get repository insights."""
        self.client.get(
            "/api/v1/insights/repository/repo-123",
            headers=self.headers
        )

# Run: locust -f locustfile.py --host=https://staging.hindsight.dev
```

**Performance Benchmarks:**

```bash
# Run load test
locust -f tests/performance/locustfile.py \
  --host=https://staging.hindsight.dev \
  --users=100 \
  --spawn-rate=10 \
  --run-time=10m \
  --html=report.html

# Expected results:
# - Search latency (p95): <1s
# - PR analysis latency (p95): <3min
# - Error rate: <1%
# - Throughput: >100 req/s
```

### 17.5 Security Testing

**Security Scan (OWASP ZAP):**

```yaml
# .github/workflows/security-scan.yml
name: Security Scan

on:
  schedule:
    - cron: '0 2 * * 0'  # Weekly on Sunday

jobs:
  zap_scan:
    runs-on: ubuntu-latest
    steps:
      - name: ZAP Scan
        uses: zaproxy/action-full-scan@v0.4.0
        with:
          target: 'https://staging.hindsight.dev'
          rules_file_name: '.zap/rules.tsv'
          cmd_options: '-a'
```

**Dependency Scanning:**

```bash
# Python dependencies
pip-audit

# Node.js dependencies
npm audit

# Container scanning
trivy image hindsight-api:latest
```

### 17.6 Test Coverage

**Coverage Requirements:**

```ini
# .coveragerc
[run]
source = src
omit = 
    */tests/*
    */migrations/*
    */venv/*

[report]
precision = 2
show_missing = True
skip_covered = False

fail_under = 80  # Minimum 80% coverage required
```

**Coverage Report:**

```bash
# Run tests with coverage
pytest --cov=src --cov-report=html --cov-report=term

# Expected coverage:
# - Overall: >80%
# - Critical paths (search, analysis): >90%
# - Utilities: >70%
```


## 18. Conclusion

### 18.1 Summary

Hindsight represents a comprehensive solution to the institutional knowledge loss problem faced by scaling development teams. By leveraging AI-powered semantic search, machine learning-based pattern detection, and proactive knowledge surfacing, the system transforms how teams capture, preserve, and reuse their collective expertise.

The architecture is designed with scalability, maintainability, and security as core principles:

- **Modular microservices architecture** enables independent scaling and deployment of components
- **Hybrid storage strategy** optimizes for both structured metadata queries and semantic similarity search
- **Event-driven processing** ensures efficient resource utilization and real-time responsiveness
- **Comprehensive security measures** protect sensitive code and maintain access controls
- **Robust monitoring and observability** provide visibility into system health and user behavior

### 18.2 Key Technical Decisions

**1. Vector Database Selection**
- MVP: FAISS (self-hosted, cost-effective)
- Production: Pinecone (managed, scalable, reliable)
- Rationale: Balance between cost and operational complexity

**2. Embedding Model**
- OpenAI text-embedding-3-small (1536 dimensions)
- Rationale: Proven quality, reasonable cost, good performance
- Future: Consider fine-tuning or self-hosted models for cost optimization

**3. Backend Framework**
- FastAPI with Python 3.10+
- Rationale: High performance, async support, excellent API documentation, strong typing

**4. Clustering Algorithm**
- DBSCAN for bug pattern detection
- Rationale: Handles noise well, doesn't require predefined cluster count, density-based

**5. Deployment Strategy**
- Containerized services on AWS ECS/Fargate
- Rationale: Serverless container management, auto-scaling, cost-effective

### 18.3 Success Factors

The success of Hindsight depends on several critical factors:

1. **Embedding Quality**: Accurate semantic representations are fundamental to search relevance
2. **Low False Positive Rate**: Preventive mode must maintain user trust through high precision
3. **Performance**: Sub-second search latency is essential for developer adoption
4. **User Experience**: Non-intrusive integration into existing workflows
5. **Data Privacy**: Strict security measures to protect sensitive code
6. **Continuous Improvement**: Feedback loops to refine models and algorithms

### 18.4 Competitive Advantages

Hindsight differentiates itself through:

- **Team-Specific Knowledge**: Focus on institutional memory rather than generic code suggestions
- **Dual-Mode Operation**: Both proactive (helpful) and preventive (protective) capabilities
- **Historical Context**: Rich metadata linking code to discussions, decisions, and evolution
- **Pattern Learning**: Automatic identification of recurring issues specific to the team
- **Transparency**: Clear explanations for suggestions and alerts, building trust

### 18.5 Next Steps

**Immediate Actions (Weeks 1-4):**
1. Set up development environment and infrastructure
2. Implement core ingestion pipeline for GitHub repositories
3. Build basic semantic search with FAISS
4. Create minimal web dashboard (Streamlit)
5. Onboard first pilot team

**Short-Term Goals (Months 1-3):**
1. Complete MVP with search and basic analytics
2. Gather user feedback and iterate on UX
3. Implement incremental indexing
4. Add support for multiple programming languages
5. Achieve 5 pilot teams with positive feedback

**Medium-Term Goals (Months 4-9):**
1. Launch preventive mode with PR analysis
2. Develop VS Code extension for proactive mode
3. Implement bug pattern clustering
4. Add GitLab and Bitbucket support
5. Scale to 50+ teams

**Long-Term Vision (Year 2+):**
1. Enterprise features (SSO, advanced RBAC, audit logs)
2. Self-hosted deployment option
3. Advanced AI capabilities (fine-tuned models, multi-modal search)
4. Platform integrations (Slack, Jira, Confluence)
5. Community features (public knowledge sharing, pattern marketplace)

### 18.6 Final Remarks

Hindsight addresses a real and growing problem in software development: the loss of institutional knowledge as teams scale. By combining modern AI techniques with thoughtful system design, we can help development teams work more efficiently, avoid repeating mistakes, and build on the collective wisdom of their organization.

The technical foundation is solid, the architecture is scalable, and the value proposition is clear. With careful execution, user-centric design, and continuous iteration based on feedback, Hindsight has the potential to become an indispensable tool for development teams worldwide.

---

**Document Status**: Ready for Implementation  
**Next Review Date**: March 15, 2026  
**Approval Required From**: Technical Lead, Product Manager, Security Team

**Prepared By**: Software Architecture Team  
**Date**: February 15, 2026  
**Version**: 1.0
