# PostgreSQL Query Planning: Generating Execution Plans

## Executive Summary
*   PostgreSQL's query planner parses SQL, generates a parse tree, and then uses the planner/optimizer to create an execution plan.
*   The planner/optimizer's goal is to find the most efficient query execution plan by considering all possible execution paths.
*   A cost-based optimizer estimates the cost of each potential plan based on factors like disk access, rows processed, and index usage.
*   Table scanning strategies considered include sequential scans and index scans.
*   For joins, PostgreSQL considers three algorithms: Nested Loop, Merge Join, and Hash Join.
*   Join order is critical; PostgreSQL (especially for small numbers of tables) performs an exhaustive search for the best join sequence.
*   The `geqo_threshold` (defaulting to 12) determines whether an exhaustive search or a statistics-based estimation is used for join order optimization.
*   Projections (columns selected in the `SELECT` clause) are ideally pushed down in the execution plan to reduce data processed at each stage.
*   The process involves generating candidate plans for table scans, join algorithms, and join orders, then selecting the one with the lowest estimated cost.
*   Subsequent videos will cover cost computation details.

## Detailed Notes
### Query Parsing and Planning Overview
*   When PostgreSQL receives a SQL query, it first parses it to create a parse tree.
*   This parse tree is then handed over to the planner and optimizer.
*   The planner/optimizer's core responsibility is to generate an optimal query execution plan for the given SQL query.
*   To find the "most optimal" plan, it must first generate *all possible* execution plans that would yield the same result.
*   The optimizer then selects the plan with the lowest estimated cost.

### Cost-Based Optimization
*   PostgreSQL employs a cost-based optimizer.
*   For each generated plan, the optimizer estimates the associated cost.
*   Cost estimation considers factors like:
    *   Estimated number of disk accesses.
    *   Estimated number of rows to be processed.
    *   Whether appropriate indexes are being used.
*   The plan with the minimum estimated cost is chosen.

### Table Scan Strategies
*   A fundamental step in query planning is determining how to scan involved tables.
*   Two primary scan methods are considered:
    *   **Sequential Scan:** Reads every row in the table. This is the default.
    *   **Index Scan:** Uses an index to locate specific rows, which is generally faster if a suitable index exists.
*   The optimizer doesn't automatically assume an index is always best; it generates candidates for both.
*   **Example:** For `SELECT * FROM blogs WHERE user_id = 1729 ORDER BY timestamp;`
    *   Candidate 1: Sequential scan of the `blogs` table.
    *   Candidate 2: Index scan on `blogs` using an index on `user_id` (if available).
    *   Candidate 3: Considers if an index on `timestamp` would be beneficial for the `ORDER BY` clause.

### Join Algorithms
*   Joining tables is a critical and complex part of query execution.
*   There are three main algorithms for joining two tables:
    *   **Nested Loop Join:** Iterates through rows of one table and for each row, scans the other table. Efficient for small outer tables or when the inner table can be efficiently accessed via an index.
    *   **Merge Join:** Requires both input tables to be sorted on the join keys. It then merges the sorted lists. Efficient for large, already sorted datasets or when the data is sorted by the join key.
    *   **Hash Join:** Builds a hash table on one (smaller) table and probes it with rows from the other (larger) table. Generally efficient for large datasets where indexes are not suitable or available.
*   The choice of join algorithm depends on:
    *   Size of the tables.
    *   The join condition (e.g., equality joins often favor Hash Join).
    *   Column value distribution (cardinality).
    *   Whether data is already sorted.

### Join Order Optimization
*   The order in which tables are joined significantly impacts performance.
*   Joining tables A and B can be done as (A JOIN B) or (B JOIN A), yielding the same result but potentially with different costs.
*   For multiple tables, the sequence of joins matters greatly. Joining tables that reduce the intermediate result set early can speed up subsequent joins.
*   This problem is analogous to matrix chain multiplication, often solved using dynamic programming.
*   PostgreSQL's planner typically performs an **exhaustive search** for the best join sequence.

#### Genetic Query Optimizer (geqo) Threshold
*   For a small number of tables (relations) in the `FROM` clause, PostgreSQL uses an exhaustive search.
*   The `geqo_threshold` parameter (defaulting to 12) defines this limit.
*   If the number of relations is less than or equal to `geqo_threshold`, an exhaustive search is performed across all join orders and algorithms.
*   If the number of relations exceeds the threshold, PostgreSQL estimates and picks the best plan using available statistics, as an exhaustive search becomes computationally too expensive.
*   The rationale is that the cost of computing an optimal plan via exhaustive search for many tables outweighs the potential benefit over a statistically estimated "good enough" plan.

### Projection Optimization (Attribute Pushdown)
*   Projections refer to the columns being selected in the `SELECT` clause.
*   The planner tries to push these projections as low as possible in the query execution plan.
*   This means selecting only the necessary columns early in the plan, rather than processing and passing unneeded columns through multiple stages.
*   **Benefit:** Reduces the amount of data processed and transferred between plan nodes, leading to more efficient execution.
*   Projections are typically applied alongside `WHERE` clauses to filter data as early as possible.

### Candidate Set Generation
*   The planner generates a candidate set of potential execution plans by combining:
    *   Table scan methods (sequential, index).
    *   Join algorithms (Nested Loop, Merge, Hash).
    *   Join orders.
    *   Projection strategies.
*   Each candidate plan is then cost-estimated, and the one with the lowest cost is selected.

## Key Engineering Insights
*   **Exhaustive Search vs. Heuristics:** The decision to use exhaustive search (up to `geqo_threshold`) versus statistics-based estimation is a classic engineering tradeoff between guaranteed optimality for small inputs and practical efficiency for large inputs.
*   **The Cost of Planning:** Query planning itself has a computational cost. The optimizer aims to find a plan that is *significantly* better than naive approaches, without spending more time planning than it saves during execution.
*   **Data Shape Matters:** The effectiveness of different join algorithms and scan methods is highly dependent on the size, distribution, and pre-sorted state of the data. This underscores the importance of understanding your data.
*   **Attribute Pushdown as a General Optimization Principle:** The concept of pushing operations (like projections) as early as possible in a processing pipeline to minimize data flow is a widely applicable pattern in system design, not just database query planning.
*   **Join Order is Critical for Multi-Way Joins:** For queries involving many tables, the join order can have an exponential impact on performance, making dedicated optimization for this aspect crucial.
*   **Tradeoff between Plan Quality and Planning Time:** For very large numbers of tables, it's more efficient to spend less time planning and accept a potentially suboptimal plan, rather than spending an excessive amount of time planning and potentially having a slower overall query.

## Actionable Takeaways
*   **Understand Your Scan Methods:** When analyzing slow queries, check `EXPLAIN` output for sequential scans on large tables where an index might be beneficial. Consider adding appropriate indexes.
*   **Monitor `geqo_threshold`:** For databases with consistently small join sets (e.g., < 12 tables) that might be experiencing slower planning, evaluate if increasing `geqo_threshold` (with caution) could yield better plans. Conversely, if planning time is excessive for queries with a moderate number of joins, consider if `geqo_threshold` is too high for your workload.
*   **Review `EXPLAIN` for Join Strategies:** Identify which join algorithms (Nested Loop, Merge, Hash) PostgreSQL is choosing for your critical queries and understand why. This can inform indexing strategies or data structuring.
*   **Consider Data Sorting for Merge Joins:** If Merge Joins are frequently chosen for large datasets, investigate if data can be efficiently sorted on join keys either through application logic, materialized views, or careful indexing.
*   **Implement Attribute Pushdown in Custom Code:** When building data processing pipelines or ETL jobs, always aim to select/filter data as early as possible to reduce the amount of data moved between stages.
*   **Experiment with Indexes:** For queries with `ORDER BY` clauses, create indexes on the ordering columns to see if PostgreSQL can leverage them effectively, potentially avoiding costly sort operations.
*   **Learn `EXPLAIN ANALYZE`:** Practice using `EXPLAIN ANALYZE` to understand not just the planned execution path but also the *actual* costs and row counts, which can reveal discrepancies between planner estimates and reality.