## Topics for Interns to Study: *Query Optimization & Indexing*

---

### **Understanding Performance Basics**

1. **What is Query Optimization?**

   * The process of improving the efficiency of SQL queries
   * Reducing response time and server load

2. **What are Indexes?**

   * Data structures (like B-trees) that speed up search queries
   * Analogy: index in a book vs. scanning every page

3. **Why Optimization Matters**

   * Impacts user experience, especially in large databases
   * Helps reduce costs on cloud database services

---

### **Indexes in Practice**

4. **Types of Indexes**

   * **Primary Key Index** (automatically created)
   * **Unique Index**
   * **Composite Index** (multi-column)
   * **Full-Text Index** (for text search)
   * **Spatial Index** (for geo-coordinates)

5. **Creating and Managing Indexes**

   ```sql
   CREATE INDEX idx_username ON users(username);
   DROP INDEX idx_username ON users;
   ```

6. **When to Use Indexes**

   * Frequently searched columns (`WHERE`, `JOIN`, `ORDER BY`)
   * Foreign key columns
   * Avoid indexing columns with high duplication (e.g., `gender`)

7. **When NOT to Use Indexes**

   * On small tables (no real performance gain)
   * On columns with very low cardinality
   * On frequently updated columns (can slow down `INSERT`/`UPDATE`)

---

### **Query Optimization Techniques**

8. **Understand the `EXPLAIN` Keyword**

   * Analyze query execution plans
   * Identify table scans, index usage, join types

   ```sql
   EXPLAIN SELECT * FROM users WHERE email = 'test@example.com';
   ```

9. **Using `LIMIT` and `OFFSET` Wisely**

   * Avoid using large offsets (`OFFSET 10000`) — prefer cursor-based pagination

10. **Avoid `SELECT *`**

    * Only query required columns to reduce data load

11. **Proper JOIN Usage**

    * Use appropriate `INNER JOIN`, `LEFT JOIN`, etc.
    * Ensure both sides of the join are indexed

12. **Filter Early, Aggregate Late**

    * Apply `WHERE` clauses before `GROUP BY` or `ORDER BY`

13. **Use Subqueries vs. Joins Carefully**

    * Depending on use case and indexes, joins may be faster

---

### **Advanced Optimization Concepts**

14. **Covering Indexes**

    * Index includes all queried columns, avoiding table access

15. **Query Caching (MySQL 5.x)**

    * Understand when and how MySQL caches queries

16. **Partitioning (Intro Only)**

    * Dividing large tables into smaller, manageable parts

---

### **Performance Monitoring & Tools**

17. **Slow Query Logs**

    * Enable MySQL’s slow query logging
    * Identify expensive queries for optimization

18. **Tools to Analyze and Optimize**

    * MySQL Workbench (Visual EXPLAIN)
    * Percona Toolkit
    * dbForge, JetBrains DataGrip

---

### Suggested Learning Path for Interns

1. Understand what indexes are and how they improve performance
2. Learn to use `EXPLAIN` to analyze queries
3. Practice writing efficient queries using indexed columns
4. Measure query speed with and without indexes
5. Optimize joins, filters, and aggregations
6. Explore slow query logging in MySQL

