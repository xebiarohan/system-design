# **Conversation Recall in Spring AI 2.1 – Session Memory**

Let's focus specifically on **Conversation Recall as implemented in Spring AI 2.1 Session Memory**, rather than the general concept of conversational memory.

There is an important distinction: Spring AI 2.1 provides a built-in mechanism for searching historical messages in a session, including messages that have already been removed from the active conversation context through compaction.

This is particularly useful in long-running conversations and AI agents.

## **1. What is Conversation Recall?**

In Spring AI 2.1, Conversation Recall allows you to search the complete session history and retrieve messages that are no longer part of the model's active context.

Remember these two concepts:

- **Active View:** The messages currently included in the LLM prompt.
- **Session Log:** The complete, persistent history of the conversation.

When compaction happens, older messages are removed from the Active View, but they are not deleted from the Session Log.

Conversation Recall searches this historical log.

### **Example**

Suppose a user has the following conversation:

| Turn | User message                  | Assistant response            |
| ---- | ----------------------------- | ----------------------------- |
| 1    | My order number is A-1042.    | Got it.                       |
| 2    | What is Spring AI?            | Explanation of Spring AI      |
| 3    | Explain Spring Boot Advisors. | Explanation of Advisors       |
| 4    | Explain Session Memory.       | Explanation of Session Memory |
| 5    | What was my order number?     | Not answered yet              |

Now suppose compaction has reduced the Active View to the last two turns.

The Active View contains:

```
Turn 4:
User: Explain Session Memory.
Assistant: Explanation of Session Memory.

Turn 5:
User: What was my order number?
```

The original order number A-1042 is no longer available in the Active View.

However, it still exists in the Session Log.

When Conversation Recall is used, Spring AI searches the historical messages and can retrieve:

```
User: My order number is A-1042.
```

The LLM can then answer:

```
Your order number is A-1042.
```

**The important point:** Compaction removes older messages from the active context, whereas Conversation Recall allows those messages to be found again without restoring the entire conversation history.

## **2. How Conversation Recall Works in Spring AI 2.1**

Spring AI provides two important components:

| Component                       | Responsibility                                                           |
| ------------------------------- | ------------------------------------------------------------------------ |
| `SessionService.searchEvents()` | Allows your Java application to search historical session messages       |
| `SessionRecallTools`            | Exposes historical conversation search as a tool that the LLM can invoke |

There are two ways to implement Conversation Recall:

1. Programmatically search the session using Java.
2. Allow the LLM to search historical messages using the `conversation_search` tool.

Let's understand both.

## **3. Approach 1: Programmatic Recall Using Java**

Spring AI provides:

```
sessionService.searchEvents(sessionId, EventQuery.keyword("invoice"));
```

This searches the messages in the specified session.

Let's implement an example.

### **Example: Search for an old order number**

```
@Service
public class ConversationRecallService {

    private final SessionService sessionService;

    public ConversationRecallService(SessionService sessionService) {
        this.sessionService = sessionService;
    }

    public List<SessionEvent> recall(
            String sessionId,
            String keyword) {

        EventQuery query = EventQuery.keyword(keyword);

        return sessionService.searchEvents(sessionId, query);
    }
}
```

Now call the service:

```
List<SessionEvent> events =
        conversationRecallService.recall(
                sessionId,
                "order number"
        );
```

Suppose the historical conversation contains:

```
User: Remember this for later:
      My order number is A-1042.

Assistant: Got it. Your order number is A-1042.
```

The search can return matching message events.

You can then inspect the returned events and use their message content in your application.

### **Searching with multiple keywords**

Spring AI also provides `EventQuery.builder()` for more advanced searches.

```
EventQuery query = EventQuery.builder()
        .keywords("invoice", "refund")
        .matchMode(EventQuery.MatchMode.ALL)
        .since(Instant.now().minus(7, ChronoUnit.DAYS))
        .page(0)
        .pageSize(20)
        .build();

List<SessionEvent> results =
        sessionService.searchEvents(sessionId, query);
```

Let's understand the parameters:

| Parameter        | Explanation                                      |
| ---------------- | ------------------------------------------------ |
| `keywords()`     | Keywords to search                               |
| `matchMode(ANY)` | Matches messages containing at least one keyword |
| `matchMode(ALL)` | Matches messages containing all keywords         |
| `since()`        | Searches messages after a particular timestamp   |
| `page()`         | Page number, starting from 0                     |
| `pageSize()`     | Number of results per page                       |

**Important:** This is keyword-based search, not vector similarity search. For example, searching for `invoice` does not automatically find a message containing only `bill` based on semantic similarity.

Spring AI searches the message text and returns matching events oldest first.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs



## **4. Approach 2: Let the LLM Perform Conversation Recall**

This is particularly interesting for AI agents.

Instead of your Java application explicitly searching historical messages, you can provide the LLM with a tool called:

`conversation_search`

Spring AI provides this functionality through:

```
SessionRecallTools
```

The LLM can decide when it needs historical information and invoke this tool.

### **How does it work?**

Suppose the user asks:

```
What was my order number?
```

The LLM currently sees only the last two conversation turns.

It does not know the order number.

However, it has access to the `conversation_search` tool.

The LLM can decide to invoke:

```
conversation_search("order number")
```

Spring AI searches the complete session history and returns the matching messages.

The LLM then uses the retrieved result to generate its response.

### **Java implementation**

This is the most important example for your Spring AI 2.1 learning.

**Step 1: Configure ChatClient**

```
@Configuration
public class ChatConfig {

    @Bean
    ChatClient chatClient(
            ChatModel chatModel,
            SessionService sessionService) {

        return ChatClient.builder(chatModel)
                .defaultAdvisors(
                        SessionAdvisors.builder(sessionService)
                                .sessionIdInToolContext(true)
                                .build()
                )
                .defaultTools(
                        SessionRecallTools.builder(sessionService)
                                .build()
                )
                .build();
    }
}
```

Here we configure two things:

**1. SessionAdvisors**

```
SessionAdvisors.builder(sessionService)
```

This enables session-based conversation memory.

The additional configuration:

```
.sessionIdInToolContext(true)
```

makes the current session ID available to tools through their `ToolContext`.

**2. SessionRecallTools**

```
SessionRecallTools.builder(sessionService).build()
```

This registers the `conversation_search` tool.

The LLM can now use this tool to search historical messages.

**Step 2: Send a user request**

```
@Service
public class ConversationService {

    private final ChatClient chatClient;

    public ConversationService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public String chat(String sessionId, String message) {

        return chatClient.prompt()
                .user(message)
                .advisors(SessionAdvisors.session(sessionId))
                .call()
                .content();
    }
}
```

Notice that we don't explicitly call the recall service here.

The LLM decides whether it needs historical information.

### **Example execution**

Assume the session contains:

```
Turn 1:

User:
Remember this for later: My order number is A-1042.

Assistant:
Got it. Your order number is A-1042.
```

After several more turns, compaction removes Turn 1 from the Active View.

The user now asks:

```
What was my order number?
```

The execution can look like this:

**1. LLM receives the current question and active conversation context.**

```
User: What was my order number?
```

**2. LLM decides it needs historical information.**

It invokes the `conversation_search` tool with a keyword query such as:

```
order number
```

**3. Spring AI executes the tool.**

It searches the complete session log, including messages outside the Active View.

**4. Tool returns the matching historical message.**

```
Remember this for later:
My order number is A-1042.
```

**5. LLM generates the final response.**

```
Your order number is A-1042.
```

This is the built-in Conversation Recall mechanism in Spring AI 2.1.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+1



## **5. Important Details About Spring AI Conversation Recall**

There are some implementation details you should remember.

### **A. Recall searches the complete session log**

It does not restrict its search to the Active View.

This is what makes it useful after compaction.

### **B. Recall is limited to one session**

If you search session `S1`, Spring AI will not automatically search session `S2`.

If you want to search across multiple sessions belonging to a user, you must first identify those sessions using metadata and search them individually.

### **C. Recall uses keyword search**

It is not semantic or vector-based retrieval.

For example:

| Search query | Historical message       | Expected result                 |
| ------------ | ------------------------ | ------------------------------- |
| invoice      | My invoice number is 101 | Match                           |
| refund       | I requested a refund     | Match                           |
| invoice      | My bill number is 101    | No match based on meaning alone |

### **D. Tool results are not searched**

This is an important limitation.

The recall mechanism searches message text. It does not search arbitrary tool-result payloads stored outside the message text.

### **E. Recall does not modify the session log**

It only reads historical messages.

It does not restore old messages into the persistent session or reverse compaction.

### **F. The session ID must be provided to the recall tool**

In the example, we used:

```
.sessionIdInToolContext(true)
```

This automatically puts the session ID into the tool context.

Alternatively, you can provide it explicitly:

```
.toolContext(
    Map.of(
        SessionRecallTools.SESSION_ID_CONTEXT_KEY,
        sessionId
    )
)
```

In that case, you can omit `sessionIdInToolContext(true)`.

One security consideration: enabling `sessionIdInToolContext(true)` exposes the session ID to every tool receiving that tool context, including MCP tools. Use it with that implication in mind.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs



## **6. Conversation Recall vs Compaction vs Summarization**

These three concepts work together but have different responsibilities.

| Feature             | Responsibility                                          |
| ------------------- | ------------------------------------------------------- |
| Compaction          | Removes older turns from the Active View                |
| Summarization       | Condenses removed historical information into a summary |
| Conversation Recall | Searches historical messages when information is needed |

An important distinction:

- Without summarization, recall can retrieve older messages from the session log.
- With summarization, the model can use the summary for general historical context.
- Recall can still search the original messages even when summarization is enabled.

Spring AI retains the original events in the log even after summarization.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://spring.io\&sz=32)

Home



## **7. Final Summary**

| Question                                      | Answer                                |
| --------------------------------------------- | ------------------------------------- |
| What is Conversation Recall?                  | Searching historical session messages |
| Which class provides programmatic search?     | `SessionService`                      |
| Which method performs the search?             | `searchEvents()`                      |
| Which class exposes recall to the LLM?        | `SessionRecallTools`                  |
| What is the tool name?                        | `conversation_search`                 |
| Does it search compacted messages?            | Yes                                   |
| Does it use vector similarity?                | No                                    |
| Does it search across sessions automatically? | No                                    |
| Does it modify the original session history?  | No                                    |

**Interview takeaway:**

Conversation Recall in Spring AI 2.1 allows an application or an LLM to retrieve historical messages from the complete session log, including messages removed from the Active View by compaction. It provides programmatic keyword search through `SessionService.searchEvents()` and model-driven retrieval through `SessionRecallTools`, which exposes the `conversation_search` tool.

**My recommendation:** For your Spring AI 2.1 roadmap, remember this distinction particularly well: `SessionRecallTools` allows the LLM to decide *when* it needs historical information, while `SessionService.searchEvents()` allows your Java application to decide *when* to retrieve it.

Official reference: [Spring AI 2.1 – Recall documentation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/recall.html?utm_source=chatgpt.com).
