# **Client Scopes in Modern MCP – Spring AI**

## **1. What are Client Scopes?**

Client Scopes define the lifecycle and reuse strategy of MCP client instances in Spring AI's Modern MCP architecture.
A client scope defines which MCP resources and capabilities are available to a particular client or group of clients, rather than exposing everything to every client.

In simple terms, they determine:

- When an MCP client instance is created.
- Whether an existing client instance can be reused.
- How client instances are shared between application requests.
- Whether you can implement your own client lifecycle management.

The central idea is:

**Client Scope controls the lifecycle of an MCP client, not directly the authorization of tools.**

### **Why do we need Client Scopes?**

In traditional MCP architecture:

- Spring AI creates an MCP client for each configured server connection.
- The client is generally shared across application requests.
- Each client represents an MCP protocol session.
- Multiple users can therefore share the same client and session.

Modern MCP introduces a different approach:

- There is no traditional MCP session.
- Every request is independent.
- Multiple client instances can use the same transport.
- You can control how many client instances are created and reused.

Client Scopes help manage this client lifecycle.

## **2. Types of Client Scopes**

Spring AI Modern MCP supports three client scopes:

| Client Scope  | Description                                                   |
| ------------- | ------------------------------------------------------------- |
| `PER_REQUEST` | Creates a new client for each request.                        |
| `SHARED`      | Creates one client and reuses it across requests.             |
| `CUSTOM`      | Allows you to implement your own client lifecycle management. |

### **2.1 PER_REQUEST**

`PER_REQUEST` is the default client scope.

A new MCP client instance is created whenever the tools are resolved for an incoming request.

**Example:**

Suppose three users access your application:

| User   | MCP Client |
| ------ | ---------- |
| User A | Client A   |
| User B | Client B   |
| User C | Client C   |

Each request gets its own client instance.

All these clients can still use the same underlying HTTP transport.

**Configuration:**

```
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            ticket-server:
              url: http://localhost:8080
              protocol: MODERN
              client-scope: PER_REQUEST
```

**When should you use PER_REQUEST?**

- When every request should have an independent client instance.
- When you want to avoid sharing client-level state.
- When different users make requests with different identities.
- When you don't need to retain a client's tool listing between requests.

**Important:** Creating a new client does not necessarily mean creating a new TCP connection or HTTP transport. Modern MCP clients can share the connection's transport.

### **2.2 SHARED**

With `SHARED`, Spring AI creates one client for a configured MCP connection and reuses it across application requests.

**Example:**

Suppose your application has three users:

| User   | MCP Client    |
| ------ | ------------- |
| User A | Shared Client |
| User B | Shared Client |
| User C | Shared Client |

All three users use the same MCP client instance.

**Configuration:**

```
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            ticket-server:
              url: http://localhost:8080
              protocol: MODERN
              client-scope: SHARED
```

**When should you use SHARED?**

Consider an internal application where all users access the MCP server using the application's service account.

For example:

- User A asks for ticket details.
- User B asks for ticket details.
- User C asks for ticket details.

All requests use the same MCP client.

This is useful when the server exposes the same tools and capabilities to every caller.

### **2.3 CUSTOM**

`CUSTOM` gives you control over MCP client creation and reuse.

You implement a custom Spring bean that decides which client instance should be returned.

This is particularly useful for multi-user and multi-tenant applications.

**Example:**

Suppose your application has three users:

| User    | MCP Client |
| ------- | ---------- |
| Alice   | Client A   |
| Bob     | Client B   |
| Charlie | Client C   |

If Alice sends five requests, you can reuse Client A for all five requests.

If Bob sends three requests, you reuse Client B.

This provides a per-user client lifecycle.

**Configuration:**

```
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            ticket-server:
              url: http://localhost:8080
              protocol: MODERN
              client-scope: CUSTOM
```

**Java implementation (synchronous client):**

```
@Configuration
public class McpClientScopeConfig {

    @Bean
    SyncModernMcpClientScope perUserClientScope() {

        Map<String, McpSyncClient> clients =
                new ConcurrentHashMap<>();

        return (connection, clientFactory) -> {

            String user = CurrentUser.name();

            String key = connection.name() + "/" + user;

            return clients.computeIfAbsent(
                    key,
                    k -> clientFactory.get()
            );
        };
    }
}
```

**Understanding the implementation:**

1. User Alice sends a request.
2. Spring AI resolves the tools for the MCP connection.
3. The custom scope receives the connection and client factory.
4. It creates a unique key: `tickets/Alice`.
5. If a client already exists for Alice, it reuses that client.
6. Otherwise, it creates a new client.
7. Alice's subsequent requests reuse the same client.

The important line is:

```
return clients.computeIfAbsent(
        key,
        k -> clientFactory.get()
);
```

`clientFactory.get()` creates a properly configured MCP client.

You should use this factory instead of manually constructing an `McpSyncClient`.

**Production considerations:**

The example uses an unbounded `ConcurrentHashMap`.

In a production application with thousands of users, consider:

- Using a bounded cache.
- Implementing idle expiration.
- Closing clients when they are evicted.
- Handling application shutdown.
- Avoiding memory leaks.
- Making sure user identities are correctly isolated.

## **3. Client Scope and Tool Listing Cache**

This is one of the most important concepts in Modern MCP.

Modern MCP supports tool-listing caching.

Suppose an MCP server exposes the following tools:

```
searchTicket()
createTicket()
updateTicket()
deleteTicket()
```

When Spring AI requests the available tools, the MCP server can return additional metadata:

- `ttlMs`: How long the tool listing can be cached.
- `cacheScope`: Whether the tool listing is public or private.

### **3.1 Types of Tool Listing Cache Scopes**

There are two possible cache scopes:

| Cache Scope | Description                                       |
| ----------- | ------------------------------------------------- |
| `PUBLIC`    | The same tool listing can be reused across users. |
| `PRIVATE`   | The tool listing belongs to a particular caller.  |

### **3.2 How Client Scope and Tool Listing Cache Work Together**

| Client Scope | PUBLIC Listing             | PRIVATE Listing             |
| ------------ | -------------------------- | --------------------------- |
| PER_REQUEST  | Cached for TTL             | Requested again per request |
| SHARED       | Cached for TTL             | Cached and shared           |
| CUSTOM       | Cached per retained client | Cached per retained client  |

An important distinction:

`PER_REQUEST` creates a new client for each request, but a public tool listing can still be cached across requests.

Also, caching only avoids repeating the `tools/list` request. Actual tool executions still go to the MCP server.

### **3.3 Multi-Tenant Example**

Imagine a ticket-management MCP server.

Your application has two tenants:

**Tenant A – Alice**

Available tools:

```
searchTicket()
createTicket()
updateTicket()
```

**Tenant B – Bob**

Available tools:

```
searchTicket()
viewReports()
```

The server exposes different tools depending on the authenticated user.

If you use `SHARED`, Alice's private tool listing could be reused for Bob.

This creates a potential security and isolation problem.

With `CUSTOM`, you can maintain separate clients and private tool listings for each user.

However, remember:

**Client separation alone does not provide authorization.**

The MCP server must still authenticate and authorize every tool execution.

## **4. Client Scope vs Authentication**

This distinction is especially important when integrating Spring Security or Keycloak.

Client Scope determines the client lifecycle.

Authentication determines the identity sent to the MCP server.

For Modern Streamable HTTP connections, Spring AI provides several customization mechanisms.

| Component                  | Responsibility                               |
| -------------------------- | -------------------------------------------- |
| `McpClientCustomizer`      | Customizes the MCP client.                   |
| `transportContextProvider` | Supplies caller-specific context.            |
| `McpHttpRequestCustomizer` | Converts context into HTTP request headers.  |
| MCP Server                 | Authenticates and authorizes tool execution. |

### **4.1 Transport Context Example**

Suppose Alice authenticates through Keycloak and accesses your Spring AI application.

You need to propagate her identity to the MCP server.

Example:

```
@Bean
McpClientCustomizer<McpClient.SyncBuilder>
callerCustomizer() {

    return (connectionName, builder) -> {

        McpTransportContext caller =
                McpTransportContext.create(
                    Map.of("user", CurrentUser.name())
                );

        builder.transportContextProvider(
                () -> caller
        );
    };
}
```

This example provides the current user identity through transport context.

### **4.2 Propagating the Access Token**

You can use `McpHttpRequestCustomizer` to add an authorization header to outgoing HTTP requests.

```
@Bean
McpHttpRequestCustomizer accessTokenCustomizer(
        TokenService tokens) {

    return McpHttpRequestCustomizer.fromSync(
        (request, headers, context) -> {

            String user = (String) context.get("user");

            headers.set(
                "Authorization",
                "Bearer " + tokens.accessToken(user)
            );
        }
    );
}
```

The MCP server can then validate the access token and determine whether the user is authorized to execute a particular tool.

**Important security considerations:**

- Never capture an expiring access token when creating a long-lived shared client.
- Retrieve the latest valid token for each HTTP request.
- Avoid sharing user-specific authentication context between users.
- Do not rely on client scope as an authorization mechanism.
- Validate permissions on the MCP server.

With `SHARED`, the client customizer runs at startup. It must not capture the first user's identity and reuse it for everyone.

## **5. When Should You Use Each Client Scope?**

| Scenario                                          | Recommended Scope                                         |
| ------------------------------------------------- | --------------------------------------------------------- |
| Internal application using one service account    | SHARED                                                    |
| Every request should have an independent client   | PER_REQUEST                                               |
| Multi-user application with private tool listings | CUSTOM                                                    |
| Multi-tenant application                          | CUSTOM with server-side authorization                     |
| Public tools shared across users                  | PER_REQUEST or SHARED, depending on identity requirements |

### **Practical recommendation**

For an application where multiple users have different permissions and access different MCP tools:

1. Use `CUSTOM` to manage client instances per user or tenant.
2. Use transport context to propagate caller identity.
3. Use HTTP request customization to propagate access tokens.
4. Use private tool-listing caching where appropriate.
5. Implement authorization on the MCP server.

## **6. Additional Feature: Tool Listing Change Notifications**

Modern MCP also supports listening for changes to the available tool list.

You can configure:

```
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            tickets:
              url: http://localhost:8080
              protocol: MODERN
              client-scope: CUSTOM
              listen: true
```

Setting:

```
listen: true
```

allows the client to receive server notifications when the tool listing changes.

Spring AI can then invalidate its retained tool listing instead of waiting for the TTL to expire.

This is useful when:

- Tools are dynamically registered.
- Tool availability changes frequently.
- Different tenants have different tools.
- You want clients to reflect tool changes without waiting for cache expiration.

## **7. Important Concepts to Remember**

| Concept                  | Meaning                                            |
| ------------------------ | -------------------------------------------------- |
| Client Scope             | Controls MCP client lifecycle and reuse.           |
| PER_REQUEST              | Creates a client per request.                      |
| SHARED                   | Reuses one client across requests.                 |
| CUSTOM                   | Allows custom client lifecycle management.         |
| TTL                      | Determines how long a tool listing remains cached. |
| PUBLIC                   | Allows tool-listing reuse across callers.          |
| PRIVATE                  | Keeps tool listings associated with their caller.  |
| Transport Context        | Carries caller-specific information.               |
| McpHttpRequestCustomizer | Customizes outgoing HTTP requests.                 |
| listen                   | Enables tool-listing change notifications.         |

## **8. Recommended Learning Path for Modern MCP**

To understand Modern MCP more deeply, study these concepts in the following order:

1. **Client Scope and Identity**
   - How clients are created and reused.
   - Difference between PER_REQUEST, SHARED, and CUSTOM.
2. **Tool Listing Cache**
   - `ttlMs`
   - `PUBLIC`
   - `PRIVATE`
   - Cache invalidation.
3. **Transport Context**
   - How caller identity reaches an MCP server.
   - How authentication information is propagated.
4. **Modern MCP Tool Filtering**
   - Controlling which tools are exposed to an AI client.
   - Filtering tools based on application requirements.
5. **Change Notifications**
   - How clients receive updates when tool listings change.
6. **Custom Client Scope**
   - Implementing per-user client management.
   - Implementing per-tenant client management.
   - Managing client lifecycle and cleanup.

## **9. Official Documentation**

- [Spring AI – Modern MCP Connections](https://docs.spring.io/spring-ai/reference/mcp/client/modern.html?utm_source=chatgpt.com)
- [Spring AI – MCP Client](https://docs.spring.io/spring-ai/reference/mcp/client/index.html?utm_source=chatgpt.com)

**Final takeaway:**

The most important distinction to understand is:

- `PER_REQUEST` = New client for each request.
- `SHARED` = One client reused across requests.
- `CUSTOM` = You control client creation and reuse.

For production-grade AI applications, understanding how these scopes interact with authentication, private tool listings, and multi-tenancy is particularly important.

Created

&#x20;Download Markdown file
