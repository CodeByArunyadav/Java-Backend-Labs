# Embeddings & Vector Search with Spring AI

Embeddings and vector search are core building blocks of Retrieval-Augmented Generation (RAG). They allow an application to retrieve information based on **meaning**, rather than relying only on exact keyword matches.

This guide covers embeddings, embedding dimensions, Spring AI's `EmbeddingModel` and `VectorStore` abstractions, and configuring PostgreSQL with pgvector.

## 1. What are embeddings?

An **embedding** is a numerical representation of data—such as text—expressed as a vector (a list of numbers). An embedding model maps text into a mathematical space where texts with related meanings tend to have nearby vectors.

### A simple analogy

Imagine organizing a library by the *meaning or topic* of each book instead of only by author or title.

You can also think about colors represented by RGB coordinates:

- Red: `(255, 0, 0)`
- Pink: `(255, 192, 203)`
- Green: `(0, 128, 0)`

Red is closer to pink than to green in RGB space. Similarly, an embedding model is trained to place semantically related pieces of text near one another in its vector space.

For example, depending on the model and context:

- “How do I reset my password?” may be close to “I forgot my login password.”
- “Java garbage collection” may be far from “How do I bake a cake?”

The important idea is that **similarity is represented geometrically**. A vector database can use this geometry to find relevant text even when the query and document do not share the same words.

> Note: The popular analogy `Vector("King") - Vector("Man") + Vector("Woman") ≈ Vector("Queen")` illustrates that word relationships can sometimes appear as vector directions. It is not a guaranteed rule for every embedding model or every context.

## 2. Embedding dimensions

An embedding model returns a vector with a fixed number of values for a given model and configuration. That number is called the **embedding dimension**.

A simplified example:

```text
[0.012, -0.440, 0.980, ..., 0.031]
```

The actual vector may contain hundreds or thousands of values.

### Examples

| Model | Common output dimension |
|---|---:|
| OpenAI `text-embedding-3-small` | 1,536 |
| OpenAI `text-embedding-3-large` | 3,072 |

Some models support configurable output dimensions, so check the model's documentation and configuration rather than assuming the default always applies.

### Key properties

- **Fixed output size:** A model normally returns vectors of the same configured dimension.
- **Variable input size:** The input text can be short or long, subject to the model's input limits.
- **Semantic representation:** The model maps text into a learned vector space.
- **Meaning is distributed:** Do not assume one vector position represents one human-readable concept. Similarity is generally assessed using the vector as a whole.

The simplified flow is:

```text
Text
  |
  v
Embedding model
  |
  v
Fixed-size numerical vector
  |
  v
Vector store
```

An embedding is not a summary and does not preserve every detail of the original text. Store the original text or a reference to it alongside the vector when your application needs to return source content.

### Lower vs. higher dimensions

| Aspect | Lower dimensions | Higher dimensions |
|---|---|---|
| Vector storage | Usually lower | Usually higher |
| Similarity computation | Usually less expensive | Usually more expensive |
| Representation capacity | May be more constrained | May represent finer distinctions |
| Retrieval quality | Depends on model and task | Depends on model and task |
| Suitable use cases | Lightweight search and constrained workloads | More demanding semantic retrieval workloads |

Higher dimensions do **not** automatically guarantee better retrieval. Model quality, training data, chunking, query design, distance metric, and evaluation results all matter. Choose dimensions based on measured retrieval quality, latency, and storage cost.

### Embedding dimensions vs. model parameters

These are two different concepts:

| Concept | Embedding dimension | Model parameters |
|---|---|---|
| Purpose | Determines the length of an embedding vector | Determines the size of the model's learned weights |
| Typical scale | Hundreds or thousands | Millions or billions |
| Used for | Representing text for retrieval and similarity | Processing input and generating model outputs |
| Stored in | Vector records in a vector store | Model files or model-serving infrastructure |
| Example | 1,536-dimensional vector | A model described as 7B parameters |

The embedding dimension does not grow with the length of each input. For a given model configuration, the output dimension remains fixed.

## 3. Spring AI `EmbeddingModel` interface

Spring AI provides the `EmbeddingModel` abstraction for converting text into vectors. This abstraction helps application code remain independent of a particular embedding provider.

Depending on the Spring AI version and dependencies, implementations can include providers such as:

- **OpenAI:** for example, `text-embedding-3-small`.
- **Ollama:** for local embedding models such as `nomic-embed-text`.

The exact model names and supported configuration options depend on the provider and version.

### Example

```java
import java.util.List;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.stereotype.Service;

@Service
public class EmbeddingService {

    private final EmbeddingModel embeddingModel;

    public EmbeddingService(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }

    public void exploreEmbeddings() {
        float[] vector = embeddingModel.embed("Spring AI is great");

        System.out.println("Vector dimension: " + vector.length);
    }
}
```

The example uses Spring AI's `EmbeddingModel` API. The vector's length depends on the selected embedding model and its configuration; do not hardcode `1536` unless you have confirmed that your configured model returns that dimension.

### Why use the abstraction?

- Swap embedding providers with fewer application-code changes.
- Keep embedding generation behind a clear interface.
- Write tests against your application's embedding workflow.
- Separate provider configuration from business logic.

**Important:** When changing embedding models, verify vector dimensions and retrieval compatibility. Vectors produced by different models are not automatically interchangeable, even if their dimensions happen to match.

## 4. The `VectorStore` abstraction

After generating embeddings, an application needs to store and search them. Spring AI provides the `VectorStore` abstraction for this purpose.

Common options include:

| Vector store | Description |
|---|---|
| `SimpleVectorStore` | In-memory store useful for demonstrations, tests, and prototypes. Persistence support depends on the Spring AI version and configured implementation. |
| `PgVectorStore` | Stores vectors in PostgreSQL using the pgvector extension. |
| `RedisVectorStore` | Uses Redis capabilities for vector storage and similarity search. |
| Pinecone, Weaviate, Qdrant, Milvus, Chroma, Neo4j | Other vector database or graph database options, depending on supported Spring AI integrations. |

A typical workflow uses the common `VectorStore` API to add documents and perform similarity searches.

### Example

```java
import java.util.List;

import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Service;

@Service
public class KnowledgeSearchService {

    private final VectorStore vectorStore;

    public KnowledgeSearchService(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    public void addKnowledge() {
        List<Document> documents = List.of(
            new Document("Spring AI integrates AI models with Spring applications."),
            new Document("PostgreSQL is a relational database.")
        );

        vectorStore.add(documents);
    }

    public List<Document> search(String question) {
        return vectorStore.similaritySearch(
            SearchRequest.builder()
                .query(question)
                .topK(3)
                .build()
        );
    }
}
```

The exact builder methods can vary across Spring AI releases. Check the API for the version used by your project.

### What happens during similarity search?

1. The application receives a user query.
2. The configured embedding model converts the query into a vector.
3. The vector store compares the query vector with stored document vectors.
4. It returns the most similar documents, subject to the search configuration.
5. The application can pass the retrieved content to an LLM as context.

```text
User question
     |
     v
EmbeddingModel
     |
     v
Query vector
     |
     v
VectorStore similarity search
     |
     v
Relevant documents
     |
     v
LLM + retrieved context
     |
     v
Grounded response
```

Similarity search is not the same as guaranteeing truth. Retrieved documents still need appropriate access control, relevance checks, and source handling.

## 5. Run PostgreSQL with pgvector using Docker Compose

The pgvector project provides a PostgreSQL image with the pgvector extension available.

Create a file named `compose.yml`:

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg17
    container_name: pgvector-local
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: postgres
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  pgdata:
```

Start the container:

```bash
docker compose -f compose.yml up -d
```

Check its status:

```bash
docker compose -f compose.yml ps
```

Connect to PostgreSQL:

```bash
docker exec -it pgvector-local psql -U postgres -d postgres
```

Enable the extension:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

For local learning, the example credentials are convenient. **Do not use these credentials in production.** Use secrets management, strong credentials, restricted network access, and appropriate database permissions.

For more installation options, see the [pgvector project](https://github.com/pgvector/pgvector).

## 6. Configure pgvector in Spring AI

The following dependency examples target **Spring AI 1.1.2**. Use the Spring AI BOM or dependency management recommended by the version you have selected so that module versions remain aligned.

### Maven dependencies

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-pgvector</artifactId>
</dependency>
```

### `application.yml`

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
    vectorstore:
      pgvector:
        initialize-schema: true

  datasource:
    url: jdbc:postgresql://localhost:5432/postgres
    username: postgres
    password: ${DB_PASSWORD:postgres}
```

Set your OpenAI key as an environment variable before starting the application:

```bash
# Linux/macOS
export OPENAI_API_KEY="your-api-key"

# PowerShell
$env:OPENAI_API_KEY = "your-api-key"
```

For a real deployment, provide database credentials through a secure secret mechanism and review schema initialization settings. Avoid committing API keys or passwords to source control.

### Configuration checklist

- PostgreSQL is running and reachable.
- The pgvector extension is installed and enabled.
- The Spring AI dependencies match the selected Spring AI release.
- The embedding model is configured and accessible.
- The vector store's configured dimensions match the embedding model output.
- API keys and database credentials are supplied securely.

## 7. Practical RAG considerations

When building a production RAG application, embeddings and vector search are only part of the solution.

1. **Chunk documents carefully:** Split large documents into meaningful sections while preserving useful context.
2. **Keep metadata:** Store document IDs, titles, source locations, timestamps, and access-control metadata where appropriate.
3. **Apply authorization:** Filter retrieval results so users can only access documents they are permitted to see.
4. **Tune retrieval:** Evaluate `topK`, similarity thresholds, metadata filters, and hybrid search where supported.
5. **Measure quality:** Create representative questions and verify whether the expected source documents are retrieved.
6. **Version embeddings:** Track the embedding model and configuration. Re-embed documents when changing to an incompatible model.
7. **Protect sensitive content:** Treat retrieved text as untrusted input and apply prompt-injection defenses before passing it to an LLM.

## 8. Quick revision questions

1. What is an embedding, and why is it represented as a vector?
2. What does embedding dimension mean?
3. Why is embedding dimension different from model parameter count?
4. Does a higher-dimensional embedding always produce better search results? Why not?
5. What is the responsibility of Spring AI's `EmbeddingModel`?
6. What is the responsibility of `VectorStore`?
7. Why must stored vectors and query vectors use compatible embedding models?
8. What does pgvector add to PostgreSQL?
9. Why should RAG retrieval apply document-level authorization?
10. How would you evaluate whether a vector search configuration retrieves relevant documents?

## 9. References

- [Spring AI documentation](https://docs.spring.io/spring-ai/reference/)
- [Spring AI vector stores](https://docs.spring.io/spring-ai/reference/api/vectordbs.html)
- [Spring AI model integrations](https://docs.spring.io/spring-ai/reference/api/)
- [pgvector GitHub repository](https://github.com/pgvector/pgvector)
- [OpenAI embeddings guide](https://platform.openai.com/docs/guides/embeddings)

---

**Key takeaway:** Embeddings turn text into vectors, and vector stores use those vectors to retrieve semantically relevant content. In Spring AI, `EmbeddingModel` and `VectorStore` provide abstractions that help build provider-flexible RAG applications.
