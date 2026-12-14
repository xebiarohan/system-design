# Spring AI 2.1 -- Modern MCP (Model Context Protocol)

Modern MCP is one of the important changes in Spring AI 2.1. It changes
how MCP clients and servers communicate, manage connections, discover
tools, and handle multiple users.

This guide builds on the concepts of MCP STDIO, Streamable HTTP,
Docker-based MCP servers, and tool filtering.

## 1. What is Modern MCP?

An MCP application typically has:

-   A Spring Boot application acting as an MCP client.
-   An MCP server exposing tools, resources, and prompts.
-   An LLM that can use those tools through Spring AI.

### Traditional MCP architecture

``` text
Spring Boot Application
(MCP Client + Spring AI ChatClient)
          |
          | MCP protocol communication
          v
      MCP Server
   (Tools, Resources,
       Prompts)
          |
          v
   External Systems
(Database, GitHub,
 filesystem, REST APIs)
```

In the traditional MCP protocol, communication generally follows this
lifecycle:

1.  The client establishes a connection with the server.
2.  The client sends an `initialize` request.
3.  The server responds with its capabilities and protocol information.
4.  The client sends an `initialized` notification.
5.  The client discovers available tools using `tools/list`.
6.  The client invokes tools using `tools/call`.
7.  The MCP session is maintained through the connection.

The important point is that traditional MCP is session-oriented: the
client and server establish a protocol session and maintain its identity
during communication.

Modern MCP changes this architecture.

## 2. Legacy MCP vs Modern MCP

Spring AI 2.1 supports the newer MCP protocol model referred to in its
documentation as Modern MCP.

  ------------------------------------------------------------------------
  Feature                 Legacy MCP              Modern MCP
  ----------------------- ----------------------- ------------------------
  Protocol model          Session-oriented        Stateless request model

  Initialize handshake    Required                Not required

  MCP session ID          Maintained              No protocol session

  Server discovery        Initialization          Explicit discovery
                          handshake               

  Tool listing            `tools/list`            `tools/list`, with
                                                  modern discovery and
                                                  caching support

  HTTP communication      Session-oriented        Stateless POST-based
                          Streamable HTTP         requests
                          behavior                

  Change notifications    Session-based           Dedicated
                          mechanisms              subscription/listening
                                                  stream

  Multiple users          Requires session        Client scopes support
                          lifecycle management    different reuse patterns
  ------------------------------------------------------------------------

Modern MCP is not an unrelated protocol. It is a newer protocol model
with a redesigned communication and session lifecycle.

## 3. Stateful vs Stateless communication

### Legacy MCP -- Stateful communication

The server creates a session and associates an identifier with it.

``` text
Client
   |
   | initialize
   v
MCP Server
   |
   | Create Session
   v
Session ID: ABC123
```

Subsequent requests belong to that session:

``` text
Client
   |
   | tools/list
   | Session: ABC123
   v
MCP Server
   |
   | tools/call
   | Session: ABC123
   v
MCP Server
```

The server can maintain session-related information, such as:

-   Session-specific state.
-   Subscriptions.
-   Protocol capabilities.
-   Connection-related context.

### Modern MCP -- Stateless communication

Modern MCP removes the MCP protocol session lifecycle. There is no
`initialize` handshake and no MCP session ID.

Conceptually:

``` text
Request 1: Discover server capabilities
Request 2: List available tools
Request 3: Execute a tool
Request 4: List resources
```

Each request can be processed independently at the protocol-session
level.

**Does stateless mean the server cannot maintain any state?**

No. Modern MCP removes the protocol session, not every form of
application state.

An MCP server can still maintain:

-   Database records.
-   User information.
-   Application-level sessions.
-   Authentication information.
-   Business transaction state.

For example, a ticket-management MCP server can store tickets in
PostgreSQL. It simply does not need an MCP protocol session to execute
each request.

## 4. Server discovery

In legacy MCP, the client uses the initialization handshake to exchange
capabilities.

Modern MCP uses an explicit discovery operation, `server/discover`, to
discover what the server supports, such as:

-   Tools.
-   Resources.
-   Prompts.
-   Completions.
-   Supported protocol versions.
-   Server capabilities.

For example, a ticket-management server might advertise:

``` text
Server: Ticket Management

Capabilities:
    Tools:
        - create_ticket
        - search_ticket
        - close_ticket

    Resources:
        - ticket://all

    Prompts:
        - ticket_summary
```

Keep these operations distinct:

-   `server/discover` discovers server capabilities.
-   `tools/list` retrieves the actual available tool definitions.
-   `tools/call` executes a particular tool.

The discovery response can also be cached according to the server's
cache settings.

## 5. Modern MCP client configuration in Spring AI 2.1

Spring AI 2.1 allows you to select the protocol for each MCP connection.
An application can have legacy and modern connections at the same time.

### 5.1 Streamable HTTP example

Suppose your application connects to two MCP servers:

-   Billing MCP server -- Legacy.
-   Ticket MCP server -- Modern.

Example `application.yml`:

``` yaml
spring:
  ai:
    mcp:
      client:
        type: SYNC
        streamable-http:
          connections:
            billing:
              url: http://localhost:8081

            tickets:
              url: http://localhost:8082
              protocol: MODERN
              client-scope: PER_REQUEST
```

The Billing connection uses the default protocol. The Tickets connection
explicitly uses:

``` yaml
protocol: MODERN
```

### 5.2 STDIO example

A modern STDIO connection can be configured in an MCP server
configuration file. For example:

``` json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/tmp"
      ],
      "protocol": "MODERN",
      "clientScope": "SHARED",
      "listen": true
    }
  }
}
```

Important properties:

  Property        Purpose
  --------------- ------------------------------
  `protocol`      Selects `LEGACY` or `MODERN`
  `clientScope`   Controls client lifecycle
  `listen`        Enables change notifications

Modern MCP can be used over STDIO and Streamable HTTP. The POST-based
HTTP behavior applies to Streamable HTTP; STDIO continues to communicate
through standard input and output.

## 6. Client scopes: PER_REQUEST, SHARED, and CUSTOM

Client scope controls how Spring AI creates and reuses MCP clients. This
is particularly useful in applications serving multiple users.

### 6.1 PER_REQUEST

A new MCP client is created whenever tools are resolved for a request.

``` text
User A -> ChatClient -> MCP Client A -> MCP Server

User B -> ChatClient -> MCP Client B -> MCP Server
```

The two requests have different MCP clients.

Creating a new client does not necessarily mean creating a new HTTP
connection or transport every time. Modern MCP clients can share the
underlying transport.

Use PER_REQUEST when:

-   Requests can come from different users.
-   Tool listings do not need to be retained between requests.
-   You want a simple default configuration.

Configuration:

``` yaml
protocol: MODERN
client-scope: PER_REQUEST
```

### 6.2 SHARED

Spring AI creates one MCP client and shares it across requests.

``` text
User A ----\
User B -----+---- Spring Boot ---- Shared MCP Client ---- MCP Server
User C ----/
```

Use SHARED when:

-   The application accesses the MCP server using a service account.
-   All users have the same access permissions.
-   You want to reuse tool listings.

Configuration:

``` yaml
protocol: MODERN
client-scope: SHARED
```

**Security consideration:** If the MCP server returns different tools
depending on the authenticated user, a shared client may reuse a tool
listing obtained for another user. Do not use SHARED for caller-specific
tool listings unless the application and server design explicitly make
that safe.

### 6.3 CUSTOM

CUSTOM allows the application to provide its own client-scope strategy.
This can be used to retain a separate MCP client for each user.

``` text
User A ---- MCP Client A ----\
User B ---- MCP Client B -----+---- MCP Server
User C ---- MCP Client C ----/
```

Configuration:

``` yaml
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            tickets:
              url: http://localhost:8082
              protocol: MODERN
              client-scope: CUSTOM
```

A custom scope can use a map to reuse clients per user. The following is
a conceptual example; adapt the factory and identity APIs to the exact
Spring AI 2.1 API in use:

``` java
@Configuration
public class McpClientConfiguration {

    @Bean
    SyncModernMcpClientScope perUserClientScope() {

        Map<String, McpSyncClient> clients =
                new ConcurrentHashMap<>();

        return (connection, clientFactory) ->
                clients.computeIfAbsent(
                    connection.name() + "/" + CurrentUser.name(),
                    key -> clientFactory.get()
                );
    }
}
```

The idea is:

1.  A request arrives from User A.
2.  Spring AI resolves the MCP tools.
3.  The scope checks whether User A already has an MCP client.
4.  If one exists, it reuses it.
5.  Otherwise, it creates a client.
6.  Subsequent requests from User A reuse that client.

A production implementation should use a bounded cache or another
eviction mechanism. Otherwise, the map can grow indefinitely as more
users access the application.

### 6.4 Scope comparison

  -----------------------------------------------------------------------
  Feature           PER_REQUEST       SHARED            CUSTOM
  ----------------- ----------------- ----------------- -----------------
  Client creation   Each request      Shared            On demand,
                                      application       according to
                                      client            custom strategy

  Client reuse      No                Globally          According to
                                                        custom strategy

  Multiple users    Separate clients  Shared client     Can isolate
                    per request                         clients per user

  User-specific     Re-fetch for each Shared listing    Can be isolated
  tool listing      request           may be unsafe     per user

  Configuration     Low               Low               Higher
  complexity                                            
  -----------------------------------------------------------------------

A practical starting point:

-   Use PER_REQUEST as a simple default.
-   Use SHARED for service-account access and identical tool listings.
-   Use CUSTOM when you need a retained client per caller.

Client scopes govern client reuse. They do not replace authentication or
authorization. The MCP server must still authenticate callers and
enforce permissions.

## 7. Runtime tool discovery and subscriptions

Suppose your MCP server initially exposes:

``` text
search_ticket
create_ticket
```

Your Spring Boot application discovers these tools.

Later, you deploy an updated MCP server that exposes:

``` text
search_ticket
create_ticket
delete_ticket
```

How does the client know that the available tools have changed?

Modern MCP supports change notifications through a dedicated
listening/subscription mechanism.

Example configuration:

``` yaml
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            tickets:
              url: http://localhost:8082
              protocol: MODERN
              client-scope: SHARED
              listen: true
```

The `listen: true` property enables the client to listen for change
notifications.

The general flow is:

1.  The application starts and discovers available tools.
2.  A new tool is deployed on the MCP server.
3.  The server sends a change notification.
4.  The client receives the notification.
5.  Spring AI invalidates the cached tool listing.
6.  The next tool resolution retrieves the updated tools.

Important points:

-   Listening is useful when tool listings are cached.
-   A notification invalidates the cached listing; it does not
    automatically restart every active LLM request.
-   If the listening stream disconnects, Spring AI can reconnect. The
    client must account for changes that might have occurred while
    disconnected.

## 8. Tool listing cache: TTL and cacheScope

Suppose your MCP server exposes 100 tools. Should Spring AI retrieve all
100 tool definitions every time a user sends a question?

Not necessarily. Modern MCP supports server-provided caching information
for list responses.

Two important properties are:

-   `ttlMs`: How long the listing can be cached.
-   `cacheScope`: Who can reuse the cached listing.

For example:

``` text
ttlMs = 60000
cacheScope = PUBLIC
```

This means:

-   The tool listing can be cached for 60 seconds.
-   All callers can reuse that listing.

Another example:

``` text
ttlMs = 60000
cacheScope = PRIVATE
```

This means:

-   The listing can be cached for 60 seconds.
-   It can only be reused within the appropriate private caller/client
    scope.

### How client scope affects caching

  -----------------------------------------------------------------------
  Server response   PER_REQUEST       SHARED            CUSTOM
  ----------------- ----------------- ----------------- -----------------
  TTL = 0           Fetch each        Fetch each        Fetch each
                    request           request           request

  PUBLIC, TTL \> 0  Cache where       Cache             Cache where
                    supported                           supported

  PRIVATE, TTL \> 0 No reuse across   Shared-client     Per-client cache
                    new clients       cache             
  -----------------------------------------------------------------------

For CUSTOM, per-client caching is useful when you retain one client per
user.

**Tool-list caching is not tool-result caching.**

For example:

``` text
tools/list
    |
    v
Tool definitions cached
    |
    v
User asks a question
    |
    v
tools/call
    |
    v
MCP server executes the tool
```

Every actual tool invocation still reaches the server.

### Example server configuration

``` yaml
spring:
  ai:
    mcp:
      server:
        protocol: MODERN
        modern:
          list-ttl: 60000
          list-cache-scope: PUBLIC
```

This tells clients that list responses can be reused for 60 seconds by
all callers.

Use PUBLIC only when the same listing is genuinely available to every
caller.

The default behavior described in the guide is:

``` text
list-ttl = 0
list-cache-scope = PRIVATE
```

This means tool listings are not cached by default.

## 9. Modern MCP tool filtering

This is particularly relevant if you have already implemented MCP tool
filtering.

In Spring AI 2.0, you may have used:

``` java
McpToolFilter
```

Modern MCP introduces a separate extension point:

``` java
McpModernToolFilter
```

For example, suppose your Ticket MCP server exposes:

``` text
search_ticket
create_ticket
delete_ticket
admin_update_ticket
```

You do not want administrative tools exposed to the LLM.

Conceptual example:

``` java
@Configuration
public class McpConfiguration {

    @Bean
    McpModernToolFilter modernToolFilter() {

        return (connection, tool) ->
            !(connection.name().equals("tickets")
              && tool.name().startsWith("admin_"));
    }
}
```

This filter excludes tools beginning with `admin_` from the `tickets`
connection.

Modern MCP tools can also be prefixed with their connection name to
avoid naming conflicts.

For example:

``` text
Connection: tickets

Original tool:
search_ticket

Exposed tool:
tickets_search_ticket
```

The prefix can be customized through:

``` java
McpModernToolNamePrefixGenerator
```

**Migration point:** Do not assume that an existing `McpToolFilter`
automatically applies to modern connections. Use the modern filter
extension point for modern connections.

## 10. Multi Round-Trip Requests (MRTR)

This is an advanced Modern MCP feature.

In traditional MCP, server-initiated interactions such as elicitation
and sampling use the existing session-based communication model.

Modern MCP supports these interactions through Multi Round-Trip Requests
(MRTR).

Imagine that your MCP server provides this tool:

``` text
book_hotel
```

The LLM invokes it:

``` json
{
  "tool": "book_hotel",
  "arguments": {
    "hotel": "Hotel ABC",
    "days": 3
  }
}
```

Before completing the booking, the MCP server needs user confirmation.

Instead of completing the operation immediately, it responds with an
`InputRequiredResult`.

The client obtains the required input and sends the same call again
with:

-   `inputResponses`
-   `requestState`

### Request flow

``` text
LLM / MCP Client
       |
       | Calls book_hotel
       v
   MCP Server
       |
       | InputRequiredResult
       v
Client obtains user confirmation
       |
       | Repeats the call with
       | inputResponses and requestState
       v
   MCP Server
       |
       | Validates response
       v
Booking operation completes
```

### Why is requestState important?

The server needs to preserve information about the original operation
without maintaining an MCP session.

It can return a sealed `requestState`.

Conceptually:

``` text
First request:
    Hotel = ABC
    Days = 3

Server:
    Confirmation required
    requestState = sealed state

Second request:
    Hotel = ABC
    Days = 3
    inputResponses = confirmed
    requestState = previous sealed state
```

The server validates the state and processes the operation.

The state is sealed to prevent clients from tampering with it.

MRTR is useful for:

-   User confirmation.
-   Additional information.
-   Multi-step interactions.
-   Sampling or other client-provided input.

MRTR is a protocol mechanism for obtaining input and continuing an
operation. It is not itself a complete workflow engine or a replacement
for business transaction management.

## 11. Synchronous vs asynchronous Modern MCP clients

Spring AI 2.1 also supports asynchronous Modern MCP clients.

Configuration:

``` yaml
spring:
  ai:
    mcp:
      client:
        type: ASYNC
```

The asynchronous client uses the asynchronous MCP Java SDK APIs.

Corresponding extension points include:

  ------------------------------------------------------------------------
  Synchronous                         Asynchronous
  ----------------------------------- ------------------------------------
  `SyncModernMcpClientScope`          `AsyncModernMcpClientScope`

  `SyncModernMcpToolCallCustomizer`   `AsyncModernMcpToolCallCustomizer`

  `SyncModernMcpChangeListener`       `AsyncModernMcpChangeListener`

  `SyncModernMcpChangeSubscriber`     `AsyncModernMcpChangeSubscriber`
  ------------------------------------------------------------------------

One important caveat: Spring AI's `ToolCallbackProvider` contract is
synchronous. Resolving modern tools involves retrieving tool listings,
which can block.

For example, in a WebFlux application, avoid resolving tools on a
non-blocking event-loop thread.

A blocking-capable scheduler can be used for the blocking operation:

``` java
Flux<String> answer =
    Flux.defer(() ->
        chatClient.prompt(question)
            .stream()
            .content()
    ).subscribeOn(Schedulers.boundedElastic());
```

This is worth remembering when integrating Modern MCP into reactive
applications.

## 12. What changed architecturally?

  -----------------------------------------------------------------------
  Area                                What Modern MCP improves
  ----------------------------------- -----------------------------------
  Communication                       Removes the initialization
                                      handshake and protocol session

  Discovery                           Introduces explicit server
                                      discovery

  Client management                   Introduces PER_REQUEST, SHARED and
                                      CUSTOM

  Tool discovery                      Supports server-controlled caching

  Dynamic tools                       Supports change notifications
                                      through subscriptions

  Security                            Supports caller-specific client
                                      contexts

  User interaction                    Supports multi-round-trip requests

  Reactive support                    Supports asynchronous MCP clients
  -----------------------------------------------------------------------

Modern MCP requires a compatible MCP Java SDK version. Prefer Spring
AI's dependency management rather than manually overriding MCP SDK
versions.

## 13. Recommended learning sequence

Follow this sequence to learn Modern MCP:

1.  **Legacy MCP vs Modern MCP**
    -   Handshake, sessions, and stateless communication.
2.  **Modern MCP protocol**
    -   `server/discover`, `tools/list`, and `tools/call`.
3.  **Modern client configuration**
    -   Streamable HTTP and STDIO.
4.  **Client scopes**
    -   PER_REQUEST, SHARED, and CUSTOM.
5.  **Tool listing and caching**
    -   `ttlMs` and `cacheScope`.
6.  **Runtime tool discovery**
    -   Listening streams and change notifications.
7.  **Modern tool filtering**
    -   `McpModernToolFilter` and tool naming.
8.  **Multi Round-Trip Requests**
    -   `InputRequiredResult` and `requestState`.
9.  **Asynchronous Modern MCP**
    -   Async clients and reactive integration.

## 14. Official documentation

-   [Spring AI 2.1 -- Modern MCP
    Client](https://docs.spring.io/spring-ai/reference/2.1/mcp/client/modern.html)
-   [Spring AI 2.1 -- Modern MCP
    Server](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html)
-   [Spring AI 2.1.0 Release
    Notes](https://github.com/spring-projects/spring-ai/releases/tag/v2.1.0)

## 15. Practical recommendation

Do not jump directly into MRTR or asynchronous clients.

First, understand these three concepts really well:

1.  **Stateless communication:** Why Modern MCP does not need an
    initialization handshake or protocol session.
2.  **Client scopes:** How Spring AI manages clients for different
    users.
3.  **Tool discovery and caching:** How tools are discovered, cached,
    and refreshed dynamically.

These three concepts form the foundation of Modern MCP.

After that, implement a small practical project: convert an existing
Spring Boot MCP client and one MCP server to Modern MCP, while keeping
one legacy connection alongside it. This lets you compare both protocol
models in the same application and understand the differences through
Java code.
