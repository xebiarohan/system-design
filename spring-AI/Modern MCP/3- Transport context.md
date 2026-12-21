# **Transport Context in Modern MCP – Spring AI**

Transport Context is an important concept in Modern MCP, especially when building applications where different users have different permissions, identities, and access tokens.

Let's understand it using a practical architecture involving:

- React frontend
- Spring Boot application using Spring AI
- Keycloak for authentication
- MCP Server exposing tools
- OAuth 2.0 / JWT for identity propagation

The main question we want to answer is:

**When a user authenticates to our Spring Boot application, how does the MCP server know which user is making a tool call?**

This is exactly where Transport Context becomes useful.

## **1. What is Transport Context?**

Transport Context is a mechanism for carrying caller-specific information through an MCP client's transport layer.

It allows you to pass information such as:

- User identity
- Tenant ID
- Access token
- Correlation ID
- Other request-specific metadata

The MCP client can use this context when communicating with the MCP server.

For example:

Suppose Alice logs into your application using Keycloak.

Her identity is:

```
Username: alice
Tenant: tenant-A
Access Token: eyJhbGciOiJSUzI1Ni...
```

Alice asks your AI application:

```
Show me my open maintenance tickets.
```

Spring AI invokes an MCP tool:

```
searchMaintenanceTickets()
```

The MCP server needs to know that this request came from Alice, not another user.

Transport Context helps carry the necessary information from the application to the transport layer, where it can be converted into HTTP headers.

### **High-level architecture**

```
React Application
       |
       | User logs in
       v
Keycloak
       |
       | Access Token (JWT)
       v
Spring Boot Application
       |
       | Authenticated user context
       v
Spring AI ChatClient
       |
       | MCP Tool Invocation
       v
MCP Client
       |
       | Transport Context
       v
HTTP Request Customizer
       |
       | Authorization: Bearer <token>
       v
MCP Server
       |
       | Validate JWT
       | Check user permissions
       v
Execute MCP Tool
```

The important point is that Transport Context itself does not authenticate the user.

It carries information that can be used to authenticate the caller at the MCP server.

## **2. Why do we need Transport Context?**

Consider an application with three users:

| User    | Role          | Permissions              |
| ------- | ------------- | ------------------------ |
| Alice   | Maintenance   | View and update tickets  |
| Bob     | Supervisor    | View tickets and reports |
| Charlie | Administrator | Access all operations    |

All three users access the same Spring Boot application.

Your application has one MCP connection:

```
ticket-server
```

The MCP server exposes these tools:

```
searchTickets()
updateTicket()
deleteTicket()
generateReport()
```

Now consider these requests:

**Alice:**

```
Show my maintenance tickets.
```

**Bob:**

```
Generate a maintenance report.
```

**Charlie:**

```
Delete ticket 123.
```

The MCP server must identify the actual caller before executing the corresponding tool.

If you use a shared MCP client without caller-specific identity propagation, all requests might reach the MCP server using the same application-level identity.

That means the MCP server cannot distinguish Alice, Bob, and Charlie based on their individual credentials.

Transport Context provides a mechanism to carry caller-specific information.

## **3. How does caller identity reach the MCP server?**

In Spring AI Modern MCP, identity propagation happens in **two steps**.

### **Step 1: McpClientCustomizer and transportContextProvider**

The first step is to provide caller-specific information to the MCP client.

Spring AI provides:

```
McpClientCustomizer<McpClient.SyncBuilder>
```

You can use this customizer to configure the client's `transportContextProvider`.

The `transportContextProvider` supplies an `McpTransportContext` for a call.

Example:

```
@Bean
McpClientCustomizer<McpClient.SyncBuilder>
callerCustomizer() {

    return (connectionName, builder) -> {

        McpTransportContext caller =
                McpTransportContext.create(
                    Map.of(
                        "user",
                        CurrentUser.name()
                    )
                );

        builder.transportContextProvider(
                () -> caller
        );
    };
}
```

Let's understand this code.

**1. McpClientCustomizer**

```
McpClientCustomizer<McpClient.SyncBuilder>
```

This allows you to customize the MCP client while Spring AI creates it.

**2. CurrentUser.name()**

```
CurrentUser.name()
```

This represents your application's mechanism for retrieving the authenticated user.

For example, with Spring Security:

```
Authentication authentication =
        SecurityContextHolder.getContext()
                .getAuthentication();

String username = authentication.getName();
```

**3. McpTransportContext.create()**

```
McpTransportContext.create(
    Map.of("user", username)
);
```

This creates a transport context containing the caller's identity.

Conceptually, the context looks like:

```
McpTransportContext
    |
    |-- user: alice
    |-- tenant: tenant-A
```

**4. transportContextProvider()**

```
builder.transportContextProvider(
        () -> caller
);
```

This tells the MCP client where to obtain the context for its calls.

At this point, we have caller information available inside the MCP client's transport context.

But the MCP server still needs to receive that information.

That's where Step 2 comes in.

### **Step 2: McpHttpRequestCustomizer**

The second step converts the transport context into HTTP headers.

Spring AI provides:

```
McpHttpRequestCustomizer
```

Example:

```
@Bean
McpHttpRequestCustomizer accessTokenCustomizer(
        TokenService tokens) {

    return McpHttpRequestCustomizer.fromSync(
        (request, headers, context) -> {

            String user =
                    (String) context.get("user");

            headers.set(
                "Authorization",
                "Bearer " + tokens.accessToken(user)
            );
        }
    );
}
```

Let's understand the implementation.

**1. Read caller identity**

```
String user =
        (String) context.get("user");
```

The customizer retrieves the user from the transport context.

**2. Obtain the access token**

```
tokens.accessToken(user)
```

Your application obtains a valid access token for that user.

For example:

```
User: alice

Access Token:
eyJhbGciOiJSUzI1Ni...
```

**3. Add the Authorization header**

```
headers.set(
    "Authorization",
    "Bearer " + tokens.accessToken(user)
);
```

This adds the HTTP authorization header.

The resulting HTTP request contains:

```
POST /mcp HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
```

Now the MCP server receives the access token and can authenticate the caller.

The important distinction:

| Component                  | What it does                            |
| -------------------------- | --------------------------------------- |
| `McpClientCustomizer`      | Configures the client.                  |
| `transportContextProvider` | Supplies caller information.            |
| `McpTransportContext`      | Holds caller-specific metadata.         |
| `McpHttpRequestCustomizer` | Converts context into HTTP headers.     |
| `Authorization` header     | Carries the access token to the server. |

This is the complete client-side identity propagation mechanism documented by Spring AI.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+1



## **4. How does the MCP server authenticate the user?**

So far, we have covered how the client sends the identity.

Now let's look at the receiving side.

Suppose your MCP server is another Spring Boot application.

It receives:

```
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
```

The MCP server must:

1. Extract the JWT from the Authorization header.
2. Validate the JWT signature.
3. Validate the issuer.
4. Validate expiration.
5. Validate the audience, where applicable.
6. Extract the user identity and authorities.
7. Check whether the user is authorized to execute the requested tool.

### **4.1 Configure Spring Security as an OAuth2 Resource Server**

For example:

```
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/my-realm
```

The issuer URI should match your Keycloak realm's actual issuer.

Add the resource-server dependency if it isn't already present:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

Configure security:

```
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/mcp/**")
                .authenticated()
                .anyRequest()
                .permitAll()
            )
            .oauth2ResourceServer(oauth -> oauth
                .jwt(Customizer.withDefaults())
            )
            .build();
    }
}
```

Now Spring Security validates incoming JWTs before allowing authenticated requests to reach the MCP endpoint.

For production, configure audience validation as well, and make sure your authorization rules cover the actual MCP endpoint and HTTP methods.

### **4.2 How does the MCP tool access caller information?**

Spring AI's Modern MCP server supports:

```
McpTransportContext
```

On the server side, the context is empty by default.

You can configure a `McpTransportContextExtractor` to extract information from the incoming HTTP request.

For example, the extractor can:

- Read HTTP headers.
- Retrieve the authenticated principal.
- Store caller-specific information in the transport context.

For WebMVC, the authenticated principal can be resolved from the request.

This gives your MCP tool access to the caller context without manually passing username and tenant information as tool arguments.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+1



### **4.3 Extracting the Transport Context in the MCP Server**

For example, suppose your MCP server needs to read a tenant header.

You can configure an extractor:

```
@Bean
McpTransportContextExtractor<ServerRequest>
tenantContextExtractor() {

    return request ->
        McpTransportContexts.fromHeaders(
            List.of("X-Tenant-ID"),
            request.headers().asHttpHeaders()::get
        );
}
```

Now the server can retrieve the tenant information from the transport context.

A tool can declare `McpModernRequestContext`:

```
@Component
public class TicketTools {

    @McpTool(
        name = "searchTickets",
        description = "Search maintenance tickets"
    )
    public String searchTickets(
            McpModernRequestContext context) {

        // Access the transport context through context
        // and retrieve the authenticated caller/tenant.

        return "Searching tickets";
    }
}
```

For production, prefer resolving the authenticated Spring Security principal on the server and placing that principal in the context, rather than trusting an arbitrary username or role header supplied by the client.

Spring AI explicitly supports this approach for WebMVC.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home+1



## **5. How does this work with Keycloak?**

Let's connect everything to Keycloak.

Suppose you have:

```
Keycloak
   |
   | JWT Access Token
   v
React Application
   |
   v
Spring Boot AI Application
   |
   v
MCP Client
   |
   v
MCP Server
```

### **Step 1: User authenticates**

Alice logs into React through Keycloak.

Keycloak generates an access token.

Example decoded JWT:

```
{
  "sub": "user-123",
  "preferred_username": "alice",
  "iss": "http://localhost:8080/realms/gan",
  "aud": ["ticket-api"],
  "realm_access": {
    "roles": [
      "MNT",
      "SAO"
    ]
  }
}
```

### **Step 2: React sends the token to Spring Boot**

```
GET /api/chat
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
```

Spring Security validates the token.

Now your Spring Boot application knows:

```
Username: alice
Roles: MNT, SAO
```

### **Step 3: Spring AI obtains the caller identity**

Your `McpClientCustomizer` retrieves the authenticated caller and provides it through `McpTransportContext`.

### **Step 4: HTTP customizer propagates the token**

The HTTP customizer adds:

```
Authorization: Bearer <Alice's access token>
```

### **Step 5: MCP server validates the token**

The MCP server validates the JWT using Keycloak's public signing keys and verifies its issuer, expiry and intended audience.

It extracts:

```
Username: alice
Roles: MNT, SAO
```

### **Step 6: MCP server authorizes the tool**

Suppose Alice requests:

```
deleteTicket(123)
```

The MCP server checks whether Alice has the required permission.

If Alice has only `MNT` and the delete operation requires `ADMIN`, the server rejects the operation.

This is how you achieve user-level authorization across MCP communication.

## **6. Important: User Token vs Service Account Token**

There are two common authentication approaches.

| Approach                         | Description                                                          | OAuth Flow         |
| -------------------------------- | -------------------------------------------------------------------- | ------------------ |
| User-level authentication        | Forward or obtain a delegated token representing the logged-in user. | Authorization Code |
| Application-level authentication | Spring Boot authenticates using its own service account.             | Client Credentials |

### **Approach A: User-level authentication**

```
Alice
  |
  | Alice's JWT
  v
Spring Boot
  |
  | Alice's JWT
  v
MCP Server
```

The MCP server knows that Alice is making the request.

Useful when:

- Different users have different permissions.
- Tools operate on user-owned data.
- You need audit logs identifying the actual user.
- Authorization depends on Keycloak roles.

### **Approach B: Service account authentication**

```
Alice
  |
  v
Spring Boot
  |
  | Application Service Account JWT
  v
MCP Server
```

The MCP server sees the application service account rather than Alice.

Useful when:

- The application performs operations under its own identity.
- Every user has the same MCP permissions.
- You want centralized application-level authorization.

**Important:** Do not confuse the authenticated user with the application service account. They represent different security identities.

## **7. Important Client Scope Considerations**

Transport Context and Client Scope work together.

Consider this configuration:

```
client-scope: SHARED
```

Spring AI creates one shared client at application startup.

There is an important limitation here.

The `McpClientCustomizer` executes when the client is created.

If you write:

```
String username = CurrentUser.name();
```

and capture that username during application startup, there might be no authenticated user.

Even worse, if a particular user's identity gets captured, subsequent users might accidentally reuse it.

Spring AI documentation highlights this issue.

### **Recommended approach**

| Client Scope | Identity handling                                                                                      |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| PER_REQUEST  | Capture the caller when the client is created for that request.                                        |
| SHARED       | Resolve the caller dynamically for each call; do not capture the first user's identity.                |
| CUSTOM       | Maintain separate clients for callers when caller-specific tool listings or client context are needed. |

For your multi-user application, `PER_REQUEST` or `CUSTOM` is worth exploring first.

Also, a retained client can outlive the request that created it. Never capture an expiring access token in the client. Retrieve the current token for that user when each HTTP request is sent.

For streaming ChatClient requests, Spring AI also takes care to preserve the caller captured during tool resolution, since tool execution can happen on another thread.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Home



## **8. Complete Conceptual Flow**

Here is the complete responsibility chain:

| Step | Component                    | Responsibility                                       |
| ---- | ---------------------------- | ---------------------------------------------------- |
| 1    | Keycloak                     | Authenticates the user and issues JWT.               |
| 2    | Spring Security              | Validates JWT in Spring Boot.                        |
| 3    | McpClientCustomizer          | Configures the MCP client.                           |
| 4    | transportContextProvider     | Supplies caller-specific context.                    |
| 5    | McpTransportContext          | Holds caller metadata.                               |
| 6    | McpHttpRequestCustomizer     | Adds authentication headers.                         |
| 7    | MCP Server Security          | Validates incoming JWT.                              |
| 8    | McpTransportContextExtractor | Makes request information available to handlers.     |
| 9    | MCP Tool                     | Uses authenticated identity and authorization rules. |

## **9. Important Interview Questions**

Try answering these questions to validate your understanding.

**Q1. What is the difference between&#x20;**`McpTransportContext`**&#x20;and&#x20;**`SecurityContext`**?**

Think about where each context lives and what information it contains.

**Q2. Does Transport Context itself authenticate a user?**

Or does it simply carry information to another component?

**Q3. Why do we need&#x20;**`McpHttpRequestCustomizer`**&#x20;if we already have&#x20;**`McpTransportContext`**?**

**Q4. What happens if we use SHARED client scope and capture Alice's identity during client creation?**

**Q5. What is the difference between forwarding a user's JWT and using a service account JWT?**

**Q6. Why should the MCP server validate the JWT even if Spring Boot has already validated it?**

## **10. Official Documentation**

These are the most relevant references:

1. [Spring AI – Modern MCP Connections: Client Scope and Identity](https://docs.spring.io/spring-ai/reference/mcp/client/modern.html?utm_source=chatgpt.com)
2. [Spring AI – Modern MCP Servers](https://docs.spring.io/spring-ai/reference/mcp/server/modern.html?utm_source=chatgpt.com)
3. [Spring AI – MCP Security](https://docs.spring.io/spring-ai/reference/mcp/security.html?utm_source=chatgpt.com)

## **My recommendation for your next practical exercise**

Build a small example with two Spring Boot applications:

**Application 1 – AI Client**

- Connect to Keycloak.
- Authenticate two users with different roles.
- Configure a Modern MCP client.
- Implement `McpClientCustomizer`.
- Implement `McpHttpRequestCustomizer`.
- Forward the user's access token.

**Application 2 – MCP Server**

- Configure Spring Security OAuth2 Resource Server.
- Validate Keycloak JWTs.
- Extract the authenticated principal.
- Create two tools: `viewTickets()` and `deleteTickets()`.
- Allow only users with the appropriate role to execute each tool.

This exercise will connect Transport Context, OAuth2, JWT, Spring Security, and Modern MCP into one working architecture.

**One key takeaway:** Transport Context is the bridge between the identity known by your Spring AI application and the information available to the MCP transport. Authentication and authorization must still be enforced independently at the MCP server.
