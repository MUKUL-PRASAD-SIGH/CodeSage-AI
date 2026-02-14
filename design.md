# Design Document: Codebase Brain + Learning Mode Hybrid

## Overview

The Codebase Brain + Learning Mode Hybrid is a sophisticated AI-powered platform that combines deep code intelligence with personalized developer education. The system architecture consists of four primary layers:

1. **Frontend Layer**: React/Next.js application providing interactive UI for code exploration, learning, and development assistance
2. **Backend Layer**: FastAPI service orchestrating analysis pipelines, LLM interactions, and data management
3. **AI/ML Layer**: Embedding models, AST parsers, and knowledge graph engines for code understanding
4. **Data Layer**: Vector database (Pinecone/Weaviate) for semantic search and graph database (Neo4j) for relationship modeling

The system follows an event-driven architecture where repository uploads trigger analysis pipelines that progressively build understanding through AST parsing, embedding generation, and graph construction. This knowledge is then leveraged for real-time developer assistance and personalized learning experiences.

### Key Design Principles

- **Incremental Processing**: Analyze code incrementally to maintain responsiveness for large codebases
- **Separation of Concerns**: Decouple analysis, storage, and presentation layers for maintainability
- **Caching Strategy**: Aggressive caching of embeddings, analysis results, and LLM responses
- **Async Processing**: Use message queues for long-running analysis tasks
- **Modular AI Components**: Pluggable embedding models and LLM providers for flexibility

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React/Next.js UI]
        WS[WebSocket Client]
    end
    
    subgraph "API Gateway"
        API[FastAPI Gateway]
        Auth[Authentication Service]
    end
    
    subgraph "Core Services"
        RepoService[Repository Service]
        AnalysisService[Analysis Orchestrator]
        LearningService[Learning Service]
        SearchService[Search Service]
    end
    
    subgraph "AI/ML Layer"
        ASTParser[AST Parser Engine]
        EmbedGen[Embedding Generator]
        LLMOrch[LLM Orchestrator]
        GraphBuilder[Knowledge Graph Builder]
    end
    
    subgraph "Data Layer"
        VectorDB[(Vector DB<br/>Pinecone)]
        GraphDB[(Graph DB<br/>Neo4j)]
        ObjectStore[(S3<br/>Code Storage)]
        Cache[(Redis Cache)]
    end
    
    subgraph "Message Queue"
        Queue[SQS/RabbitMQ]
    end
    
    UI --> API
    WS --> API
    API --> Auth
    API --> RepoService
    API --> SearchService
    API --> LearningService
    
    RepoService --> ObjectStore
    RepoService --> Queue
    
    Queue --> AnalysisService
    
    AnalysisService --> ASTParser
    AnalysisService --> EmbedGen
    AnalysisService --> GraphBuilder
    
    ASTParser --> GraphDB
    EmbedGen --> VectorDB
    GraphBuilder --> GraphDB
    
    SearchService --> VectorDB
    SearchService --> Cache
    
    LearningService --> LLMOrch
    LearningService --> GraphDB
    LearningService --> Cache
    
    LLMOrch --> VectorDB
    LLMOrch --> GraphDB
```

### Analysis Pipeline

```mermaid
sequenceDiagram
    participant User
    participant API
    participant RepoService
    participant Queue
    participant AnalysisOrch
    participant ASTParser
    participant EmbedGen
    participant GraphBuilder
    participant Storage
    
    User->>API: Upload Repository
    API->>RepoService: Store Repository
    RepoService->>Storage: Save to S3
    RepoService->>Queue: Enqueue Analysis Job
    Queue->>AnalysisOrch: Process Job
    
    AnalysisOrch->>ASTParser: Parse Source Files
    ASTParser->>Storage: Store AST Data
    
    AnalysisOrch->>EmbedGen: Generate Embeddings
    EmbedGen->>Storage: Store Embeddings
    
    AnalysisOrch->>GraphBuilder: Build Knowledge Graph
    GraphBuilder->>Storage: Store Graph
    
    AnalysisOrch->>API: Analysis Complete
    API->>User: Notify Completion
```

## Components and Interfaces

### 1. Repository Service

**Responsibility**: Manage repository ingestion, storage, and version tracking

**Interface**:
```python
class RepositoryService:
    def upload_repository(repo_data: bytes, metadata: RepoMetadata) -> RepositoryId
    def clone_repository(git_url: str, credentials: Optional[GitCredentials]) -> RepositoryId
    def get_repository(repo_id: RepositoryId) -> Repository
    def list_files(repo_id: RepositoryId) -> List[FileInfo]
    def get_file_content(repo_id: RepositoryId, file_path: str) -> str
    def detect_changes(repo_id: RepositoryId) -> List[FileChange]
```

**Key Operations**:
- Validate repository structure and supported languages
- Extract compressed archives (zip, tar.gz)
- Clone Git repositories with authentication
- Store repository contents in S3 with versioning
- Emit analysis job events to message queue

### 2. AST Parser Engine

**Responsibility**: Parse source code into abstract syntax trees and extract structural information

**Interface**:
```python
class ASTParserEngine:
    def parse_file(file_path: str, content: str, language: Language) -> ParseResult
    def extract_functions(ast: AST) -> List[FunctionNode]
    def extract_classes(ast: AST) -> List[ClassNode]
    def extract_imports(ast: AST) -> List[ImportNode]
    def extract_calls(ast: AST) -> List[CallNode]
    def get_dependencies(ast: AST) -> List[Dependency]
```

**Supported Languages**:
- Python: Use `ast` module
- JavaScript/TypeScript: Use `@babel/parser` or `typescript` compiler API
- Java: Use `JavaParser` library
- Go: Use `go/parser` package
- Rust: Use `syn` crate via Python bindings

**Key Operations**:
- Parse source files into language-specific ASTs
- Extract code entities (functions, classes, variables)
- Identify relationships (calls, inheritance, imports)
- Handle parsing errors gracefully with partial results
- Normalize AST representations across languages

### 3. Embedding Generator

**Responsibility**: Generate semantic embeddings for code components

**Interface**:
```python
class EmbeddingGenerator:
    def generate_code_embedding(code: str, context: CodeContext) -> Embedding
    def generate_query_embedding(query: str) -> Embedding
    def batch_generate(code_snippets: List[str]) -> List[Embedding]
    def get_model_info() -> ModelInfo
```

**Embedding Strategy**:
- Use CodeBERT or similar code-aware transformer models
- Generate embeddings at multiple granularities:
  - Function-level embeddings for fine-grained search
  - Class-level embeddings for component understanding
  - File-level embeddings for architectural queries
- Include contextual information (file path, surrounding code)
- Batch processing for efficiency (batch size: 32)

**Model Selection**:
- Primary: `microsoft/codebert-base` (768-dim embeddings)
- Alternative: `Salesforce/codet5-base` for better multi-language support
- Fallback: OpenAI `text-embedding-ada-002` for general text

### 4. Knowledge Graph Builder

**Responsibility**: Construct and maintain graph database of code relationships

**Interface**:
```python
class KnowledgeGraphBuilder:
    def create_node(entity: CodeEntity) -> NodeId
    def create_relationship(source: NodeId, target: NodeId, rel_type: RelationType) -> RelationshipId
    def build_from_ast(ast_data: ASTData) -> GraphBuildResult
    def update_incremental(changes: List[FileChange]) -> UpdateResult
    def query_relationships(node_id: NodeId, depth: int) -> List[Relationship]
```

**Graph Schema**:

```
Nodes:
- Function (name, signature, file_path, line_start, line_end)
- Class (name, file_path, line_start, line_end)
- Module (name, file_path)
- Variable (name, type, scope)

Relationships:
- CALLS (Function -> Function)
- INHERITS (Class -> Class)
- IMPORTS (Module -> Module)
- DEFINES (Class -> Function)
- USES (Function -> Variable)
- DEPENDS_ON (Module -> Module)
```

**Key Operations**:
- Create nodes for each code entity from AST
- Establish relationships based on code analysis
- Support incremental updates for changed files
- Provide efficient graph traversal queries
- Generate architecture visualizations from graph data

### 5. Search Service

**Responsibility**: Provide semantic code search using natural language queries

**Interface**:
```python
class SearchService:
    def search(query: str, repo_id: RepositoryId, filters: SearchFilters) -> SearchResults
    def search_similar_code(code_snippet: str, repo_id: RepositoryId) -> List[CodeMatch]
    def get_suggestions(partial_query: str) -> List[str]
```

**Search Algorithm**:
1. Convert natural language query to embedding
2. Perform vector similarity search in embedding database
3. Retrieve top-k candidates (k=50)
4. Re-rank using cross-encoder model for relevance
5. Return top-10 results with context

**Optimization**:
- Cache frequent queries in Redis (TTL: 1 hour)
- Use approximate nearest neighbor (ANN) for speed
- Pre-filter by repository and file type
- Highlight relevant code sections in results

### 6. Learning Service

**Responsibility**: Provide personalized learning experiences and concept explanations

**Interface**:
```python
class LearningService:
    def generate_explanation(code: str, context: CodeContext) -> Explanation
    def create_learning_path(developer_id: DeveloperId, repo_id: RepositoryId) -> LearningPath
    def track_progress(developer_id: DeveloperId, concept_id: ConceptId) -> ProgressUpdate
    def recommend_next_topic(developer_id: DeveloperId) -> List[Topic]
    def assess_knowledge(developer_id: DeveloperId) -> KnowledgeProfile
```

**Learning Path Generation**:
1. Analyze codebase to identify required concepts
2. Assess developer's current knowledge level
3. Build dependency graph of concepts
4. Generate ordered learning sequence
5. Provide estimated time and difficulty for each topic

**Explanation Generation**:
- Use LLM (GPT-4 or Claude) with code context
- Include relevant code examples from codebase
- Adapt complexity based on developer level
- Link to external resources for deeper learning
- Track which explanations were helpful

### 7. Impact Analysis Engine

**Responsibility**: Analyze how code changes affect the rest of the codebase

**Interface**:
```python
class ImpactAnalysisEngine:
    def analyze_change(file_path: str, changes: CodeDiff) -> ImpactReport
    def find_dependents(entity_id: EntityId) -> List[Dependent]
    def estimate_risk(changes: CodeDiff) -> RiskScore
    def suggest_tests(changes: CodeDiff) -> List[TestSuggestion]
```

**Analysis Process**:
1. Identify changed entities (functions, classes)
2. Query knowledge graph for dependents
3. Traverse dependency chains (max depth: 5)
4. Classify impact severity (low/medium/high)
5. Identify critical paths requiring testing

**Risk Scoring**:
- Analyze change complexity (lines changed, cyclomatic complexity)
- Check historical bug patterns in similar code
- Evaluate test coverage of affected code
- Consider dependency criticality
- Generate risk score (0-100)

### 8. LLM Orchestrator

**Responsibility**: Manage interactions with large language models for explanations and suggestions

**Interface**:
```python
class LLMOrchestrator:
    def generate_explanation(prompt: str, context: Context) -> str
    def generate_documentation(code: str) -> Documentation
    def suggest_improvements(code: str) -> List[Suggestion]
    def answer_question(question: str, context: Context) -> Answer
```

**LLM Strategy**:
- Use GPT-4 for complex explanations and architecture discussions
- Use GPT-3.5-turbo for simple queries and documentation
- Use Claude for long-context analysis (100k tokens)
- Implement prompt templates for consistency
- Cache LLM responses to reduce costs

**Context Management**:
- Retrieve relevant code snippets from vector DB
- Include knowledge graph relationships
- Add developer's knowledge profile
- Limit context to model's token limit
- Prioritize most relevant information

## Data Models

### Repository

```python
@dataclass
class Repository:
    id: RepositoryId
    name: str
    owner_id: UserId
    git_url: Optional[str]
    storage_path: str
    language_stats: Dict[Language, int]  # lines per language
    created_at: datetime
    last_analyzed: datetime
    analysis_status: AnalysisStatus
```

### CodeEntity

```python
@dataclass
class CodeEntity:
    id: EntityId
    type: EntityType  # FUNCTION, CLASS, MODULE, VARIABLE
    name: str
    qualified_name: str  # full path including module
    file_path: str
    line_start: int
    line_end: int
    signature: Optional[str]
    docstring: Optional[str]
    embedding_id: Optional[EmbeddingId]
    metadata: Dict[str, Any]
```

### Embedding

```python
@dataclass
class Embedding:
    id: EmbeddingId
    entity_id: EntityId
    vector: List[float]  # 768-dimensional
    model: str
    created_at: datetime
```

### KnowledgeProfile

```python
@dataclass
class KnowledgeProfile:
    developer_id: DeveloperId
    concepts_learned: Set[ConceptId]
    skill_levels: Dict[Skill, Level]  # e.g., {"python": "intermediate"}
    learning_velocity: float  # concepts per week
    last_updated: datetime
```

### LearningPath

```python
@dataclass
class LearningPath:
    id: LearningPathId
    developer_id: DeveloperId
    repo_id: RepositoryId
    topics: List[Topic]
    current_position: int
    estimated_completion: timedelta
    created_at: datetime
```

### Topic

```python
@dataclass
class Topic:
    id: TopicId
    title: str
    description: str
    concepts: List[ConceptId]
    code_examples: List[CodeExample]
    estimated_time: timedelta
    difficulty: Difficulty
    prerequisites: List[TopicId]
```

### ImpactReport

```python
@dataclass
class ImpactReport:
    change_id: ChangeId
    affected_entities: List[EntityId]
    dependency_chains: List[List[EntityId]]
    risk_score: float  # 0-100
    critical_paths: List[DependencyPath]
    test_suggestions: List[TestSuggestion]
    estimated_scope: ImpactScope  # LOW, MEDIUM, HIGH
```

### SearchResult

```python
@dataclass
class SearchResult:
    entity: CodeEntity
    relevance_score: float
    code_snippet: str
    highlighted_lines: List[int]
    context: str  # surrounding code
    explanation: Optional[str]
```

### FileChange

```python
@dataclass
class FileChange:
    file_path: str
    change_type: ChangeType  # ADDED, MODIFIED, DELETED
    diff: str
    affected_entities: List[EntityId]
    timestamp: datetime
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Repository Ingestion Properties

**Property 1: Repository validation completeness**
*For any* repository connection attempt, the system should validate that it contains parseable source code and return either success with repository ID or a descriptive error message indicating the specific failure reason.
**Validates: Requirements 1.4, 1.5**

**Property 2: Archive extraction round-trip**
*For any* valid compressed repository archive, extracting and storing the contents should preserve all files such that the stored repository contains the same file structure and content as the original archive.
**Validates: Requirements 1.2**

### Code Analysis Properties

**Property 3: Complete entity extraction**
*For any* source file in a supported language, parsing should extract all functions, classes, interfaces, and modules, and create corresponding nodes in the knowledge graph.
**Validates: Requirements 2.2, 4.1**

**Property 4: Embedding generation and retrieval round-trip**
*For any* code component, generating an embedding, storing it in the vector database, and retrieving it should produce an embedding vector that is identical (or within floating-point tolerance) to the original.
**Validates: Requirements 2.3, 2.4**

**Property 5: Parsing resilience**
*For any* repository where some files fail to parse, the system should continue processing remaining files, log all errors, and complete analysis with a summary that includes both successful and failed files.
**Validates: Requirements 2.5, 2.6**

**Property 6: Relationship completeness**
*For any* codebase, the knowledge graph should contain edges for all function calls, class inheritance, module imports, and dependencies that exist in the source code.
**Validates: Requirements 3.2, 4.2**

**Property 7: Graph storage and query round-trip**
*For any* knowledge graph built from a codebase, storing it in the graph database and querying for relationships between any two connected components should return the correct relationship path.
**Validates: Requirements 3.5, 4.3**

### Search Properties

**Property 8: Search result ranking**
*For any* natural language query, search results should be ranked by semantic similarity such that results with higher relevance scores appear before results with lower scores.
**Validates: Requirements 5.2, 5.3**

**Property 9: Search result completeness**
*For any* search result, the returned data should include the code entity, relevance score, code snippet, and highlighted relevant portions.
**Validates: Requirements 5.3, 5.4**

### Learning and Explanation Properties

**Property 10: Explanation content completeness**
*For any* component explanation request, the generated explanation should include the component's purpose, responsibilities, relationships to other components, and specific code examples from the codebase.
**Validates: Requirements 6.3, 6.5, 7.3, 7.4**

**Property 11: Explanation complexity adaptation**
*For any* concept explanation, the complexity level should differ based on the developer's experience level such that beginner explanations are simpler than advanced explanations for the same concept.
**Validates: Requirements 6.4**

**Property 12: Learning path relevance**
*For any* generated learning path, all included topics should contain concepts that are actually used in the target codebase.
**Validates: Requirements 8.2**

**Property 13: Knowledge profile updates**
*For any* learning module completion event, the developer's knowledge profile should be updated to include the completed concept with a timestamp.
**Validates: Requirements 8.3, 9.1**

**Property 14: Progress metrics completeness**
*For any* progress display request, the system should show all required metrics including concepts mastered, time spent learning, skill level changes, and learning velocity.
**Validates: Requirements 9.3, 9.5**

**Property 15: Concept reinforcement tracking**
*For any* previously learned concept that a developer revisits, the system should mark it as reinforced in the knowledge profile.
**Validates: Requirements 9.4**

### Impact Analysis Properties

**Property 16: Dependency identification completeness**
*For any* modified function or class, the impact analysis should identify all code entities that directly or indirectly depend on the modified component by traversing the knowledge graph.
**Validates: Requirements 11.1, 11.2**

**Property 17: Impact report completeness**
*For any* completed impact analysis, the report should include affected files, affected components, relationship explanations, critical dependencies, and an impact scope estimate.
**Validates: Requirements 11.3, 11.4, 11.5**

**Property 18: Risk score provision**
*For any* code change, the system should provide a risk score between 0 and 100 along with specific explanations for high-risk changes.
**Validates: Requirements 10.3, 10.4**

### Code Improvement Properties

**Property 19: Suggestion safety**
*For any* code edit suggestion that is accepted and applied, running existing tests should produce the same results as before the edit (all passing tests should still pass).
**Validates: Requirements 12.2, 12.5**

**Property 20: Suggestion explanation completeness**
*For any* code improvement suggestion, the system should include an explanation of the rationale and benefits.
**Validates: Requirements 12.3**

### Documentation Properties

**Property 21: Documentation generation completeness**
*For any* function, class, or module, generated documentation should include parameter descriptions, return values, usage examples, and links to related code sections.
**Validates: Requirements 13.1, 13.2, 13.5**

**Property 22: Documentation synchronization**
*For any* code change, all documentation that references the changed code should be updated such that documentation remains consistent with the current code state.
**Validates: Requirements 13.3**

**Property 23: Documentation format availability**
*For any* generated documentation, it should be available in both Markdown and HTML formats.
**Validates: Requirements 13.4**

### Multi-Language Properties

**Property 24: Language parsing support**
*For any* source file in Python, JavaScript, TypeScript, Java, Go, or Rust, the AST parser should successfully parse the file or return a specific parsing error.
**Validates: Requirements 15.1**

**Property 25: Multi-language identification**
*For any* repository containing multiple programming languages, the system should correctly identify and parse files in each language present.
**Validates: Requirements 15.2**

**Property 26: Language-specific best practices**
*For any* explanation or suggestion, the best practices and patterns mentioned should be appropriate for the programming language of the code being discussed.
**Validates: Requirements 15.4**

### Collaboration Properties

**Property 27: Annotation sharing**
*For any* annotation or note created by a developer, it should be shareable with team members and display the author and timestamp when viewed.
**Validates: Requirements 16.1, 16.2**

**Property 28: Knowledge base persistence**
*For any* shared insight or explanation, it should be stored in the team knowledge base and remain retrievable by team members.
**Validates: Requirements 16.5**

### Security Properties

**Property 29: Access control enforcement**
*For any* repository with access restrictions, only developers with explicit permissions should be able to view or analyze the repository.
**Validates: Requirements 17.4**

**Property 30: Code anonymization**
*For any* code snippet sent to external LLM services, proprietary identifiers (company names, project names, internal URLs) should be replaced with generic placeholders.
**Validates: Requirements 17.5**

### Scalability Properties

**Property 31: Concurrent repository analysis**
*For any* set of repositories being analyzed concurrently, each analysis should complete successfully without errors caused by concurrent processing.
**Validates: Requirements 18.3**

**Property 32: Cache effectiveness**
*For any* frequently accessed analysis result, the second access should be faster than the first access due to caching.
**Validates: Requirements 18.5**

### Integration Properties

**Property 33: Webhook notification delivery**
*For any* analysis completion or important event, registered webhooks should be triggered with event details.
**Validates: Requirements 19.2**

**Property 34: Export format compliance**
*For any* data export request, the exported knowledge graphs and documentation should conform to standard formats (GraphML for graphs, Markdown/HTML for documentation).
**Validates: Requirements 19.3**

### Incremental Update Properties

**Property 35: Change detection**
*For any* code change in a connected repository, the system should detect the change within the configured polling interval or via Git hook.
**Validates: Requirements 20.1**

**Property 36: Incremental processing efficiency**
*For any* code change, only the modified files and their direct dependents should be re-analyzed, not the entire repository.
**Validates: Requirements 20.2, 20.4**

**Property 37: Graph update correctness**
*For any* code change, the knowledge graph should be updated to add new relationships, remove relationships for deleted code, and modify relationships for changed code.
**Validates: Requirements 20.3**

## Error Handling

### Error Categories

1. **Repository Access Errors**
   - Invalid Git URLs
   - Authentication failures
   - Network timeouts
   - Corrupted archives

2. **Parsing Errors**
   - Syntax errors in source files
   - Unsupported language versions
   - Malformed code structures
   - Encoding issues

3. **Analysis Errors**
   - Embedding generation failures
   - Graph database connection issues
   - Vector database unavailability
   - LLM service timeouts

4. **User Input Errors**
   - Invalid search queries
   - Malformed API requests
   - Unauthorized access attempts
   - Invalid file paths

### Error Handling Strategies

**Graceful Degradation**:
- If embedding generation fails, continue with AST-based search
- If LLM service is unavailable, use cached explanations
- If graph database is down, use cached relationship data
- If parsing fails for some files, complete analysis for remaining files

**Error Recovery**:
- Implement exponential backoff for transient failures
- Retry failed operations up to 3 times
- Queue failed jobs for later processing
- Maintain partial results for incremental recovery

**Error Reporting**:
- Log all errors with context (file path, operation, timestamp)
- Provide user-friendly error messages without technical jargon
- Include actionable suggestions for resolution
- Track error rates for monitoring and alerting

**Error Boundaries**:
- Isolate repository analysis failures (one repo failure doesn't affect others)
- Isolate file parsing failures (one file failure doesn't stop analysis)
- Isolate LLM request failures (use fallback responses)
- Isolate database operation failures (use caching layer)

### Critical Error Handling

**Data Corruption**:
- Validate data integrity before storage
- Use checksums for repository contents
- Implement database transaction rollbacks
- Maintain backup copies of critical data

**Security Errors**:
- Log all authentication failures
- Rate limit failed login attempts
- Alert on suspicious access patterns
- Automatically revoke compromised credentials

**Resource Exhaustion**:
- Implement request rate limiting
- Set memory limits for analysis jobs
- Use circuit breakers for external services
- Queue overflow requests for later processing

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Test specific repository structures (empty repos, single-file repos, large repos)
- Test specific parsing scenarios (syntax errors, edge cases)
- Test integration points between components
- Test error handling for known failure modes
- Test security controls and access restrictions

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random repositories with varying structures
- Generate random code snippets in different languages
- Generate random queries and verify search behavior
- Generate random code changes and verify incremental updates
- Test properties hold across 100+ randomized inputs

### Property-Based Testing Configuration

**Testing Library**: Use `hypothesis` for Python components, `fast-check` for TypeScript/JavaScript components

**Test Configuration**:
- Minimum 100 iterations per property test
- Each test must reference its design document property
- Tag format: **Feature: codebase-brain-learning-hybrid, Property {number}: {property_text}**

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st

@given(st.text(min_size=1), st.lists(st.text()))
def test_property_8_search_ranking(query: str, code_snippets: List[str]):
    """
    Feature: codebase-brain-learning-hybrid, Property 8: Search result ranking
    For any natural language query, search results should be ranked by semantic 
    similarity such that results with higher relevance scores appear before 
    results with lower scores.
    """
    results = search_service.search(query, code_snippets)
    scores = [r.relevance_score for r in results]
    assert scores == sorted(scores, reverse=True)
```

### Test Coverage Requirements

**Component Coverage**:
- Repository Service: 90% code coverage
- AST Parser Engine: 85% code coverage (varies by language)
- Embedding Generator: 80% code coverage
- Knowledge Graph Builder: 90% code coverage
- Search Service: 85% code coverage
- Learning Service: 80% code coverage
- Impact Analysis Engine: 85% code coverage

**Integration Testing**:
- End-to-end repository analysis pipeline
- Search with real embeddings and vector database
- Learning path generation with real LLM
- Impact analysis with real knowledge graph
- Incremental updates with real Git repositories

**Performance Testing**:
- Benchmark analysis time for repositories of varying sizes
- Benchmark search latency under load
- Benchmark concurrent repository analysis
- Benchmark incremental update performance
- Load testing with 100+ concurrent users

### Testing Best Practices

**Avoid Excessive Unit Tests**:
- Don't write unit tests for every possible input combination
- Use property-based tests to cover input space comprehensively
- Focus unit tests on specific edge cases and integration points
- Prioritize tests that catch real bugs over coverage metrics

**Property Test Design**:
- Each correctness property should have exactly one property-based test
- Use appropriate generators for realistic test data
- Include edge cases in generators (empty inputs, large inputs, special characters)
- Verify properties hold across diverse, randomized inputs

**Test Maintenance**:
- Keep tests close to implementation code
- Update tests when requirements change
- Remove obsolete tests promptly
- Document complex test scenarios
- Use descriptive test names that explain what is being tested
