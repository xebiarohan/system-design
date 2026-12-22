# **Circuit Breaker Pattern**

The **Circuit Breaker Pattern** is a design pattern used in distributed systems to prevent an application from repeatedly calling a failing or unhealthy service.

Its primary objective is to:

- Prevent cascading failures.
- Protect application resources.
- Avoid unnecessary requests to unhealthy services.
- Allow failing services time to recover.
- Improve overall system resilience.

It is commonly used in microservices architectures when services communicate over HTTP, REST, gRPC, or other remote protocols.

## **1. Why do we need a Circuit Breaker?**

Consider an e-commerce application with these services:

```
                  Order Service
                       |
                       |
                       v
                 Payment Service
                       |
                       v
                 External Bank API
```

Suppose the External Bank API becomes unavailable.

Without a Circuit Breaker:

1. Customer places an order.
2. Order Service calls Payment Service.
3. Payment Service calls the External Bank API.
4. External Bank API takes 30 seconds to respond.
5. Payment Service waits for the response.
6. More customers place orders.
7. Payment Service starts accumulating waiting requests.
8. Threads and connections become exhausted.
9. Eventually, Payment Service becomes unavailable.

The original problem was with the External Bank API, but now Payment Service is also affected.

This is called **cascading failure**.

A Circuit Breaker helps prevent this situation.

## **2. How does a Circuit Breaker work?**

A Circuit Breaker has three states:

1. CLOSED
2. OPEN
3. HALF_OPEN

Let's understand each state.

### **2.1 CLOSED State**

Normal operation

This is the default state.

- Requests are allowed to reach the downstream service.
- Circuit Breaker monitors successful and failed requests.
- If the failure rate crosses a configured threshold, the circuit opens.

Example:

```
Payment Service
      |
      v
Circuit Breaker (CLOSED)
      |
      v
External Bank API
```

Suppose we configure:

```
Sliding Window Size = 10
Failure Rate Threshold = 50%
```

The Circuit Breaker monitors the last 10 calls.

Suppose the results are:

| Request | Result  |
| ------- | ------- |
| 1       | Success |
| 2       | Failure |
| 3       | Failure |
| 4       | Success |
| 5       | Failure |
| 6       | Failure |
| 7       | Success |
| 8       | Failure |
| 9       | Failure |
| 10      | Success |

Results:

- Total requests: 10
- Successful requests: 4
- Failed requests: 6
- Failure rate: 60%

Since the failure rate is greater than the configured 50% threshold, the Circuit Breaker transitions to OPEN.

### **2.2 OPEN State**

Requests blocked

When the Circuit Breaker is OPEN:

- Requests are rejected immediately.
- The downstream service is not called.
- The application avoids wasting resources waiting for a failing service.
- A fallback can be executed if configured.

Example:

```
Payment Service
      |
      v
Circuit Breaker (OPEN)
      |
      X
      |
 External Bank API
```

Suppose the configured waiting duration is 10 seconds.

During these 10 seconds, new requests are rejected without calling the External Bank API.

This gives the downstream service time to recover.

**Important:** The Circuit Breaker does not continuously send health-check requests to the downstream service. It generally waits for the configured period before allowing test calls in HALF_OPEN.

### **2.3 HALF_OPEN State**

Testing recovery

After the configured waiting duration expires, the Circuit Breaker transitions to HALF_OPEN.

Now it allows a limited number of requests to reach the downstream service.

Example:

```
Permitted calls in HALF_OPEN = 3
```

Suppose three test requests are allowed.

**Scenario A: All three requests succeed**

```
OPEN
  |
  | Wait duration expires
  v
HALF_OPEN
  |
  | 3 successful requests
  v
CLOSED
```

The service appears healthy again, so the Circuit Breaker closes.

**Scenario B: Requests fail**

```
OPEN
  |
  | Wait duration expires
  v
HALF_OPEN
  |
  | Test requests fail
  v
OPEN
```

The downstream service is still unhealthy, so the Circuit Breaker opens again.

## **3. Circuit Breaker Configuration Parameters**

Let's understand the important configuration parameters.

| Parameter                    | Meaning                                                  |
| ---------------------------- | -------------------------------------------------------- |
| Sliding Window Size          | Number of calls considered for failure-rate calculation. |
| Failure Rate Threshold       | Failure percentage that opens the circuit.               |
| Slow Call Duration Threshold | Duration beyond which a call is considered slow.         |
| Slow Call Rate Threshold     | Percentage of slow calls that can open the circuit.      |
| Minimum Number of Calls      | Minimum calls required before calculating failure rate.  |
| Wait Duration in Open State  | How long the circuit remains OPEN.                       |
| Permitted Calls in Half Open | Number of test calls allowed in HALF_OPEN.               |

### **Sliding Window**

Resilience4j supports two types of sliding windows:

**1. COUNT_BASED**

Considers the last N calls.

Example:

```
Sliding Window Size = 10
```

The Circuit Breaker evaluates the most recent 10 calls.

**2. TIME_BASED**

Considers calls made during a configured time period.

Example:

```
Sliding Window Size = 10 seconds
```

The Circuit Breaker evaluates calls made during the last 10 seconds.

### **Minimum Number of Calls**

Suppose:

```
Sliding Window Size = 10
Minimum Number of Calls = 5
Failure Rate Threshold = 50%
```

The Circuit Breaker will not calculate the failure rate until at least five calls have been recorded.

This prevents opening the circuit based on insufficient data.

## **4. Implementing Circuit Breaker in Spring Boot**

One of the popular libraries for implementing Circuit Breaker in Spring Boot is **Resilience4j**.

Resilience4j provides several resilience patterns:

- Circuit Breaker
- Retry
- Rate Limiter
- Bulkhead
- Time Limiter
- Cache

### **Step 1: Add Maven Dependency**

For a Spring Boot 3 application:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
```

Use dependency versions compatible with your Spring Boot and Resilience4j versions.

### **Step 2: Configure Circuit Breaker**

In `application.yml`:

```
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        registerHealthIndicator: true

        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10

        minimumNumberOfCalls: 5

        failureRateThreshold: 50

        waitDurationInOpenState: 10s

        permittedNumberOfCallsInHalfOpenState: 3

        automaticTransitionFromOpenToHalfOpenEnabled: true
```

Let's understand the configuration:

| Configuration                                | Value       | Explanation                                   |
| -------------------------------------------- | ----------- | --------------------------------------------- |
| slidingWindowType                            | COUNT_BASED | Monitor calls by count.                       |
| slidingWindowSize                            | 10          | Consider last 10 calls.                       |
| minimumNumberOfCalls                         | 5           | Start evaluating after 5 calls.               |
| failureRateThreshold                         | 50          | Open if failures reach 50%.                   |
| waitDurationInOpenState                      | 10s         | Wait 10 seconds before recovery testing.      |
| permittedNumberOfCallsInHalfOpenState        | 3           | Allow 3 test calls.                           |
| automaticTransitionFromOpenToHalfOpenEnabled | true        | Automatically transition after wait duration. |

### **Step 3: Implement Circuit Breaker**

Consider a Payment Service client.

```
@Service
public class PaymentClient {

    private final RestClient restClient;

    public PaymentClient(RestClient restClient) {
        this.restClient = restClient;
    }

    @CircuitBreaker(
        name = "paymentService",
        fallbackMethod = "paymentFallback"
    )
    public String processPayment() {

        return restClient.get()
                .uri("http://payment-service/pay")
                .retrieve()
                .body(String.class);
    }

    public String paymentFallback(Exception ex) {

        return "Payment service temporarily unavailable";
    }
}
```

What happens here?

1. `processPayment()` is invoked.
2. Resilience4j intercepts the method call.
3. If the circuit is CLOSED, the actual method executes.
4. If the circuit is OPEN, the actual method is skipped.
5. The fallback method executes.
6. If the circuit is HALF_OPEN, the call may be allowed depending on the permitted test-call limit.

**Important:** The fallback should not falsely report that a payment succeeded. For a payment operation, returning a generic failure response or a pending status is safer than pretending the transaction completed.

Also, the fallback method signature must be compatible with the original method and include the exception as its final parameter.

## **5. Circuit Breaker vs Retry**

This is a particularly important distinction.

Both patterns handle failures, but they solve different problems.

### **Retry Pattern**

Retry attempts to execute a failed operation again.

Example:

```
Payment Service
      |
      v
External Bank API
      |
      X Failure
      |
      v
Retry after 1 second
      |
      v
External Bank API
      |
      X Failure
      |
      v
Retry after 2 seconds
      |
      v
External Bank API
```

Retry is useful for temporary failures.

### **Circuit Breaker Pattern**

Circuit Breaker stops calling a failing dependency after detecting a sufficiently high failure rate.

```
Payment Service
      |
      v
Circuit Breaker (OPEN)
      |
      X
      |
External Bank API
```

### **Comparison**

| Feature                       | Retry                           | Circuit Breaker                              |
| ----------------------------- | ------------------------------- | -------------------------------------------- |
| Primary objective             | Recover from temporary failures | Prevent repeated calls to unhealthy services |
| Repeats requests              | Yes                             | No, while OPEN                               |
| Monitors failure rate         | Not inherently                  | Yes                                          |
| Has states                    | No three-state model            | CLOSED, OPEN, HALF_OPEN                      |
| Protects downstream service   | Limited                         | Yes                                          |
| Useful for transient failures | Yes                             | Yes, by temporarily blocking calls           |

**Can we use both together?**

Absolutely.

For example:

```
Client Request
      |
      v
Circuit Breaker
      |
      v
Retry
      |
      v
Payment Service
```

The exact decorator ordering matters. With this arrangement, retries happen inside the Circuit Breaker, so the Circuit Breaker can observe the final outcome of the retry operation.

Configure retries carefully. Excessive retries can increase load on an already unhealthy service.

For payment operations, also consider idempotency keys because retrying a request does not guarantee the previous attempt was not processed.

## **6. Circuit Breaker vs Bulkhead**

These two patterns are often used together.

| Circuit Breaker                             | Bulkhead                                       |
| ------------------------------------------- | ---------------------------------------------- |
| Prevents calls to an unhealthy service.     | Limits resources consumed by concurrent calls. |
| Uses failure-rate and slow-call thresholds. | Uses concurrency or thread-pool limits.        |
| Protects against repeated failures.         | Protects against resource exhaustion.          |
| Has three states.                           | Does not use the three circuit states.         |

Example:

Suppose Notification Service is taking 30 seconds to respond.

- Circuit Breaker detects slow calls and eventually opens.
- Bulkhead limits the number of concurrent notification calls.
- Both prevent Notification Service from exhausting application resources.

## **7. Important Production Considerations**

A Circuit Breaker is useful, but there are some things to consider before using it in production.

**1. Not all exceptions should count as failures.**

For example:

- HTTP 500: Usually a failure.
- HTTP 503: Usually a failure.
- HTTP 400: Usually not a dependency availability failure.
- HTTP 401: Usually an authentication/configuration issue.

Configure exception recording and ignoring rules appropriately.

**2. Circuit Breaker does not replace timeouts.**

If a downstream request takes 60 seconds, the Circuit Breaker may only identify it as slow after the call completes.

Use appropriate HTTP connection and response timeouts.

**3. Fallbacks must be meaningful.**

A fallback should provide a safe alternative, not hide important failures.

**4. Monitor Circuit Breaker states.**

Expose metrics and monitor:

- Number of successful calls.
- Number of failed calls.
- Number of slow calls.
- Current Circuit Breaker state.
- Number of rejected calls.
- Number of fallback executions.

Resilience4j integrates with Micrometer and Spring Boot Actuator for monitoring.

**5. Consider distributed instances.**

By default, each application instance has its own Circuit Breaker state.

For example:

```
              Load Balancer
               /        \
              /          \
             v            v
         Instance 1    Instance 2
             |            |
         CLOSED         OPEN
             |            |
             v            X
        Payment API   Payment API
```

One instance might consider the service healthy while another considers it unhealthy.

This is normal for local Circuit Breakers. A distributed Circuit Breaker would require additional coordination and is not automatically provided by Resilience4j.

## **8. Interview Questions to Practice**

Try answering these without looking at the explanation.

1. What is the Circuit Breaker Pattern, and why do we need it?
2. Explain CLOSED, OPEN, and HALF_OPEN states.
3. What happens when the Circuit Breaker is OPEN?
4. What is the difference between COUNT_BASED and TIME_BASED sliding windows?
5. What is the difference between Circuit Breaker and Retry?
6. Can we use Circuit Breaker and Bulkhead together?
7. Does Circuit Breaker replace timeout configuration?
8. Does Resilience4j maintain Circuit Breaker state across multiple application instances?
9. How would you configure a Circuit Breaker for an external payment API?
10. What problems can an incorrectly configured fallback introduce?

## **9. Quick Revision Notes**

| Concept           | Remember                                           |
| ----------------- | -------------------------------------------------- |
| Circuit Breaker   | Prevents repeated calls to unhealthy dependencies. |
| CLOSED            | Requests allowed; failures monitored.              |
| OPEN              | Requests rejected immediately.                     |
| HALF_OPEN         | Limited test requests allowed.                     |
| Failure Threshold | Determines when the circuit opens.                 |
| Sliding Window    | Defines which calls are evaluated.                 |
| Wait Duration     | Time spent waiting before recovery testing.        |
| Retry             | Attempts failed operations again.                  |
| Bulkhead          | Limits resource consumption.                       |
| Timeout           | Limits how long an operation can wait.             |

**My recommendation:** Since you are learning Spring Boot microservices and distributed system design, implement a small project with two Spring Boot services:

- Order Service
- Payment Service

Make Payment Service deliberately slow or unavailable, then experiment with CLOSED, OPEN, and HALF_OPEN states using Resilience4j.

That practical exercise will make the Circuit Breaker pattern much easier to understand in real-world system design interviews.
