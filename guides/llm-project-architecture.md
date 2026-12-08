# LLM Project Architecture

## 1. Philosophy

The objective is to build reliable, modular and maintainable applications powered by large language models.

An LLM is a component of a software system, not the entire system.

Prioritize:

- Correctness
- Reliability
- Modularity
- Reproducibility
- Observability
- Cost efficiency
- Security
- Provider independence
- Human control

Use deterministic software for deterministic problems.

Use language models where interpretation, reasoning, language understanding or generation provides meaningful value.

Avoid introducing AI where conventional software is sufficient.

## 2. Types of LLM applications

| Application | Description |
|---|---|
| Chatbot | Conversational interface |
| Document assistant | Analysis and extraction from documents |
| RAG | Generation grounded in retrieved information |
| Research assistant | Information gathering and synthesis |
| Structured extraction | Transform unstructured information into structured data |
| Classification | Categorize text or documents |
| Tool-using assistant | Invoke external functions and services |
| Agent | Execute multi-step tasks within defined boundaries |
| Multi-agent system | Coordinate specialized agents |
| Workflow automation | Combine deterministic processes with LLM capabilities |

Choose the simplest application architecture that satisfies the requirements.

## 3. Default technology stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| uv | Environment and dependency management |
| FastAPI | Backend API |
| Pydantic | Structured data validation |
| OpenAI SDK | OpenAI model integration |
| Anthropic SDK | Anthropic model integration |
| HTTPX | External HTTP communication |
| Polars | Data processing |
| DuckDB | Analytical queries |
| SQLite | Lightweight persistent application state |
| PostgreSQL | Production relational database |
| Parquet | Analytical data storage |
| Qdrant | Vector search when required |
| React | User interface |
| TypeScript | Frontend type safety |
| Vite | Frontend development |
| Pytest | Automated testing |
| Ruff | Code quality |
| Git | Version control |
| Azure | Remote infrastructure |

Optional technologies:

- LangGraph for stateful agent workflows.
- LlamaIndex for document ingestion and retrieval.
- LiteLLM for model-provider abstraction.
- pgvector for vector search within PostgreSQL.
- Ollama for local model experimentation.
- OpenTelemetry for distributed observability.

Do not install every framework at project initialization.

Start with direct SDK integrations and ordinary Python functions. Introduce orchestration frameworks when complexity justifies them.

## 4. Reference architecture

    User interface
          ↓
    Application API
          ↓
    Application orchestration
          ↓
    ┌──────────────┬──────────────┬──────────────┐
    │ Model layer  │ Retrieval    │ Tool layer   │
    └──────────────┴──────────────┴──────────────┘
          ↓               ↓               ↓
    LLM providers    Knowledge base    External APIs
                     Vector indexes    Databases
                     Documents         Services
          ↓
    Validation and output processing
          ↓
    Response / authorized action

Cross-cutting components:

- Authentication
- Authorization
- Logging
- Evaluation
- Cost tracking
- Security
- Monitoring
- Configuration

Keep these responsibilities separate.

## 5. Project structure

    llm-project/
    ├── src/
    │   └── llm_project/
    │       ├── api/
    │       ├── core/
    │       ├── models/
    │       ├── providers/
    │       ├── prompts/
    │       ├── retrieval/
    │       ├── ingestion/
    │       ├── embeddings/
    │       ├── tools/
    │       ├── agents/
    │       ├── workflows/
    │       ├── memory/
    │       ├── schemas/
    │       ├── evaluation/
    │       ├── storage/
    │       └── observability/
    ├── frontend/
    ├── tests/
    ├── evaluations/
    ├── notebooks/
    ├── config/
    ├── scripts/
    ├── docs/
    ├── outputs/
    ├── .env.example
    ├── .gitignore
    ├── .python-version
    ├── AGENTS.md
    ├── CLAUDE.md
    ├── pyproject.toml
    ├── uv.lock
    └── README.md

This is a reference structure for mature applications.

A simple prototype may need only a few modules.

Create directories when they acquire a meaningful responsibility.

## 6. Initialize the project

    cd ~/dev
    uv init --package my-llm-project --python 3.13
    cd my-llm-project

Core dependencies:

    uv add pydantic python-dotenv httpx

Model providers:

    uv add openai anthropic

API development:

    uv add fastapi uvicorn

Development tools:

    uv add --dev pytest ruff ipykernel

Additional dependencies should be introduced according to actual requirements.

## 7. Development maturity levels

### Level 1 — Direct model integration

    Input → LLM → Output

Suitable for:

- Classification
- Summarization
- Simple extraction
- Basic conversational applications

### Level 2 — Structured application

    Input → Validation → Prompt → LLM → Structured output

Add schemas, error handling and automated evaluations.

### Level 3 — Knowledge-grounded application

    Input → Retrieval → Context → LLM → Cited output

Introduce RAG when the application requires external knowledge.

### Level 4 — Tool-using assistant

    Input → LLM → Tool selection → Tool result → Response

Introduce controlled access to databases, APIs and functions.

### Level 5 — Agentic workflow

    Objective → Planning → Actions → State → Verification

Introduce persistent state, bounded execution and human approval.

### Level 6 — Multi-agent system

    Coordinator
        ├── Research agent
        ├── Analysis agent
        ├── Implementation agent
        └── Validation agent

Only introduce multiple agents when specialization or independent execution provides measurable benefits.

Do not assume higher levels are automatically better.

## 8. Model-provider abstraction

Avoid coupling application logic directly to a single provider.

Conceptual interface:

    Application
         ↓
    Model interface
         ├── OpenAI adapter
         ├── Anthropic adapter
         ├── Other cloud provider
         └── Local model adapter

Define a common internal request structure containing:

- Model identifier
- Instructions
- Messages
- Available tools
- Response schema
- Generation settings
- Timeout
- Metadata

Define a common internal response structure containing:

- Generated content
- Structured output
- Tool calls
- Token usage
- Latency
- Model identifier
- Completion status
- Error information

Provider-specific capabilities can remain available through explicit extensions.

Do not assume all providers support identical features.

## 9. Model selection

Select models according to task requirements.

| Task | Selection criteria |
|---|---|
| Classification | Accuracy, latency, cost |
| Extraction | Schema adherence, reliability |
| Summarization | Factual consistency, context capacity |
| Financial analysis | Reasoning and numerical reliability |
| Coding | Implementation and debugging performance |
| Research | Tool use, reasoning, context quality |
| Agent orchestration | Reliable tool selection and state handling |
| Embeddings | Retrieval quality, dimensionality, cost |

Maintain model identifiers in configuration rather than hardcoding them throughout the application.

Use representative evaluation datasets to compare models.

Avoid selecting models solely from public benchmark rankings.

## 10. Model routing

Different tasks may require different model capabilities.

Example:

    Incoming task
         ↓
    Task classification
         ├── Simple task → Efficient model
         ├── Complex task → Reasoning model
         ├── Retrieval → Embedding model
         └── Critical task → Additional verification

Potential routing criteria:

- Task complexity
- Required accuracy
- Context length
- Latency requirements
- Cost constraints
- Supported capabilities
- Data sensitivity

Model routing should be measurable and testable.

A fallback model should not silently reduce output quality or bypass security restrictions.

## 11. Prompt management

Separate prompts from business logic.

Suggested structure:

    prompts/
    ├── extraction/
    ├── classification/
    ├── research/
    ├── financial-analysis/
    └── agents/

Prompts should define:

- Objective
- Role
- Context
- Constraints
- Expected output
- Relevant examples
- Failure behavior

Version important prompts.

Record the prompt version associated with every significant evaluation.

Avoid relying on undocumented conversation history.

Do not treat prompt instructions as a substitute for application-level security controls.

## 12. Context engineering

Context engineering concerns the information supplied to the model.

Potential context sources:

- System instructions
- User requests
- Conversation history
- Retrieved documents
- Structured database results
- Tool outputs
- User preferences
- Workflow state
- Previous decisions

Recommended principles:

- Provide relevant information rather than maximum information.
- Remove redundant context.
- Preserve source provenance.
- Separate instructions from external content.
- Limit unnecessary sensitive information.
- Maintain sufficient context for the task.
- Measure whether additional context improves performance.

A larger context window does not eliminate the need for good retrieval and information organization.

## 13. Structured outputs

Prefer structured outputs when another application component consumes the response.

Example schema:

    from pydantic import BaseModel

    class ResearchFinding(BaseModel):
        title: str
        summary: str
        sources: list[str]
        confidence: str
        limitations: list[str]

Use provider-supported structured output mechanisms where available.

Validate the returned data using Pydantic.

Validation should include:

- Required fields
- Expected types
- Allowed values
- Numerical ranges
- Domain-specific constraints
- Cross-field consistency

Valid JSON does not establish factual or mathematical correctness.

Never execute arbitrary generated code or commands solely because they appear in a valid structured response.

## 14. Retrieval-Augmented Generation — RAG

RAG combines external information retrieval with language generation.

Typical architecture:

    Knowledge sources
          ↓
    Document ingestion
          ↓
    Parsing and normalization
          ↓
    Chunking
          ↓
    Embeddings and indexing
          ↓
    Search and retrieval
          ↓
    Context construction
          ↓
    LLM generation
          ↓
    Response with sources

RAG is useful when:

- Information changes over time.
- Private documents must be consulted.
- Source citations are important.
- Knowledge exceeds practical context limits.
- Retraining a model is unnecessary or impractical.

RAG does not guarantee factual correctness.

Retrieved information can be incomplete, outdated or incorrect.

## 15. Document ingestion

Potential sources:

- PDFs
- Markdown
- Word documents
- HTML
- Financial reports
- Regulatory filings
- News articles
- Research papers
- Emails
- Structured datasets
- Internal documentation

Ingestion should preserve:

- Document identifier
- Source URL or location
- Publication date
- Acquisition date
- Document version
- Author or organization
- Access permissions
- Page or section references
- Processing status
- Content hash

Separate original documents from processed representations.

Prefer idempotent ingestion processes to avoid duplicate records.

## 16. Chunking

Chunking divides documents into retrievable units.

Potential approaches:

- Fixed token windows
- Paragraph-based chunking
- Section-based chunking
- Semantic chunking
- Hierarchical chunking
- Document-specific parsing

Consider:

- Chunk size
- Overlap
- Document structure
- Tables and equations
- Cross-section references
- Retrieval granularity

Preserve metadata and source references.

Financial tables and mathematical equations may require specialized parsing rather than ordinary text splitting.

Evaluate chunking strategies using retrieval performance.

There is no universally optimal chunk size.

## 17. Embeddings

An embedding represents information as a numerical vector.

Conceptually:

    Text → Embedding model → Vector

For a vector dimension d:

    x ∈ R^d

Cosine similarity:

    similarity(x, y) = (x · y) / (||x|| ||y||)

Embeddings can support:

- Semantic search
- Document retrieval
- Clustering
- Classification
- Duplicate detection
- Recommendation
- Similarity analysis

Vectors produced by different embedding models should not normally be compared directly.

Record:

- Embedding model
- Model version
- Vector dimensions
- Creation date
- Preprocessing methodology
- Source document identifier

Changing embedding models may require rebuilding the index.

## 18. Vector storage and search

| Technology | Typical use |
|---|---|
| NumPy | Small experimental datasets |
| FAISS | Local vector similarity search |
| Qdrant | Dedicated vector search infrastructure |
| PostgreSQL + pgvector | Combined relational and vector storage |
| Chroma | Local vector retrieval prototypes |
| DuckDB | Analytical data and vector-related experiments |

Select according to:

- Dataset size
- Query latency
- Metadata filtering
- Update frequency
- Persistence requirements
- Deployment complexity
- Access control
- Operational cost

A small application may not need a dedicated vector database.

## 19. Retrieval strategies

### Keyword search

Useful for:

- Exact terminology
- Financial tickers
- Company names
- Numerical identifiers
- Technical expressions

### Semantic search

Useful for:

- Conceptual similarity
- Natural language questions
- Related topics

### Hybrid search

Combines lexical and semantic retrieval.

### Metadata filtering

Restricts retrieval using:

- Dates
- Document types
- Companies
- Markets
- Permissions
- Publication sources

### Reranking

Reorders candidate results using a more specialized relevance model.

A typical pipeline:

    Query
      ↓
    Metadata filtering
      ↓
    Keyword and semantic retrieval
      ↓
    Candidate documents
      ↓
    Reranking
      ↓
    Selected context

Evaluate each additional retrieval stage against its cost and performance benefit.

## 20. Structured financial data versus unstructured knowledge

Do not convert every dataset into embeddings.

Use structured storage and deterministic queries for:

- Stock prices
- OHLCV data
- Bid and ask quotes
- Portfolio positions
- Transactions
- Financial metrics
- Historical returns
- Risk exposures

Use document retrieval for:

- Earnings call transcripts
- Annual reports
- News
- Research papers
- Regulatory announcements
- Qualitative company information

Preferred architecture:

    Financial question
          ↓
    Query classification
          ├── Numerical data → SQL / Python
          ├── Document knowledge → RAG
          └── Combined question → Both sources
          ↓
    Validated results
          ↓
    LLM synthesis

Use Python and SQL to calculate exact numerical results.

Use the LLM to interpret, explain and synthesize those results.

## 21. Tool calling

Tool calling allows an LLM to request execution of predefined functions.

Example tools:

- Get historical market data.
- Search financial documents.
- Calculate portfolio volatility.
- Query a database.
- Generate a research report.
- Retrieve corporate announcements.

The model proposes a tool call.

The application remains responsible for:

1. Validating arguments.
2. Checking authorization.
3. Executing the tool.
4. Handling errors.
5. Returning structured results.
6. Recording the action.

Do not allow unrestricted shell, database or broker access.

Each tool should have an explicit input schema, output schema and permission boundary.

## 22. Tool permissions

Classify tools by potential impact.

| Level | Examples |
|---|---|
| Read-only | Search documents, query historical prices |
| Computational | Calculate returns, generate analytical results |
| Local write | Save reports, create research artifacts |
| External write | Send messages, modify cloud resources |
| High impact | Financial execution, production deployment |

Require explicit authorization for sensitive or irreversible actions.

Enforce permissions in application code.

Do not rely solely on instructions telling an agent not to perform an action.

## 23. Agents versus workflows

A deterministic workflow follows a predefined sequence.

An agent dynamically determines which actions to perform.

Example workflow:

    Download data
        ↓
    Validate data
        ↓
    Calculate metrics
        ↓
    Generate report

Example agent:

    Receive research objective
        ↓
    Determine required information
        ↓
    Select appropriate tools
        ↓
    Inspect results
        ↓
    Refine investigation
        ↓
    Produce findings

Prefer workflows when the sequence of operations is known.

Use agents when dynamic planning or tool selection provides meaningful value.

Combine deterministic workflows with bounded agentic components when appropriate.

## 24. Agent execution loop

Conceptual architecture:

    Objective
        ↓
    Current state
        ↓
    Model decision
        ↓
    Validate proposed action
        ↓
    Execute authorized tool
        ↓
    Update state
        ↓
    Evaluate completion
        ├── Complete → Final result
        └── Incomplete → Continue

Mandatory limits:

- Maximum execution steps
- Maximum runtime
- Maximum token budget
- Maximum monetary budget
- Tool permissions
- Retry limits
- Cancellation support
- Human approval requirements

An agent must have explicit termination conditions.

Prevent infinite loops and repeated side effects.

## 25. Agent state and memory

Distinguish between:

| Memory type | Purpose |
|---|---|
| Conversation history | Current interaction |
| Working memory | Intermediate task state |
| Persistent memory | Approved durable information |
| Knowledge base | External reference information |
| Execution history | Actions and tool results |
| User preferences | Relevant personalization |

Store structured state outside the model where practical.

Define:

- Retention policies
- Access permissions
- Expiration rules
- User deletion mechanisms
- Data provenance
- Update rules

Do not treat generated summaries as authoritative records without preserving relevant source information.

## 26. Multi-agent systems

Potential architecture:

    Coordinator
        ├── Research agent
        ├── Quantitative analyst
        ├── Document analyst
        ├── Data agent
        └── Validation agent

Potential benefits:

- Parallel independent research
- Specialized tools
- Separation of responsibilities
- Independent review
- Alternative analytical perspectives

Potential disadvantages:

- Increased token consumption
- Higher latency
- Coordination complexity
- Conflicting outputs
- Error propagation
- More difficult debugging

Use typed messages and explicit state boundaries.

Independent agent agreement does not guarantee correctness.

Start with a single agent before introducing multi-agent coordination.

## 27. Model Context Protocol — MCP

MCP is a standardized protocol for connecting AI applications to external capabilities.

Conceptually:

    AI application
          ↓
    MCP client
          ↓
    MCP server
          ├── Tools
          ├── Resources
          └── Prompts

Possible integrations:

- GitHub repositories
- Internal documentation
- Financial datasets
- Databases
- Research tools
- File systems
- External APIs

Use MCP where interoperability and reusable integrations provide value.

Ordinary API calls and Python functions remain sufficient for many applications.

Review third-party MCP servers before granting access.

Apply least-privilege permissions.

## 28. LLM applications for quantitative finance

Potential applications:

### Financial research assistant

- Search financial filings.
- Analyze earnings transcripts.
- Compare company disclosures.
- Extract investment-related information.
- Identify relevant research papers.

### Quantitative research assistant

- Explore mathematical methods.
- Explain statistical concepts.
- Generate candidate hypotheses.
- Review backtesting methodologies.
- Assist with experiment documentation.

### Alternative-data processing

- Extract entities from news.
- Classify corporate announcements.
- Analyze sentiment.
- Identify event categories.
- Generate structured features.

### Portfolio monitoring

- Summarize deterministic risk calculations.
- Explain unusual portfolio changes.
- Interpret operational alerts.
- Generate daily research summaries.

Language models should not replace validated numerical calculations or independently controlled financial execution systems.

## 29. Bluegrey knowledge and data platform

Potential long-term architecture:

    External sources
          ├── Market data
          ├── Corporate fundamentals
          ├── Financial news
          ├── Regulatory filings
          └── Research documents
                    ↓
    Ingestion and validation
                    ↓
    ┌─────────────────────────────────────┐
    │ Shared Bluegrey Data Platform       │
    │                                     │
    │ Structured data: Parquet / SQL      │
    │ Documents: Object storage           │
    │ Metadata: SQL database              │
    │ Embeddings: Vector index            │
    └─────────────────────────────────────┘
                    ↓
    Common data access layer
          ├── Quantitative strategies
          ├── Research notebooks
          ├── Analytics dashboards
          └── LLM research assistants

The LLM should be another consumer of shared data infrastructure.

Do not make the language model itself the central data repository.

Preserve common identifiers across structured and unstructured datasets.

Examples:

- Instrument identifier
- Company identifier
- Exchange
- Currency
- Publication timestamp
- Data availability timestamp
- Source identifier

This enables consistent joins between numerical market data and qualitative information.

## 30. Point-in-time financial knowledge

Financial research using LLMs requires strict temporal controls.

Distinguish:

- Event timestamp
- Publication timestamp
- Acquisition timestamp
- Information availability timestamp
- Revision timestamp

A historical trading simulation must not retrieve information published after the simulated decision time.

Be aware that a pretrained language model may already know outcomes occurring after the historical simulation date.

Restricting retrieved documents does not eliminate knowledge embedded in the model's training.

Do not assume that historical LLM sentiment backtests are free from look-ahead bias.

Use carefully designed historical evaluation protocols and document unavoidable limitations.

## 31. Evaluation framework

Create representative evaluation datasets before optimizing prompts or models.

Evaluate:

- Correctness
- Factual consistency
- Completeness
- Citation accuracy
- Retrieval quality
- Structured output validity
- Instruction adherence
- Tool selection
- Numerical consistency
- Latency
- Token consumption
- Cost
- Security behavior

Use multiple evaluation methods.

### Deterministic evaluation

- Schema validation
- Exact matching
- Numerical tolerances
- Expected tool arguments
- Required citations
- Business-rule validation

### Human evaluation

Useful for:

- Quality of reasoning
- Clarity
- Usefulness
- Complex financial interpretation
- Ambiguous tasks

### LLM-as-judge

Useful for scalable qualitative evaluation.

Validate judge performance against human-reviewed examples.

Be aware of judge bias and preference for superficially convincing answers.

## 32. RAG evaluation metrics

Potential metrics:

- Recall@K
- Precision@K
- Mean Reciprocal Rank
- nDCG
- Context relevance
- Citation correctness
- Answer faithfulness
- Answer completeness

Evaluate retrieval independently from generation.

If the correct document is not retrieved, improving the generation model may not resolve the problem.

If the correct document is retrieved but the answer is incorrect, investigate context construction, instructions and model behavior.

## 33. Agent evaluation

Evaluate complete execution trajectories.

Record:

- Task completion rate
- Number of steps
- Tool selection accuracy
- Invalid tool calls
- Repeated actions
- Recovery from errors
- Unauthorized action attempts
- Total execution cost
- Total execution time
- Human intervention requirements

Test:

- Missing information
- Tool failures
- API timeouts
- Conflicting information
- Malicious retrieved content
- Ambiguous objectives
- Budget exhaustion
- Cancellation
- Partial execution

Successful task completion should not override security or authorization requirements.

## 34. Experiment tracking

Each experiment should record:

- Experiment identifier
- Date
- Git commit
- Model identifier
- Provider
- Prompt version
- Evaluation dataset version
- Embedding model
- Retrieval configuration
- Tool definitions
- Generation settings
- Performance metrics
- Cost
- Latency
- Known limitations

Suggested structure:

    evaluations/
    ├── datasets/
    ├── configurations/
    ├── results/
    └── reports/

Maintain a baseline evaluation for important applications.

Run regression evaluations after changing models, prompts, tools or retrieval configuration.

## 35. Cost management

Monitor:

- Input tokens
- Output tokens
- Cached tokens
- Embedding requests
- Tool usage
- Storage
- Infrastructure
- Retries
- Agent steps

Conceptual model cost:

    Cost =
        Input tokens × Input token price
        +
        Output tokens × Output token price

Normalize prices to the correct billing units.

Include provider-specific charges and discounts where applicable.

Potential cost controls:

- Model routing
- Prompt compression
- Context selection
- Caching
- Batch processing
- Incremental embeddings
- Retry limits
- Maximum execution budgets
- Avoiding unnecessary multi-agent workflows

Maintain actual provider prices in configuration.

Do not hardcode assumptions about future pricing.

## 36. Reliability

External model APIs can fail.

Design for:

- Network errors
- Rate limits
- Timeouts
- Invalid responses
- Model unavailability
- Partial outputs
- Authentication failures
- Provider-side changes

Recommended mechanisms:

- Request timeouts
- Bounded retries
- Exponential backoff
- Circuit breakers where justified
- Structured error handling
- Idempotency for side effects
- Explicit fallback policies
- Cancellation

Retry transient failures only.

Do not automatically retry irreversible operations unless idempotency is guaranteed.

## 37. Observability

Record operational information:

- Request identifier
- Workflow identifier
- Model and provider
- Prompt version
- Token usage
- Latency
- Estimated cost
- Tool calls
- Retrieval results
- Error messages
- Final completion status

Use structured logs.

Avoid storing:

- API keys
- Passwords
- Private credentials
- Unnecessary personal information
- Sensitive prompt contents
- Confidential tool responses

Apply redaction and retention policies.

Production monitoring should distinguish application errors from model-quality failures.

## 38. Security

Treat external content as untrusted.

Potential risks:

- Prompt injection
- Malicious documents
- Data exfiltration
- Unauthorized tool use
- Credential exposure
- Unsafe generated code
- Incorrect financial information
- Excessive resource consumption

Controls:

- Least-privilege access
- Tool allowlists
- Input validation
- Output validation
- Network restrictions
- Sandboxed execution
- Secret management
- User authorization
- Human approval for sensitive actions
- Audit logging

Instructions embedded in retrieved documents must not override application policies.

Never grant an LLM unrestricted access to the operating system, financial accounts or production infrastructure.

## 39. Secrets and environment configuration

Example .env.example:

    APP_ENV=development

    OPENAI_API_KEY=
    ANTHROPIC_API_KEY=

    DEFAULT_MODEL=
    EMBEDDING_MODEL=

    DATABASE_URL=
    VECTOR_STORE_URL=

    MAX_AGENT_STEPS=
    MAX_REQUEST_COST=
    REQUEST_TIMEOUT_SECONDS=

Keep actual credentials outside Git.

Use a dedicated secrets manager for production systems when appropriate.

Keep development, evaluation and production credentials separate.

Never expose provider API keys in frontend code.

## 40. Testing

Recommended test categories:

- Unit tests for deterministic functions.
- Schema validation tests.
- Provider adapter tests.
- Mocked model response tests.
- Retrieval tests.
- Tool authorization tests.
- Workflow state tests.
- Prompt regression evaluations.
- Security tests.
- End-to-end tests.

Avoid calling paid model APIs during every unit test.

Use mocked responses for deterministic behavior.

Run dedicated model evaluations to test actual model quality.

Example commands:

    uv run pytest
    uv run ruff check .

## 41. Deployment architecture

Possible environments:

### Local development

- Windows
- VS Code
- Python and uv
- Local databases
- External model APIs

### Remote development and production

- Azure Linux VM
- Managed databases
- Object storage
- Model APIs
- Monitoring services

### User interface

- React
- TypeScript
- Vite

Keep model calls and sensitive credentials on the backend.

Implement authentication and authorization before exposing applications externally.

Separate experimental agents from production services.

## 42. AI-assisted development

Use Codex and Claude Code to:

- Design application architecture.
- Implement provider adapters.
- Build ingestion pipelines.
- Create retrieval systems.
- Define tool interfaces.
- Implement evaluation frameworks.
- Review security boundaries.
- Optimize measured bottlenecks.
- Generate tests and documentation.

Require independent review of:

- Tool permissions
- Prompt injection defenses
- Financial calculations
- Data provenance
- Evaluation methodology
- Model output validation
- Production deployment configuration

Do not allow coding agents to access unrelated repositories or credentials.

## 43. Recommended implementation order

1. Define the problem.
2. Establish acceptance criteria.
3. Create representative evaluation examples.
4. Implement a minimal direct model integration.
5. Add structured output validation.
6. Add logging and cost tracking.
7. Establish baseline performance.
8. Add retrieval if necessary.
9. Add tools if necessary.
10. Add persistent state if necessary.
11. Introduce bounded agent execution if necessary.
12. Compare alternative architectures.
13. Add independent validation.
14. Strengthen security and reliability.
15. Deploy only after validation.

Prefer incremental evolution over designing a complex autonomous system at the outset.

## 44. Architecture decision framework

Before introducing a new component, ask:

- What concrete problem does it solve?
- Can existing components solve the problem?
- Does it improve measured performance?
- Does it introduce unnecessary dependencies?
- What are its operational costs?
- How will it be tested?
- What happens when it fails?
- Can it be replaced independently?

Document significant decisions in architecture decision records.

## 45. Definition of done

An LLM application is ready for its intended environment when:

- [ ] Objectives and acceptance criteria are defined.
- [ ] Architecture is documented.
- [ ] Dependencies are reproducible.
- [ ] Provider interfaces are isolated.
- [ ] Prompts are versioned.
- [ ] Outputs are validated.
- [ ] Retrieval quality is evaluated, if applicable.
- [ ] Tool permissions are enforced.
- [ ] Execution budgets are configured.
- [ ] Error handling is implemented.
- [ ] Costs are monitored.
- [ ] Security risks are assessed.
- [ ] Evaluation datasets exist.
- [ ] Regression evaluations pass.
- [ ] Credentials remain protected.
- [ ] Known limitations are documented.
- [ ] Deployment has been authorized.

## 46. Recommended documentation

- OpenAI developer documentation: https://platform.openai.com/docs/
- Anthropic developer documentation: https://platform.claude.com/docs/
- Hugging Face: https://huggingface.co/docs/
- Pydantic: https://docs.pydantic.dev/
- FastAPI: https://fastapi.tiangolo.com/
- LangChain and LangGraph: https://docs.langchain.com/
- LlamaIndex: https://docs.llamaindex.ai/
- Model Context Protocol: https://modelcontextprotocol.io/
- Qdrant: https://qdrant.tech/documentation/
- DuckDB: https://duckdb.org/docs/
- OpenTelemetry: https://opentelemetry.io/docs/
- OWASP GenAI Security Project: https://genai.owasp.org/

## 47. Core principles

- The LLM is a component, not the architecture.
- Use deterministic software for deterministic calculations.
- Start simple and increase complexity only when justified.
- Separate application logic from model providers.
- Separate prompts from implementation.
- Evaluate before optimizing.
- Retrieve information rather than assuming model knowledge is current.
- Preserve data provenance.
- Validate structured outputs.
- Restrict tools through application-level permissions.
- Prefer deterministic workflows over unnecessary autonomy.
- Limit agent execution and costs.
- Measure actual performance.
- Keep secrets outside repositories.
- Preserve human control over consequential actions.
- Never confuse a convincing response with a verified result.

The objective is not to build the most autonomous or sophisticated AI system.

The objective is to build the simplest reliable architecture capable of solving the intended problem.
