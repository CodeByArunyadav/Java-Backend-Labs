# Mastering Advisors in Spring AI

## The Interceptors Between Your Application and the AI Model

Spring AI **Advisors** provide a reusable middleware layer around AI model interactions. They let an application add context, retrieve knowledge, apply guardrails, and observe requests and responses without placing all of that logic inside business services.

This guide introduces the main Advisor patterns and explains when to use them in a Java/Spring Boot application.

> **Version note:** Spring AI APIs evolve. Check the reference documentation for the Spring AI version used by your project before copying code. Some examples below are conceptual or version-dependent; in particular, custom token-usage tracking and safety policies may require application-specific implementations.

---

## 1. What are Advisors?

An Advisor sits in the call path between application code and the chat model. It can inspect or modify the request before the model is called and inspect or transform the response afterward.

A useful comparison:

| Spring concept | Responsibility |
| :--- | :--- |
| Spring Web Filter | Intercepts HTTP requests and responses |
| Spring AOP advice | Adds behavior around method execution |
| Spring AI Advisor | Adds reusable behavior around AI model calls |

### Typical responsibilities
- Add conversation history to a prompt.
- Retrieve relevant documents from a vector store.
- Apply user-specific filters to retrieval.
- Enforce input or output policies.
- Log prompts, responses, and diagnostic information.
- Collect usage metadata for monitoring and cost estimation.

### Simplified execution flow

```text
Client
  |
  v
Controller
  |
  v
Application Service
  |
  v
ChatClient
  |
  v
Advisor chain
  |-- Chat memory
  |-- RAG retrieval
  |-- Safety checks
  |-- Logging / observation
  |
  v
Chat Model
  |
  v
Advisor response processing
  |
  v
Application Service
  |
  v
Client
```

The actual order and behavior depend on the Advisors configured in the chain. Advisor ordering matters: for example, retrieval must happen before the model receives the augmented prompt.

---

## 2. Giving the AI Context: Chat Memory Advisors

Most LLM calls do not automatically retain the conversation state from earlier requests. Your application must provide the relevant history again when it wants the model to use it.

Spring AI chat-memory support stores conversation messages and makes selected history available to later model calls.

There are two common strategies:
1. **Recent-message memory:** include a limited window of the latest messages.
2. **Semantic memory retrieval:** search stored conversation content for messages relevant to the current question.

### 2.1 `MessageChatMemoryAdvisor` — short-term memory

**How it works**

The Advisor retrieves recent messages for a conversation and adds them to the prompt context. A bounded message window helps prevent the prompt from growing indefinitely.

**Best for**
- Standard conversational chatbots.
- Follow-up questions that depend on recent turns.
- Customer-support conversations.
- Keeping a conversation coherent during an active session.

**Conceptual configuration**

```java
ChatMemory chatMemory = MessageWindowChatMemory.builder()
        .maxMessages(10)
        .build();

ChatClient chatClient = ChatClient.builder(chatModel)
        .defaultAdvisors(
                MessageChatMemoryAdvisor.builder(chatMemory).build()
        )
        .build();
```

When making a request, supply a stable conversation identifier using the mechanism supported by your Spring AI version. A conversation ID should identify the conversation, not be trusted as proof of the caller's identity.

```java
String answer = chatClient.prompt()
        .user("Can you summarize what we discussed?")
        .advisors(advisor -> advisor.param(
                ChatMemory.CONVERSATION_ID, conversationId))
        .call()
        .content();
```

**Important considerations**
- Choose a message-window size based on token budget and the kind of conversation.
- Persist memory if it must survive application restarts.
- Keep conversation ownership checks in your application/service layer.
- Do not use a user ID as a conversation ID if one user can have multiple independent conversations.

### 2.2 `VectorStoreChatMemoryAdvisor` — semantic or long-term recall

**How it works**

Instead of relying only on the most recent messages, conversation content can be embedded and stored in a vector store. Relevant past content is retrieved by similarity to the current query.

**Best for**
- Recalling decisions made weeks or months ago.
- Long-running assistants.
- Knowledge assistants that need relevant historical context.
- Conversations that exceed a practical prompt-window size.

**Conceptual configuration**

```java
ChatClient chatClient = ChatClient.builder(chatModel)
        .defaultAdvisors(
                VectorStoreChatMemoryAdvisor.builder(vectorStore)
                        .build()
        )
        .build();
```

The exact builder options and conversation filtering support depend on the Spring AI release. Configure the conversation identifier and retrieval limits using the API available in your selected version.

**Short-term vs. semantic memory**

| Feature | Recent-message memory | Vector-store memory |
| :--- | :--- | :--- |
| Retrieval method | Latest messages | Similarity search |
| Main strength | Conversation continuity | Relevant historical recall |
| Typical use | Current chat session | Long-running history |
| Main risk | Older context falls out of window | Similarity search may miss or mis-rank context |
| Storage | In-memory or persistent chat-memory store | Vector store |

**Design tip:** These approaches can complement each other. Use a small recent-message window for conversational flow and semantic retrieval for older, relevant facts. Avoid injecting large amounts of raw history into every prompt.

---

## 3. The RAG Family: Giving the AI Your Knowledge

Retrieval-Augmented Generation (RAG) lets an application retrieve relevant information from its own data and provide that information to the model as context.

A typical document RAG pipeline:

```text
PDF / DOCX / TXT
      |
      v
Document extraction
      |
      v
Chunking
      |
      v
Embedding model
      |
      v
Vector store (for example, PostgreSQL + PGVector)

User question
      |
      v
Embedding + similarity search
      |
      v
Relevant document chunks
      |
      v
QuestionAnswerAdvisor
      |
      v
Chat model
      |
      v
Grounded answer
```

### 3.1 `QuestionAnswerAdvisor` — document question answering

**How it works**

The Advisor uses the user's question to search a vector store. Retrieved documents are added to the model prompt so the model can answer using the supplied context.

**Best for**
- Chat with PDF applications.
- Internal documentation assistants.
- Product and technical knowledge bases.
- Policy and procedure search.
- Enterprise knowledge assistants.

**Conceptual configuration**

```java
QuestionAnswerAdvisor ragAdvisor =
        QuestionAnswerAdvisor.builder(vectorStore)
                .searchRequest(
                        SearchRequest.builder()
                                .topK(5)
                                .similarityThreshold(0.80)
                                .build()
                )
                .build();

ChatClient chatClient = ChatClient.builder(chatModel)
        .defaultAdvisors(ragAdvisor)
        .build();
```

The exact search-request API may vary by Spring AI version. A similarity threshold is not a universal confidence score: its meaning and useful value depend on the embedding model, vector-store metric, and data.

### 3.2 Multi-tenant retrieval and document security

In a multi-user application, retrieval must not expose one tenant's documents to another tenant.

For example, documents can carry metadata such as:

```text
owner_id = "user-123"
tenant_id = "tenant-01"
document_type = "technical-guide"
```

The retrieval query should be restricted to the authenticated user's permitted tenant or document scope.

Conceptual filter:

```java
.filterExpression("tenant_id == 'tenant-01'")
```

**Security rules**
1. Derive the tenant/user scope from the authenticated server-side security context.
2. Never trust a `userId` or `tenantId` supplied directly by the browser.
3. Apply the filter to every relevant retrieval operation.
4. Enforce authorization when documents are uploaded, updated, deleted, and retrieved.
5. Test that one tenant cannot retrieve another tenant's documents.
6. Treat retrieved text as untrusted input; documents can contain prompt-injection instructions.

A filter is only one layer of security. It does not replace authentication, authorization, database access controls, or careful metadata management.

### 3.3 RAG quality checklist
- Use an appropriate chunk size and overlap.
- Store useful metadata with each chunk.
- Select an embedding model suitable for your language and domain.
- Tune `topK` and similarity thresholds using a representative test set.
- Return source references where possible.
- Tell the model to say when the retrieved context does not contain the answer.
- Evaluate retrieval quality separately from answer quality.

---

## 4. Safety and Governance: Guarding AI Interactions

AI applications should apply safety and data-governance checks before sending user input to a model and, where required, before returning a response.

### 4.1 `SafeGuardAdvisor` and keyword-based checks

A safeguard Advisor can reject or flag prompts that match configured prohibited terms or patterns.

**Possible use cases**
- Blocking requests that contain restricted internal terms.
- Detecting simple policy violations.
- Preventing accidental submission of known secrets.
- Adding a first layer of application-specific input validation.

Illustrative example:

```java
List<String> blockedTerms = List.of(
        "password",
        "secret_key"
);
```

The exact `SafeGuardAdvisor` class, constructor, and behavior are version-dependent. Confirm that it exists in the Spring AI version you use; otherwise, implement a custom Advisor or a dedicated validation component.

**Important limitation**

A simple keyword list is not a complete jailbreak defense. It can miss paraphrases and encoded content, and it can block harmless messages. It cannot guarantee that a model will follow every policy.

### 4.2 Recommended layered approach
- Validate request size and input format.
- Authenticate the caller and authorize the requested operation.
- Detect and redact secrets or sensitive data where appropriate.
- Apply policy checks to user input.
- Treat retrieved documents and tool output as untrusted.
- Restrict tools and functions to explicitly authorized operations.
- Validate model output before using it in sensitive workflows.
- Record security events without unnecessarily logging private prompt content.

**Example:** If an application should not answer political questions, define a clear policy and implement a tested classifier or moderation/policy layer. A short list of blocked words is not sufficient because users can phrase the same request in many ways.

---

## 5. Observability and Logic Advisors

Production AI systems need visibility into prompts, retrieval, model latency, token usage, failures, and cost.

### 5.1 `SimpleLoggerAdvisor` — debugging

**How it works**

A logging Advisor can help inspect the request and response as they pass through the AI call pipeline.

**Best for**
- Local development.
- Debugging prompt construction.
- Checking whether RAG context was added.
- Understanding Advisor ordering and behavior.

Illustrative configuration:

```java
ChatClient chatClient = ChatClient.builder(chatModel)
        .defaultAdvisors(
                new SimpleLoggerAdvisor()
        )
        .build();
```

**Production caution**

Full prompts and responses can contain personal data, credentials, confidential documents, or business information. Avoid unrestricted prompt logging in production. Prefer redaction, access controls, retention limits, and structured diagnostic metadata.

### 5.2 `TokenUsageAdvisor` — custom usage and cost tracking

Token-usage tracking is often implemented as a custom Advisor, callback, observation integration, or service-layer component, depending on the Spring AI version and provider.

**How it works**

After a model response is received, inspect its usage metadata when the provider supplies it. Record values such as:
- Prompt/input tokens.
- Completion/output tokens.
- Total tokens.
- Model/provider name.
- Request duration.
- Estimated cost.

Illustrative data model:

```java
public record AiUsageRecord(
        String userId,
        String conversationId,
        String model,
        Integer promptTokens,
        Integer completionTokens,
        Integer totalTokens,
        long durationMs
) {}
```

A provider may return usage metadata with a response, but availability and field names can vary. Some providers do not report every usage field for every request.

**Cost calculation**

A basic estimate is:

```text
estimated_cost =
    (input_tokens  / 1,000,000 × input_price_per_million)
  + (output_tokens / 1,000,000 × output_price_per_million)
```

Use the current provider pricing and the correct model-specific rates. This is an estimate; additional charges, cached tokens, tool calls, and provider billing rules may affect the final bill.

**Best for**
- Usage dashboards.
- Per-user or per-tenant quotas.
- Cost monitoring.
- Budget alerts.
- Chargeback and billing workflows.

---

## 6. Choosing the Right Advisor

| Requirement | Suitable approach |
| :--- | :--- |
| Normal chatbot with recent context | `MessageChatMemoryAdvisor` |
| Search and answer questions about PDFs | `QuestionAnswerAdvisor` |
| Recall relevant conversations from months ago | `VectorStoreChatMemoryAdvisor` |
| Apply basic input/output safety policies | Safeguard Advisor or custom policy component |
| Inspect prompts and responses while debugging | `SimpleLoggerAdvisor` |
| Track tokens and estimate model cost | Custom usage tracking / observability |

### Quick decision guide

```text
Need recent conversation context?
  -> MessageChatMemoryAdvisor

Need relevant older conversation recall?
  -> VectorStoreChatMemoryAdvisor

Need answers from PDFs or company documents?
  -> QuestionAnswerAdvisor

Need policy enforcement?
  -> Safety / governance layer

Need to debug prompt construction?
  -> SimpleLoggerAdvisor

Need token and cost reporting?
  -> Usage metadata + custom tracking
```

---

## 7. Putting the Pieces Together

A production-oriented assistant may combine several capabilities:

```text
Incoming request
      |
      v
Authentication + authorization
      |
      v
Input validation / safety policy
      |
      v
ChatClient
      |
      v
Advisor chain
  |-- Recent chat memory
  |-- Relevant long-term memory (if needed)
  |-- RAG document retrieval
  |-- Prompt/response diagnostics
      |
      v
Chat model
      |
      v
Response validation
      |
      v
Usage metadata + audit event
      |
      v
Response to client
```

Do not add every Advisor by default. Each component should solve a real requirement, and the order should be tested. For example, memory and RAG can both add context, so their combined prompt size and relevance need to be monitored.

### Suggested architecture for a Java + Spring AI + PostgreSQL/PGVector project

| Component | Responsibility |
| :--- | :--- |
| Spring Boot REST API | Expose chat and document endpoints |
| Spring Security | Authenticate users and enforce access |
| `ChatClient` | Coordinate model calls |
| Advisors | Add memory, RAG, safeguards, and diagnostics |
| PostgreSQL | Store application data and metadata |
| PGVector | Store and search document embeddings |
| Chat-memory store | Persist conversation messages |
| Embedding model | Convert text into vectors |
| Chat model | Generate responses |
| Observability | Track latency, errors, and token usage |

For a small first implementation, start with a single RAG flow using `QuestionAnswerAdvisor` and PGVector. Add short-term memory next, then tenant-aware retrieval, policy enforcement, and usage tracking.

---

## 8. Practical Learning Roadmap

1. Build a basic Spring AI `ChatClient` endpoint.
2. Add `MessageChatMemoryAdvisor` and test follow-up questions.
3. Persist chat history so it survives application restarts.
4. Ingest a PDF, split it into chunks, generate embeddings, and store them in PGVector.
5. Add `QuestionAnswerAdvisor` and return source information.
6. Add tenant-aware metadata filtering and authorization tests.
7. Add input validation and a safety policy layer.
8. Add safe diagnostic logging.
9. Capture token usage and estimate cost.
10. Test latency, retrieval quality, prompt size, and failure handling.

---

## 9. Key Takeaways

- Advisors keep cross-cutting AI behavior separate from business logic.
- Chat memory supplies conversation context; it does not make the underlying LLM inherently stateful.
- Recent-message memory and vector-based recall solve different problems.
- RAG grounds answers in retrieved content, but retrieval quality and access control are essential.
- Metadata filters help isolate tenant data, but must be combined with server-side authorization.
- Keyword safeguards are limited and should not be treated as complete security.
- Logging and token tracking are important, but production telemetry must protect sensitive data.
- Start with the smallest useful Advisor chain and add complexity only when the application needs it.

## References

- [Spring AI Reference Documentation](https://docs.spring.io/spring-ai/reference/)
- [Spring AI Advisors](https://docs.spring.io/spring-ai/reference/api/advisors.html)
- [Spring AI Chat Memory](https://docs.spring.io/spring-ai/reference/api/chat-memory.html)
- [Spring AI Vector Stores](https://docs.spring.io/spring-ai/reference/api/vectordbs.html)

> Always verify package names, builder methods, and Advisor availability against the Spring AI version configured in your `pom.xml`.