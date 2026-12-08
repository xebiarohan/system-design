# **Spring AI 2.1 – Session Memory: Compaction Triggers and Strategies**

Let's revisit **Compaction Triggers and Compaction Strategies** in Spring AI 2.1, using Java examples, plain-text diagrams, tables, and practical scenarios.

The goal is to understand two questions:

1. **Trigger:** When should Spring AI decide that the conversation history needs compaction?
2. **Strategy:** Once compaction is needed, which parts of the conversation should remain in the active view?

These are two separate responsibilities.

## **1. First, understand why compaction is needed**

An LLM does not automatically remember previous conversations. Spring AI maintains conversation history and supplies the relevant history to the model with each request.

As a conversation grows, the history can become very large.

For example:

```
Turn 1: User asks about Java records
        Assistant explains Java records

Turn 2: User asks about sealed classes
        Assistant explains sealed classes

Turn 3: User asks about virtual threads
        Assistant explains virtual threads

Turn 4: User asks about structured concurrency
        Assistant explains structured concurrency

Turn 5: User asks about CompletableFuture
        Assistant explains CompletableFuture

...
```

After 50 turns, sending the entire conversation to the LLM every time can cause problems:

- Higher token consumption.
- Increased API cost.
- Longer response times.
- Less room for the current question and answer.
- Eventually, the model's context-window limit may be reached.

Spring AI Session API addresses this through **compaction**.

Compaction reduces the active conversation history while retaining useful context.

### **Important distinction**

Spring AI maintains an append-only session event log. Compaction does not delete old events. Instead, it creates a boundary that determines which events are visible in the active view.

```
Complete event log
        |
        v
Compaction boundary
        |
        v
Active conversation view
        |
        v
LLM receives relevant context
```

The complete event log remains available for historical inspection and recall.

## **2. Compaction Trigger – When should compaction happen?**

A trigger determines **when the active conversation history has become large enough to require compaction**.

Spring AI 2.1 provides three useful approaches:

1. `TurnCountTrigger`
2. `TokenCountTrigger`
3. `CompositeCompactionTrigger`

You can also implement a custom trigger.

### **2.1 TurnCountTrigger**

This trigger checks the number of conversation turns in the active view.

A turn generally consists of a user message and the corresponding assistant interaction, including any tool interactions.

**Example:**

Suppose we configure the trigger to compact when the conversation exceeds 20 turns.

```
CompactionTrigger trigger = new TurnCountTrigger(20);
```

Conceptually:

```
Turn 1
Turn 2
Turn 3
...
Turn 19
Turn 20
Turn 21
   |
   v
Trigger fires
```

Important: `TurnCountTrigger(20)` fires when there are **more than 20 turns**, not when there are exactly 20.

The trigger counts non-synthetic user messages as turn starts. Synthetic messages introduced by compaction summaries are not counted as ordinary user turns.

**When should you use it?**

- When your application has predictable conversation lengths.
- When you want a simple limit on how many turns remain in the active view.
- When token estimation is not your primary concern.

**Limitation:** Not all turns have the same size.

For example:

| Turn   | Approximate tokens |
| ------ | ------------------ |
| Turn 1 | 100                |
| Turn 2 | 500                |
| Turn 3 | 2,000              |
| Turn 4 | 300                |
| Turn 5 | 1,500              |

A 20-turn conversation could be small or extremely large, depending on the messages and tool outputs.

That is why token-based triggering is also useful.

### **2.2 TokenCountTrigger**

This trigger checks the estimated token count of the active view.

```
CompactionTrigger trigger =
        TokenCountTrigger.builder()
                .threshold(4000)
                .build();
```

Conceptually:

```
Active conversation history
        |
        v
Estimate token count
        |
        v
Is token count >= 4000?
        |
   +----+----+
   |         |
  Yes        No
   |         |
   v         v
Compact    Continue
```

Unlike the turn-count trigger, this trigger considers the approximate size of the conversation.

For example:

| Turn      | Estimated tokens |
| --------- | ---------------- |
| Turn 1    | 500              |
| Turn 2    | 800              |
| Turn 3    | 600              |
| Turn 4    | 900              |
| Turn 5    | 700              |
| Turn 6    | 800              |
| **Total** | **4,300**        |

With a threshold of 4,000, the trigger fires.

Spring AI uses a token-count estimator to estimate the context size. You can also supply a custom estimator if required.

```
CompactionTrigger trigger =
        TokenCountTrigger.builder()
                .threshold(4000)
                .build();
```

**When should you use it?**

- When conversations have highly variable message sizes.
- When users can submit long documents or large prompts.
- When tool responses can contain substantial amounts of data.
- When you want to control the approximate size of the model context.

This is generally more useful than turn counting when your main concern is the model's context window.

### **2.3 CompositeCompactionTrigger**

What if you want to compact based on either the number of turns or the number of tokens?

For example:

- Compact when the conversation exceeds 20 turns.
- OR compact when the estimated token count reaches 8,000.

You can combine triggers using `CompositeCompactionTrigger.anyOf()`.

```
CompactionTrigger trigger =
        CompositeCompactionTrigger.anyOf(
                new TurnCountTrigger(20),
                TokenCountTrigger.builder()
                        .threshold(8000)
                        .build()
        );
```

The logic is:

```
                 Active conversation
                         |
                +--------+--------+
                |                 |
                v                 v
         Turn count > 20?   Tokens >= 8000?
                |                 |
                +--------+--------+
                         |
                    OR condition
                         |
                +--------+--------+
                |                 |
               Yes                No
                |                 |
                v                 v
             Compact          Continue
```

**When should you use it?**

This is a good approach for production applications because it protects against both:

- Very long conversations with short messages.
- Short conversations containing very large messages.

### **2.4 Custom CompactionTrigger**

You can implement your own trigger when the built-in conditions are insufficient.

For example, suppose you want compaction to happen based on a custom application-specific condition.

`CompactionTrigger` is a functional interface, so you can provide your own implementation.

```
CompactionTrigger customTrigger = request -> {
    return request.turnCount() > 30;
};
```

The exact custom logic depends on the information available through `CompactionRequest`.

You could use custom logic for application-specific policies, such as deciding when a particular workflow phase has completed.

## **3. Compaction Strategy – What should remain in the active view?**

Now that we understand when compaction happens, let's look at the second part.

A strategy decides **which events should be covered by the compaction boundary and which events should remain in the active view**.

In Spring AI 2.1.0, the built-in strategy is:

`WindowCompactionStrategy`

It supports three window configurations:

1. `lastEvents()`
2. `lastTurns()`
3. `tokenBudget()`

These are configurations of the same strategy, not three separate strategy classes.

### **3.1&#x20;**`lastEvents()`**&#x20;– Keep the latest N events**

This configuration keeps the latest specified number of events in the active view.

```
CompactionStrategy strategy =
        WindowCompactionStrategy.builder()
                .lastEvents(20)
                .build();
```

Suppose the active view contains 30 events:

```
E1 E2 E3 E4 E5 E6 E7 E8 E9 E10
E11 E12 E13 E14 E15 E16 E17 E18 E19 E20
E21 E22 E23 E24 E25 E26 E27 E28 E29 E30
```

With `lastEvents(20)`, the intention is to retain the latest 20 events.

Conceptually:

```
Events to be covered:
E1 E2 E3 E4 E5 E6 E7 E8 E9 E10

Events to be retained:
E11 E12 E13 E14 E15 E16 E17 E18 E19 E20
E21 E22 E23 E24 E25 E26 E27 E28 E29 E30
```

**Important detail: Spring AI preserves complete turns.**

It will not split a turn just to meet the exact event count. The boundary is adjusted to a turn boundary.

Therefore, the final active view may contain more than 20 events.

**When should you use it?**

- When you want a straightforward event-based window.
- When event sizes and turn structures are relatively predictable.
- When you don't need a strict token budget.

### **3.2&#x20;**`lastTurns()`**&#x20;– Keep the latest N complete turns**

This configuration keeps the latest specified number of complete conversation turns.

```
CompactionStrategy strategy =
        WindowCompactionStrategy.builder()
                .lastTurns(10)
                .build();
```

Consider this conversation:

```
Turn 1:
    User: Explain Java records.
    Assistant: Explanation of records.

Turn 2:
    User: Explain sealed classes.
    Assistant: Explanation of sealed classes.

Turn 3:
    User: Explain virtual threads.
    Assistant: Explanation of virtual threads.

Turn 4:
    User: Explain structured concurrency.
    Assistant: Explanation of structured concurrency.

Turn 5:
    User: Explain CompletableFuture.
    Assistant: Explanation of CompletableFuture.
```

Suppose the active view contains 25 turns.

With `lastTurns(10)`, the strategy retains the latest 10 complete turns.

```
Before compaction:

Turn 1  \
Turn 2   |
Turn 3   |
Turn 4   |
Turn 5   |  Covered by compaction
Turn 6   |
Turn 7   |
Turn 8   |
Turn 9   |
Turn 10 /
---------------- Compaction boundary ----------------
Turn 11
Turn 12
Turn 13
Turn 14
Turn 15
Turn 16
Turn 17
Turn 18
Turn 19
Turn 20
Turn 21
Turn 22
Turn 23
Turn 24
Turn 25
```

After compaction:

```
Active view:

Turn 16
Turn 17
Turn 18
Turn 19
Turn 20
Turn 21
Turn 22
Turn 23
Turn 24
Turn 25
```

The important point is that a turn is treated as a logical unit.

For example, consider a turn involving tool calling:

```
User message
    |
    v
Assistant tool-call request
    |
    v
Tool execution
    |
    v
Tool response
    |
    v
Assistant final response
```

Spring AI should preserve the complete turn rather than retaining only the assistant's final response or only the tool result.

**When should you use it?**

This is a good choice for conversational applications where complete user-assistant interactions matter more than the raw number of events.

For example:

- Customer support chatbots.
- Technical assistants.
- Multi-step question-and-answer applications.
- Assistants that frequently invoke tools.

### **3.3&#x20;**`tokenBudget()`**&#x20;– Keep the latest turns within a token budget**

This configuration keeps the newest contiguous sequence of complete turns that fits within a specified token budget.

```
CompactionStrategy strategy =
        WindowCompactionStrategy.builder()
                .tokenBudget(3000)
                .build();
```

This is particularly useful when you want to control how much conversation history is retained for the LLM.

Let's understand it with an example.

Suppose the conversation contains the following turns:

| Turn   | Estimated tokens |
| ------ | ---------------- |
| Turn 1 | 500              |
| Turn 2 | 700              |
| Turn 3 | 400              |
| Turn 4 | 1,000            |
| Turn 5 | 600              |
| Turn 6 | 900              |
| Turn 7 | 500              |

Our configured budget is 3,000 tokens.

The strategy starts from the newest turn and works backwards, retaining a contiguous sequence of complete turns that fits the budget.

```
Turn 7 = 500
Turn 6 = 900
Turn 5 = 600
Turn 4 = 1000
----------------
Total   = 3000
```

Therefore:

```
Covered by compaction:

Turn 1
Turn 2
Turn 3

Retained in active view:

Turn 4 = 1000 tokens
Turn 5 =  600 tokens
Turn 6 =  900 tokens
Turn 7 =  500 tokens
------------------------
Total  = 3000 tokens
```

**Important details:**

- The strategy retains the newest contiguous suffix of complete turns.
- It does not split a turn to fit the budget.
- The newest turn is always retained, even if that turn alone exceeds the configured budget.
- The latest stored system message and relevant preamble events are pinned and handled separately. Their token usage is accounted for before selecting the retained window.

Consequently, the final active view can exceed the configured token budget.

**When should you use it?**

- When the LLM has a limited context window.
- When you want predictable control over the approximate size of conversation history.
- When conversations contain large tool responses or user messages.
- When token consumption and API costs matter.

### **3.4 Comparing the three configurations**

| Configuration       | What it retains                                | Main consideration |
| ------------------- | ---------------------------------------------- | ------------------ |
| `lastEvents(20)`    | Latest 20 events, adjusted to turn boundaries  | Event-based window |
| `lastTurns(10)`     | Latest 10 complete turns                       | Turn-based window  |
| `tokenBudget(3000)` | Latest complete turns fitting the token budget | Token-based window |

My general recommendation:

- Use `lastTurns()` when conversation structure is important.
- Use `tokenBudget()` when controlling model context size is important.
- Use `lastEvents()` when you want a simple event-based window.

## **4. Trigger threshold vs strategy budget**

This is one of the most important distinctions in Spring AI compaction.

A trigger and a strategy solve different problems.

**Trigger = When should compaction happen?**

**Strategy = What should be retained after compaction?**

For example:

```
CompactionTrigger trigger =
        TokenCountTrigger.builder()
                .threshold(8000)
                .build();

CompactionStrategy strategy =
        WindowCompactionStrategy.builder()
                .tokenBudget(4000)
                .build();
```

The flow is:

```
Active view grows
       |
       v
Estimated tokens reach 8000
       |
       v
Trigger fires
       |
       v
WindowCompactionStrategy executes
       |
       v
Retain latest complete turns
within approximately 4000 tokens
       |
       v
New active view
```

Notice the difference:

| Setting             | Purpose                                   |
| ------------------- | ----------------------------------------- |
| `threshold(8000)`   | Decides when compaction should happen     |
| `tokenBudget(4000)` | Decides how much recent history to retain |

There is no requirement for these values to be identical.

For example, you might compact at 8,000 tokens and retain approximately 4,000 tokens. This gives the conversation room to grow again before the next compaction.

## **5. What happens to older conversation history?**

You might be wondering:

"If we cover older turns, won't the LLM forget everything discussed earlier?"

Yes, the LLM will no longer receive those original events in its active context. However, Spring AI provides an optional summarization mechanism.

This is where `ChatModelSummarizer` comes in.

### **5.1 Without a summarizer**

Suppose we have:

```
Turn 1: User asks about Java records
Turn 2: User asks about sealed classes
Turn 3: User asks about virtual threads
Turn 4: User asks about structured concurrency
Turn 5: User asks about CompletableFuture
```

If the strategy retains only the latest two turns:

```
Covered:
Turn 1
Turn 2
Turn 3

Retained:
Turn 4
Turn 5
```

The original first three turns are not part of the active view.

The model receives only the retained context, along with any pinned context.

### **5.2 With a summarizer**

Instead of simply covering older turns, you can configure a summarizer.

```
CompactionStrategy strategy =
        WindowCompactionStrategy.builder()
                .lastTurns(10)
                .summarizer(
                        ChatModelSummarizer.builder(chatModel)
                                .overlapSize(2)
                                .build()
                )
                .build();
```

The summarizer uses a ChatModel to summarize the covered conversation history.

For example, the original conversation might be:

```
Turn 1:
User: Explain Java records.
Assistant: Records are immutable data carriers...

Turn 2:
User: Explain sealed classes.
Assistant: Sealed classes restrict inheritance...

Turn 3:
User: Explain virtual threads.
Assistant: Virtual threads are lightweight threads...
```

The summarizer might produce:

```
Summary:
The user has been learning advanced Java concepts.

Topics already discussed:
1. Java records and their purpose.
2. Sealed classes and restricted inheritance.
3. Virtual threads and lightweight concurrency.

The user prefers practical Java examples.
```

The active view can then contain:

```
Summary of older conversation
          |
          v
Recent conversation turns
          |
          v
Current user question
```

The LLM can use the summary to maintain continuity without receiving every original message.

**Important:** The original events are not deleted. The summary is added to the active view through the compaction mechanism.

### **5.3 What does&#x20;**`overlapSize(2)`**&#x20;mean?**

You might have noticed this configuration:

```
ChatModelSummarizer.builder(chatModel)
        .overlapSize(2)
        .build()
```

The overlap provides the summarizer with the first two preserved events as additional continuity context.

Why is that useful?

Imagine the covered conversation ends with:

```
User: I want to compare these two approaches.
Assistant: Sure, let's compare them.
```

And the preserved conversation begins with:

```
User: Which one would you recommend?
```

The summarizer may need some surrounding context to understand what "these two approaches" refers to.

Overlap helps preserve that continuity.

It does not mean that the strategy retains two additional turns in the active view.

### **5.4 Does summarization delete the original events?**

No.

This is a fundamental feature of the Session API.

```
Complete Session Event Log
------------------------------------------------
User 1
Assistant 1
User 2
Assistant 2
User 3
Assistant 3
COMPACTION BOUNDARY
Summary
User 4
Assistant 4
User 5
Assistant 5
------------------------------------------------

Active View
------------------------------------------------
Summary
User 4
Assistant 4
User 5
Assistant 5
------------------------------------------------
```

The complete log remains available. The compaction boundary controls which events appear in the active view.

If the summarizer fails or produces a blank result, the compaction is declined and the active view remains unchanged. The original history is not lost.

## **6. Complete Java configuration**

Let's put everything together.

Suppose we are building a technical assistant using Spring AI 2.1.

Our requirements:

1. Compact when the conversation exceeds 20 turns.
2. Also compact when the estimated token count reaches 8,000.
3. Retain the latest 10 complete turns.
4. Summarize older conversation history.
5. Use two preserved events as summarization overlap.

Here is the configuration:

```
@Configuration
public class ChatConfiguration {

    @Bean
    public ChatClient chatClient(
            ChatModel chatModel,
            SessionService sessionService) {

        // 1. Configure compaction triggers
        CompactionTrigger trigger =
                CompositeCompactionTrigger.anyOf(
                        new TurnCountTrigger(20),

                        TokenCountTrigger.builder()
                                .threshold(8000)
                                .build()
                );

        // 2. Configure compaction strategy
        CompactionStrategy strategy =
                WindowCompactionStrategy.builder()
                        .lastTurns(10)
                        .summarizer(
                                ChatModelSummarizer.builder(chatModel)
                                        .overlapSize(2)
                                        .build()
                        )
                        .build();

        // 3. Configure Session API
        return ChatClient.builder(chatModel)
                .defaultAdvisors(
                        SessionAdvisors.builder(sessionService)
                                .compaction(trigger, strategy)
                                .build()
                )
                .build();
    }
}
```

You can then use the ChatClient with a session ID:

```
@Service
public class TechnicalAssistant {

    private final ChatClient chatClient;

    public TechnicalAssistant(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public String chat(String sessionId, String question) {

        return chatClient.prompt()
                .user(question)
                .advisors(SessionAdvisors.session(sessionId))
                .call()
                .content();
    }
}
```

### **6.1 What happens when the user sends a message?**

The high-level flow is:

```
User sends a question
        |
        v
ChatClient receives the request
        |
        v
SessionTurnAdvisor manages the turn
        |
        v
SessionMemoryAdvisor loads active session context
        |
        v
LLM processes the request
        |
        v
Assistant response and tool interactions
are recorded in the session
        |
        v
ChatClient call completes
        |
        v
Compaction trigger is evaluated
        |
        +--------------------------+
        |                          |
        v                          v
  Trigger fires              Trigger does not fire
        |                          |
        v                          v
Compaction strategy          Keep current active
is executed                  view unchanged
        |
        v
Older history is covered
        |
        v
Optional summary is created
        |
        v
New active view is available
for the next interaction
```

One important implementation detail: with `SessionTurnAdvisor`, compaction is evaluated after the ChatClient call returns. Therefore, the current request can temporarily push the active view beyond the configured trigger threshold. Compaction then prepares the context for subsequent requests.

## **7. How do you choose the right configuration?**

Here are some practical examples.

| Application                 | Suggested trigger         | Suggested strategy           |
| --------------------------- | ------------------------- | ---------------------------- |
| Simple chatbot              | `TurnCountTrigger(20)`    | `lastTurns(10)`              |
| Technical assistant         | `TokenCountTrigger(8000)` | `tokenBudget(4000)`          |
| Customer support chatbot    | Composite trigger         | `lastTurns(10)` + summarizer |
| Tool-heavy AI agent         | Composite trigger         | `lastTurns()` + summarizer   |
| Document analysis assistant | Token-based trigger       | `tokenBudget()` + summarizer |

These are starting configurations, not universal optimal values. You should tune them based on the model's context window, system prompt size, tool responses, and application requirements.

## **8. Important things to remember**

1. A trigger decides **when** compaction happens.
2. A strategy decides **what remains** in the active view.
3. `TurnCountTrigger` counts turns, not tokens.
4. `TokenCountTrigger` estimates the active view's token count.
5. `CompositeCompactionTrigger.anyOf()` combines triggers using OR logic.
6. `WindowCompactionStrategy` provides `lastEvents()`, `lastTurns()`, and `tokenBudget()`.
7. Spring AI preserves complete turns instead of splitting them to satisfy a window limit.
8. `ChatModelSummarizer` can summarize covered history.
9. Compaction does not delete the original session events.
10. The compaction boundary determines the active view.

For reference, these behaviors are documented in the [official Spring AI 2.1 Compaction documentation](https://docs.spring.io/spring-ai/reference/api/session-compaction.html?utm_source=chatgpt.com).

## **9. My recommendation for your Spring AI learning**

I would study these concepts in this order:

| Order | Topic               | Why it matters                                     |
| ----- | ------------------- | -------------------------------------------------- |
| 1     | Compaction triggers | Understand when history is compacted               |
| 2     | Window strategies   | Understand which events are retained               |
| 3     | ChatModelSummarizer | Understand how older context is preserved          |
| 4     | Compaction boundary | Understand how the active view is reconstructed    |
| 5     | Session event log   | Understand how the complete conversation is stored |

**The next particularly important topic is the compaction boundary.**

It is what connects the Session API's append-only event log with the smaller active conversation view that the LLM actually receives. Understanding it will make the event-sourcing architecture of Spring AI Session API much clearer.
