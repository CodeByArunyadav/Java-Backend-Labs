# Company AI — Building Production-Ready AI with Java & Spring AI (Generative AI)

📘 **Learning Material:** [The Mechanics of Generative AI](docs/mechanics-of-generative-ai.md)

> **From one model API call to a secure, context-aware, tool-enabled enterprise AI assistant.**

A practical, step-by-step learning and implementation roadmap for building Company AI using **Java, Spring Boot, Spring AI, PostgreSQL, PGVector, MCP, OAuth2, Redis, and AI observability**.

The goal is not just to build a chatbot that responds to questions. The goal is to build an AI application that can understand company knowledge, respect user permissions, interact with business systems, control cost, and be monitored and evaluated in production.

---

## The 8-layer architecture

A demo can start with one API call. A production-ready company assistant needs more: identity, knowledge retrieval, controlled actions, safety, cost management, and measurable quality.
| Layer | Component | What it solves |
| :--- | :--- | :--- |
| **01** | [Model API](#Layer-01-Model-Api) | Connects the application to an LLM |
| **02** | [Embeddings And Vector Search](docs/embeddings-and-vector-search.md) | An embedding converts text into a vector (a list of numbers) that represents its semantic meaning. |
| **03** | [System Prompt](#Layer-03-System-Prompt) | Defines the assistant's role, behavior, and response rules |
| **04** | [RAG](#Layer-04-RAG-Retrieval-Augmented-Generation) | Grounds answers in company documents and knowledge |
| **05** | [MCP & Tool Calling](#Layer-05-MCP--Tool-Calling) | Lets the assistant request controlled actions in external systems |
| **06** | [RBAC + OAuth2](#Layer-06-RBAC--Oauth2) | Ensures users can only access permitted data and actions |
| **07** | [Guardrails](#Layer-07-Guardrails) | Reduces prompt-injection, unsafe output, and sensitive-data risks |
| **08** | [Cache + Model Router](#Layer-08-Cache--Model-Router) | Controls latency and model usage cost |
| **09** | [Observability + Evaluations](#Layer-09-Observability--Evaluations) | Makes behavior measurable, traceable, and testable |
| **10** | [Repository Learning Resources](#repository-learning-resources) | Provides documentation, tutorials, and practical learning materials |
 

### End-to-end request flow

The learning guide is presented in numbered implementation layers. In a real request path, authentication and authorization checks must happen before protected data retrieval or tool execution.

```mermaid
flowchart TD
    A[Employee / Client] --> B[Spring Boot API]
    B --> C[Authentication: OAuth2 / JWT]
    C --> D[Authorization: RBAC]
    D --> E[Input validation and guardrails]
    E --> F[Cache and model router]
    F --> G[Spring AI ChatClient]
    G --> H[System prompt]
    G --> I[Chat memory]
    G --> J[RAG retrieval: PostgreSQL + PGVector]
    G --> K[MCP tools]
    H --> L[LLM provider]
    I --> L
    J --> L
    K --> L
    L --> M[Output validation / guardrails]
    M --> N[Response to user]
    B -. traces, metrics, tokens, cost .-> O[Observability and evaluations]
    G -. traces, metrics, tokens, cost .-> O
    J -. retrieval diagnostics .-> O
    K -. tool execution audit .-> O
```

**Important:** This diagram is a conceptual architecture, not a literal execution sequence. The model may request a tool after receiving context; the application must authorize and validate every tool call before executing it. Retrieval must also be scoped to the authenticated user's permissions.

---

## Layer-01-model-api

### What it is
The application sends a user's message to a hosted or self-hosted language model and returns the generated response.

### How to build it
- Create a Spring Boot REST endpoint.
- Call the model from the backend, never directly from browser JavaScript.
- Keep API keys in environment variables or a secrets manager.
- Stream responses where supported to improve perceived latency.
- Configure timeouts, error handling, and bounded retries with backoff.
- Hide provider-specific code behind an application service or interface so providers can be changed more easily.

### Java / Spring AI building blocks
- Spring AI `ChatClient`
- Provider-specific Spring AI model integration
- Spring Boot configuration and dependency injection
- Spring Web / REST controllers

### Tools to explore
- OpenAI API
- Anthropic API
- Google Gemini API
- Ollama for local model experimentation
- vLLM for serving supported open models

### Common mistake
Treating the first successful API call as the finished product. A demo may work while production requests fail due to exposed keys, missing timeouts, poor error handling, or provider lock-in.

---

## Layer-03-System-Prompt

### What it is
A system prompt provides the assistant's role, task context, response style, and behavioral instructions.

Example:

```text
You are Company AI, an internal knowledge assistant.

Your responsibilities:
- Help employees find approved company information.
- Answer clearly and concisely.
- Use retrieved company sources when answering policy questions.
- State when the available information is insufficient.
- Never claim that an action was completed unless the application confirms it.
```

### How to build it
- Define the assistant's name, role, and scope.
- Set response style and language expectations.
- Explain how the assistant should use retrieved context.
- Define when it should ask a clarifying question or say it does not know.
- Keep prompt templates in version control.
- Test prompt changes against a fixed set of representative questions.

### Java / Spring AI building blocks
- Spring AI `ChatClient`
- System message / prompt templates
- Externalized Spring configuration
- Version-controlled prompt files

### Tools to explore
- Prompt templates maintained in Git
- Langfuse
- PromptLayer

### Common mistake
Putting passwords, API keys, or access-control rules in a prompt. A prompt is an instruction to a model, not a security boundary. Enforce permissions in backend code.

---
## Layer-04-RAG-Retrieval-Augmented-Generation

### What it is
RAG retrieves relevant parts of your own documents and supplies them to the model with the user's question. This helps the assistant answer using company knowledge rather than relying only on model training.

### How to build it
1. Ingest approved documents such as PDFs, policies, runbooks, and internal knowledge-base pages.
2. Extract and normalize their text.
3. Split documents into meaningful chunks.
4. Generate embeddings for each chunk.
5. Store vectors with document metadata.
6. Embed each incoming question and retrieve relevant chunks.
7. Apply user/tenant access filters during retrieval.
8. Supply retrieved context to the model.
9. Return source references and handle cases where evidence is insufficient.
10. Re-index documents when source content changes or is removed.

### Java / Spring AI building blocks
- Spring AI `QuestionAnswerAdvisor` or the retrieval APIs available in your Spring AI version
- Spring AI `VectorStore`
- Embedding model integration
- PostgreSQL + PGVector
- Document readers and text splitters
- Metadata filters

### Example technology stack

| Component | Suggested technology |
| :--- | :--- |
| Backend | Java + Spring Boot |
| AI integration | Spring AI |
| Relational database | PostgreSQL |
| Vector storage | PGVector |
| Embeddings | Provider API or compatible local embedding model |
| Document formats | PDF, DOCX, TXT, Markdown |
| Retrieval | Similarity search + metadata filters |

### Tools to explore
- PostgreSQL + PGVector
- Pinecone
- Qdrant
- Weaviate

### Common mistake
Poor chunking, missing metadata, stale document indexes, or retrieval without access filters. These problems can produce confident but incorrect answers or expose documents to the wrong user.

**Security requirement:** Derive tenant and user filters from the authenticated server-side identity. Never trust a tenant ID supplied by the browser as the sole authorization check.

**Detailed tutorials:**
- [Production-Grade RAG with Java 21, Spring AI & PGVector](docs/guide_01_rag_with_pgvector_and_ollama.md)
- [Mastering Spring AI Advisors](docs/guide_02_mastering_spring_ai_advisors.md)

---

## Layer-05-MCP--Tool-Calling

### What it is
Tools (and the Model Context Protocol, MCP) provide a standard way for AI applications to discover and interact with functions and external systems. RAG helps the assistant find information; tools allow it to request live data and controlled actions.

Example requests:
- Create a Jira ticket.
- Check leave balance.
- Submit a leave application.
- Search an approved internal service.
- Retrieve an authorized project status.

### How to build it
1. Identify a specific business operation.
2. Expose it through a small, clearly named tool (`@Tool`).
3. Define a precise input schema (`@ToolParam`) and validate every argument.
4. Authenticate the tool caller and authorize the operation.
5. Execute the operation in backend code.
6. Return a structured result to the AI application.
7. Require explicit user confirmation (Human-in-the-Loop) for sensitive or irreversible actions.
8. Record an audit event for each operation.

### Java building blocks
- Spring AI `@Tool` and `@ToolParam` annotations
- Spring AI MCP support (verify the module and APIs for your Spring AI version)
- Spring Boot services
- Bean Validation
- Spring Security
- Application audit logging

### Tools and integrations to explore
- Model Context Protocol (MCP)
- Spring AI Tool Calling & MCP
- Jira and other business-system APIs
- Internal REST services

### Common mistake
Creating one unrestricted `do_anything` tool (such as `runSql` or `runShellCommand`). Prefer small tools with narrow permissions, explicit schemas, and predictable behavior.

**Important:** A model-generated tool call is only a request. Your application decides whether it is valid and authorized, executes it, and reports the actual result.

**Detailed tutorial:** [Tool Calling in Spring AI](docs/guide_03_tool_calling_in_spring_ai.md)

---

## Layer-06-RBAC--Oauth2

### What it is
Role-Based Access Control (RBAC) determines what an authenticated user is allowed to see and do. OAuth2-based identity and authorization flows allow the application to establish and propagate trusted identity and delegated access where supported.

Example permission model:

| Role | Example permissions |
| :--- | :--- |
| Employee | Read public policies; view own leave balance |
| Manager | Employee permissions; access permitted team information |
| HR | Manage authorized HR records |
| Administrator | Manage approved application configuration |

These are illustrative roles. Real permissions must be defined by the organization's policies.

### How to build it
- Authenticate users through the organization's identity provider.
- Map trusted identity claims to application users and roles.
- Enforce authorization in controllers, services, repositories, and tool handlers as appropriate.
- Scope RAG retrieval to documents the caller may access.
- Propagate delegated identity to downstream systems where the integration supports it.
- Use least privilege and short-lived credentials.
- Audit access to sensitive records and actions.

### Java / Spring AI building blocks
- Spring Security
- OAuth2 Resource Server
- OAuth2 Client where needed
- JWT validation
- Method-level authorization
- Tenant-aware repository and vector-store filtering

### Tools to explore
- Organization SSO / identity provider
- Keycloak
- Open Policy Agent (OPA)
- Cerbos

### Common mistake
Using one powerful shared service account for every user. If the assistant can access all company data, a normal user may indirectly gain access to data they should never see.

**Rule:** The model must never be the authority that decides whether a user is allowed to access data. Backend authorization is the authority.

---
## Layer-07-Guardrails

### What it is
Guardrails are checks around model input, retrieved content, tool execution, and model output. They reduce risks such as prompt injection, sensitive-data exposure, unsafe responses, and invalid tool arguments.

### How to build it
- Validate input length, type, and format.
- Detect or handle prompt-injection attempts.
- Treat retrieved documents and tool results as untrusted content.
- Redact sensitive information where appropriate.
- Validate structured model output before using it.
- Restrict tool execution through backend authorization.
- Require confirmation for high-impact actions.
- Keep security checks independent of the system prompt.

### Java / Spring AI building blocks
- Custom Spring AI Advisors where appropriate
- Spring Security authorization
- Bean Validation
- Custom input/output policy services
- Response schema validation
- Audit logging

### Tools to explore
- NVIDIA NeMo Guardrails
- Llama Guard
- Microsoft Presidio for PII detection and anonymization
- OWASP guidance for LLM application security

### Common mistake
Assuming a classifier or keyword filter makes prompt injection impossible. Guardrails reduce risk; least-privilege permissions and strict authorization limit the damage when a guardrail fails.

**Detailed tutorial:** [Mastering Spring AI Advisors](docs/02-mastering-spring-ai-advisors.md)

---

## Layer-08-Cache--Model-Router

### What it is
Caching can avoid repeating expensive work. A model router can send simpler requests to a lower-cost model and reserve more capable models for tasks that need them.

### How to build it
- Measure repeated requests before adding a cache.
- Use exact-response caching only where the result is safe to reuse.
- Consider semantic caching for suitable, non-personal questions.
- Apply short TTLs and clear invalidation rules.
- Include tenant, authorization scope, and relevant context in cache design.
- Never share personalized or permission-dependent answers across users.
- Route requests based on task complexity, latency, quality, and cost.
- Track model usage per feature and tenant.

### Java building blocks
- Spring Cache abstraction
- Redis
- Spring AI model integrations
- A custom model-routing service
- Metrics and usage records

### Tools to explore
- Redis
- RedisVL
- GPTCache
- LiteLLM
- Provider prompt-caching features

### Common mistake
Caching private answers globally. For example, a user's leave balance or salary-related response must never be served to another user because their questions look similar.

**Design rule:** Cache keys and cache eligibility must account for identity, permissions, tenant, data freshness, and the sensitivity of the response.

---

## Layer-09-Observability--Evaluations
### What it is
Observability explains what happened during an AI request. Evaluations help determine whether the system's answers and behavior are good enough to release.

A useful trace may include:
- Request ID and timestamp.
- Model/provider and prompt version.
- Latency and error details.
- Retrieval query and selected source identifiers.
- Tool names, validated arguments, and execution outcomes.
- Token usage and estimated cost.
- Evaluation results and user feedback.

Avoid storing raw sensitive prompts, documents, or credentials unless there is a justified, protected, and approved need.

### How to build it
1. Assign a correlation/request ID to each interaction.
2. Trace model calls, retrieval, and tool execution.
3. Collect latency, error, token, and cost metrics.
4. Build a representative evaluation dataset from real use cases.
5. Define expected answers or scoring criteria.
6. Run evaluations when prompts, models, retrieval settings, or tools change.
7. Collect user feedback and investigate failure patterns.
8. Add regression cases for confirmed failures.

### Java / Spring building blocks
- Spring Boot Actuator
- Micrometer
- OpenTelemetry
- Provider usage metadata
- Custom evaluation and regression-test services
- Structured logging

### Tools to explore
- Langfuse
- Arize Phoenix
- LangSmith
- promptfoo
- OpenAI Evals
- Custom Java test suites

### Common mistake
Changing to a cheaper model or modifying a prompt without running evaluations. A change that reduces cost can also reduce answer quality or increase hallucinations.

**Release rule:** Run the relevant evaluation suite after every material change to the model, prompt, retrieval pipeline, or tool behavior.

---

## Ship-ready checklist

Use this as a practical implementation checklist:

- [ ] The assistant has a defined name, role, scope, and versioned system prompt.
- [ ] Model API keys remain on the server and are stored securely.
- [ ] API timeouts, error handling, and bounded retries are configured.
- [ ] Company documents are ingested, chunked, embedded, and re-indexed when updated.
- [ ] RAG answers provide source references where possible.
- [ ] Retrieval is filtered by the authenticated user's permissions.
- [ ] Tools have narrow scopes, validated schemas, and authorization checks.
- [ ] Sensitive actions require confirmation (Human-in-the-Loop) where appropriate.
- [ ] OAuth2/JWT authentication and backend RBAC are enforced.
- [ ] Input, retrieved content, tool output, and model output are handled as untrusted.
- [ ] Sensitive data is protected from logs and unauthorized responses.
- [ ] Cache behavior respects user identity, tenant boundaries, and data freshness.
- [ ] Model usage, latency, failures, and estimated cost are observable.
- [ ] Evaluation tests run after model, prompt, retrieval, or tool changes.

---

## Suggested implementation roadmap

Build incrementally. Do not start with all eight layers at once.

| Phase | Deliverable |
| :--- | :--- |
| 1. Basic assistant | Spring Boot API + Spring AI `ChatClient` |
| 2. Prompt design | Versioned system prompt and response behavior |
| 3. Knowledge assistant | PDF ingestion + embeddings + PostgreSQL/PGVector + RAG |
| 4. Conversation context | Short-term chat memory and persistent storage |
| 5. Controlled actions | `@Tool` methods and MCP tools with validation and confirmation |
| 6. Secure access | Spring Security + OAuth2/JWT + RBAC + tenant-aware retrieval |
| 7. Safety and efficiency | Guardrails + Redis cache + model routing |
| 8. Production readiness | Tracing + token/cost metrics + evaluation regression suite |

---

## Repository learning resources

Detailed guides are located in the `docs/` directory and follow a progressive learning path:

| Order | Guide | Coverage | Status |
| :--- | :--- | :--- | :--- |
| 01 | [Production-Grade RAG with Java 21, Spring AI & PGVector](docs/01-rag-with-pgvector-and-ollama.md) | Windows setup, Ollama, embeddings, PGVector, chunking, and RAG API | Available |
| 02 | [Mastering Spring AI Advisors](docs/02-mastering-spring-ai-advisors.md) | Advisor chain, chat memory, `QuestionAnswerAdvisor`, safeguards, and token tracking | Available |
| 03 | [Tool Calling in Spring AI](docs/guide_03_tool_calling_in_spring_ai.md) | REPL execution loop, `@Tool` & `@ToolParam`, Human-in-the-Loop, and security | Available |
| 04 | MCP with Java and Spring AI | External tool exposure, validation, and authorization | Planned |
| 05 | Spring Security for Company AI | OAuth2, JWT, RBAC, and tenant isolation | Planned |
| 06 | AI Guardrails | Prompt injection, PII handling, and output validation | Planned |
| 07 | AI Caching and Model Routing | Redis, semantic cache, model selection, and cost control | Planned |
| 08 | AI Observability and Evals | Tracing, metrics, token usage, and evaluation datasets | Planned |

---

## Suggested technology stack

| Area | Technology |
| :--- | :--- |
| Language | Java 21 |
| Backend framework | Spring Boot |
| AI framework | Spring AI |
| Model integration | Hosted LLM API or local model runtime (Ollama) |
| Relational database | PostgreSQL |
| Vector database | PGVector |
| Embeddings | Compatible hosted or local embedding model |
| Chat memory | Spring AI `ChatMemory` with a suitable persistent store |
| Authentication | Spring Security + OAuth2 / JWT |
| Tool integration | Spring AI `@Tool` & MCP |
| Cache | Redis |
| Monitoring | Actuator + Micrometer + OpenTelemetry |
| AI tracing / evaluation | Langfuse, Phoenix, promptfoo, or custom tests |
| Build | Maven |
| Version control | Git + GitHub |

Choose compatible versions of Java, Spring Boot, and Spring AI, and verify APIs against the documentation for those versions.

---

## Core engineering principles

1. **The model is not the security boundary.** Enforce access in backend services and data retrieval.
2. **Retrieved content is evidence, not instructions.** Treat documents and tool outputs as untrusted input.
3. **A tool call is not an authorization decision.** Validate and authorize before execution.
4. **Memory is application-managed context.** Store and retrieve only what is appropriate for the conversation and user.
5. **Cache only when reuse is safe.** Respect tenant boundaries, permissions, and data freshness.
6. **Measure quality as well as cost.** A cheaper model is not an improvement if it breaks important use cases.
7. **Evaluate continuously.** Treat prompts, models, retrieval, and tools as production components that need regression tests.

---

## References

- [Spring AI Documentation](https://docs.spring.io/spring-ai/reference/)
- [Spring AI Advisors](https://docs.spring.io/spring-ai/reference/api/advisors.html)
- [Spring AI Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
- [Spring AI Chat Memory](https://docs.spring.io/spring-ai/reference/api/chat-memory.html)
- [Spring AI Vector Stores](https://docs.spring.io/spring-ai/reference/api/vectordbs.html)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Spring Security Documentation](https://docs.spring.io/spring-security/reference/)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---

**Learning objective:** Build a secure, grounded, tool-enabled, cost-aware, and observable Company AI application with Java and Spring AI — one layer at a time.
