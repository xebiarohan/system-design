Cache invalidation is one of the most important aspects of implementing semantic caching in a production RAG application.

Suppose your application stores documentation about employees.

Initially:

```plaintext
Question:
What is the leave policy?

Cached answer:
Employees get 25 days of annual leave.
```

Later, HR updates the policy:

```plaintext
New policy:
Employees get 30 days of annual leave.
```

But your semantic cache still contains the old answer.

A user asks:

```plaintext
How many annual leave days do employees get?
```

The semantic cache finds the previous question and returns 25 days.

This is a **stale cache problem**.

Let's look at how to solve it in Spring AI.

# **1. Understand the available invalidation mechanisms**

There are four useful approaches:

| Approach                   | When to use                                       |
| -------------------------- | ------------------------------------------------- |
| TTL expiration             | Data changes occasionally                         |
| Clear entire cache         | Major data or prompt changes                      |
| Scope/version invalidation | A particular tenant or knowledge base changes     |
| Selective invalidation     | Only a particular document or data entity changes |

Spring AI's `SemanticCache` interface provides `clear()`, which removes all cached entries. It also supports TTL-based expiration. However, the standard interface does not provide a general document-ID-based eviction operation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+1



# **2. Approach 1: TTL-based invalidation**

The simplest approach is to configure a time-to-live.

For example:

```properties
spring.ai.vectorstore.redis.semantic-cache.ttl=1h
```

This means cached responses expire after one hour.

Alternatively, when using the API directly:

```java
semanticCache.set(
    query,
    chatResponse,
    Duration.ofHours(1)
);
```

**Advantages:**

- Very easy to implement.
- No manual invalidation required.
- Prevents indefinitely stale responses.

**Disadvantage:**

If your data changes after five minutes, users could still receive stale answers for another 55 minutes.

Use TTL when some staleness is acceptable.

# **3. Approach 2: Clear the entire semantic cache**

Spring AI exposes a `clear()` method.

You can inject `SemanticCache` and invoke it whenever you need to invalidate everything.

```java
@Service
public class SemanticCacheService {

    private final SemanticCache semanticCache;

    public SemanticCacheService(SemanticCache semanticCache) {
        this.semanticCache = semanticCache;
    }

    public void clearCache() {
        semanticCache.clear();
    }
}
```

For example:

```java
@Transactional
public void updateCompanyPolicy(Policy policy) {

    policyRepository.save(policy);

    semanticCacheService.clearCache();
}
```



Important

&#x20;This removes every cached response, including responses unrelated to the updated policy.



For a large application, this can significantly reduce cache effectiveness.

Also, consider transaction boundaries: don't invalidate before the database update successfully commits.

# **4. Approach 3: Version-based invalidation (my recommendation)**

This is particularly useful for applications using RAG with multiple knowledge bases or tenants.

Instead of physically deleting old cache entries, you can make old entries inaccessible by changing the cache scope.

### **How it works**

Suppose your application has a knowledge base:

```plaintext
Knowledge Base: HR
Version: 1
```

Your cache scope is:

```plaintext
tenant-101:hr:v1
```

Now an HR document is updated.

Increment the knowledge base version:

```plaintext
Knowledge Base: HR
Version: 2
```

Your new cache scope becomes:

```plaintext
tenant-101:hr:v2
```

Because the cache lookup happens in a different scope, old cached answers cannot be returned.

**Before document update**

Cache scope: tenant-101:hr:v1

Cached answer: 25 annual leave days

HR document updated

**After document update**

Cache scope: tenant-101:hr:v2

No existing entries in this scope

New LLM response generated using updated documents

### **Implementation**

First, maintain a version for each knowledge base.

```java
@Entity
public class KnowledgeBase {

    @Id
    private Long id;

    private String tenantId;

    private String name;

    private Long version;
}
```

Next, implement the scope resolver:

```java
@Bean
public SemanticCacheScopeResolver semanticCacheScopeResolver(
        KnowledgeBaseRepository repository) {

    return request -> {

        String tenantId =
            (String) request.context().get("tenantId");

        Long knowledgeBaseId =
            (Long) request.context().get("knowledgeBaseId");

        if (tenantId == null || knowledgeBaseId == null) {
            return null;
        }

        KnowledgeBase kb = repository
                .findById(knowledgeBaseId)
                .orElseThrow();

        return tenantId
                + ":"
                + knowledgeBaseId
                + ":v"
                + kb.getVersion();
    };
}
```

Pass the required information through the advisor context:

```java
public String ask(
        String query,
        String tenantId,
        Long knowledgeBaseId) {

    return chatClient.prompt()
            .user(query)
            .advisors(a -> a
                    .param("tenantId", tenantId)
                    .param("knowledgeBaseId", knowledgeBaseId))
            .call()
            .content();
}
```

Whenever a document changes, increment the version:

```java
@Transactional
public void updateDocument(Document document) {

    documentRepository.save(document);

    KnowledgeBase kb = knowledgeBaseRepository
            .findById(document.getKnowledgeBaseId())
            .orElseThrow();

    kb.setVersion(kb.getVersion() + 1);
}
```

For production, ensure the version increment is concurrency-safe, and publish the new version only after the transaction commits.

**Advantages:**

- No need to search for individual cache entries.
- No need to delete old cache entries immediately.
- Existing cache entries for unrelated knowledge bases remain usable.
- Works naturally with multi-tenant applications.

The old entries still occupy storage until their TTL expires or they are cleaned up. Versioning makes them unreachable; it does not physically delete them.

# **5. Approach 4: Selective invalidation**

What if you want to invalidate only cache entries related to a particular document?

For example:

```plaintext
Knowledge Base
    |
    +-- Employee Leave Policy
    |
    +-- Employee Salary Policy
    |
    +-- Employee Attendance Policy
```

Suppose only the Leave Policy changes.

Ideally, you want to invalidate:

```plaintext
Employee Leave Policy → Invalidate
Employee Salary Policy → Keep cache
Employee Attendance Policy → Keep cache
```

The standard Spring AI `SemanticCache` API doesn't expose a `deleteByDocumentId()` operation.

If you need this level of control, implement your own semantic cache using PostgreSQL/pgvector.

For example, extend your cache table:

```sql
CREATE TABLE semantic_cache (
    id BIGSERIAL PRIMARY KEY,
    query TEXT NOT NULL,
    response TEXT NOT NULL,
    embedding VECTOR(1536),
    tenant_id VARCHAR(100),
    knowledge_base_id BIGINT,
    document_id BIGINT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

When a document changes:

```java
public void invalidateDocument(Long documentId) {

    jdbcTemplate.update(
        "DELETE FROM semantic_cache WHERE document_id = ?",
        documentId
    );
}
```

However, there is an important architectural consideration.

A cached answer might have been generated using multiple documents.

For example:

```plaintext
Question: What is the employee leave policy?

Answer generated using:
    Document 101
    Document 102
    Document 103
```

If Document 102 changes, you must invalidate this cached answer even though its primary document might be Document 101.

For this reason, maintain a relationship between cache entries and all source documents used to generate them.

For example:

```sql
CREATE TABLE semantic_cache_sources (
    cache_id BIGINT,
    document_id BIGINT,
    PRIMARY KEY (cache_id, document_id)
);
```

Now you can invalidate every cached answer that depends on a changed document.

# **6. What I would implement in a production Spring AI application**

I'd combine three mechanisms:

| Mechanism           | Purpose                                               |
| ------------------- | ----------------------------------------------------- |
| TTL                 | Automatic cleanup of old entries                      |
| Version-based scope | Invalidate a complete knowledge base                  |
| Selective deletion  | Invalidate individual dependent responses when needed |

The update flow should look like this:

```plaintext
        Document Updated
               |
               v
        Database Transaction
               |
               v
       Save Updated Document
               |
               v
     Increment Knowledge Base Version
               |
               v
       Transaction Successfully Commits
               |
               v
        Publish Update Event
               |
               v
       Cache Invalidation Handler
               |
        +------+------+
        |             |
    Incremented    Delete related
    scope makes    cache entries
    old entries    (if supported)
    unreachable
```

For reliable production processing, consider using the transactional outbox pattern so that a committed document update cannot lose its cache-invalidation event.

## **7. One important distinction: Semantic cache vs RAG vector store**

Don't confuse these two.

| Component        | Stores                             | What happens when a document changes?                            |
| ---------------- | ---------------------------------- | ---------------------------------------------------------------- |
| RAG Vector Store | Document embeddings and content    | Update/delete old document chunks and insert new embeddings      |
| Semantic Cache   | Previously generated LLM responses | Invalidate responses potentially affected by the document change |

You need to maintain both correctly.

For example, deleting old embeddings from pgvector does not automatically invalidate answers previously generated and stored in Redis semantic cache.

## **Final recommendation**

For your Spring AI + PostgreSQL/pgvector learning project, I'd implement **version-based invalidation first**.

It is relatively straightforward and demonstrates an important production architecture concept.

Then experiment with selective invalidation using a custom PostgreSQL semantic cache.

One final point: if you're using Spring AI's built-in Redis `SemanticCacheAdvisor`, `semanticCache.clear()` clears the entire cache. Don't assume that Spring's regular `@CacheEvict` annotation automatically evicts semantic cache entries; these are different cache abstractions.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+2



Official reference: [Spring AI Semantic Caching documentation](https://docs.spring.io/spring-ai/reference/rag/semantic-cache.html?utm_source=chatgpt.com).
