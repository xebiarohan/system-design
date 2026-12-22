# **Topic 46 — Disaster Recovery (DR)**

Disaster Recovery is an important part of system design because **even a highly available system can completely fail due to a major disaster.**

Let's consider an e-commerce application running in production.

Your architecture looks like this:

```
                 Users
                   |
             Load Balancer
                   |
          -------------------
          |        |        |
        App 1    App 2    App 3
          |        |        |
          -------------------
                   |
                Database
                   |
              Kafka Cluster
```

Everything works perfectly. Your application has multiple instances, database replication, caching, and load balancing.

Now imagine:

- The entire cloud region becomes unavailable.
- Someone accidentally deletes production data.
- A database gets corrupted.
- A ransomware attack compromises your infrastructure.
- A major infrastructure failure makes your production environment unusable.

Having three application instances doesn't help if all three run in the same failed region.

This is where **Disaster Recovery (DR)** comes into the picture.

## **1. What is Disaster Recovery?**

Disaster Recovery is the process of restoring your application, infrastructure, and data after a major failure.

The primary objectives are to minimize:

1. **Data loss** — How much data can we afford to lose?
2. **Downtime** — How long can the application remain unavailable?

A typical DR architecture has two environments:

- **Primary site:** Handles normal production traffic.
- **Disaster Recovery site:** Used when the primary site becomes unavailable.

```
                 Users
                   |
             Global DNS
                   |
             Primary Region
                   |
          -------------------
          |        |        |
        App 1    App 2     DB
                            |
                     Data Replication
                            |
                       DR Region
                            |
                    ----------------
                    |              |
                  App 1            DB
```

The DR region is prepared to take over when the primary region experiences a disaster.

### **Disaster Recovery vs High Availability**

These concepts are related but solve different problems.

| High Availability (HA)                         | Disaster Recovery (DR)                              |
| ---------------------------------------------- | --------------------------------------------------- |
| Minimizes service interruption                 | Restores service after a major disruption           |
| Handles individual component failures          | Handles major infrastructure or regional failures   |
| Uses multiple instances and availability zones | Uses backups, replication and recovery environments |
| Usually provides automatic recovery            | May require automated or manual recovery            |

They complement each other.

## **2. Backup**

A backup is a copy of data that can be used to recover the original data if it gets lost, corrupted, or accidentally deleted.

For example, imagine your application uses PostgreSQL.

Your production database contains:

```
Users
Orders
Payments
Products
Transactions
```

You periodically create backups of this database.

If the production database gets corrupted, you can restore it from a valid backup.

### **Types of backups**

**A. Full Backup**

Copies the entire database.

```
Monday:    Full Backup
Tuesday:   Full Backup
Wednesday: Full Backup
```

Advantages:

- Simple restoration.
- Everything is included in one backup.

Disadvantages:

- Requires more storage.
- Takes longer to create.

**B. Incremental Backup**

Copies only the changes made since the previous backup.

```
Monday:    Full Backup
Tuesday:   Changes since Monday
Wednesday: Changes since Tuesday
Thursday:  Changes since Wednesday
```

Advantages:

- Less storage consumption.
- Faster backup operations.

Disadvantages:

\- Restoration may require the full backup and every subsequent incremental backup.

**C. Differential Backup**

Copies changes made since the last full backup.

```
Monday:    Full Backup
Tuesday:   Changes since Monday
Wednesday: Changes since Monday
Thursday:  Changes since Monday
```

Advantages:

- Restoration is simpler than incremental backup.
- Requires the full backup and the latest differential backup.

Disadvantages:

\- Differential backups grow over time until the next full backup.

### **Backup comparison**

| Type         | What it copies                 | Restore complexity |
| ------------ | ------------------------------ | ------------------ |
| Full         | Everything                     | Low                |
| Incremental  | Changes since previous backup  | Higher             |
| Differential | Changes since last full backup | Medium             |

### **Backup vs Replication**

These two concepts are related, but they are NOT the same.

| Backup                                                  | Replication                                                  |
| ------------------------------------------------------- | ------------------------------------------------------------ |
| Creates a recoverable copy of data                      | Continuously or periodically copies data to another database |
| Usually scheduled                                       | Often continuous                                             |
| Helps recover historical data                           | Helps maintain availability                                  |
| Can recover from accidental deletion if backup is clean | Accidental deletion may also replicate                       |
| Recovery may take longer                                | Can support faster failover                                  |

**Example:**

Suppose someone accidentally deletes 10,000 customer records.

- Database replication copies the deletion to the replica.
- A backup taken before deletion can help recover the records.

This is why replication alone is not a complete disaster recovery strategy.

### **Backup best practices**

In production systems, consider:

1. Store backups in a separate region or account.
2. Encrypt backups.
3. Keep multiple backup versions.
4. Use immutable backups to protect against ransomware and accidental deletion.
5. Regularly test restoration.
6. Define backup retention policies.

One important lesson:

**A backup that has never been restored successfully is an unverified backup.**

## **3. RPO — Recovery Point Objective**

RPO answers this question:

**How much data can we afford to lose?**

It defines the maximum acceptable period of data loss, measured backward from the time of a disaster.

Let's understand with an example.

Suppose your e-commerce application processes orders continuously.

You take a database backup every 4 hours.

```
08:00  Backup
09:00  Orders
10:00  Orders
11:00  Orders
12:00  Backup
13:00  Orders
14:00  Orders
15:00  Disaster!
```

Your latest backup is from 12:00.

You may lose orders created between 12:00 and 15:00 if no other recovery mechanism exists.

Therefore:

**RPO = 3 hours**

The RPO is the maximum acceptable data-loss window.

### **Different RPO requirements**

| Application               | Possible RPO requirement |
| ------------------------- | ------------------------ |
| Social media posts        | 15 minutes               |
| E-commerce orders         | 1–5 minutes              |
| Banking transactions      | Near zero                |
| Internal reporting system | 24 hours                 |

These are illustrative requirements, not universal industry standards.

### **How do we achieve a lower RPO?**

There are several approaches:

- Take backups more frequently.
- Use continuous database replication.
- Use transaction logs / Write-Ahead Logs (WAL).
- Replicate data asynchronously or synchronously depending on requirements.

For PostgreSQL, for example, you can use:

- Base backups.
- WAL archiving.
- Continuous WAL replay.

This allows recovery to a specific point in time.

This technique is called **Point-in-Time Recovery (PITR)**.

### **Point-in-Time Recovery**

Imagine:

```
10:00 Database backup
10:01 Transaction A
10:02 Transaction B
10:03 Transaction C
10:04 Transaction D
10:05 Transaction E
10:06 Database corruption
```

Instead of restoring only the 10:00 backup, PostgreSQL can replay the archived WAL records and recover the database to a selected point before corruption.

This gives much better recovery granularity than relying on periodic full backups alone.

## **4. RTO — Recovery Time Objective**

RTO answers a different question:

**How long can our application remain unavailable?**

It defines the maximum acceptable downtime after a disaster.

Example:

Your production application becomes unavailable at 15:00.

Your business requires the application to be operational again within 30 minutes.

**RTO = 30 minutes**

Your disaster recovery process must restore service within that time.

### **What contributes to RTO?**

Consider these recovery activities:

| Activity                   | Time           |
| -------------------------- | -------------- |
| Detect disaster            | 2 minutes      |
| Confirm failure            | 3 minutes      |
| Activate DR infrastructure | 5 minutes      |
| Restore database           | 10 minutes     |
| Start application services | 5 minutes      |
| Validate application       | 5 minutes      |
| **Total**                  | **30 minutes** |

This is an illustrative recovery plan.

### **How do we reduce RTO?**

- Keep standby infrastructure ready.
- Automate infrastructure provisioning.
- Use database replication.
- Automate deployment.
- Automate DNS or traffic switching.
- Regularly conduct disaster recovery drills.

The more manual steps your recovery process requires, the more difficult it becomes to meet a strict RTO.

## **5. RPO vs RTO — Understand the difference**

This is one of the most important distinctions in disaster recovery interviews.

**RPO — Data loss**

Maximum acceptable data loss measured in time.

**RTO — Downtime**

Maximum acceptable time to restore service.

Consider this scenario:

```
              Disaster occurs
                    |
                  15:00
                    |
          ---------------------
          |                   |
       RPO = 5 min        RTO = 30 min
          |                   |
  Recover data to       Restore service
  within acceptable     by 15:30
  data-loss window
```

Notice that RPO and RTO measure different things.

- RPO determines the recovery point of your data.
- RTO determines the deadline for restoring service.

### **Relationship between RPO and RTO**

Usually, achieving lower RPO and RTO requires more infrastructure investment.

| DR strategy                           | RPO             | RTO      | Relative cost |
| ------------------------------------- | --------------- | -------- | ------------- |
| Periodic backups                      | Hours           | Hours    | Low           |
| Frequent backups + standby            | Minutes         | Hours    | Medium        |
| Database replication + warm standby   | Seconds/minutes | Minutes  | High          |
| Synchronous replication + hot standby | Near zero       | Very low | Very high     |

These are approximate design characteristics. Actual values depend on the technology, geography, failure scenario, and operational readiness.

## **6. Failover**

Failover means switching application traffic from a failed primary system to a healthy secondary system.

Suppose you have two regions:

- Region A: Primary
- Region B: Secondary (DR)

Under normal conditions:

```
             Users
               |
         Global DNS
               |
          Region A
            ACTIVE

          Region B
           STANDBY
```

Now imagine Region A becomes unavailable.

The failover process starts:

```
             Users
               |
         Global DNS
               |
          Region B
            ACTIVE

          Region A
           FAILED
```

Users are redirected to Region B.

### **Types of failover**

**A. Automatic failover**

The infrastructure detects a failure and switches traffic automatically.

Example:

```
Health Check
     |
     v
Region A unhealthy?
     |
    YES
     |
     v
Switch traffic to Region B
```

Advantages:

- Faster recovery.
- Less manual intervention.

Disadvantages:

- False failure detection can cause unnecessary switching.
- Requires reliable health checks and automation.
- Can introduce split-brain problems if the old primary is not actually isolated.

**B. Manual failover**

An administrator or operations team confirms the disaster and initiates the switch.

Advantages:

- Greater control.
- Reduces accidental failover.

Disadvantages:

- Takes longer.
- Requires human intervention.

### **What happens during failover?**

A typical failover process involves:

1. Detect the primary region failure.
2. Confirm that the secondary region is healthy.
3. Promote the secondary database if required.
4. Ensure the application can access the promoted database.
5. Update routing or DNS.
6. Validate application functionality.
7. Monitor the new primary region.

**Important:** Failover is not just changing DNS.

Your database, application configuration, message brokers, secrets, storage, and other dependencies must also be ready.

## **7. Multi-Region Architecture**

Multi-region architecture means deploying your application across multiple geographical regions.

For example:

- UAE region
- Europe region

Why?

If an entire geographical region becomes unavailable, another region can continue serving users.

A simplified architecture:

```
                  GLOBAL USERS
                       |
                GLOBAL LOAD BALANCER
                       |
              ---------------------
              |                   |
           REGION A            REGION B
           Primary             Secondary
              |                   |
        -------------         -------------
        |     |     |         |     |     |
       App1  App2  App3       App1  App2  App3
              |                   |
          Database A <--------> Database B
                  Replication
```

There are different ways to configure multi-region deployments.

### **A. Active-Passive Architecture**

One region handles production traffic, while the other remains ready to take over.

```
             Users
               |
          Global Router
               |
          Region A
           ACTIVE
               |
           Database A
               |
           Replication
               |
          Database B
               |
          Region B
           STANDBY
```

If Region A fails:

- Region B becomes active.
- Database B is promoted if necessary.
- Traffic is redirected to Region B.

Advantages:

- Easier to manage.
- Simpler data consistency model.
- Usually less expensive than active-active.

Disadvantages:

- Secondary infrastructure may be underutilized.
- Failover introduces some downtime.
- Replication lag may cause data loss.

This is a common starting point for DR architecture.

### **B. Active-Active Architecture**

Both regions handle production traffic simultaneously.

```
                 GLOBAL USERS
                      |
                GLOBAL ROUTER
                  /       \
                 /         \
          REGION A       REGION B
          ACTIVE         ACTIVE
             |              |
          App A           App B
             |              |
          Database A <--> Database B
```

Advantages:

- Both regions serve traffic.
- Better utilization of infrastructure.
- A region can continue serving users when another fails.
- Potentially lower latency for geographically distributed users.

Disadvantages:

- More complicated data consistency.
- Conflict resolution may be required.
- More difficult deployment and operational management.
- Higher infrastructure cost.

For example:

A user in Dubai updates their profile in Region A.

At almost the same time, another request updates the same profile in Region B.

How do you resolve the conflicting updates?

You need an explicit consistency and conflict-resolution strategy.

Active-active is not simply running two application deployments. The data layer is usually the hardest part.

## **8. Disaster Recovery Strategies**

In real-world cloud architecture, you will encounter four common disaster recovery strategies.

| Strategy                 | Description                                                                      | Cost        | Recovery speed |
| ------------------------ | -------------------------------------------------------------------------------- | ----------- | -------------- |
| Backup & Restore         | Restore infrastructure and data from backups                                     | Low         | Slow           |
| Pilot Light              | Keep critical components running; start remaining infrastructure during disaster | Low–Medium  | Medium         |
| Warm Standby             | Maintain a scaled-down but functional environment                                | Medium–High | Fast           |
| Multi-site / Hot Standby | Maintain fully operational infrastructure across regions                         | High        | Very fast      |

Let's understand these.

### **A. Backup and Restore**

- Take regular backups.
- Store them in another region.
- When a disaster occurs, provision infrastructure.
- Restore the database.
- Deploy application services.

This is suitable when the business can tolerate relatively long recovery times.

### **B. Pilot Light**

Keep only essential infrastructure running in the DR region.

For example:

- Database replication is running.
- Critical storage is available.
- Application servers are not running at full capacity.

During a disaster, provision the remaining infrastructure and activate the DR environment.

### **C. Warm Standby**

Maintain a smaller but fully functional environment in the secondary region.

For example:

```
Region A (Production)
    5 Application Instances
    Database Primary

Region B (Standby)
    2 Application Instances
    Database Replica
```

During a disaster:

- Increase application capacity.
- Promote the database replica.
- Redirect traffic.

### **D. Multi-site / Hot Standby**

Maintain fully provisioned infrastructure in the secondary region.

It is ready to take production traffic with minimal activation work.

It is generally more expensive but supports much lower recovery times.

## **9. Disaster Recovery with Spring Boot and Kafka**

Let's connect these concepts to technologies you work with.

Imagine you have an e-commerce platform built using Spring Boot and Kafka.

Your architecture:

```
                  Users
                    |
               Load Balancer
                    |
             Spring Boot APIs
                    |
          -----------------------
          |                     |
       PostgreSQL              Kafka
          |                     |
          |                 Consumers
          |
       Replication
          |
      DR Region
```

Suppose the primary region becomes unavailable.

What should happen?

### **PostgreSQL recovery**

Possible approaches:

- Continuous WAL archiving.
- PostgreSQL streaming replication.
- Standby promotion.
- Point-in-time recovery using backups and WAL.

### **Kafka recovery**

Kafka requires its own disaster recovery strategy.

Important considerations:

1. Replicate topics and messages to the DR cluster.
2. Consider consumer offsets and committed positions.
3. Ensure topic configurations and ACLs are available.
4. Decide how to prevent duplicate message processing.
5. Validate consumer behavior after failover.

For example:

```
Primary Region
    |
    Kafka Cluster A
    |
    | Replication
    |
    v
DR Region
    |
    Kafka Cluster B
```

If Kafka Cluster A fails, Cluster B can become the active cluster.

Tools such as Kafka MirrorMaker 2 can replicate data between Kafka clusters.

However, don't assume that replicating Kafka messages automatically gives you an exact copy of the entire production system.

Consumer offsets, ordering, replication lag, and producer/consumer switching must also be addressed.

### **Spring Boot application recovery**

Ideally, your Spring Boot applications should be stateless.

That makes it easier to start additional instances in the DR region.

You also need:

- Environment-specific configurations.
- Secrets and certificates.
- Database connection configuration.
- Kafka bootstrap server configuration.
- Health checks.
- Automated deployment.

This is where infrastructure automation becomes important.

## **10. Important Disaster Recovery Challenges**

There are several concepts worth understanding before designing a production DR solution.

### **A. Split Brain**

Imagine Region A and Region B both believe they are the primary region.

```
Region A                  Region B
PRIMARY                   PRIMARY
    |                         |
Database A                Database B
    |                         |
    ------ Conflicting writes ------
```

Both regions accept writes.

Now you have conflicting data.

This situation is called **Split Brain**.

Solutions include:

- Strong leader election.
- Quorum-based coordination.
- Fencing mechanisms.
- Preventing the old primary from accepting writes before promoting the new primary.

### **B. Replication Lag**

Suppose Region A writes an order to its database.

```
Region A:
Order 1001 created
       |
       | Replication delay
       |
Region B:
Order 1001 not yet received
```

Now Region A fails.

Region B may not have the latest order.

This is why asynchronous replication can result in some data loss during failover.

### **C. Failback**

Failover means switching from the primary region to the DR region.

But what happens when the original region recovers?

You eventually need to return to your preferred primary region.

This process is called **Failback**.

```
Normal:
Region A = Primary
Region B = Standby

Disaster:
Region A = Failed
Region B = Primary

Recovery:
Region A = Rebuilt
Region B = Primary

Failback:
Region A = Primary
Region B = Standby
```

Failback needs careful data synchronization to avoid losing changes made while Region B was primary.

### **D. DR Testing**

Never assume your DR architecture works simply because it has been configured.

Regularly test:

- Database restoration.
- Application startup in DR.
- Kafka recovery.
- DNS switching.
- Authentication and authorization.
- External integrations.
- RPO and RTO compliance.

A DR drill is essentially a controlled disaster simulation.

## **11. Disaster Recovery in a System Design Interview**

Suppose an interviewer asks:

**Design a disaster recovery architecture for an e-commerce application.**

I would approach it like this.

### **Step 1: Understand business requirements**

Ask:

- What is the acceptable downtime?
- How much data loss is acceptable?
- Does the application require global availability?
- Are there regulatory requirements around data location?

Example requirements:

```
RPO = 5 minutes
RTO = 30 minutes
```

### **Step 2: Choose a DR strategy**

For these requirements, a warm standby architecture could be a reasonable starting point.

### **Step 3: Design the architecture**

```
                     USERS
                       |
                 GLOBAL DNS
                       |
               ----------------
               |              |
           REGION A        REGION B
           PRIMARY         STANDBY
               |              |
          Load Balancer   Load Balancer
               |              |
          Spring Boot     Spring Boot
          Instances       Instances
               |              |
          PostgreSQL      PostgreSQL
          Primary         Replica
               |              |
               ------ Replication
```

Kafka clusters should also have a defined cross-region replication strategy.

### **Step 4: Explain failure handling**

If Region A becomes unavailable:

1. Detect the outage.
2. Verify Region B is healthy.
3. Promote PostgreSQL replica.
4. Activate Kafka DR cluster.
5. Scale Spring Boot instances.
6. Redirect traffic.
7. Validate application operations.

### **Step 5: Explain data consistency**

Discuss:

- Replication lag.
- Duplicate message processing.
- Idempotency.
- Database consistency.
- Kafka consumer offsets.

### **Step 6: Explain testing**

Demonstrate that the architecture actually meets the defined RPO and RTO through regular DR exercises.

This is what makes a DR design production-ready rather than just an architecture diagram.

## **12. Quick Revision Notes**

| Concept             | Meaning                                      |
| ------------------- | -------------------------------------------- |
| Disaster Recovery   | Recovering a system after a major disaster   |
| Backup              | Recoverable copy of data                     |
| Full Backup         | Copies all data                              |
| Incremental Backup  | Copies changes since previous backup         |
| Differential Backup | Copies changes since last full backup        |
| Replication         | Copies data between systems                  |
| PITR                | Recover database to a specific point in time |
| RPO                 | Maximum acceptable data-loss window          |
| RTO                 | Maximum acceptable recovery time             |
| Failover            | Switching to a secondary system              |
| Failback            | Returning to the preferred primary system    |
| Active-Passive      | One region active, another on standby        |
| Active-Active       | Multiple regions serve traffic               |
| Split Brain         | Multiple nodes believe they are primary      |
| Replication Lag     | Delay in copying changes                     |
| DR Drill            | Testing disaster recovery procedures         |

## **13. Interview Questions to Practice**

Try answering these without looking at the notes.

1. What is the difference between High Availability and Disaster Recovery?
2. What is the difference between RPO and RTO?
3. Why is database replication not a replacement for backups?
4. What is the difference between Active-Passive and Active-Active?
5. What happens if asynchronous database replication has not completed when failover occurs?
6. What is split brain and how can you prevent it?
7. Why should disaster recovery be tested regularly?
8. What are the differences between Backup & Restore, Pilot Light, Warm Standby and Hot Standby?
9. How would you design disaster recovery for a Spring Boot application using PostgreSQL and Kafka?
10. What is the difference between failover and failback?

## **14. What You Should Remember**

For system design interviews, focus particularly on these five things:

1. **RPO vs RTO** — Understand them deeply and be able to calculate them from scenarios.
2. **Backup vs Replication** — Know why both are necessary.
3. **Active-Passive vs Active-Active** — Understand the trade-offs.
4. **Failover and Failback** — Understand the complete recovery lifecycle.
5. **Multi-region data consistency** — This is where the difficult architectural decisions happen.

One final distinction in your roadmap:

- **Topic 46 — Disaster Recovery:** Focus on recovering a system after a disaster.
- **Topic 47 — Multi-Region Systems:** Explore global traffic routing, regional databases, replication strategies, and consistency challenges in greater depth.

You don't need to master every multi-region database architecture in Topic 46. We'll go deeper into that in Topic 47.
