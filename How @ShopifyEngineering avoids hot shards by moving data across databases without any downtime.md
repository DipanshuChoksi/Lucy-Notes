# Shopify's Zero-Downtime Shard Rebalancing

## Executive Summary

*   Scalable systems primarily rely on horizontal scaling, often achieved by sharding databases.
*   A "hot shard" occurs when one shard experiences disproportionately high load, impacting all shops on it.
*   Rebalancing shards by moving data is necessary to equalize load and prevent failures due to over-utilization.
*   Shopify uses a custom-built, open-source tool called "ghostferry" (written in Go) for this process.
*   The core challenge is moving stateful data without incurring any perceivable downtime or data loss.
*   Key constraints for shard migration are: continuous shop availability, no data loss/corruption, and minimal infrastructure burden.
*   The rebalancing process is broken down into three phases: Batch Copy & Binlog Tailing, Cutover Preparation, and Routing Table Update.
*   Phase 1 involves a bulk copy of existing data and simultaneously capturing ongoing changes via MySQL's binary logs (binlogs).
*   Change Data Capture (CDC) or binlog coordinates are used to track changes that occur during the initial batch copy.
*   Newer writes are captured, filtered for the specific shop, and applied to the new database, creating a replication lag.
*   Phase 2 involves minimizing this lag to a few seconds and then briefly pausing writes to the source database to ensure data consistency.
*   Application-level retries are crucial to mask this brief write-pause from end-users.
*   Phase 3 updates the routing layer (e.g., Nginx modules) to direct traffic for the migrated shop to the new database shard.
*   Once traffic is redirected, write operations resume on the new shard.
*   Post-migration, data validation is performed, and the data is eventually cleaned up from the original shard.
*   The process is highly automated but requires human oversight for monitoring and handling exceptions.
*   The overall flow is adaptable to different technologies but the fundamental principles remain consistent.

## Detailed Notes

### System Scalability and Sharding

*   A truly scalable system allows for horizontal scaling.
*   Databases are typically scaled by splitting data across multiple shards.
*   **Problem:** A particular shard can become "hot" due to excessive load, while others remain underutilized.

### The Hot Shard Problem and Rebalancing

*   **Hot Shard:** A single shard experiencing a disproportionate amount of read/write traffic.
*   **Impact:** Can make the entire pod (logical grouping of shops sharing a database) "hot," affecting all shops within that pod, even if only one shop is causing the overload.
*   **Solution:** Rebalance shards by moving data (fragments of shops) from one database shard to another.
*   **Challenge:** Moving stateful data from one database to another without incurring downtime is extremely difficult.

### Reasons for Moving Data/Shards

1.  **Risk of Failure due to Over-utilization:** A hot shard increases the probability of infrastructure failure. Downtime for one shop affecting others is unacceptable.
2.  **Inconsistent Database Utilization:** Uneven distribution of load across shards (e.g., one at 100% capacity, others at 10-5%). Rebalancing aims for near-equal distribution.

### Deciding Shop Placement on Shards

*   **Data Science Involvement:** Typically handled by data science teams using models to determine optimal shard placement.
*   **Factors to Consider:**
    *   **Number of Shops:** A simple count is insufficient as it doesn't account for resource intensity.
    *   **Historical Database Utilization:** Understanding a shop's past resource consumption patterns.
    *   **Historical Traffic:** Analyzing past request volumes for a shop.
    *   **Forecasting:** Predicting future traffic, especially for events like flash sales, to proactively move resource-intensive shops.
*   **Heuristics:** A combination of factors, often involving assigning weights and adjustments.
*   **Automation:** The process needs to be automated due to frequent rebalancing (e.g., every few weeks).

### Moving Shops Without Downtime: Constraints

1.  **Continuous Shop Availability:** No perceivable downtime for the shop. This impacts revenue for both Shopify and its customers.
2.  **No Data Loss or Corruption:** Every data row is critical. Data integrity must be maintained.
3.  **Seamless and Non-Burdening Movement:** The migration process itself should not overload the existing infrastructure or databases.

### The Three-Phase Migration Process (Shopify's Ghostferry)

The problem statement is broken down into three phases.

#### Phase 1: Batch Copy and Tailing Binlog

*   **Tool:** Ghostferry (open-source, written in Go).
*   **Process:**
    1.  **Batch Copy:** Iterate through all tables in the source database (DB1). For a specific shop ID, copy its associated rows into the target database (DB2). This is a bulk copy.
    2.  **Handling Live Updates:** While batch copy is happening, DB1 is still live and accepting new requests.
    3.  **Change Data Capture (CDC) / Binlog:** MySQL's binary logs (binlogs) record all data modifications.
        *   The process starts copying from a specific point in the binlog.
        *   Binlogs contain events like `INSERT` or `UPDATE` operations with column values.
        *   These binlogs are dumped on every transaction commit.
    4.  **Tracking Changes:**
        *   **Method A (CDC Queue):** Stream binlog events to a message queue.
        *   **Method B (Binlog Coordinates):** Note the binlog coordinates at the start of the batch copy. Once batch copy finishes, read and apply updates from that point forward.
    5.  **Performance Optimization:** Use multiple threads for batch copying.
    6.  **Filtering and Applying Changes:** After batch copy, capture new writes from the binlog, filter them for the specific shop being migrated, and apply them to DB2.
    7.  **Replication Lag:** A gap (lag) will exist between new writes in DB1 and their application in DB2. This lag needs to be monitored.

#### Phase 2: Cutover Preparation

*   **Goal:** Minimize the replication lag to near real-time (e.g., a few seconds).
*   **Cutover Steps:**
    1.  **Stop Writes:** Briefly stop accepting new writes to the source DB1 for the shop being migrated.
    2.  **Catch Up:** Wait for DB2 to apply all remaining pending changes from the binlog, effectively catching up with DB1.
    3.  **Application Retries:** Implement application-level retries to handle the very brief period where writes are paused on DB1. This masks the downtime from end-users.
    4.  **State Synchronization:** At this point, DB1 (source) and DB2 (target) for the specific shop's data are identical, and no new writes are incoming to DB1.

#### Phase 3: Updating the Routing Table

*   **Action:** Update the routing layer (e.g., Nginx custom routing modules).
*   **Change:** Reroute traffic for the specific shop from its old pod (Pod 1) to the new pod (Pod 2).
*   **Traffic Redirection:** New requests hit Nginx, which now directs them to Pod 2 instead of Pod 1.
*   **Zero Downtime Achieved:** Because the databases were synchronized and writes were briefly paused (retried by the app), the switch is seamless for users.
*   **Post-Migration:**
    *   Resume accepting requests on the new shard.
    *   Validate the data in the new location.
    *   Delete the data from the old DB (DB1).

### Automation and Monitoring

*   The process is highly automated.
*   Human engineers still need to monitor the process to watch for anomalies or failures.
*   The general flow is technology-agnostic, with minor cosmetic changes for different systems.

## Key Engineering Insights

*   **Horizontal Scaling as the Foundation:** True scalability hinges on the ability to distribute load across multiple instances, not just making a single instance more powerful.
*   **The "Hot Shard" is an Inevitable Symptom:** As systems scale and data grows, load imbalances are bound to occur. Proactive rebalancing mechanisms are crucial.
*   **Stateful Data Migration is the Hard Part:** Moving stateless services is trivial; moving databases requires meticulous planning to maintain availability and integrity.
*   **Zero-Downtime Migration is a Multi-Stage Process:** It's not a single operation but a carefully orchestrated sequence of steps involving data copying, change synchronization, brief quiescence, and traffic redirection.
*   **Binlogs are Your Friend for Replication:** Understanding and leveraging database-specific replication logs (like MySQL's binlogs) is fundamental for capturing and applying changes incrementally.
*   **The Importance of Replication Lag:** Monitoring and managing the gap between the source and target data is critical for determining cutover readiness.
*   **Application-Level Resilience is Key:** Techniques like retries are not just for external API calls but are vital for masking internal infrastructure maintenance (like brief write pauses) from the end-user.
*   **The Routing Layer is the Control Plane:** The ability to dynamically change where traffic is directed is the linchpin that allows for seamless cutovers.
*   **Automation with Human Oversight:** While complex processes can and should be automated, critical infrastructure changes still benefit from human monitoring to catch edge cases.
*   **Tooling is Essential:** Building or adopting specialized tools (like ghostferry) abstracts away the complexity and makes these operations repeatable and less error-prone.

## Actionable Takeaways

*   **Implement a Hot Shard Detection Mechanism:** Set up alerts based on database metrics (e.g., CPU, IOPS, query latency) for individual shards to identify potential hot spots early.
*   **Explore Binlog/CDC for Your Database:** Investigate how your current database technology (PostgreSQL, SQL Server, etc.) handles change data capture or replication logs. Understand how to access and parse this information.
*   **Develop a Proof-of-Concept for Data Migration:**
    *   Select a non-critical table or dataset.
    *   Implement a script to perform a bulk copy to a staging database.
    *   Simultaneously, try to capture and apply updates from binlogs or a similar mechanism to the staging database.
    *   Measure the replication lag.
*   **Introduce Application-Level Retries:** Review your critical data write paths. Ensure that brief network glitches or temporary service unavailability result in retries rather than immediate failures that impact users.
*   **Design for Dynamic Routing:** If not already in place, explore how your load balancing or API gateway layer can be configured to dynamically switch traffic between different backend instances or shards based on configuration changes.
*   **Automate Infrastructure Data Movement:** Evaluate if any manual data migration tasks in your infrastructure could be scripted and automated.
*   **Consider Open-Source Sharding Tools:** If you are using sharding, research open-source tools like Ghostferry or other database-specific migration utilities that can simplify your operations.
*   **Document Your Migration Playbook:** Even if manual, document the step-by-step process for migrating data between shards, including pre-checks, migration steps, verification, and rollback procedures.
*   **Learn About Ghostferry:** If using MySQL, explore Ghostferry on GitHub. Even if not directly using it, studying its codebase can provide valuable insights into zero-downtime migration patterns.
*   **Review Your Database Utilization Metrics:** Regularly analyze resource utilization across your database shards to identify potential imbalances before they become critical hot spots.