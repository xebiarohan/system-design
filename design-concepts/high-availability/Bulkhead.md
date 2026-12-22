# **48. Bulkhead Pattern**

The **Bulkhead Pattern** is a resilience design pattern used in distributed systems to isolate resources so that a failure or slowdown in one component does not affect the availability of other components.

Its primary objective is to **prevent one failing or overloaded dependency from consuming all the resources of an application.**

It is closely related to Failure Isolation, Circuit Breaker, and Fault Tolerance.

## **1. Why do we need the Bulkhead Pattern?**

The name comes from ships.

Ships have separate watertight compartments. If one compartment gets flooded, water cannot spread throughout the entire ship.

The ship can continue operating because the damage is isolated.

The same principle applies to software systems.

### **Example: E-commerce application**

Imagine an application with three downstream services:

- Payment Service
- Inventory Service
- Notification Service

Your Order Service communicates with all three.

```
                 Order Service
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Payment     Inventory    Notification
       Service      Service       Service
```

Suppose Notification Service becomes extremely slow.

It takes 30 seconds to respond instead of 200 milliseconds.

Without resource isolation:

1. Order Service receives customer requests.
2. Each request calls Notification Service.
3. Requests keep waiting for 30 seconds.
4. Application threads become occupied.
5. More requests arrive.
6. Eventually, all available threads are exhausted.
7. Payment and Inventory operations also stop working.

The problem is that Notification Service has consumed resources needed by unrelated operations.

**The Bulkhead Pattern solves this by allocating separate resource limits to different dependencies.**

## **2. How does the Bulkhead Pattern work?**

Instead of sharing one thread pool among all downstream operations, we allocate separate resources.

### **Without Bulkhead**

Suppose your Spring Boot application has 100 available threads.

All three downstream services share them.

| Operation    | Threads consumed |
| ------------ | ---------------- |
| Payment      | 20               |
| Inventory    | 20               |
| Notification | 60               |
| Total        | 100              |

If Notification Service becomes slow, it can consume all 100 threads.

Payment and Inventory operations cannot get the resources they need.

### **With Bulkhead**

We create separate resource pools.

| Operation         | Dedicated threads |
| ----------------- | ----------------- |
| Payment           | 30                |
| Inventory         | 30                |
| Notification      | 20                |
| Reserved capacity | 20                |
| Total             | 100               |

Now, even if Notification Service consumes all its allocated threads, Payment and Inventory can continue operating.

This is resource isolation.

The numbers above are illustrative. Actual pool sizes should be based on workload, concurrency, and resource capacity.

## **3. Types of Bulkhead Implementations**

There are two important types:

1. Semaphore Bulkhead
2. Thread Pool Bulkhead

### **3.1 Semaphore Bulkhead**

A Semaphore Bulkhead limits the maximum number of concurrent calls.

It does not create a separate thread pool.

Instead, it uses a semaphore to control how many calls can execute simultaneously.

Example:

```
Maximum concurrent calls = 10
```

Suppose 15 requests arrive simultaneously.

- First 10 requests are allowed.
- Remaining 5 requests are rejected immediately if no waiting time is configured.

```
          Notification Service
                   |
                   v
             Semaphore
                   |
          +--------+--------+
          |                 |
          v                 v
      10 Allowed        5 Rejected
          |
          v
    Downstream API
```

**Spring Boot + Resilience4j example**

Configuration:

```
resilience4j:
  bulkhead:
    instances:
      notificationService:
        maxConcurrentCalls: 10
        maxWaitDuration: 0
```

Implementation:

```
@Service
public class NotificationClient {

    @Bulkhead(
        name = "notificationService",
        type = Bulkhead.Type.SEMAPHORE
    )
    public String sendNotification() {

        // Call notification service

        return "Notification sent";
    }
}
```

Important configuration:

| Property           | Meaning                                       |
| ------------------ | --------------------------------------------- |
| maxConcurrentCalls | Maximum simultaneous executions.              |
| maxWaitDuration    | Maximum time to wait for an available permit. |

When the limit is reached and no permit becomes available within the configured waiting period, Resilience4j throws `BulkheadFullException`.

**When to use Semaphore Bulkhead:**

- When you want to limit concurrent requests.
- When you don't need a separate thread pool.
- When you want lightweight resource isolation.

### **3.2 Thread Pool Bulkhead**

A Thread Pool Bulkhead creates a separate thread pool for a particular operation or dependency.

For example:

```
                  Order Service
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Payment   Inventory  Notification
             |         |         |
             v         v         v
          Pool A    Pool B     Pool C
          20        20         10
          threads   threads    threads
```

If Notification Service becomes slow, only its dedicated thread pool gets occupied.

Other services continue operating using their own pools.

**Spring Boot + Resilience4j configuration**

```
resilience4j:
  thread-pool-bulkhead:
    instances:
      notificationService:
        maxThreadPoolSize: 10
        coreThreadPoolSize: 5
        queueCapacity: 20
        keepAliveDuration: 20ms
```

Implementation:

```
@Service
public class NotificationClient {

    @Bulkhead(
        name = "notificationService",
        type = Bulkhead.Type.THREADPOOL
    )
    public CompletableFuture<String> sendNotification() {

        return CompletableFuture.supplyAsync(() -> {

            // Call notification service

            return "Notification sent";
        });
    }
}
```

A Thread Pool Bulkhead returns a `CompletableFuture` and executes the operation asynchronously.

Important configuration:

| Property           | Meaning                                    |
| ------------------ | ------------------------------------------ |
| maxThreadPoolSize  | Maximum number of threads.                 |
| coreThreadPoolSize | Core number of threads.                    |
| queueCapacity      | Maximum tasks waiting in the queue.        |
| keepAliveDuration  | How long excess idle threads remain alive. |

**When to use Thread Pool Bulkhead:**

- When downstream operations can block.
- When you want separate execution pools.
- When you need to isolate slow operations from other execution workloads.

## **4. Semaphore vs Thread Pool Bulkhead**

This is an important distinction for interviews.

| Feature             | Semaphore Bulkhead           | Thread Pool Bulkhead          |
| ------------------- | ---------------------------- | ----------------------------- |
| Resource isolation  | Limits concurrent executions | Dedicated thread pool         |
| Creates threads     | No                           | Yes                           |
| Execution model     | Caller thread                | Separate worker threads       |
| Concurrency control | Semaphore permits            | Thread pool size              |
| Queue               | No dedicated task queue      | Supports bounded queue        |
| Overhead            | Lower                        | Higher                        |
| Best suited for     | Limiting concurrent calls    | Isolating blocking operations |

**Recommendation:** Start with Semaphore Bulkhead. Understand it thoroughly before moving to Thread Pool Bulkhead.

## **5. Combining Bulkhead with Circuit Breaker and Retry**

In real-world systems, these patterns are often combined.

Let's consider an application calling an external Payment API.

Each pattern has a different responsibility:

| Pattern         | Responsibility                                      |
| --------------- | --------------------------------------------------- |
| Timeout         | Prevent requests from waiting indefinitely.         |
| Retry           | Retry temporary failures.                           |
| Circuit Breaker | Stop calling an unhealthy dependency.               |
| Bulkhead        | Limit concurrent requests and resource consumption. |

Example architecture:

```
             Customer Request
                    |
                    v
               Order Service
                    |
                    v
             Bulkhead (10 calls)
                    |
                    v
             Circuit Breaker
                    |
                    v
                  Retry
                    |
                    v
                 Timeout
                    |
                    v
              Payment API
```

This is an illustrative arrangement; actual decorator order should be chosen deliberately.

### **What happens if Payment API becomes slow?**

1. Bulkhead limits concurrent Payment API calls.
2. Timeout prevents individual requests from waiting indefinitely.
3. Circuit Breaker detects repeated failures or slow calls.
4. Circuit Breaker opens and stops further calls.
5. Bulkhead prevents excessive concurrent execution during the failure.

Together, these mechanisms provide stronger resilience than using any one pattern alone.

One important consideration: retries should use backoff and be limited. Retrying inside a Bulkhead can occupy a concurrency permit throughout the retry sequence.

## **6. Bulkhead at Different Architectural Levels**

Bulkhead is not limited to thread pools.

It can be implemented at several levels.

| Level                    | Example                                       |
| ------------------------ | --------------------------------------------- |
| Thread Isolation         | Separate thread pools for different services. |
| Connection Isolation     | Separate database connection pools.           |
| CPU Isolation            | Container CPU limits.                         |
| Memory Isolation         | Container memory limits.                      |
| Tenant Isolation         | Per-tenant resource quotas.                   |
| Service Isolation        | Deploy critical services independently.       |
| Infrastructure Isolation | Separate nodes or availability zones.         |

### **Example: Database Connection Pool Isolation**

Imagine a Spring Boot application with:

- Transaction Service
- Reporting Service

Both services use the same database.

Reporting Service executes expensive queries and consumes all available database connections.

Transaction Service cannot obtain a connection, so money transfers fail.

One solution is to use separate connection pools.

```
             Spring Boot Application
                       |
             +---------+---------+
             |                   |
             v                   v
       Transaction Service  Reporting Service
             |                   |
             v                   v
       Hikari Pool A         Hikari Pool B
       20 connections        5 connections
             |                   |
             +---------+---------+
                       |
                       v
                   Database
```

Now Reporting Service cannot consume Transaction Service's allocated connections.

Example configuration:

```
app:
  datasource:
    transaction:
      maximum-pool-size: 20
    reporting:
      maximum-pool-size: 5
```

You would configure two separate Hikari data sources to use these properties.

**Important:** Separate connection pools do not automatically isolate database CPU, I/O, locks, or query execution capacity. Database-level workload controls may also be necessary.

## **7. Common Mistakes When Implementing Bulkhead**

1. **Allocating too many threads:** Every thread consumes memory and scheduling resources.
2. **Unlimited queues:** A large queue can create excessive memory consumption and latency.
3. **Ignoring rejected requests:** Handle `BulkheadFullException` appropriately.
4. **Using the same pool everywhere:** This defeats the purpose of isolation.
5. **Ignoring database capacity:** Separate pools can still overload the same database.
6. **Not monitoring pool utilization:** Monitor active threads, queue size, rejected calls, and connection usage.

## **8. Interview Questions**

Try answering these questions without looking at the explanations.

1. What is the Bulkhead Pattern, and why is it called Bulkhead?
2. How does Bulkhead prevent cascading failures?
3. What is the difference between Semaphore and Thread Pool Bulkhead?
4. Does Semaphore Bulkhead create a separate thread pool?
5. What happens when all Bulkhead permits are occupied?
6. How can you implement Bulkhead in Spring Boot using Resilience4j?
7. What is the difference between Bulkhead and Circuit Breaker?
8. How would you isolate database connections between Transaction and Reporting services?
9. Can Bulkhead and Circuit Breaker be used together?
10. What are the disadvantages of creating too many thread pools?

## **9. Quick Revision Notes**

| Concept               | Remember                                                |
| --------------------- | ------------------------------------------------------- |
| Bulkhead              | Isolates resources to prevent cascading failures.       |
| Semaphore Bulkhead    | Limits concurrent executions.                           |
| Thread Pool Bulkhead  | Uses a dedicated thread pool.                           |
| maxConcurrentCalls    | Maximum simultaneous calls in Semaphore Bulkhead.       |
| maxThreadPoolSize     | Maximum worker threads in Thread Pool Bulkhead.         |
| queueCapacity         | Maximum queued tasks in Thread Pool Bulkhead.           |
| BulkheadFullException | Indicates that the Bulkhead cannot accept another call. |

### **Most Important Takeaway**

Remember the difference:

- **Circuit Breaker:** Protects your application from repeatedly calling an unhealthy dependency.
- **Bulkhead:** Protects your application from allowing one dependency to consume all available resources.
- **Retry:** Attempts a failed operation again.
- **Timeout:** Limits how long an operation can wait.

These patterns complement each other and are commonly used together when designing resilient Spring Boot microservices.
