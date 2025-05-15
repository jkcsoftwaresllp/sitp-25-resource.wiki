
## **Node.js Training Topics (1 Week Plan)**

### **Day 1: Introduction to Node.js & Environment Setup**

* What is Node.js? Why use it?
* Understanding the event loop and non-blocking I/O
* Installing Node.js and using `npm`
* Intro to `package.json` and project initialization
* Writing your first Node script

> Mini Task: Build a simple CLI tool that logs your name and current time.

---

### **Day 2: Core Modules & File System**

* Understanding CommonJS (`require`, `module.exports`)
* `fs` module (read, write, append, delete)
* `path` module and cross-platform paths
* Creating and reading JSON files
* Basic error handling with `try/catch`

> Mini Task: Build a basic note-taking CLI tool (create, list, delete notes)

---

### **Day 3: Building an HTTP Server (No Framework)**

* `http` module basics
* Handling routes manually (`/`, `/about`, etc.)
* Sending JSON and HTML responses
* Understanding request and response objects
* Setting headers and status codes

> Mini Task: Build a small HTTP server that serves different content based on routes

---

### **Day 4: Express.js Introduction**

* Installing and using Express
* Creating routes and route handlers
* Handling query params and route params
* Sending JSON responses
* Using `nodemon` for hot-reload

> Mini Task: Create a RESTful API with basic `GET`, `POST`, and `DELETE` endpoints

---

### **Day 5: Middleware, Error Handling & Modularization**

* What is middleware? Types of middleware
* `express.json()` and custom middleware
* Error handling middleware
* Breaking code into modules (routes, controllers)
* Project folder structure

> Mini Task: Build a modular CRUD API (e.g., for users or tasks)

---

### **Day 6: Working with Databases (MySQL Integration)**

* Installing MySQL driver or ORM (e.g., `mysql2`, `sequelize`, or `drizzle-orm`)
* Connecting Node.js to MySQL
* Performing basic queries (SELECT, INSERT, UPDATE, DELETE)
* Using async/await with DB operations
* Environment variables using `dotenv`

> Mini Task: Create a small backend with MySQL (e.g., User Management API)

---

### **Day 7: REST API, Security & Deployment Basics**

* RESTful architecture best practices
* Securing APIs with Helmet, rate-limiting, CORS
* Validating input with `express-validator` or `joi`
* Introduction to deployment (e.g., Render, Railway, or Vercel for backend)
* Logging and monitoring basics

> Mini Task: Secure and deploy your API from Day 6

---

## Optional Advanced Topics (post-training or future roadmap)

* JWT Authentication (Login/Register)
* Session handling with `express-session`
* File upload using `multer`
* Real-time communication using `Socket.io`
* Caching with Redis
* Unit testing with Mocha/Chai or Jest
