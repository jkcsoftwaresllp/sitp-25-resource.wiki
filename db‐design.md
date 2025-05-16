## Topics for Interns to Study: *Database Design & Normalization*


### **Introduction to Databases**

1. **What is a Database?**

   * Purpose and types: Relational (SQL) vs. Non-relational (NoSQL)
   * Use cases for SQL (MySQL, PostgreSQL) vs. NoSQL (MongoDB)

2. **Basic Database Terminology**

   * Tables, Rows, Columns
   * Primary Keys & Foreign Keys
   * Indexes, Constraints

3. **ERD (Entity Relationship Diagram)**

   * Visualizing tables, relationships, and attributes
   * One-to-One, One-to-Many, Many-to-Many relationships

---

### **Relational Database Design**

4. **Schema Design Best Practices**

   * Naming conventions (snake\_case or camelCase)
   * Data type selection (INT, VARCHAR, BOOLEAN, etc.)
   * Avoiding redundant and inconsistent data

5. **Types of Relationships**

   * One-to-One
   * One-to-Many (most common)
   * Many-to-Many (using join tables)

6. **Keys & Constraints**

   * Primary Key
   * Foreign Key
   * Unique, NOT NULL, DEFAULT, CHECK constraints

7. **Indexes**

   * Basic indexing
   * When and why to use indexes
   * Impact on performance

---

### **Normalization**

8. **What is Normalization?**

   * Goal: reduce data redundancy and improve data integrity
   * Steps are called "Normal Forms" (1NF, 2NF, 3NF, etc.)

9. **1NF – First Normal Form**

   * Eliminate repeating groups
   * Atomic values only

10. **2NF – Second Normal Form**

    * Remove partial dependencies (only applies to composite keys)

11. **3NF – Third Normal Form**

    * Remove transitive dependencies (non-key depending on non-key)

12. **Beyond 3NF**

    * BCNF (Boyce-Codd Normal Form)
    * Denormalization (when and why to do it for performance)

---

### **Design Patterns & Tools**

13. **Designing for Scalability**

    * Sharding vs. Partitioning
    * Horizontal vs. Vertical scaling (overview level)

14. **Using ERD Tools**

    * dbdiagram.io, Lucidchart, DrawSQL
    * Reverse engineering existing databases

15. **Version Control for Databases**

    * SQL migrations using tools like:

      * Sequelize / Prisma / Drizzle (ORMs)
      * Knex / Liquibase / Flyway (migration tools)

---

### **Advanced Topics (Optional for Later Stages)**

16. **ACID Properties**

    * Atomicity, Consistency, Isolation, Durability

17. **Transactions**

    * Committing or rolling back changes

18. **Referential Integrity**

    * Enforcing valid relationships between tables

19. **Data Modeling in NoSQL (Optional)**

    * Embedding vs. referencing
    * Denormalization in document databases like MongoDB

---

### Suggested Learning Path

1. Learn SQL basics and ERD modeling
2. Understand relationships and constraints
3. Apply 1NF → 3NF normalization to real examples
4. Build a normalized schema for a sample app
5. Use an ORM (like Sequelize/Prisma) to enforce your schema
6. Practice writing migration scripts and queries

