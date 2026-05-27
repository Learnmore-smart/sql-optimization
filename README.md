# SQL Optimization Skill

An expert guide to accelerating and tuning database queries. It covers the interpretation of query execution plans (`EXPLAIN ANALYZE`), composited indexing strategies, query rewriting patterns, and the N+1 query problem diagnosis.

## 🎯 When to Use This Skill
- A query is running slower than expected and needs optimization.
- You need to read and interpret `EXPLAIN` / `EXPLAIN ANALYZE` output.
- You are designing indexes for frequently-run queries or large tables.
- Debugging N+1 query problems in application code.
- Optimizing complex operations like `JOIN`s, subqueries, or aggregations.
- Choosing the best approach (e.g., `JOIN` vs Subquery, `CTE` vs Subquery, `EXISTS` vs `IN`).

## 🛠️ Key Techniques & Patterns

### 1. Execution Plan Analysis
Always use **`EXPLAIN ANALYZE`** to get real metrics. Watch for indicators like `Seq Scan` (missing index), `Nested Loop` with many rows (wrong join strategy), high-cost `Sort` (disk-based spills), and time vs. expected duration.

### 2. Indexing Strategies
- **The Golden Rule**: Index columns that appear in `WHERE`, `JOIN`, `ORDER BY`, or `GROUP BY` clauses.
- **Composite Indexes (Leftmost Prefix Rule)**: Order matters! Put equality columns first, then range/sort columns, and consider cardinality.
- Avoid functions on columns (use expression indexes instead) and type casting that prevents index usage.

### 3. Query Rewriting Patterns
- **Avoid `SELECT *`**: Fetch only necessary columns to save I/O and memory.
- **Subqueries vs JOINs**: Replace correlated subqueries with `JOIN` + `GROUP BY`.
- **`EXISTS` vs `IN`**: Use `EXISTS` for large subquery datasets (stops at first match) and `IN` for smaller ones.
- **Pagination**: Replace slow `OFFSET` pagination with Keyset pagination (cursor-based).
- **Avoid `DISTINCT`**: Reframe queries using `GROUP BY` or `EXISTS` to skip expensive sort/deduplication steps.

---

# SQL 优化技能 (SQL Optimization Skill)

加速数据库查询性能的系统指南。精通执行计划(`EXPLAIN`)的解读方式，分享复合索引策略以及优化左前缀规则的最佳实践。提供经典查询重写模式与 N+1 慢查询问题的通用排查和应对方案。

## 🎯 核心应用场景
- 修复因慢查询导致的系统响应延迟问题。
- 解析和分析 `EXPLAIN` / `EXPLAIN ANALYZE` 的输出结果，定位系统性能瓶颈。
- 为高频或大数据量的表单设计合理的数据库索引架构。
- 解决应用程序中的 N+1 查询问题。
- 对复杂的 `JOIN`、子查询和聚合操作进行重写和优化设计。

## 🛠️ 关键技术与优化方案

### 1. 执行计划深度解析
在优化时永远使用 **`EXPLAIN ANALYZE`**。关注异常指标，如 `Seq Scan`（全表扫描/缺少索引）、高耗时的 `Nested Loop`、以及落盘的 `Sort` 操作。

### 2. 索引设计策略
- **黄金法则**：务必为出现在 `WHERE`、`JOIN`、`ORDER BY` 或 `GROUP BY` 中的字段创建索引。
- **复合索引（最左前缀法则）**：严格注意字段顺序！优先放置等值匹配字段（`=`，`IN`），其后是范围和排序字段，并根据选择度（基数）进行优化。
- 规避因使用函数或强制数据类型转换导致的索引失效问题（可以考虑使用表达式索引修复）。

### 3. 查询重写模式
- **避免 `SELECT *`**：按需查询所需字段，减少 I/O 损耗与内存占用。
- **改造嵌套子查询**：避免在 `SELECT` 中使用每一行都会执行的关联子查询，改用 `JOIN` 搭配 `GROUP BY`。
- **合理使用 `EXISTS` 与 `IN`**：当子查询返回海量结果时使用 `EXISTS`；反之使用 `IN`。
- **深度分页优化**：舍弃耗时的 `OFFSET`，采用基于游标（Keyset）的分页方式避免无谓的全表扫描。
- **避免滥用 `DISTINCT`**：通过 `EXISTS` 或在特定的子查询去重后 `JOIN` 来替代昂贵的整体排序与去重。
