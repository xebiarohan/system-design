Reducing token usage in an LLM-based application is important because it directly impacts:

1. **Cost:** Fewer input and output tokens mean lower API expenses.
2. **Latency:** Smaller prompts generally result in faster responses.
3. **Context window:** More available context for relevant information.
4. **Scalability:** Lower resource consumption when handling thousands of requests.

However, the goal should not simply be to minimize tokens. It should be to **minimize unnecessary tokens while maintaining response quality and accuracy.**

Let's go through the techniques from an application architecture and implementation perspective.

# **1. Optimize system prompts**

System prompts are sent to the LLM with every request in many application designs.

A lengthy system prompt can significantly increase token consumption.

**Things to consider:**

- Keep system instructions concise.
- Remove redundant instructions.
- Avoid explaining the same requirement in multiple ways.
- Don't include examples unless they are necessary.
- Avoid unnecessary conversational instructions.

For example:

Inefficient prompt

```plaintext
You are an intelligent assistant.
You should always try your best to answer
the questions asked by the user.
You should provide accurate information.
You should make sure that your responses
are concise and easy to understand.
You should not provide unnecessary information.
```

Optimized prompt

```plaintext
Answer accurately and concisely.
Avoid irrelevant information.
```

The second prompt communicates essentially the same requirements with fewer tokens.

# **2. Limit conversation history**

This is one of the biggest opportunities for reducing token consumption in conversational applications.

Consider a conversation:

```plaintext
User: Explain microservices.
Assistant: [1000 tokens]

User: Explain service discovery.
Assistant: [800 tokens]

User: Explain API Gateway.
Assistant: [900 tokens]

User: Explain circuit breaker.
Assistant: [700 tokens]
```

When the user asks the fifth question, sending the entire conversation history might consume thousands of tokens.

**Possible solutions:**

### **A. Sliding window**

Maintain only the last N conversation turns.

For example:

```java
List<Message> recentMessages =
    conversationHistory.getLast(4);
```

Older messages are removed from the context.

Advantages:

- Simple implementation.
- Predictable token consumption.
- Easy to implement.

Disadvantage:

\- Important information from older conversations might be lost.

### **B. Conversation summarization**

Instead of retaining the entire conversation, summarize older messages.

Example:

Original conversation:

```plaintext
User: I am building an e-commerce application.
Assistant: ...

User: I am using Spring Boot.
Assistant: ...

User: PostgreSQL is my database.
Assistant: ...

User: I want to implement payment processing.
Assistant: ...
```

Summarized context:

```plaintext
User is building an e-commerce application
using Spring Boot and PostgreSQL.
Currently implementing payment processing.
```

You can retain:

- Recent conversation messages.
- A compact summary of older messages.

This significantly reduces context consumption.

### **C. Token-based conversation management**

Instead of retaining a fixed number of messages, maintain a token budget.

For example:

```plaintext
Maximum conversation context: 4000 tokens

System prompt:          500
Conversation summary:   500
Recent messages:       2000
Current user query:     500
Reserved output:        500
```

Remove or summarize older messages when the budget is exceeded.

This is generally more reliable than simply retaining the last five messages because individual messages can have very different token counts.

# **3. Optimize RAG (Retrieval Augmented Generation)**

If your application uses RAG, retrieved documents can consume a significant number of tokens.

Suppose a user asks:

```plaintext
Explain Spring Boot transactions.
```

Your vector database retrieves five documents, each containing 1,000 tokens.

You are potentially sending 5,000 tokens of retrieved context to the LLM.

Consider these optimizations.

### **A. Optimize chunk size**

Avoid unnecessarily large chunks.

For example:

| Chunk size   | Potential impact                                      |
| ------------ | ----------------------------------------------------- |
| 200 tokens   | Smaller context, potentially missing information      |
| 500 tokens   | Balanced context                                      |
| 1,000 tokens | More context, potentially more irrelevant information |

The ideal chunk size depends on your documents and retrieval strategy.

### **B. Reduce Top-K**

Suppose your vector search returns:

```java
SearchRequest.builder()
    .query(query)
    .topK(10)
    .build();
```

You retrieve ten documents.

Try reducing it:

```java
SearchRequest.builder()
    .query(query)
    .topK(4)
    .build();
```

Only retrieve the documents needed to answer the question.

Be careful: reducing Top-K too aggressively can reduce answer quality.

### **C. Use a reranker**

A reranker helps select the most relevant documents from the retrieved candidates.

Example:

```plaintext
User Query
    |
    v
Vector Search
    |
    v
Retrieve 10 documents
    |
    v
Reranker
    |
    v
Select top 3 documents
    |
    v
LLM
```

This prevents irrelevant documents from consuming context tokens.

### **D. Remove unnecessary metadata**

Don't send unnecessary document metadata to the LLM.

For example, instead of:

```json
{
  "documentId": "DOC-123",
  "fileName": "spring-transactions.pdf",
  "uploadedBy": "admin",
  "uploadDate": "2026-12-01",
  "pageNumber": 15,
  "content": "..."
}
```

Send only the information needed:

```plaintext
Source: spring-transactions.pdf
Content: ...
```

# **4. Control the maximum output tokens**

Input tokens aren't the only concern. LLM-generated responses also consume tokens.

Configure an appropriate maximum output token limit.

For example, with Spring AI:

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultOptions(
        OpenAiChatOptions.builder()
            .maxTokens(500)
            .temperature(0.2)
            .build()
    )
    .build();
```

The exact option name depends on your Spring AI version and model API.

Also instruct the LLM to avoid unnecessarily lengthy responses.

```plaintext
Answer in a maximum of 150 words.
Use bullet points where appropriate.
Avoid repeating information.
```

Remember that a maximum token setting is a ceiling, not a guarantee that the model will use that many tokens.

# **5. Use smaller models for simpler tasks**

Not every operation requires an expensive, powerful LLM.

Consider this architecture:

| Task                  | Model selection |
| --------------------- | --------------- |
| Intent classification | Small model     |
| Query rewriting       | Small model     |
| Simple summarization  | Small model     |
| Complex reasoning     | Powerful model  |
| Code generation       | Powerful model  |
| Complex RAG responses | Powerful model  |

Example architecture:

```plaintext
             User Request
                  |
                  v
           Intent Classifier
                  |
          +-------+-------+
          |               |
       Simple           Complex
          |               |
          v               v
      Small LLM        Large LLM
          |               |
          +-------+-------+
                  |
                  v
               Response
```

This is called model routing.

It can reduce costs substantially, particularly in applications where most requests are simple.

# **6. Avoid unnecessary LLM calls**

This is an important architectural consideration.

Suppose your application performs the following:

```plaintext
User Request
     |
     v
LLM - Identify Intent
     |
     v
LLM - Extract Parameters
     |
     v
LLM - Generate Response
     |
     v
LLM - Format Response
```

Four LLM calls might be unnecessary.

Consider combining operations:

```plaintext
User Request
     |
     v
LLM - Identify Intent,
      Extract Parameters,
      Generate Response
     |
     v
Response
```

Other optimizations:

- Use regular expressions for predictable input extraction.
- Use Java validation instead of asking the LLM to validate everything.
- Use deterministic business logic for calculations.
- Cache frequently requested responses.
- Avoid calling an LLM for operations that can be handled by normal application code.

**Remember:** LLMs should handle tasks requiring language understanding or reasoning, not replace ordinary application logic.

# **7. Implement semantic caching**

Caching can avoid repeated LLM calls.

Consider these requests:

```plaintext
Request 1: What is the circuit breaker pattern?

Request 2: Explain circuit breaker in system design.

Request 3: How does circuit breaker work?
```

These requests are semantically similar.

A traditional cache might not identify them as identical because their strings differ.

Semantic caching works differently:

1. Generate an embedding for the incoming query.
2. Search previously cached queries using vector similarity.
3. If a sufficiently similar query exists, return the cached response.
4. Otherwise, call the LLM and cache the response.

Architecture:

```plaintext
          User Query
              |
              v
       Generate Embedding
              |
              v
      Semantic Cache Search
              |
         +----+----+
         |         |
       Found     Not Found
         |         |
         v         v
     Cached       LLM
     Response      |
         |         v
         |       Cache
         |         |
         +----+----+
              |
              v
           Response
```

Important considerations:

- Use an appropriate similarity threshold.
- Consider cache expiration.
- Include relevant user/tenant context in cache keys.
- Don't reuse responses containing user-specific or sensitive information across users.
- Invalidate cached responses when underlying knowledge changes.

# **8. Optimize tool calling and MCP**

If you are building an agent-based application using MCP, tool definitions themselves consume tokens.

Suppose you register 30 tools with an LLM.

Each tool has:

- Tool name.
- Description.
- Input schema.
- Parameter descriptions.
- Other metadata.

All these definitions can contribute to prompt token consumption.

Consider these optimizations:

### **A. Register only relevant tools**

Instead of exposing all tools to the LLM:

```java
chatClient.prompt()
    .tools(allTools)
    .user(query)
    .call();
```

Expose only tools relevant to the current task.

For example:

```plaintext
User Query: Get employee details

Available tools:
- getEmployee
- getDepartment
```

There is no reason to expose unrelated payment or inventory tools.

### **B. Optimize tool descriptions**

Avoid verbose descriptions.

Inefficient:

```plaintext
This tool is responsible for retrieving employee
information from the employee database.
You should use this tool whenever the user
wants to retrieve information about an employee.
```

Optimized:

```plaintext
Retrieve employee details by employee ID.
```

### **C. Optimize tool schemas**

Use only necessary parameters.

Avoid deeply nested JSON schemas when simpler structures are sufficient.

# **9. Use structured output**

If your application expects JSON, don't ask the LLM to generate lengthy explanations alongside JSON.

For example:

Instead of:

```plaintext
Please explain your reasoning and then provide
the result in JSON format.
```

Use:

```plaintext
Return only valid JSON matching the requested schema.
```

Example:

```json
{
  "employeeId": 101,
  "employeeName": "John",
  "department": "IT"
}
```

This reduces unnecessary output tokens and makes parsing easier.

# **10. Use prompt caching**

Some LLM providers support prompt caching.

Consider an application that repeatedly sends:

```plaintext
System Prompt: 1000 tokens
Company Policies: 3000 tokens
User Query: 100 tokens
```

The first two sections remain unchanged across requests.

With supported prompt caching, the provider may reuse previously processed prompt prefixes rather than processing them as entirely new input each time.

Benefits:

- Reduced input processing cost where cached-token pricing applies.
- Lower latency.
- Particularly useful for large, repeated system prompts and static context.

Important: Prompt caching does not necessarily reduce the number of tokens logically present in the request. It reduces the cost of processing cached tokens.

# **11. Monitor token consumption**

You cannot optimize what you don't measure.

Track token usage for every LLM request.

Important metrics:

| Metric                  | Purpose                                |
| ----------------------- | -------------------------------------- |
| Input tokens            | Tokens sent to the LLM                 |
| Output tokens           | Tokens generated by the LLM            |
| Cached tokens           | Tokens served through provider caching |
| Tokens per request      | Overall consumption                    |
| Tokens per conversation | Conversation-level consumption         |
| Cost per request        | Financial impact                       |
| LLM calls per request   | Detect unnecessary calls               |
| Cache hit ratio         | Measure caching effectiveness          |

With Spring AI, you can inspect usage metadata from the response.

For example:

```java
ChatResponse response = chatClient.prompt()
    .user("Explain circuit breaker")
    .call()
    .chatResponse();

Usage usage = response.getMetadata().getUsage();

System.out.println(
    "Input tokens: " + usage.getPromptTokens()
);

System.out.println(
    "Output tokens: " + usage.getCompletionTokens()
);

System.out.println(
    "Total tokens: " + usage.getTotalTokens()
);
```

The exact API can vary between Spring AI releases and model providers.

You can also integrate token metrics with your application monitoring system.

# **12. Recommended optimization architecture**

Putting these techniques together, consider the following architecture for a production LLM application.

**User Request**

**Request Preprocessing**

Input validation · Query normalization · Token estimation

**Semantic Cache**

Check for an existing relevant response

**Cache Hit**

Return cached result

**Cache Miss**

Continue processing

**Context Optimization**

Conversation summarization · RAG filtering · Top-K · Relevant tools

**Model Router**

Select an appropriate model for the task

**LLM Execution**

Optimized prompt · Output token limit · Relevant tool definitions

**Response + Usage Tracking**

Record input/output tokens · Cost · Latency

# **13. Priority checklist**

If I were implementing token optimization in a Spring AI production application, I would prioritize these activities:

| Priority | Optimization                  | Expected benefit                      |
| -------- | ----------------------------- | ------------------------------------- |
| 1        | Optimize system prompts       | Lower input tokens                    |
| 2        | Limit conversation history    | Lower input tokens                    |
| 3        | Optimize RAG Top-K and chunks | Lower input tokens                    |
| 4        | Limit output tokens           | Lower output tokens                   |
| 5        | Avoid unnecessary LLM calls   | Lower overall cost                    |
| 6        | Semantic caching              | Fewer LLM calls                       |
| 7        | Model routing                 | Lower model cost                      |
| 8        | Optimize MCP tool definitions | Lower tool-definition overhead        |
| 9        | Prompt caching                | Lower repeated prompt processing cost |
| 10       | Token monitoring              | Identify optimization opportunities   |

## **My recommendation: Three concepts worth understanding deeply**

Since you're working with Spring AI, MCP, agents, RAG and session management, I'd particularly focus on these three areas:

1. **Context Engineering:** How to construct the smallest useful context for an LLM.
2. **Token Budget Management:** How to dynamically allocate tokens between system prompts, conversation history, retrieved documents and output.
3. **LLM Cost Optimization:** How to combine semantic caching, model routing and prompt caching.

These are important production-level LLM engineering skills.

One particularly interesting next step would be implementing a **Token Budget Manager in Spring AI** that dynamically decides how much conversation history, RAG context and other information can be included in each LLM request.
