In Spring AI, there are two different types of filtering you should consider when implementing semantic caching:

1. **Cache scope filtering:** Controls which cached responses can be shared between users, tenants or application contexts.
2. **Query-based filtering:** Controls which incoming queries are eligible for semantic caching at all.

Spring AI's `SemanticCacheScopeResolver` supports the first. For the second, you can implement a custom advisor or put a filtering layer before the cache advisor.

Let's look at both.

# **1. Cache scope filtering using SemanticCacheScopeResolver**

Suppose you have a multi-tenant application.

Your application has two tenants:

```plaintext
Tenant A
    User 1
    User 2

Tenant B
    User 3
    User 4
```

You want:

- Users belonging to Tenant A to share eligible cached responses.
- Users belonging to Tenant B to share eligible cached responses.
- Tenant A and Tenant B must never share cached responses.

You can achieve this using `SemanticCacheScopeResolver`.

```java
@Configuration
public class SemanticCacheConfig {

    @Bean
    public SemanticCacheScopeResolver semanticCacheScopeResolver() {

        return request -> {
            String tenantId =
                (String) request.context().get("tenantId");

            return tenantId;
        };
    }
}
```

Pass the tenant ID when making the request:

```java
public String ask(String query, String tenantId) {

    return chatClient.prompt()
        .user(query)
        .advisors(a -> a.param("tenantId", tenantId))
        .call()
        .content();
}
```

The result:

| Request                | Tenant | Cache sharing       |
| ---------------------- | ------ | ------------------- |
| User 1 asks Q1         | A      | Cache entry created |
| User 2 asks similar Q1 | A      | Cache HIT           |
| User 3 asks similar Q1 | B      | Cache MISS          |

The resolver provides a cache isolation boundary, not a general-purpose query filter. Returning `null` or blank bypasses caching entirely.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+1



# **2. Custom filtering of incoming queries**

Now consider a different requirement.

You don't want to cache every query.

For example:

| Query                            | Cache? | Reason                           |
| -------------------------------- | ------ | -------------------------------- |
| Explain microservices            | Yes    | Static knowledge                 |
| Explain circuit breaker          | Yes    | Static knowledge                 |
| What is today's weather?         | No     | Time-sensitive                   |
| What is my account balance?      | No     | User-specific                    |
| What is the current stock price? | No     | Real-time information            |
| Calculate 10% of 500             | No     | Simple deterministic calculation |

Here, you need a custom filtering mechanism.

I recommend creating a `SemanticCacheEligibilityService`.

## **Step 1. Create an eligibility service**

```java
@Service
public class SemanticCacheEligibilityService {

    private static final List<String> EXCLUDED_KEYWORDS =
            List.of(
                "today",
                "currently",
                "latest",
                "right now",
                "current price",
                "account balance",
                "my transactions"
            );

    public boolean isCacheable(String query) {

        if (query == null || query.isBlank()) {
            return false;
        }

        String normalizedQuery = query.toLowerCase();

        return EXCLUDED_KEYWORDS.stream()
                .noneMatch(normalizedQuery::contains);
    }
}
```

This is a simple rule-based implementation.

In a production application, I would use more robust intent classification rather than relying exclusively on keywords.

For example, these two questions should probably have different caching policies:

```plaintext
What is the stock market?

What is the stock market doing today?
```

The first is general knowledge. The second requires current information.

## **Step 2. Create two ChatClient instances**

This is a clean way to bypass semantic caching without complicating the advisor implementation.

- `cachedChatClient`: Has SemanticCacheAdvisor.
- `normalChatClient`: Does not have SemanticCacheAdvisor.

```java
@Configuration
public class ChatClientConfig {

    @Bean("cachedChatClient")
    public ChatClient cachedChatClient(
            ChatModel chatModel,
            SemanticCacheAdvisor cacheAdvisor) {

        return ChatClient.builder(chatModel)
                .defaultAdvisors(cacheAdvisor)
                .build();
    }

    @Bean("normalChatClient")
    public ChatClient normalChatClient(ChatModel chatModel) {

        return ChatClient.builder(chatModel)
                .build();
    }
}
```

## **Step 3. Select the ChatClient dynamically**

```java
@Service
public class AIService {

    private final ChatClient cachedChatClient;
    private final ChatClient normalChatClient;
    private final SemanticCacheEligibilityService eligibilityService;

    public AIService(
            @Qualifier("cachedChatClient") ChatClient cachedChatClient,
            @Qualifier("normalChatClient") ChatClient normalChatClient,
            SemanticCacheEligibilityService eligibilityService) {

        this.cachedChatClient = cachedChatClient;
        this.normalChatClient = normalChatClient;
        this.eligibilityService = eligibilityService;
    }

    public String ask(String query, String tenantId) {

        if (eligibilityService.isCacheable(query)) {

            return cachedChatClient.prompt()
                    .user(query)
                    .advisors(a -> a.param("tenantId", tenantId))
                    .call()
                    .content();
        }

        return normalChatClient.prompt()
                .user(query)
                .call()
                .content();
    }
}
```



Result

&#x20;You now have complete control over whether a query enters the semantic cache.



Notice that non-cacheable requests still call the LLM normally, but neither read from nor write to the semantic cache.

# **3. Advanced: Use an LLM for cache eligibility**

Rule-based filtering works well for simple applications, but sometimes the intent isn't obvious.

You could use a small, inexpensive model to classify whether a query is cacheable.

Example classification prompt:

```plaintext
Determine whether the following query can be safely
cached for future semantically similar queries.

CACHEABLE:
- General knowledge
- Programming concepts
- Static documentation

NOT CACHEABLE:
- Real-time information
- Personal account information
- Financial transactions
- Time-sensitive information

Return only:
CACHEABLE or NOT_CACHEABLE

Query: {query}
```

However, this introduces another LLM call. For cost optimization, I'd prefer deterministic rules for known cases and an intent classifier only when necessary.

# **4. One more important consideration: Context filtering**

Suppose your application has two different system prompts:

```plaintext
ChatClient A:
You are a Java programming expert.

ChatClient B:
You are a financial advisor.
```

Both receive:

```plaintext
Explain transactions.
```

The answers could be completely different.

Therefore, your cache scope should consider more than just the tenant ID.

For example:

```java
@Bean
public SemanticCacheScopeResolver semanticCacheScopeResolver() {

    return request -> {
        String tenantId =
            (String) request.context().get("tenantId");

        String promptVersion = "java-expert-v1";

        if (tenantId == null || tenantId.isBlank()) {
            return null;
        }

        return tenantId + "|" + promptVersion;
    };
}
```

Use different prompt versions or scopes for different application personas.

Spring AI's scope is the boundary for sharing cached responses, so this is particularly important when your application has multiple agents.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+1



# **5. My recommended production architecture**

For your Spring AI application, I'd combine these three mechanisms:

| Mechanism                  | Responsibility                                          |
| -------------------------- | ------------------------------------------------------- |
| Eligibility Service        | Decide whether a query should be cached                 |
| SemanticCacheScopeResolver | Decide which requests can share cached responses        |
| Similarity Threshold       | Decide whether a previous query is sufficiently similar |

The complete flow:

```plaintext
             User Query
                  |
                  v
        Cache Eligibility Check
                  |
           +------+------+
           |             |
       Cacheable      Not Cacheable
           |             |
           v             v
      SemanticCache    Direct LLM
           |
           v
      Scope Filtering
           |
           v
      Similarity Search
           |
       +---+---+
       |       |
     HIT     MISS
       |       |
       v       v
     Return   LLM
     Cached    |
     Answer    v
             Store
             Response
```

**My recommendation:** Keep cache eligibility separate from `SemanticCacheAdvisor`. This makes your architecture easier to test, maintain and extend.

One additional safeguard: never cache a response if it contains user-specific information merely because the query itself appears generic. Cache eligibility must consider the response context too, or enforce strict isolation through the cache scope.

For reference: [Spring AI Semantic Caching documentation](https://docs.spring.io/spring-ai/reference/rag/semantic-cache.html?utm_source=chatgpt.com).
