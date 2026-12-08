# **Session Event Storage in Spring AI 2.1**

This is a fundamental part of understanding Session Memory. Let's look at it from the implementation perspective: **where events are stored, how they are associated with a session, and how Spring AI retrieves the correct conversation history.**

The most important thing to understand is:

**Spring AI Session Memory uses an append-only event log, managed through&#x20;**`SessionRepository`**. Every event contains a&#x20;**`sessionId`**&#x20;that identifies the session to which it belongs.**

Unlike the older `ChatMemory` implementation, Session Memory does not simply maintain a list of messages against a conversation ID. It maintains sessions and their associated events separately.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+2



## **1. Where are the session events stored?**

Spring AI 2.1 provides two main repository implementations:

| Repository                  | Storage                  | Intended usage     |
| --------------------------- | ------------------------ | ------------------ |
| `InMemorySessionRepository` | Application memory (RAM) | Testing and demos  |
| `JdbcSessionRepository`     | Relational database      | Persistent storage |

The important component is:

```
SessionRepository
```

It is the storage abstraction responsible for storing sessions and their event logs.

`SessionService` uses this repository to create sessions, append events, retrieve history and perform compaction.

### **Option A: InMemorySessionRepository**

```
SessionService sessionService =
        DefaultSessionService.builder()
                .sessionRepository(
                    InMemorySessionRepository.builder().build()
                )
                .build();
```

In this implementation:

- Sessions are stored in application memory.
- Events are stored in application memory.
- Restarting the application loses the session data.
- Data is not shared between application instances.

This is useful when experimenting with Session Memory locally.

### **Option B: JdbcSessionRepository**

For a production application, you can use JDBC-based storage.

Spring AI provides:

```
JdbcSessionRepository
```

It supports databases such as:

- PostgreSQL
- MySQL
- MariaDB
- Microsoft SQL Server
- H2
- HSQLDB

For example, since you are already experimenting with PostgreSQL and pgvector, you could use PostgreSQL for session persistence as well.

The JDBC repository persists session information and events in relational database tables.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+1



## **2. How does Spring AI distinguish which event belongs to which session?**

This is the most important part of your question.

Spring AI uses a unique `sessionId` to associate events with their respective sessions.

Consider two users interacting with the same Spring Boot application.

| User   | Session ID    |
| ------ | ------------- |
| User A | `session-101` |
| User B | `session-202` |

Both users send messages.

**Session 101:**

```
User: My name is Rahul.
Assistant: Nice to meet you, Rahul.

User: I am learning Spring AI.
Assistant: Great! Let's learn it together.
```

**Session 202:**

```
User: My name is Amit.
Assistant: Nice to meet you, Amit.

User: I am learning Kafka.
Assistant: Great! Let's learn Kafka.
```

Spring AI stores the events with their corresponding session IDs.

Conceptually, the event records look like this:

| Event ID | Session ID  | Event type | Message                        |
| -------- | ----------- | ---------- | ------------------------------ |
| E1       | session-101 | MESSAGE    | My name is Rahul               |
| E2       | session-101 | MESSAGE    | Nice to meet you, Rahul        |
| E3       | session-101 | MESSAGE    | I am learning Spring AI        |
| E4       | session-101 | MESSAGE    | Great! Let's learn it together |
| E5       | session-202 | MESSAGE    | My name is Amit                |
| E6       | session-202 | MESSAGE    | Nice to meet you, Amit         |
| E7       | session-202 | MESSAGE    | I am learning Kafka            |
| E8       | session-202 | MESSAGE    | Great! Let's learn Kafka       |

Notice the `sessionId` column.

This is how Spring AI knows which session an event belongs to.

When the application requests:

```
sessionService.getEvents(
    "session-101",
    EventFilter.all()
);
```

It retrieves only events belonging to `session-101`.

Internally, the repository scopes the event lookup by session ID.

The `SessionEvent` itself contains a `sessionId` field, and the JDBC implementation also uses a foreign-key relationship between the event table and the session table.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+1



## **3. How is the session ID generated?**

Spring AI supports two approaches.

**Approach A: Application provides the session ID**

Your application can generate a UUID:

```
String sessionId = UUID.randomUUID().toString();
```

Then use that ID for subsequent requests belonging to the same conversation.

**Approach B: Spring AI generates the session ID**

You can create a session without specifying an ID:

```
Session session = sessionService.create(
    CreateSessionRequest.builder().build()
);

String sessionId = session.id();
```

Spring AI generates a random UUID when no ID is supplied.

You must retain this ID and provide it in subsequent requests.

There is also an important convenience in Spring AI 2.1: when using the Session Advisors, a session that does not yet exist is created on its first use, provided you supply its ID.

The ID is required on every call. Spring AI deliberately does not use a shared default session, because that could mix different users' conversations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+1



## **4. How does the application pass the session ID to Spring AI?**

Consider this code:

```
String answer = chatClient.prompt()
        .user("What is Spring AI?")
        .advisors(SessionAdvisors.session("session-101"))
        .call()
        .content();
```

The important line is:

```
.advisors(SessionAdvisors.session("session-101"))
```

This tells Spring AI which session should be used for this request.

The Session Advisors use that session to:

1. Retrieve the appropriate conversation context.
2. Add the active messages to the LLM request.
3. Execute the model interaction.
4. Store the resulting conversation events in the same session.

On the next request, if you pass the same session ID, Spring AI retrieves the history belonging to that session.

If you pass a different session ID, it uses a different conversation.

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+1

## **5. What does the database structure look like?**

If you use `JdbcSessionRepository`, Spring AI 2.1 creates three tables.

| Table              | Responsibility                          |
| ------------------ | --------------------------------------- |
| `AI_SESSION`       | Stores session information              |
| `AI_SESSION_INDEX` | Stores indexed session metadata         |
| `AI_SESSION_EVENT` | Stores all events belonging to sessions |

Let's understand each table.

### **A. AI_SESSION**

This table stores information about each session.

Important columns include:

| Column          | Description                            |
| --------------- | -------------------------------------- |
| `id`            | Unique session ID                      |
| `created_at`    | Session creation time                  |
| `expires_at`    | Session expiration time                |
| `metadata`      | Additional session information in JSON |
| `event_version` | Version of the session event log       |

Example:

| id          | created_at | expires_at |
| ----------- | ---------- | ---------- |
| session-101 | 2026-12-08 | 2027-02-06 |
| session-202 | 2026-12-08 | 2027-02-06 |

### **B. AI_SESSION_EVENT**

This is the most important table for conversation history.

It stores the actual events associated with each session.

Some important fields are:

| Column            | Description                                              |
| ----------------- | -------------------------------------------------------- |
| `id`              | Unique event ID                                          |
| `session_id`      | Session to which the event belongs                       |
| `seq`             | Database-assigned event ordering                         |
| `event_type`      | MESSAGE, COMPACTION, etc.                                |
| `message_type`    | UserMessage, AssistantMessage, ToolResponseMessage, etc. |
| `message_content` | Plain-text message content                               |
| `payload`         | JSON containing message parts or event payload           |
| `metadata`        | Additional event metadata                                |

For example:

| id | session_id  | event_type | message_content   |
| -- | ----------- | ---------- | ----------------- |
| E1 | session-101 | MESSAGE    | My name is Rahul  |
| E2 | session-101 | MESSAGE    | Nice to meet you  |
| E3 | session-101 | MESSAGE    | Explain Spring AI |
| E4 | session-202 | MESSAGE    | My name is Amit   |
| E5 | session-202 | MESSAGE    | Explain Kafka     |

The relationship is:

```
AI_SESSION
    |
    | id
    |
    +----------------------+
                           |
                           v
                  AI_SESSION_EVENT
                  ----------------
                  session_id
                  event_id
                  event_type
                  message_content
```

One session can have multiple events.

The `AI_SESSION_EVENT.session_id` references `AI_SESSION.id`.

### **C. AI_SESSION_INDEX**

This table stores indexed metadata attributes.

For example, you might associate sessions with authenticated users.

| session_id  | attr_name     | attr_value |
| ----------- | ------------- | ---------- |
| session-101 | principalName | user-A     |
| session-202 | principalName | user-B     |

This helps you find all sessions belonging to a particular user.

These three tables and their relationships are documented in Spring AI's JDBC Repository implementation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs



## **6. Complete Java Example Using PostgreSQL**

Let's put everything together.

Since you are already working with Spring AI and PostgreSQL, let's use JDBC-based session storage.

### **Step 1: Add dependency**

```
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
</dependency>
```

### **Step 2: Configure application.properties**

```
spring.datasource.url=jdbc:postgresql://localhost:5432/ai_db
spring.datasource.username=postgres
spring.datasource.password=password

spring.ai.session.repository.jdbc.initialize-schema=always
```

The JDBC auto-configuration creates the `JdbcSessionRepository` and `SessionService` beans when the required dependencies and DataSource are available.

For PostgreSQL, `initialize-schema=always` enables schema initialization.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+1



### **Step 3: Configure ChatClient**

```
@Configuration
public class ChatConfig {

    @Bean
    public ChatClient chatClient(
            ChatModel chatModel,
            SessionService sessionService) {

        return ChatClient.builder(chatModel)
                .defaultAdvisors(
                    SessionAdvisors.builder(sessionService)
                        .build()
                )
                .build();
    }
}
```

### **Step 4: Create a session and use it**

```
@Service
public class ConversationService {

    private final ChatClient chatClient;
    private final SessionService sessionService;

    public ConversationService(
            ChatClient chatClient,
            SessionService sessionService) {

        this.chatClient = chatClient;
        this.sessionService = sessionService;
    }

    public String createSession() {

        Session session = sessionService.create(
            CreateSessionRequest.builder()
                .build()
        );

        return session.id();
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

### **Step 5: Test with two sessions**

```
String session1 = conversationService.createSession();
String session2 = conversationService.createSession();

// Session 1
conversationService.chat(
    session1,
    "My name is Rahul"
);

conversationService.chat(
    session1,
    "I am learning Spring AI"
);

// Session 2
conversationService.chat(
    session2,
    "My name is Amit"
);

conversationService.chat(
    session2,
    "I am learning Kafka"
);

// Continue Session 1
String response = conversationService.chat(
    session1,
    "What is my name?"
);
```

Expected response:

```
Your name is Rahul.
```

Even though both conversations are handled by the same `ChatClient` bean, their histories remain isolated because they use different session IDs.

In a real application, you should persist the session ID against the authenticated user and conversation, and verify ownership before accepting it from a client. Do not use an unverified session ID as an authorization mechanism.

## **7. What happens when the application restarts?**

This depends on the repository implementation.

| Repository                | After application restart                  |
| ------------------------- | ------------------------------------------ |
| InMemorySessionRepository | All sessions and events are lost           |
| JdbcSessionRepository     | Sessions and events remain in the database |

This is one of the major reasons to use JDBC storage in production.

Another important benefit is that multiple Spring Boot instances can access the same session data through a shared database.

For example:

- Request 1 reaches application instance A.
- Request 2 reaches application instance B.
- Both requests use `session-101`.
- Both instances access the same PostgreSQL session repository.

The conversation can continue across instances because the session state is stored centrally, not inside an individual application instance.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+1



## **8. Important distinction: Session ID vs User ID**

This is worth remembering.

A user can have multiple conversations.

For example:

| User ID  | Session ID  | Conversation       |
| -------- | ----------- | ------------------ |
| user-101 | session-001 | Spring AI learning |
| user-101 | session-002 | Kafka learning     |
| user-101 | session-003 | System design      |
| user-202 | session-004 | React learning     |

Therefore:

- **User ID** identifies the person.
- **Session ID** identifies one continuous conversation.
- **Event ID** identifies an individual event.

Spring AI does not automatically treat the session ID as the authenticated user's identity. The relationship between the user and their sessions is maintained through session metadata, such as `SessionAttributes.PRINCIPAL_NAME`.

You can retrieve sessions belonging to a user using:

```
List<Session> sessions =
    sessionService.findByMetadata(
        SessionAttributes.PRINCIPAL_NAME,
        "user-101"
    );
```

This is useful when building applications where users can resume previous conversations.

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Docs+1

## **9. Final Summary**

| Question                                           | Answer                                    |
| -------------------------------------------------- | ----------------------------------------- |
| Where are events stored?                           | `SessionRepository`                       |
| Which repository is used for testing?              | `InMemorySessionRepository`               |
| Which repository is used for persistent storage?   | `JdbcSessionRepository`                   |
| Which database table stores events?                | `AI_SESSION_EVENT`                        |
| Which field identifies the session?                | `session_id`                              |
| Which field uniquely identifies an event?          | `id`                                      |
| How are events retrieved?                          | Using `SessionService` and the session ID |
| Can multiple users share the same ChatClient?      | Yes                                       |
| Can multiple application instances share sessions? | Yes, using shared persistent storage      |

### **Interview takeaway**

Spring AI 2.1 Session Memory uses an append-only event log managed by `SessionRepository`. Each `SessionEvent` contains a unique event ID and a session ID that associates it with a particular session. With `JdbcSessionRepository`, sessions and events are persisted in `AI_SESSION` and `AI_SESSION_EVENT`, respectively. The application supplies the session ID on every ChatClient request through `SessionAdvisors.session(sessionId)`, allowing Spring AI to retrieve and update the correct conversation independently of other sessions.

**Official documentation:**

- [Spring AI 2.1 – Session Memory](https://docs.spring.io/spring-ai/reference/api/session.html?utm_source=chatgpt.com)
- [Session Concepts](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/concepts.html?utm_source=chatgpt.com)
- [JDBC Repository](https://docs.spring.io/spring-ai/reference/api/session/jdbc.html?utm_source=chatgpt.com)
