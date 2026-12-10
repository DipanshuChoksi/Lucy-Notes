# Shopify Database Shard Rebalancing for Scalability

## Executive Summary

*   Scalable systems are primarily achieved through horizontal scaling, often involving sharding databases.
*   A "hot shard" problem occurs when one shard experiences disproportionately high load, impacting other shops on the same shard.
*   Moving shops/data between shards is necessary to rebalance load and prevent failures.
*   The primary challenge in rebalancing is performing data migration without incurring downtime for the affected shop.
*   Shopify uses a tool called "ghostferry" (open-source, written in Go) for this migration process.
*   The migration strategy is divided into three phases: Batch Copy & Binlog Tailing, Cutover Preparation, and Routing Table Update.
*   Key constraints for this process are: zero perceivable downtime, no data loss or corruption, and minimal impact on existing infrastructure.
*   Shop data is identified by a `shop_id` column in database tables.
*   Deciding which shop to move to which shard involves complex heuristics considering historical utilization, traffic patterns, and forecasting (e.g., flash sales).
*   Phase 1 involves a bulk copy of existing data and simultaneously capturing ongoing changes via MySQL's binlog (Change Data Capture - CDC).
*   Binlog coordinates or CDC event queues are used to track changes that occur during the initial batch copy.
*   Phase 2 involves applying captured binlog events to the target database until replication lag is minimal (a few seconds).
*   During a brief cutover window, writes to the source database are stopped, and the system waits for the target database to fully catch up.
*   Application-level retries are crucial to mask this very short cutover window from end-users.
*   Phase 3 involves updating the routing layer (e.g., nginx configuration) to direct traffic for the migrated shop to the new shard/pod.
*   After successful routing, the source data is cleaned up.
*   The process is largely automated but requires human oversight.

## Detailed Notes

### Introduction to Scalability and Sharding

*   A truly scalable system is one that can be scaled horizontally.
*   Databases are typically scaled by splitting data across multiple shards.
*   A "hot shard" occurs when one shard receives excessive load, leading to underutilization of other shards.
*   Rebalancing involves moving data fragments from overloaded shards to underutilized ones.
*   Shopify's approach to rebalancing shards without downtime is discussed, using MySQL as their primary database.

### Shopify's Current Architecture (Pre-Rebalancing)

*   Requests hit a front-end proxy (typically nginx).
*   Nginx has custom routing modules to direct requests to the corresponding "pod."
*   A "pod" is a logical grouping of shops sharing a common database shard.
    *   Example: Shop 1 and Shop 2 share Database A (Pod 1); Shop 3 and Shop 4 share Database B (Pod 2).
    *   Databases A and B have no data in common; they are distinct MySQL shards.
*   Each table in the database has a `shop_id` column to identify which shop a row belongs to.

### The Problem: Hot Shards and Their Impact

*   A single "hot" shop (high resource usage) can make its entire shard (pod) hot.
*   This impacts all other shops co-located on that same hot shard.
*   Migrating stateless services is easy, but migrating stateful data (databases) without downtime is challenging.
*   A naive approach of iterating and moving rows directly would cause significant downtime.

### Reasons for Shard Rebalancing

*   **Risk of Failure due to Over-utilization:** A hot shard increases the probability of infrastructure failure, which is unacceptable as it can take down multiple shops.
*   **Inconsistent Database Utilization:** Aims for near-equal distribution of load across all shards, avoiding situations where one shard is at 100% capacity while others are at 2-10%.

### Deciding Which Shop to Move (Heuristics)

*   This decision is often made by data science teams.
*   Factors considered:
    *   **Number of shops per database:** Simple splitting isn't ideal as it might consolidate multiple "hot" shops onto one shard.
    *   **Historical database utilization:** Understanding a shop's typical resource consumption.
    *   **Historical traffic:** Analyzing past request patterns.
    *   **Forecasting:** Anticipating future load, especially for events like flash sales, allows for proactive movement of shops to more isolated or capable shards.
*   It's a heuristic-based approach, often involving weighting different factors to determine optimal placement.
*   The rebalancing process might occur periodically (e.g., once every few weeks), necessitating automation.

### Critical Constraints for Data Migration

1.  **Zero Perceivable Downtime:** The shop must remain entirely available to end-users. Downtime impacts revenue for both Shopify and its customers.
2.  **No Data Loss or Corruption:** Every row is critical; no data can be missed or corrupted during the transfer.
3.  **Seamless and Non-Burdening Movement:** The migration process itself should not excessively strain the existing infrastructure or the source database.

### The Three-Phase Migration Process (Shopify's ghostferry Approach)

The overall problem is broken down into three phases:

#### Phase 1: Batch Copy and Tailing Binlog

*   **Batch Copy:**
    *   Iterate through all tables in the source database.
    *   For a specific `shop_id`, copy all corresponding rows to the target database (often within a transaction for integrity).
    *   This is a bulk copy operation.
*   **Tailing Binlog (Change Data Capture - CDC):**
    *   While batch copy is happening, the source database (DB1) remains live and handles new incoming requests and updates.
    *   MySQL's binlog (write-ahead log) records all changes (inserts, updates, deletes).
    *   Capture binlog events to track changes that occur *after* the batch copy started.
    *   This can be done by:
        *   Recording the starting binlog coordinates for the batch copy.
        *   Using CDC tools to stream events into a queue.
    *   **Performance Optimization:** Utilize multiple threads for batch copying to speed up the process.

#### Phase 2: Cutover and Catch-up

*   **Applying Changes:**
    *   Once the batch copy is complete up to a certain point, start consuming and applying the captured binlog events to the target database (DB2).
    *   Filter these events to include only those relevant to the shop being migrated.
    *   This process establishes a replication lag between DB1 and DB2.
*   **Replication Lag Measurement:**
    *   Monitor the age of entries in DB2 compared to DB1.
    *   The goal is to reduce this lag to near real-time (e.g., a few seconds).
*   **Cutover Window:**
    *   When the lag is minimal, stop accepting **writes** to the **source DB1**. This is the critical, brief moment of potential downtime.
    *   Allow the target DB2 to fully catch up by consuming any remaining in-flight binlog events.
    *   Application-level retries are essential here to handle any write failures during this short window, preventing end-user perception of downtime.
    *   At this point, DB1 and DB2 are synchronized, with no new writes to DB1.

#### Phase 3: Updating Routing Table and Validation

*   **Switching Traffic:**
    *   Update the routing layer (e.g., nginx configuration) to direct traffic for the specific shop from the old pod/shard to the new pod/shard.
    *   The nginx module is updated to point to the new location.
*   **Accepting New Requests:**
    *   Once the routing is updated, start accepting requests for the shop at the new location.
    *   All new requests will now go to the new shard via the updated routing.
*   **Post-Migration:**
    *   **Validation:** Verify the data integrity on the new shard.
    *   **Cleanup:** Delete the data from the old database shard.
    *   The entire process is designed to be highly automated, though human oversight is still recommended.

### Tooling and Resources

*   **ghostferry:** Shopify's open-source tool for this migration process, written in Go.
*   **Shopify Engineering Blog:** The source of this information, with links provided in the original content.
*   **MySQL Binlog:** Key technology for Change Data Capture.

### Overall Flow Summary

1.  **Batch Copy:** Copy historical data to the new shard.
2.  **Tail Binlog:** Capture live changes from the source shard.
3.  **Apply Changes:** Apply captured changes to the new shard, reducing lag.
4.  **Stop Writes:** Briefly halt writes to the source shard.
5.  **Catch Up:** Ensure the new shard has all pending changes.
6.  **Update Routing:** Redirect traffic to the new shard.
7.  **Resume Writes:** Start accepting traffic at the new shard.
8.  **Validate & Cleanup:** Verify data and remove from the old shard.

## Key Engineering Insights

*   **Horizontal Scaling is Paramount:** The fundamental principle for handling growth is distributing load across multiple instances rather than making a single instance more powerful.
*   **Stateful Systems are the Bottleneck:** While stateless services are easily scaled, managing state (databases, persistent storage) during scaling operations introduces significant complexity.
*   **Downtime is a Business Requirement, Not Just Technical:** The "zero downtime" constraint is driven by revenue and customer satisfaction, forcing creative engineering solutions for migrations.
*   **Binlog as a Reliable CDC Mechanism:** MySQL's binlog is a robust, low-level mechanism for tracking all database changes, forming the backbone of real-time data replication and migration.
*   **Phased Migration for Fault Tolerance:** Breaking down a complex operation into distinct phases (copy, sync, switch) allows for better control, rollback points (implicitly), and monitoring.
*   **Replication Lag as a Key Metric:** The acceptable "lag" between source and target databases is a critical decision point that balances migration speed with data consistency.
*   **Application Retries for Seamlessness:** Even with near-perfect infrastructure synchronization, a brief cutover window necessitates application-level resilience (retries) to mask the transition from the end-user.
*   **Heuristics over Simple Metrics:** Deciding shard placement based on simple counts is insufficient; complex heuristics incorporating historical data, traffic patterns, and future projections are needed for effective load balancing.
*   **Automation is Essential for Frequency:** If rebalancing is required periodically (e.g., weekly/monthly), manual processes are unsustainable, driving the need for automated tooling like ghostferry.
*   **Open Source as a Foundation:** Leveraging and contributing to open-source tools like ghostferry can significantly accelerate development and adoption of complex solutions.

## Actionable Takeaways

*   **Implement a Binlog-Based Replication Strategy:** Explore using MySQL binlogs (or equivalent logs in other databases) for change data capture to replicate data between instances, for backup, analytics, or migration.
*   **Develop a Data Migration Playbook:** Document a step-by-step process for migrating data between database shards, including pre-migration checks, migration execution, cutover, and post-migration validation/cleanup.
*   **Introduce Application-Level Retries:** Ensure critical write operations in your application have robust retry mechanisms to handle transient network issues or brief service interruptions during infrastructure changes.
*   **Monitor Replication Lag:** Set up active monitoring for replication lag between primary and replica databases, or between source and target databases during migrations. Define alerts for when lag exceeds acceptable thresholds.
*   **Analyze Shard Utilization Metrics:** Regularly analyze database shard utilization metrics (CPU, memory, IOPS, query latency) to proactively identify potential "hot" shards before they become critical.
*   **Experiment with CDC Tools:** Investigate and potentially pilot Change Data Capture tools (e.g., Debezium, Maxwell's Daemon, or cloud provider services) to stream database changes for various use cases.
*   **Build or Adopt a Migration Tool:** If you frequently face sharding/rebalancing challenges, consider developing or adopting an open-source tool like ghostferry to automate the process.
*   **Refactor Routing Logic:** Ensure your service discovery or routing layer (e.g., Kubernetes Services, API Gateway, Nginx) is easily configurable and updatable to enable seamless traffic redirection between different service instances or database shards.
*   **Develop Shard Placement Heuristics:** For systems with dynamic sharding, begin developing or refining the algorithms and heuristics used to decide which data or customer should reside on which shard, considering factors beyond simple load balancing.