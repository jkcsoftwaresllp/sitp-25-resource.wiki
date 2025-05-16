## Topics for Interns to Study: *API Design & REST Principles*

---

### **Introduction to APIs**

1. **What is an API?**

   * Definition and real-world examples (e.g., weather API, payment API)
   * Types: REST, GraphQL, SOAP (focus on REST)

2. **HTTP Basics**

   * HTTP methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
   * Status codes: `200`, `201`, `400`, `401`, `403`, `404`, `500`, etc.
   * Request structure (headers, body, params, query)

3. **REST Principles (REpresentational State Transfer)**

   * Statelessness
   * Client-server separation
   * Resource-based (everything is a "noun": `/users`, `/orders`)
   * Uniform interface
   * Cacheable responses

---

### **Designing RESTful APIs**

4. **Resource Naming Conventions**

   * Use plural nouns (`/users`, `/products`)
   * Avoid verbs in endpoints (`/createUser`)

5. **Route Structure**

   * CRUD pattern:

     * `GET /users` – list users
     * `POST /users` – create user
     * `GET /users/:id` – get user by ID
     * `PUT /users/:id` – update user
     * `DELETE /users/:id` – delete user

6. **Versioning**

   * `v1`, `v2` in URL or header (e.g., `/api/v1/users`)

7. **Filtering, Sorting, Pagination**

   * Query params: `?page=2&limit=10`, `?sort=asc`, `?status=active`

---

### **Request & Response Standards**

8. **Standard Response Format**

   * Use JSON: `{ success: true, data: {...}, message: "" }`
   * Consistent error structure

9. **Error Handling**

   * Proper status codes
   * Informative messages
   * Don’t leak server internals

10. **Request Validation**

    * Validate `body`, `params`, and `query`
    * Use libraries: `express-validator`, `joi`, `zod`

---

### **Authentication & Security**

11. **Authentication Strategies**

    * API keys
    * JWT (JSON Web Tokens)
    * OAuth basics

12. **Security Best Practices**

    * Avoid exposing sensitive data
    * Rate limiting
    * CORS handling
    * HTTPS usage

---

### **Best Practices & Tooling**

13. **Idempotency**

    * `GET`, `PUT`, `DELETE` should be idempotent
    * `POST` is not idempotent

14. **API Documentation**

    * Swagger/OpenAPI basics
    * Postman collections for testing
    * Readable docs for frontend/backend teams

15. **Testing APIs**

    * Manual testing (Postman, Insomnia)
    * Automated tests (Jest + Supertest)

---

### Learning Roadmap

1. Learn HTTP & REST fundamentals
2. Build a basic CRUD API using Express
3. Implement versioning, pagination, and filtering
4. Add validation and authentication
5. Write Postman tests and generate documentation
