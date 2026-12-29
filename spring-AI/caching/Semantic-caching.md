You can implement **Semantic Caching in Spring AI using Embeddings + a Vector Database**.

The idea is to avoid calling an LLM when a semantically similar question has already been answered.

Unlike traditional caching, semantic caching doesn't require the incoming query to match the cached query exactly.

For example, these questions are different strings but have nearly the same meaning:

```plaintext
1. What is the Circuit Breaker pattern?

2. Explain circuit breaker in system design.

3. How does a circuit breaker work?
```

Instead of making three LLM calls, your application can generate an embedding for each question, find a previously cached question with sufficient similarity, and return its cached answer.

Let's implement this using Spring AI and PostgreSQL with pgvector.

# **1. Architecture**

**Incoming User Query**

**Embedding Model**

Convert query into a vector

**Semantic Cache Lookup**

Search PostgreSQL / pgvector for similar questions

Cache HIT

**Return cached answer**

No LLM generation call

Cache MISS

**Call ChatModel**

Generate new answer

**Store Query + Answer in Cache**

Reuse for future similar queries

There are two important operations:

1. Embedding generation and similarity search.
2. LLM invocation only when the cache lookup misses.

Notice that embedding generation still happens on every lookup. The primary saving is avoiding expensive LLM generation calls.

# **2. Spring AI implementation**

One important correction to the architecture above: **Spring AI provides a built-in&#x20;**`SemanticCacheAdvisor`**&#x20;backed by Redis**, rather than a built-in pgvector semantic-cache implementation.

You can still build a custom semantic cache using your existing PostgreSQL/pgvector setup, but I'd recommend starting with Spring AI's Redis implementation if you want the simplest integration.

Official documentation: [Spring AI – Semantic Caching](https://docs.spring.io/spring-ai/reference/rag/semantic-cache.html?utm_source=chatgpt.com).

## **Step 1. Add Maven dependencies**

Use the Spring AI BOM to manage compatible versions.

Add these dependencies:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-autoconfigure-vector-store-redis-semantic-cache</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-redis-semantic-cache</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-transformers</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

The semantic cache implementation requires Redis with vector-search capabilities (Redis Stack or a compatible Redis deployment).

## **Step 2. Configure Redis**

Add the following to `application.properties`:

```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.client-type=jedis

# Semantic cache configuration
spring.ai.vectorstore.redis.semantic-cache.enabled=true

spring.ai.vectorstore.redis.semantic-cache.similarity-threshold=0.95

spring.ai.vectorstore.redis.semantic-cache.index-name=semantic-cache-index

spring.ai.vectorstore.redis.semantic-cache.prefix=semantic-cache:

spring.ai.vectorstore.redis.semantic-cache.ttl=1h
```

Explanation:

| Property             | Purpose                                     |
| -------------------- | ------------------------------------------- |
| enabled              | Enable semantic caching                     |
| similarity-threshold | Minimum similarity required for a cache hit |
| index-name           | Redis vector index name                     |
| prefix               | Prefix for cache entries                    |
| ttl                  | Expiration time for cached responses        |

**Similarity threshold:** A higher threshold means stricter matching.

For example:

- 0.95: Require a very close match.
- 0.90: Allow somewhat broader matches.
- 0.80: Allow more loosely related matches.

These are starting points, not universal accuracy guarantees. Tune them using actual queries.

The documented default threshold is 0.95.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+1



## **Step 3. Configure SemanticCacheScopeResolver**

This is an important part of the implementation.

Spring AI uses `SemanticCacheScopeResolver` to determine which requests are allowed to share cached responses.

For example, suppose you have two users:

```plaintext
User A:
What is my account balance?

User B:
What is my account balance?
```

You must not return User A's cached account balance to User B.

Create a configuration:

```java
@Configuration
public class SemanticCacheConfig {

    @Bean
    public SemanticCacheScopeResolver semanticCacheScopeResolver() {

        return request ->
            (String) request.context().get("tenantId");
    }
}
```

Here, `tenantId` isolates cache entries between tenants.

For a shared, public knowledge base, you could instead use a constant scope:

```java
@Bean
public SemanticCacheScopeResolver semanticCacheScopeResolver() {
    return request -> "public-knowledge";
}
```

Only use a shared scope when responses are genuinely safe to share.

The scope must come from trusted application context, not an arbitrary user-supplied value.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home



## **Step 4. Integrate SemanticCacheAdvisor with ChatClient**

This is where Spring AI makes the implementation interesting.

You don't need to manually perform:

- Embedding generation.
- Vector similarity search.
- Cache lookup.
- Cache insertion.

The `SemanticCacheAdvisor` handles these operations.

Create your ChatClient:

```java
@Configuration
public class ChatClientConfig {

    @Bean
    public ChatClient chatClient(
            ChatModel chatModel,
            SemanticCacheAdvisor semanticCacheAdvisor) {

        return ChatClient.builder(chatModel)
                .defaultAdvisors(semanticCacheAdvisor)
                .build();
    }
}
```

Now use it in your service:

```java
@Service
public class AIService {

    private final ChatClient chatClient;

    public AIService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public String ask(String query, String tenantId) {

        return chatClient.prompt()
                .user(query)
                .advisors(a -> a.param("tenantId", tenantId))
                .call()
                .content();
    }
}
```

That's essentially the integration!

## **Step 5. Understand what happens internally**

Let's execute three requests.

**Request 1**

```plaintext
What is the circuit breaker pattern?
```

Internal execution:

```plaintext
Generate embedding
       |
       v
Search Redis
       |
       v
No matching result
       |
       v
Call ChatModel
       |
       v
Generate response
       |
       v
Store query + response in Redis
```

Cache MISS

**Request 2**

```plaintext
Explain circuit breaker in system design.
```

Internal execution:

```plaintext
Generate embedding
       |
       v
Search Redis
       |
       v
Find similar cached question
       |
       v
Return cached response
```

Cache HIT

No ChatModel generation call is required.

**Request 3**

```plaintext
Explain database transactions in Spring Boot.
```

Internal execution:

```plaintext
Generate embedding
       |
       v
Search Redis
       |
       v
No sufficiently similar result
       |
       v
Call ChatModel
       |
       v
Store response in Redis
```

Cache MISS

## **6. Important considerations for production**

There are some things I would pay particular attention to.

| Consideration      | Recommendation                                  |
| ------------------ | ----------------------------------------------- |
| Cache threshold    | Start with 0.95 and evaluate                    |
| Cache expiration   | Use TTL for changing information                |
| User isolation     | Implement tenant/user scopes                    |
| Embedding model    | Use the same compatible embedding space         |
| Dynamic queries    | Avoid caching time-sensitive responses          |
| Cache invalidation | Clear or version entries when knowledge changes |
| Monitoring         | Track cache hit ratio and avoided LLM calls     |

One particularly important issue is that two questions can be semantically similar but require different answers.

For example:

```plaintext
What is the exchange rate of USD to INR today?

What was the exchange rate of USD to INR yesterday?
```

A semantic cache could consider these questions similar even though their answers are different.

Therefore, avoid caching requests involving:

- Real-time information.
- Account balances.
- Financial transactions.
- User-specific information without proper isolation.
- Frequently changing data.

Also consider including the model/system-prompt version in your cache scope so that responses generated using an old prompt aren't reused after your application changes its instructions.

# **7. What if I want to use PostgreSQL instead of Redis?**

Since you already have PostgreSQL 17 and pgvector running in your Spring AI project, you can implement your own semantic cache.

The design would be:

**Database table:**

```sql
CREATE TABLE semantic_cache (
    id BIGSERIAL PRIMARY KEY,
    query TEXT NOT NULL,
    response TEXT NOT NULL,
    embedding VECTOR(1536),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP
);
```

The `1536` dimension is just an example. It must match your embedding model.

**Implementation flow:**

1. Generate the query embedding using Spring AI's `EmbeddingModel`.
2. Search PostgreSQL using cosine similarity.
3. Check whether the nearest result exceeds your similarity threshold.
4. If matched, return the stored response.
5. Otherwise, invoke ChatClient.
6. Store the new query, response and embedding.

You can use pgvector's cosine-distance operator:

```sql
SELECT query, response,
       1 - (embedding <=> CAST(:embedding AS vector))
           AS similarity
FROM semantic_cache
WHERE expires_at IS NULL
   OR expires_at > CURRENT_TIMESTAMP
ORDER BY embedding <=> CAST(:embedding AS vector)
LIMIT 1;
```

You would then compare the returned similarity against your threshold in Java.

This approach gives you complete control over the implementation and allows you to reuse your existing PostgreSQL infrastructure.

## **8. Which implementation should you choose?**

| Criteria                  | Redis SemanticCache | Custom PostgreSQL     |
| ------------------------- | ------------------- | --------------------- |
| Spring AI integration     | Built-in advisor    | Custom implementation |
| Vector search             | Redis vector search | pgvector              |
| Implementation effort     | Low                 | Medium                |
| TTL                       | Built-in support    | Implement yourself    |
| Custom filtering          | Less flexibility    | Full control          |
| Existing PostgreSQL reuse | No                  | Yes                   |

**My recommendation:** Start with the built-in `SemanticCacheAdvisor` to understand the concept and its integration with ChatClient. If you want to avoid introducing Redis into your architecture, implement the same abstraction using your existing PostgreSQL/pgvector database.

Useful documentation:

- [Spring AI Semantic Caching](https://docs.spring.io/spring-ai/reference/rag/semantic-cache.html?utm_source=chatgpt.com)
- [Spring AI PGVector integration](https://docs.spring.io/spring-ai/reference/integrations/vector-stores/pgvector.html?utm_source=chatgpt.com)
- [SemanticCache API](https://docs.spring.io/spring-ai/docs/2.1.x/api/org/springframework/ai/chat/cache/semantic/SemanticCache.html?utm_source=chatgpt.com)

**One important distinction:** Semantic caching and conversation memory are different things. Semantic caching reuses previous answers to save LLM calls; conversation memory preserves conversational context to help the LLM answer follow-up questions. They solve different problems.
