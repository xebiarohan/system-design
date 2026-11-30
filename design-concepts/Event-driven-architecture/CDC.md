# **Topic 40 — Change Data Capture (CDC)**

System Design — Phase 5: Messaging & Event-Driven Architecture

CDC is one of the most important concepts in modern distributed systems, especially when working with Kafka, microservices, database synchronization, and event-driven architectures.

Since you've already covered Kafka fundamentals, message delivery semantics, event-driven architecture, eventual consistency, and the Outbox Pattern, we'll connect CDC to those concepts rather than treating it as an isolated topic.

We'll cover:

1. What is CDC?
2. Why do we need CDC?
3. How CDC works internally.
4. CDC implementation approaches.
5. Log-based CDC in detail.
6. CDC with Kafka and Debezium.
7. CDC architecture in microservices.
8. CDC vs Outbox Pattern.
9. CDC vs Event Sourcing.
10. Handling duplicates, ordering, and failures.
11. Real-world use cases.
12. Advantages, disadvantages, and interview questions.

## **1. What is Change Data Capture (CDC)?**

**Change Data Capture (CDC) is a technique used to capture changes made to a database and make those changes available to other systems.**

Whenever a record is:

- Inserted
- Updated
- Deleted

CDC detects that change and publishes information about it to another system.

For example, imagine an e-commerce application with an Orders database.

Initially, the database contains:

| Order ID | Customer | Status  | Amount |
| -------- | -------- | ------- | ------ |
| 101      | John     | CREATED | 500    |
| 102      | Alice    | CREATED | 800    |

Now John makes a payment, and the order status changes from `CREATED` to `PAID`.

The database changes:

```
UPDATE orders
SET status = 'PAID'
WHERE order_id = 101;
```

CDC detects this database change.

It can publish an event such as:

```
{
  "eventType": "UPDATE",
  "table": "orders",
  "orderId": 101,
  "before": {
    "status": "CREATED"
  },
  "after": {
    "status": "PAID"
  },
  "timestamp": "2026-11-30T10:30:00Z"
}
```

Other systems can consume this event.

For example:

- Notification Service sends an order confirmation.
- Analytics Service updates sales statistics.
- Inventory Service updates inventory-related projections.
- Search Service updates its searchable order data.

The important point is:

**The application does not need to explicitly publish an event every time it modifies the database. CDC captures database changes independently.**

## **2. Why do we need CDC?**

Let's understand the problem CDC solves.

Imagine you have an e-commerce system consisting of multiple microservices.

```
             Client
                |
                v
          Order Service
                |
                v
          Orders Database
```

Now suppose the Order Service updates an order.

The business requirement is that the following systems should also receive this information:

- Notification Service
- Analytics Service
- Inventory Service

One straightforward implementation is to publish a Kafka event directly from the application.

### **Approach 1: Application publishes events**

```
              Client
                 |
                 v
            Order Service
              /       \
             v         v
        Database     Kafka
                       |
             +---------+---------+
             |         |         |
             v         v         v
        Notification Analytics Inventory
```

Example:

```
@Transactional
public void updateOrderStatus(Long orderId) {

    Order order = orderRepository.findById(orderId)
            .orElseThrow();

    order.setStatus("PAID");

    orderRepository.save(order);

    kafkaTemplate.send(
            "order-events",
            new OrderPaidEvent(orderId)
    );
}
```

Looks simple, right?

But there is a serious problem.

### **The Dual Write Problem**

The application is performing two independent operations:

1. Writing to the database.
2. Publishing an event to Kafka.

These operations are not automatically part of the same atomic transaction.

Consider the following scenarios.

**Scenario A: Database succeeds, Kafka fails**

```
Order Service
     |
     v
Update Database
     |
     v
SUCCESS
     |
     v
Publish Kafka Event
     |
     v
FAILURE
```

Result:

- Database contains the updated order.
- Kafka does not contain the event.
- Other services never learn about the order update.

Your system has become inconsistent.

**Scenario B: Kafka succeeds, database fails**

```
Order Service
     |
     v
Publish Kafka Event
     |
     v
SUCCESS
     |
     v
Update Database
     |
     v
FAILURE
```

Result:

- Kafka contains an event saying the order was paid.
- Database still says the order is not paid.

Now consumers are processing an event for a change that never actually happened.

This is the dual write problem.

You may remember that we studied the Outbox Pattern in Topic 39. The Outbox Pattern addresses this problem by storing the event in the same database transaction as the business data.

CDC provides another way to capture and distribute database changes.

## **3. How CDC solves this problem**

Instead of asking the application to publish events explicitly, CDC observes the database itself.

```
                  Order Service
                       |
                       v
                 Orders Database
                       |
                       v
                 Database Changes
                       |
                       v
                    CDC Tool
                       |
                       v
                      Kafka
                       |
          +------------+------------+
          |            |            |
          v            v            v
     Notification  Analytics   Inventory
       Service      Service     Service
```

The flow:

1. Order Service updates an order.
2. The database commits the transaction.
3. The database records the change in its transaction log.
4. CDC reads the transaction log.
5. CDC identifies the changed record.
6. CDC converts the change into an event.
7. The event is published to Kafka.
8. Other services consume the event.

Notice something important:

The Order Service only needs to perform its normal database operation.

```
@Transactional
public void updateOrderStatus(Long orderId) {

    Order order = orderRepository.findById(orderId)
            .orElseThrow();

    order.setStatus("PAID");

    orderRepository.save(order);
}
```

There is no explicit Kafka publishing in this method.

CDC independently detects the committed database change.

This eliminates the specific dual-write problem between the business database update and a separate application-level Kafka publish, provided the CDC pipeline is configured correctly.

## **4. Different approaches to implementing CDC**

There are three common approaches to implementing CDC.

1. Query-based CDC (Polling)
2. Trigger-based CDC
3. Log-based CDC

Let's understand each one.

### **4.1 Query-based CDC (Polling)**

In this approach, a separate process periodically queries the database to identify modified records.

For example, consider an `orders` table:

| order_id | status  | updated_at |
| -------- | ------- | ---------- |
| 101      | CREATED | 10:00      |
| 102      | PAID    | 10:05      |
| 103      | SHIPPED | 10:10      |

The CDC process maintains a timestamp representing the last time it checked for changes.

Suppose the last processed timestamp was `10:05`.

It executes:

```
SELECT *
FROM orders
WHERE updated_at > '10:05';
```

It discovers that order 103 was updated.

It then publishes the change to Kafka.

The process repeats periodically.

**Architecture:**

```
             Database
                 |
                 v
          Orders Table
                 |
                 v
          CDC Polling Job
                 |
           Query updated_at
                 |
                 v
              Kafka
                 |
                 v
             Consumers
```

Example Java implementation:

```
@Scheduled(fixedDelay = 5000)
public void captureChanges() {

    List<Order> updatedOrders =
            orderRepository.findUpdatedAfter(lastProcessedTime);

    for (Order order : updatedOrders) {

        kafkaTemplate.send(
                "order-events",
                order.getId().toString(),
                order
        );
    }

    lastProcessedTime = LocalDateTime.now();
}
```

This is a simplified example. A production implementation needs durable checkpoints and careful handling of records with identical timestamps, retries, and failures.

**Advantages:**

- Easy to implement.
- Does not require database transaction-log access.
- Works with many relational databases.
- Relatively easy to understand and debug.

**Disadvantages:**

- Continuous database polling creates additional load.
- Changes are detected only when the next polling cycle runs.
- Hard to capture deleted records using only an `updated_at` column.
- Can miss changes if checkpoint handling is incorrect.
- Does not naturally capture every intermediate update.

For example:

```
10:00 - Order status = CREATED
10:01 - Order status = PAID
10:02 - Order status = SHIPPED
10:05 - CDC polling executes
```

If the polling query only retrieves the current database state, it may capture only:

```
Order status = SHIPPED
```

The intermediate `PAID` state is lost.

**When to use it:**

- Small applications.
- Simple synchronization requirements.
- Systems where a few seconds of delay are acceptable.
- Databases where log-based CDC is unavailable or difficult to configure.

### **4.2 Trigger-based CDC**

In this approach, database triggers capture changes whenever an INSERT, UPDATE, or DELETE operation happens.

A database trigger is a piece of SQL logic that automatically executes when a particular database operation occurs.

For example, suppose we have two tables:

```
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    status VARCHAR(50),
    amount DECIMAL(10,2)
);
```

And a CDC tracking table:

```
CREATE TABLE order_changes (
    id BIGINT PRIMARY KEY,
    order_id BIGINT,
    operation VARCHAR(20),
    old_status VARCHAR(50),
    new_status VARCHAR(50),
    created_at TIMESTAMP
);
```

Now create a trigger:

```
CREATE TRIGGER order_update_trigger
AFTER UPDATE ON orders
FOR EACH ROW
INSERT INTO order_changes (
    id,
    order_id,
    operation,
    old_status,
    new_status,
    created_at
)
VALUES (
    NEXT VALUE FOR order_changes_seq,
    NEW.order_id,
    'UPDATE',
    OLD.status,
    NEW.status,
    CURRENT_TIMESTAMP
);
```

*Note: Trigger syntax differs across database engines; this example illustrates the concept rather than a portable SQL definition.*

Now suppose the application executes:

```
UPDATE orders
SET status = 'PAID'
WHERE order_id = 101;
```

The trigger automatically inserts a corresponding record into `order_changes`.

```
              Order Service
                   |
                   v
              Orders Table
                   |
                   v
              DB Trigger
                   |
                   v
            Order Changes Table
                   |
                   v
             CDC Polling Job
                   |
                   v
                 Kafka
```

The CDC process can periodically read the `order_changes` table and publish events.

**Advantages:**

- Captures inserts, updates, and deletes.
- Can capture old and new values.
- Changes are recorded transactionally with the original database operation.
- Does not require reading database transaction logs.

**Disadvantages:**

- Adds additional work to database transactions.
- Can affect application write performance.
- Trigger management becomes complicated as the application grows.
- Business database schema becomes coupled with CDC implementation.
- Database-specific trigger syntax can reduce portability.

**When to use it:**

- Systems where database triggers are acceptable.
- Legacy systems.
- When transaction-log access is unavailable.
- When a dedicated audit/change table is already part of the design.

### **4.3 Log-based CDC**

Most important approach

This is the approach you should understand particularly well for system design interviews.

Instead of repeatedly querying tables or creating triggers, log-based CDC reads the database's transaction log.

Most relational databases maintain logs that record changes made by transactions.

Examples:

| Database   | Relevant log          |
| ---------- | --------------------- |
| PostgreSQL | Write-Ahead Log (WAL) |
| MySQL      | Binary Log (Binlog)   |
| SQL Server | Transaction Log       |
| Oracle     | Redo Log              |

These logs exist primarily to support database recovery, replication, and durability.

CDC tools can consume the changes recorded in these logs.

Let's understand how.

## **5. Understanding Log-based CDC internally**

Consider a PostgreSQL database containing an `orders` table.

Initially:

| order_id | status  | amount |
| -------- | ------- | ------ |
| 101      | CREATED | 500    |
| 102      | CREATED | 800    |

The Order Service executes:

```
UPDATE orders
SET status = 'PAID'
WHERE order_id = 101;
```

What happens internally?

### **Step 1: Application executes a database transaction**

```
BEGIN;

UPDATE orders
SET status = 'PAID'
WHERE order_id = 101;

COMMIT;
```

### **Step 2: Database records the change in its transaction log**

PostgreSQL writes relevant changes into its Write-Ahead Log (WAL).

Conceptually, the log contains information similar to:

```
Transaction ID: 5001

Operation: UPDATE
Table: orders
Primary Key: 101

Before:
    status = CREATED

After:
    status = PAID
```

The actual WAL is a binary, low-level database log. It is not necessarily a human-readable stream of SQL statements or JSON records.

The important concept is that the database records enough information for the CDC mechanism to identify committed changes.

### **Step 3: CDC reads the transaction log**

A CDC connector continuously reads the database log.

```
             PostgreSQL
                  |
                  v
              WAL Log
                  |
                  v
             CDC Connector
```

The connector maintains a position in the log.

For PostgreSQL, this is represented using a Log Sequence Number (LSN).

For MySQL, the equivalent tracking information commonly includes the binlog file and position, or GTID.

The connector remembers how far it has processed.

For example:

```
Last processed LSN = 0/16B6C50

New changes:
    LSN = 0/16B6D20
    LSN = 0/16B6E40
    LSN = 0/16B6F10
```

The connector reads changes after its last successfully processed position.

### **Step 4: CDC converts database changes into events**

The connector converts low-level database changes into structured events.

For example:

```
{
  "before": {
    "order_id": 101,
    "status": "CREATED",
    "amount": 500
  },
  "after": {
    "order_id": 101,
    "status": "PAID",
    "amount": 500
  },
  "source": {
    "database": "ecommerce",
    "table": "orders"
  },
  "op": "u"
}
```

Common operation codes in Debezium include:

| Operation | Code | Meaning       |
| --------- | ---- | ------------- |
| Create    | `c`  | Insert        |
| Read      | `r`  | Snapshot read |
| Update    | `u`  | Update        |
| Delete    | `d`  | Delete        |

The exact event envelope and available before/after fields depend on the connector and database configuration.

### **Step 5: CDC publishes events to Kafka**

The CDC connector publishes the change events to Kafka topics.

For example:

```
ecommerce.public.orders
```

A topic might contain:

```
Partition 0:

Event 1: Order 101 CREATED
Event 2: Order 102 CREATED
Event 3: Order 101 PAID
Event 4: Order 102 PAID
```

The actual topic naming convention is configurable.

### **Step 6: Other services consume the events**

```
                  Kafka
                    |
          ecommerce.public.orders
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Inventory  Analytics  Notification
        Service    Service    Service
```

Each consumer can process the event independently.

For example:

**Notification Service**

```
@KafkaListener(topics = "ecommerce.public.orders")
public void consumeOrderChange(OrderChangeEvent event) {

    if ("PAID".equals(event.getAfter().getStatus())) {
        sendPaymentConfirmation(event.getAfter().getOrderId());
    }
}
```

**Analytics Service**

It can update its sales statistics when an order's status changes to `PAID`.

**Important:** The example assumes an application-specific event model has already been mapped from the Debezium envelope.

## **6. CDC using Kafka Connect and Debezium**

Now let's connect the theory to actual technologies.

Two important components are:

- Apache Kafka Connect
- Debezium

### **6.1 What is Kafka Connect?**

Apache Kafka Connect is a framework used to move data between Kafka and external systems.

For example:

```
PostgreSQL → Kafka
Kafka → Elasticsearch
Kafka → S3
Kafka → Another Database
```

Kafka Connect provides a standardized framework for these integrations.

It supports two types of connectors.

**Source Connector**

Reads data from an external system and sends it to Kafka.

```
Database → Source Connector → Kafka
```

**Sink Connector**

Reads data from Kafka and writes it to an external system.

```
Kafka → Sink Connector → Database
```

In CDC architecture, we primarily use a source connector.

### **6.2 What is Debezium?**

Debezium is an open-source CDC platform.

It provides database-specific connectors that capture changes from databases.

For example:

- PostgreSQL connector.
- MySQL connector.
- SQL Server connector.
- Oracle connector.
- MongoDB connector.

Debezium integrates with Kafka Connect and can publish database changes to Kafka.

### **6.3 Complete architecture**

[Day 38: Change Data Capture with Debezium - by sysdai](https://images.openai.com/static-rsc-4/AVMomeDSnDm7yCvvnGKf3xEkKWscomxOz58PfMjDpFVgVCwGWf_TmXtwU_d8N4oa9OCl7IBaCeiUR5NpGi_-EcSjQtvyHags3v68Y61PiIyvCa_ZJ9LCbH4biAMx6szm-GW4VheD4KEXMWfjht_PohlXx0Soi9gvuTezWE0ZZpI?purpose=inline)

[handsonkafka.substack.com](https://handsonkafka.substack.com/p/day-38-change-data-capture-with-debezium?utm_source=chatgpt.com)

```
                 Order Service
                      |
                      v
                PostgreSQL DB
                      |
                      v
                    WAL
                      |
                      v
             Kafka Connect Worker
                      |
                      v
              Debezium Connector
                      |
                      v
                    Kafka
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Inventory   Analytics   Notification
       Service     Service      Service
```

Let's understand the responsibilities.

| Component     | Responsibility                                       |
| ------------- | ---------------------------------------------------- |
| PostgreSQL    | Stores business data                                 |
| WAL           | Records database changes                             |
| Kafka Connect | Runs and manages connector tasks                     |
| Debezium      | Reads database changes and converts them into events |
| Kafka         | Stores and distributes events                        |
| Consumers     | Process events independently                         |

One important distinction: Debezium is not the same thing as Kafka Connect.

Kafka Connect is the integration framework. Debezium provides CDC connector implementations that run within that framework.

### **6.4 Example Debezium PostgreSQL configuration**

A simplified connector configuration could look like this:

```
{
  "name": "orders-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "localhost",
    "database.port": "5432",
    "database.user": "debezium",
    "database.password": "password",
    "database.dbname": "ecommerce",
    "topic.prefix": "ecommerce",
    "plugin.name": "pgoutput",
    "slot.name": "orders_slot",
    "publication.autocreate.mode": "filtered",
    "table.include.list": "public.orders"
  }
}
```

This tells Debezium:

1. Connect to PostgreSQL.
2. Read changes using the `pgoutput` logical decoding plugin.
3. Monitor the `public.orders` table.
4. Publish changes to Kafka using the configured topic prefix.

For this to work, PostgreSQL must have logical replication configured appropriately, and the Debezium user needs the required permissions.

### **6.5 What is a database snapshot?**

Suppose you introduce CDC to an existing production database.

Your database already contains:

| order_id | status  |
| -------- | ------- |
| 101      | PAID    |
| 102      | SHIPPED |
| 103      | CREATED |

If CDC starts reading only new transaction-log changes, it will not automatically know about all existing records.

This creates a problem.

Consumers might need the complete existing database state, not just future changes.

This is where an initial snapshot comes in.

**A snapshot is an initial read of existing database records before or while CDC begins streaming new changes.**

The general process is:

```
       Existing Database
              |
              v
       Initial Snapshot
              |
              v
         Publish Records
              |
              v
             Kafka
              |
              v
       Start Streaming Changes
              |
              v
         Continue Publishing
```

Debezium supports snapshot modes and coordinates the initial snapshot with subsequent log streaming to avoid gaps.

The events captured during the initial snapshot commonly have operation code `r` (read).

After the snapshot, CDC continues capturing new changes.

This means consumers can build an initial representation of the database and then keep it updated.

## **7. CDC architecture in a microservices system**

Let's consider a practical example.

Imagine an e-commerce application with three microservices:

1. Order Service
2. Payment Service
3. Inventory Service

Each service owns its database.

```
+-------------------+
|   Order Service   |
+-------------------+
         |
         v
   Orders Database
         |
         v
        CDC
         |
         v
       Kafka
         |
         +---------------------+
         |                     |
         v                     v
   Analytics Service    Notification Service
```

Suppose an order is created.

The Order Service executes:

```
INSERT INTO orders (
    order_id,
    customer_id,
    status,
    amount
)
VALUES (
    101,
    5001,
    'CREATED',
    500
);
```

CDC captures the INSERT and publishes it.

```
{
  "op": "c",
  "after": {
    "order_id": 101,
    "customer_id": 5001,
    "status": "CREATED",
    "amount": 500
  }
}
```

Now imagine another service needs to maintain a read-only view of orders.

For example, an Analytics Service maintains:

```
analytics_orders
```

It consumes CDC events and updates its own database.

```
         Order Service
               |
               v
         Orders DB
               |
               v
              CDC
               |
               v
             Kafka
               |
               v
        Analytics Service
               |
               v
        Analytics Database
```

This creates a loosely coupled architecture.

The Order Service does not need to know:

- Which services consume its changes.
- How many consumers exist.
- Where their databases are.
- How they process the events.

It simply writes to its own database.

CDC and Kafka take care of distributing the changes.

### **An important architectural consideration**

CDC captures database-level changes, not necessarily meaningful business events.

For example, consider this database operation:

```
UPDATE orders
SET status = 'PAID'
WHERE order_id = 101;
```

CDC can tell us that a row was updated.

But it does not automatically know the business meaning:

```
OrderPaymentCompleted
```

Similarly, an UPDATE might be caused by:

- A user action.
- A scheduled job.
- A data correction.
- An administrative operation.
- A migration script.

All these operations can produce database changes.

Therefore, consumers should not blindly interpret every database update as a business event.

This is one of the most important design considerations when using CDC.

## **8. CDC vs Outbox Pattern**

This is particularly important because you have just completed Topic 39.

Both CDC and the Outbox Pattern are commonly used to reliably publish events from a database.

However, they solve the problem differently.

### **Outbox Pattern**

In the Outbox Pattern, the application explicitly creates an event and stores it in an outbox table in the same transaction as the business data.

Example:

```
          Order Service
                |
                v
          DB Transaction
                |
          +-----+------+
          |            |
          v            v
      Orders Table  Outbox Table
          |            |
          +-----+------+
                |
              COMMIT
                |
                v
          Outbox Publisher
                |
                v
              Kafka
```

The application controls the event creation.

For example:

```
@Transactional
public void payOrder(Long orderId) {

    Order order = orderRepository.findById(orderId)
            .orElseThrow();

    order.setStatus("PAID");

    orderRepository.save(order);

    OutboxEvent event = new OutboxEvent(
            UUID.randomUUID().toString(),
            "OrderPaymentCompleted",
            orderId
    );

    outboxRepository.save(event);
}
```

The important part is that both database writes happen in the same transaction.

If the transaction rolls back, neither change is committed.

### **CDC**

In CDC, the application does not need to create an event explicitly.

Instead, the CDC connector observes database changes.

```
          Order Service
                |
                v
          Orders Database
                |
                v
              WAL
                |
                v
          Debezium CDC
                |
                v
              Kafka
```

### **Comparison**

| Aspect              | Outbox Pattern                                            | Direct CDC                                   |
| ------------------- | --------------------------------------------------------- | -------------------------------------------- |
| Event creation      | Application                                               | CDC captures DB changes                      |
| Business meaning    | Explicitly defined                                        | Must be inferred or mapped                   |
| Database changes    | Business data + outbox record                             | Monitored database changes                   |
| Application changes | Requires outbox implementation                            | Usually no event-publishing code             |
| Coupling            | Application knows event contract                          | Consumers may become coupled to DB schema    |
| Event granularity   | Business events                                           | Row-level changes                            |
| Reliability         | Atomic DB transaction for business data and outbox record | Reads committed changes from transaction log |
| Infrastructure      | Outbox publisher or CDC connector                         | CDC connector                                |

### **Can we combine CDC and the Outbox Pattern?**

Absolutely!

In fact, this is a very common architecture.

Instead of implementing a custom polling job to read the outbox table, we can use Debezium to monitor it.

```
              Order Service
                    |
                    v
              DB Transaction
                    |
              +-----+------+
              |            |
              v            v
         Orders Table  Outbox Table
                           |
                           v
                          WAL
                           |
                           v
                    Debezium CDC
                           |
                           v
                         Kafka
                           |
                           v
                       Consumers
```

The application writes meaningful business events into the outbox table.

Debezium captures changes to that table and publishes them to Kafka.

This gives us two benefits:

1. The application explicitly controls which business events are created.
2. CDC handles reliably transferring those events to Kafka.

For example, the outbox record could contain:

```
{
  "eventId": "evt-1001",
  "aggregateType": "Order",
  "aggregateId": "101",
  "eventType": "OrderPaymentCompleted",
  "payload": {
    "orderId": 101,
    "amount": 500
  }
}
```

Debezium can also use an Outbox Event Router transformation to convert outbox records into appropriately structured Kafka events.

**My recommendation:** Understand direct CDC and the Outbox Pattern as separate concepts, but remember that combining them is often a strong architectural choice.

## **9. CDC vs Event Sourcing**

These two concepts are sometimes confused because both involve capturing changes over time.

However, they are fundamentally different.

### **Event Sourcing**

In Event Sourcing, the application stores every business event as the primary source of truth.

Instead of storing only the current state of an entity, it stores the sequence of events that produced that state.

For example, an order might have these events:

```
OrderCreated
      |
      v
PaymentCompleted
      |
      v
OrderPacked
      |
      v
OrderShipped
      |
      v
OrderDelivered
```

The current order status is calculated by replaying these events.

For example:

```
OrderCreated       → status = CREATED
PaymentCompleted   → status = PAID
OrderPacked        → status = PACKED
OrderShipped       → status = SHIPPED
```

The event history is the source of truth.

### **CDC**

In CDC, the database is generally the source of truth.

CDC observes changes to the database and publishes those changes to other systems.

For example:

```
Database State:

CREATED
   |
   v
PAID
   |
   v
SHIPPED
```

CDC captures the database changes and distributes them.

### **Comparison**

| Aspect            | CDC                               | Event Sourcing                           |
| ----------------- | --------------------------------- | ---------------------------------------- |
| Source of truth   | Usually current database state    | Event store                              |
| Primary purpose   | Capture and distribute DB changes | Store business history                   |
| Event creation    | Derived from database changes     | Explicitly created by application        |
| Business meaning  | Not guaranteed                    | Business-oriented                        |
| Current state     | Stored in database                | Reconstructed from events or projections |
| Historical events | Depends on retained logs/history  | Core part of the design                  |
| Complexity        | Moderate                          | Higher                                   |

**Remember:**

CDC asks:

> What changed in the database?

Event Sourcing asks:

> What business events happened to this entity?

They can also coexist in the same architecture.

## **10. Important challenges in CDC**

CDC sounds straightforward, but production systems have several challenges.

These are particularly important for system design interviews.

### **10.1 Duplicate Events**

Suppose Debezium reads a database change and publishes it to Kafka.

```
CDC Connector
     |
     v
Publish Event to Kafka
     |
     v
Kafka SUCCESS
     |
     v
Connector crashes before saving its offset
```

When the connector restarts, it may read the same database change again.

```
First attempt:
    Order 101 PAID

Second attempt:
    Order 101 PAID
```

Now Kafka contains duplicate events.

This is possible because publishing an event and persisting the connector's processing position are separate operations.

Therefore, CDC consumers should be designed to handle duplicate events.

**Solution: Idempotent consumers**

One common approach is to include a unique event identifier.

```
{
  "eventId": "evt-1001",
  "orderId": 101,
  "status": "PAID"
}
```

The consumer maintains a record of processed event IDs.

```
@Transactional
public void process(OrderEvent event) {

    if (processedEventRepository.existsById(event.getEventId())) {
        return;
    }

    updateOrderProjection(event);

    processedEventRepository.save(
            new ProcessedEvent(event.getEventId())
    );
}
```

Both the business update and processed-event record should be committed in the same local database transaction.

This prevents the same event from being applied repeatedly.

### **10.2 Event Ordering**

Consider an order whose status changes three times:

```
Order 101:

CREATED
   |
   v
PAID
   |
   v
SHIPPED
```

The CDC system captures:

```
Event 1: CREATED
Event 2: PAID
Event 3: SHIPPED
```

Ideally, consumers should process them in the same order.

But distributed processing can introduce ordering challenges.

For example:

```
Event 1 → Consumer A
Event 2 → Consumer B
Event 3 → Consumer C
```

If these consumers update the same projection independently, the final state might become incorrect.

**How can we preserve ordering?**

In Kafka, messages within a single partition are ordered.

Therefore, use the entity's primary key as the Kafka message key.

For example:

```
kafkaTemplate.send(
    "order-events",
    String.valueOf(orderId),
    event
);
```

All events for order 101 will normally go to the same partition, assuming the topic's partitioning configuration remains compatible.

This preserves their partition order.

Important distinction:

- Kafka guarantees ordering within a partition.
- Kafka does not guarantee global ordering across all partitions.
- Multiple consumer threads processing records concurrently can introduce application-level ordering problems.
- Ordering across database transactions also requires careful consideration of how the connector and database expose transaction changes.

### **10.3 Handling Deletes**

Consider:

```
DELETE FROM orders
WHERE order_id = 101;
```

After the deletion, the row no longer exists.

How does CDC communicate that to consumers?

It publishes a delete event.

A simplified Debezium delete event looks like:

```
{
  "before": {
    "order_id": 101,
    "status": "PAID"
  },
  "after": null,
  "op": "d"
}
```

Consumers can use this event to delete the corresponding record from their own databases or projections.

**Important Kafka detail:**

Debezium can also publish a tombstone record after a delete event.

A tombstone is a Kafka record with the same key and a null value.

It is particularly useful with Kafka log compaction because it indicates that a previously existing key should eventually be removed from the compacted topic.

Do not confuse a Debezium delete event with its subsequent Kafka tombstone record.

### **10.4 Database Schema Changes**

Suppose your original database table looks like this:

```
CREATE TABLE orders (
    order_id BIGINT,
    status VARCHAR(50)
);
```

Now you add a new column:

```
ALTER TABLE orders
ADD COLUMN payment_method VARCHAR(50);
```

Your CDC connector must handle this schema change.

Questions to consider:

- Can the connector detect the schema change?
- Will existing consumers understand the new field?
- Will old consumers continue working?
- Does the event schema need to evolve?

For example, the new event might contain:

```
{
  "order_id": 101,
  "status": "PAID",
  "payment_method": "CARD"
}
```

A consumer expecting the old schema should ideally continue working.

This is why schema evolution and backward compatibility are important.

When using Kafka with Debezium, schema management can be handled with schema formats and, where applicable, a Schema Registry.

### **10.5 CDC Connector Failure**

Imagine your PostgreSQL database continues receiving updates, but the Debezium connector becomes unavailable.

```
Order Service
     |
     v
PostgreSQL
     |
     v
WAL
     |
     v
Debezium Connector
     |
     X
   FAILURE
```

The database continues operating.

The connector cannot publish changes while it is down.

When it recovers, it can resume from its previously stored position and process the accumulated changes, provided the required database log records are still retained and available.

However, if the required WAL or binlog records are removed before the connector catches up, recovery may require a new snapshot or another recovery procedure.

**Important operational consideration:**

CDC systems require sufficient database log retention.

For PostgreSQL, logical replication slots can retain WAL needed by consumers.

If a connector stops consuming for too long, the retained WAL can grow significantly and consume disk space.

Therefore, monitor:

- Connector availability.
- Connector processing lag.
- Replication slot status.
- WAL/binlog retention.
- Kafka publishing failures.
- Kafka topic storage.

### **10.6 Initial Snapshot and Large Databases**

Imagine a database containing 500 million records.

Starting CDC with an initial snapshot can be expensive.

The snapshot may:

- Consume database resources.
- Generate a large volume of Kafka messages.
- Take considerable time.
- Increase the workload on consumers.

You need to plan initial snapshots carefully.

For example:

- Snapshot only required tables.
- Use appropriate snapshot modes.
- Monitor database load.
- Ensure Kafka has enough capacity.
- Ensure consumers can handle the initial data volume.

## **11. CDC and Eventual Consistency**

CDC is frequently used to implement eventually consistent architectures.

Consider two databases:

```
             Order Service
                  |
                  v
             Orders DB
                  |
                  v
                 CDC
                  |
                  v
                Kafka
                  |
                  v
            Analytics Service
                  |
                  v
             Analytics DB
```

Suppose the Order Service updates an order.

At time T1:

```
Orders DB:
Order 101 = PAID

Analytics DB:
Order 101 = CREATED
```

At this moment, the databases are inconsistent.

At time T2:

CDC publishes the event to Kafka.

At time T3:

Analytics Service consumes the event.

At time T4:

```
Orders DB:
Order 101 = PAID

Analytics DB:
Order 101 = PAID
```

Now both databases are consistent.

This is eventual consistency.

The key idea:

**The secondary database may temporarily contain stale data, but it eventually catches up if changes are successfully delivered and processed.**

This is especially useful when building:

- Search indexes.
- Analytics databases.
- Reporting systems.
- Read replicas or materialized projections.
- Data warehouses.

### **What if the consumer is slow?**

Suppose the database generates 10,000 events per second, but the consumer processes only 5,000 events per second.

The backlog increases by approximately 5,000 events per second.

This is called consumer lag.

A production CDC architecture must consider:

- Kafka partition count.
- Consumer concurrency.
- Processing capacity.
- Event size.
- Database write throughput.
- Backlog recovery time.

CDC does not automatically guarantee that all downstream systems remain up to date in real time.

## **12. CDC real-world use cases**

Let's look at some practical examples.

### **Use Case 1: Database synchronization**

Suppose an organization has two databases.

```
Production PostgreSQL
         |
         v
        CDC
         |
         v
     Kafka
         |
         v
 Reporting Database
```

Whenever production data changes, CDC publishes the changes to Kafka.

A consumer updates the reporting database.

This avoids repeatedly querying the production database for reporting purposes.

### **Use Case 2: Elasticsearch synchronization**

Suppose your application stores product information in PostgreSQL but uses Elasticsearch for search.

```
       Product Service
              |
              v
        PostgreSQL
              |
              v
             CDC
              |
              v
            Kafka
              |
              v
     Elasticsearch Consumer
              |
              v
        Elasticsearch
```

When a product is updated in PostgreSQL, CDC publishes the change.

The Elasticsearch consumer updates the search index.

This keeps your search index synchronized with your primary database.

Remember that Elasticsearch might temporarily show stale information because synchronization is asynchronous.

### **Use Case 3: Data Warehouse and Analytics**

Imagine an e-commerce application.

It has separate databases for:

- Orders.
- Payments.
- Customers.
- Inventory.

You want to build a central analytics platform.

```
    Orders DB       Payments DB
        |                |
        v                v
       CDC              CDC
        |                |
        +-------+--------+
                |
                v
              Kafka
                |
                v
          Data Processing
                |
                v
          Data Warehouse
                |
                v
             Reports
```

CDC captures changes from multiple databases and makes them available for analytical processing.

This reduces the need to run heavy analytical queries against transactional databases.

### **Use Case 4: Cache synchronization**

Suppose an application uses Redis as a cache.

The database is the source of truth.

Whenever a product is updated:

```
PostgreSQL
    |
    v
   CDC
    |
    v
  Kafka
    |
    v
Cache Consumer
    |
    v
  Redis
```

The consumer can invalidate or update the Redis entry.

For example:

```
@KafkaListener(topics = "product-events")
public void handleProductChange(ProductChangeEvent event) {

    redisTemplate.delete(
        "product:" + event.getProductId()
    );
}
```

This helps keep cached data synchronized with the database.

However, cache synchronization requires care.

For example, a delayed invalidation event could arrive after a newer cache value has been written. Version checks or other coordination mechanisms may be needed to prevent stale data from replacing fresh data.

## **13. CDC vs Database Replication**

Another important distinction.

You already studied database replication earlier in your database roadmap.

They are related concepts, but their purposes are different.

### **Database Replication**

Replication maintains copies of a database.

```
       Primary Database
               |
               v
       Replica Database
```

The purpose is generally:

- High availability.
- Read scaling.
- Disaster recovery.
- Database redundancy.

### **CDC**

CDC captures database changes and exposes them to other systems.

```
       Primary Database
               |
               v
              CDC
               |
               v
             Kafka
               |
         +-----+-----+
         |           |
         v           v
    Elasticsearch  Analytics
```

### **Comparison**

| Aspect      | Database Replication     | CDC                                           |
| ----------- | ------------------------ | --------------------------------------------- |
| Purpose     | Maintain database copies | Distribute database changes                   |
| Output      | Another database         | Events or change records                      |
| Typical use | HA and read scaling      | Integration and synchronization               |
| Consumer    | Database replica         | Kafka consumers, applications, data platforms |
| Data        | Database state           | Individual changes                            |

Both can use database transaction logs internally.

However, database replication and CDC solve different architectural problems.

## **14. CDC guarantees: What can we actually expect?**

This is a good interview discussion.

A common misconception is that CDC automatically guarantees exactly-once delivery.

It does not.

Consider this sequence:

```
1. Database commits transaction.
2. CDC reads transaction log.
3. CDC publishes event to Kafka.
4. CDC saves its processing offset.
```

There can be failures between these steps.

For example:

```
1. Database commits transaction.
2. CDC reads transaction log.
3. CDC publishes event to Kafka.
4. Connector crashes.
5. Offset was not saved.
6. Connector restarts.
7. Same event is published again.
```

This produces duplicate events.

Therefore, the system must be designed around the actual guarantees of its CDC connector and Kafka configuration.

A useful way to think about it:

| Area                  | Consideration                                              |
| --------------------- | ---------------------------------------------------------- |
| Database commit       | Captured changes should represent committed transactions   |
| CDC processing        | Checkpoint/offset tracking is required                     |
| Kafka publishing      | Retries can produce duplicates                             |
| Consumer processing   | Idempotency is important                                   |
| Ordering              | Usually guaranteed within a Kafka partition                |
| End-to-end processing | Must be designed carefully; not automatically exactly once |

### **How to build a reliable CDC architecture**

I would generally recommend:

1. Use log-based CDC.
2. Use Kafka as the event transport.
3. Use stable record keys.
4. Make consumers idempotent.
5. Monitor CDC lag.
6. Configure appropriate database log retention.
7. Handle schema evolution.
8. Provide a recovery strategy for connector failures.
9. Use event IDs or database transaction metadata where appropriate.
10. Monitor consumer lag and failed event processing.

## **15. When should you use CDC?**

CDC is particularly useful when:

- Multiple systems need to receive database changes.
- You need to synchronize databases.
- You want to update Elasticsearch from a relational database.
- You want to build analytics pipelines.
- You want to distribute changes without modifying every application write path.
- You need to integrate legacy applications with event-driven systems.
- You want to build read models for CQRS.

### **When should you avoid CDC?**

CDC may not be the right choice when:

- You need meaningful business events rather than raw database changes.
- The database does not expose suitable change logs.
- The team cannot operate the additional infrastructure.
- The change volume is very small and a simpler integration is sufficient.
- Consumers should not be coupled to internal database structures.
- You need synchronous business workflow execution.

For example, if a Payment Service needs to initiate a business operation immediately after an order is paid, do not assume that a CDC event is a replacement for a synchronous business workflow.

CDC is primarily an asynchronous data-change distribution mechanism.

## **16. Putting everything together: Complete CDC architecture**

Let's take one final example combining the concepts we've discussed.

Imagine an e-commerce system with:

- Order Service
- PostgreSQL
- Debezium
- Kafka
- Inventory Service
- Notification Service
- Analytics Service
- Elasticsearch

**Complete architecture**

```
                   Client
                     |
                     v
                Order Service
                     |
                     v
                PostgreSQL
                     |
              +------+------+
              |             |
              v             v
         Orders Table    Transaction Log
                            (WAL)
                              |
                              v
                       Debezium Connector
                              |
                              v
                        Kafka Connect
                              |
                              v
                            Kafka
                              |
            +-----------------+-----------------+
            |                 |                 |
            v                 v                 v
       Inventory         Notification        Analytics
        Service            Service            Service
            |                 |                 |
            v                 v                 v
       Inventory DB      Notification DB    Analytics DB

                              |
                              v
                       Elasticsearch
```

Let's walk through a complete business scenario.

**Step 1:** Customer places an order.

Order Service inserts a record into PostgreSQL.

```
INSERT INTO orders
(order_id, status, amount)
VALUES
(101, 'CREATED', 500);
```

**Step 2:** PostgreSQL commits the transaction and records the change in WAL.

**Step 3:** Debezium reads the committed change from WAL.

**Step 4:** Debezium converts it into a structured event.

**Step 5:** Kafka receives the event.

**Step 6:** Multiple consumers independently process the event.

- Inventory Service updates its inventory-related data.
- Notification Service sends an order confirmation.
- Analytics Service updates its reporting data.
- Elasticsearch updates its searchable representation.

**Step 7:** Later, the customer pays for the order.

```
UPDATE orders
SET status = 'PAID'
WHERE order_id = 101;
```

CDC captures this update and distributes another event.

All downstream systems can react accordingly.

The key architectural advantage is that the Order Service does not need to know about all these downstream consumers.

## **17. Important interview questions and answers**

These are the questions I would prepare after studying CDC.

### **Q1. What is Change Data Capture?**

CDC is a technique used to capture INSERT, UPDATE, and DELETE operations performed on a database and make those changes available to external systems.

It is commonly used for database synchronization, event-driven architectures, analytics, and search indexing.

### **Q2. Why do we need CDC?**

CDC eliminates the need for applications to explicitly publish every database change to downstream systems.

It also helps build asynchronous integrations without tightly coupling services.

### **Q3. What is log-based CDC?**

Log-based CDC reads database transaction logs such as PostgreSQL WAL or MySQL Binlog to identify committed changes.

It generally has less overhead on application queries compared with polling or trigger-based approaches.

### **Q4. What is Debezium?**

Debezium is an open-source CDC platform that captures database changes using database-specific connectors.

It commonly integrates with Kafka Connect to publish changes to Kafka topics.

### **Q5. What is Kafka Connect?**

Kafka Connect is a framework for integrating Kafka with external systems.

It supports source connectors, which bring data into Kafka, and sink connectors, which export data from Kafka.

### **Q6. How does CDC solve the dual-write problem?**

CDC captures committed database changes directly from the database transaction log.

The application does not need to separately publish an event to Kafka after updating the database.

This avoids the specific failure scenario where the database commit succeeds but an independently executed Kafka publish fails.

### **Q7. Does CDC guarantee exactly-once delivery?**

No, not automatically.

Connector failures and offset management can result in duplicate events.

Consumers should be idempotent, and the complete delivery and processing guarantees must be evaluated across the database, CDC connector, Kafka, and consumer.

### **Q8. What happens if the CDC connector goes down?**

The database continues operating.

Changes accumulate in the transaction log, subject to database retention and replication-slot constraints.

When the connector recovers, it can resume from its stored position if the required log records are still available.

Otherwise, recovery may require a new snapshot or another recovery procedure.

### **Q9. How does CDC handle existing database records?**

Through an initial snapshot.

The CDC connector reads existing records and publishes them before continuing with new database changes.

### **Q10. How do you maintain event ordering?**

Use the database record's primary key as the Kafka message key.

This generally sends changes for the same record to the same partition, preserving their order within that partition.

### **Q11. What is the difference between CDC and Outbox Pattern?**

CDC captures database changes automatically.

The Outbox Pattern explicitly stores business events in an outbox table within the same transaction as the business data.

Debezium can capture outbox records and publish them to Kafka.

### **Q12. What is the difference between CDC and Event Sourcing?**

CDC captures changes to an existing database.

Event Sourcing stores business events as the primary source of truth and reconstructs entity state from those events.

### **Q13. Can CDC capture DELETE operations?**

Yes. Log-based CDC can capture deletes from the database transaction log and publish delete events to downstream consumers.

### **Q14. What is CDC lag?**

CDC lag is the delay between a database change being committed and that change becoming available to downstream consumers.

High lag can result from connector issues, insufficient processing capacity, network problems, or high database write volume.

### **Q15. What is the difference between database replication and CDC?**

Database replication maintains copies of database state, whereas CDC exposes individual database changes for consumption by other systems.

## **18. Practical exercise for your Java + Spring Boot + Kafka background**

I recommend doing one small hands-on project after understanding the theory.

**Project: PostgreSQL CDC with Debezium and Kafka**

Recommended practical exercise

Build the following:

```
Spring Boot Application
         |
         v
    PostgreSQL
         |
         v
       Debezium
         |
         v
        Kafka
         |
         v
  Spring Boot Consumer
         |
         v
   Separate Database
```

### **Step 1: Create a Spring Boot application**

Create an `orders` table.

```
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_name VARCHAR(100),
    status VARCHAR(50),
    amount DECIMAL(10,2)
);
```

### **Step 2: Configure PostgreSQL for logical replication**

Enable logical replication and create an appropriate database user and permissions for Debezium.

### **Step 3: Run Kafka and Kafka Connect**

Use Docker Compose to run:

- PostgreSQL
- Kafka
- Kafka Connect with Debezium PostgreSQL connector

### **Step 4: Register the Debezium connector**

Configure it to monitor the `orders` table.

### **Step 5: Insert a record**

```
INSERT INTO orders
VALUES (101, 'John', 'CREATED', 500);
```

Verify that Kafka receives the corresponding CDC event.

### **Step 6: Update the record**

```
UPDATE orders
SET status = 'PAID'
WHERE id = 101;
```

Verify that Kafka receives an UPDATE event.

### **Step 7: Delete the record**

```
DELETE FROM orders
WHERE id = 101;
```

Verify that Kafka receives a DELETE event.

### **Step 8: Create a Spring Boot Kafka consumer**

Consume the CDC events and update another database.

This exercise will help you understand the complete flow rather than just the theoretical architecture.

## **19. Final revision notes**

These are the most important points to remember from Topic 40.

| Concept              | What to remember                                                  |
| -------------------- | ----------------------------------------------------------------- |
| CDC                  | Captures database changes                                         |
| Polling CDC          | Periodically queries modified records                             |
| Trigger CDC          | Uses database triggers to capture changes                         |
| Log-based CDC        | Reads database transaction logs                                   |
| WAL                  | PostgreSQL transaction log                                        |
| Binlog               | MySQL binary log                                                  |
| Kafka Connect        | Framework for integrating external systems with Kafka             |
| Debezium             | CDC platform with database connectors                             |
| Snapshot             | Captures existing database records                                |
| CDC offset           | Tracks the position processed in the database log                 |
| CDC lag              | Delay in propagating database changes                             |
| Idempotency          | Prevents duplicate events from causing duplicate effects          |
| Tombstone            | Kafka record with a key and null value, useful for log compaction |
| Outbox + CDC         | Reliable way to publish explicitly defined business events        |
| Eventual consistency | Downstream systems eventually reflect source database changes     |

### **The five things I want you to remember particularly well**

1. **CDC captures database changes without requiring application-level event publishing for every change.**
2. **Log-based CDC is the most important approach to understand in modern distributed architectures.**
3. **Debezium + Kafka Connect + Kafka is a widely used CDC architecture.**
4. **CDC captures database changes, not necessarily meaningful business events.**
5. **CDC can be combined with the Outbox Pattern to distribute explicitly defined business events reliably.**

## **20. Test your understanding**

Before moving to Topic 41 (Horizontal Scaling), try answering these questions without looking at the explanations above.

**CDC knowledge check**

0/6 answered

**1. An application updates PostgreSQL successfully, but publishing an event to Kafka fails. Which problem does this illustrate?**

Eventual consistency

Dual write problem

Database replication

Leader election

**2. Which CDC approach reads PostgreSQL WAL directly?**

Polling CDC

Trigger-based CDC

Log-based CDC

API-based CDC

**3. What is Debezium's role in a Kafka CDC architecture?**

It replaces PostgreSQL

It captures database changes and publishes them through Kafka Connect

It manages application transactions

It replaces Kafka consumers

**4. Why might the same CDC event be published twice?**

Kafka always duplicates messages

The connector crashes after publishing but before persisting its offset

The database uses ACID

A table has a primary key

**5. What is the best approach when you need meaningful business events such as OrderPaymentCompleted?**

Publish every raw database update

Use the Outbox Pattern and CDC

Use database replication only

Use polling without an event contract

**6. How can you generally preserve ordering of events for the same order in Kafka?**

Use a random key

Use the order ID as the Kafka message key

Use a different topic for every event

Use multiple consumer groups

Submit answers

**My suggested learning sequence from here:**

- Topic 39 — Outbox Pattern: Understand how the application reliably creates events.
- Topic 40 — CDC: Understand how database changes are captured and distributed.
- Topic 41 — Horizontal Scaling: Understand how application instances handle increasing workloads.

These three topics together provide a strong foundation for designing scalable, event-driven microservices.
