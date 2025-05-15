## **MySQL + Node.js Training Topics (1 Week Plan)**

### **Day 1: MySQL Basics**

* What is a relational database?
* Installing MySQL and setting up MySQL Workbench / CLI
* Creating a database and tables
* Data types (`INT`, `VARCHAR`, `DATE`, `TEXT`, `BOOLEAN`, etc.)
* CRUD operations:

  * `CREATE TABLE`
  * `INSERT INTO`
  * `SELECT`
  * `UPDATE`
  * `DELETE`

> Mini Task: Create a `users` table and perform basic CRUD operations

---

### **Day 2: MySQL Relationships & Constraints**

* Primary Key, Foreign Key, Unique, NOT NULL
* One-to-One, One-to-Many, Many-to-Many relationships
* `JOIN` operations (`INNER`, `LEFT`, `RIGHT`)
* Table normalization basics (1NF, 2NF, 3NF)
* Basic indexing

> Mini Task: Create `users` and `orders` tables with foreign key relation and join them in a SELECT query

---

### **Day 3: SQL Queries & Filtering**

* Filtering with `WHERE`, `LIKE`, `BETWEEN`, `IN`
* Sorting with `ORDER BY`
* Grouping with `GROUP BY`, `HAVING`, `COUNT`, `SUM`, `AVG`
* Subqueries and nested selects

> Mini Task: Fetch total orders and amounts per user using `GROUP BY`

---

### **Day 4: Connecting MySQL with Node.js**

* Installing MySQL packages (`mysql2`, `mysql`, `sequelize`, or `drizzle-orm`)
* Connecting MySQL using `mysql2` or ORM
* Creating reusable DB utility functions
* Performing queries using async/await
* Environment variables (`.env`) and secure DB credentials

```js
import mysql from 'mysql2/promise';
const db = await mysql.createConnection({ host, user, password, database });
```

> Mini Task: Fetch all users and render them via API endpoint (`/api/users`)

---

### **Day 5: Building a REST API (Node.js + Express + MySQL)**

* Project structure for scalability (MVC or modular)
* Creating routes, controllers, and services
* Performing CRUD operations via API
* Handling errors and status codes properly
* Using Postman to test APIs

> Mini Task: Build `/users` CRUD API using Express and MySQL

---

### **Day 6: Advanced DB Integration Topics**

* Input validation (e.g., `express-validator`)
* SQL Injection prevention with parameterized queries
* Pagination using `LIMIT`, `OFFSET`
* Dynamic query building (filters, search)
* Logging queries/errors

> Mini Task: Add pagination and search feature to the `/users` list endpoint

---

### **Day 7: Modularization & Deployment Basics**

* Splitting DB logic into separate files (`db.js`, `query.js`)
* Handling environment-based configs
* Testing DB APIs locally with `nodemon`
* Overview of hosting MySQL online (e.g., PlanetScale, Railway, Render)
* Simple deployment of Node.js + MySQL backend

> Mini Task: Deploy your REST API using Render/Railway and test from browser/Postman

---

## Optional Advanced Topics

* MySQL Views, Triggers, and Stored Procedures
* Connection pooling in Node.js
* Using MySQL with ORM (e.g., Sequelize or Drizzle ORM)
* DB migrations and version control
* Integrating authentication with MySQL (JWT + bcrypt)
