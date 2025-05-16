## Topics to Study: *CI/CD Pipeline Basics*


### **What is a CI/CD Pipeline?**

1. **Definition**

   * Continuous Integration (CI): Automate building and testing of code on every change
   * Continuous Delivery/Deployment (CD): Automate releasing code to staging or production

2. **Purpose of a Pipeline**

   * Automate repetitive tasks
   * Ensure code quality and faster delivery
   * Minimize human errors

---

### **Core Components of a Pipeline**

3. **Source Control Integration**

   * Trigger pipelines on commits, pull requests, or merges

4. **Build Stage**

   * Compile code, install dependencies, prepare artifacts

5. **Test Stage**

   * Run automated tests (unit, integration, E2E)

6. **Deploy Stage**

   * Deploy artifacts to staging or production environments

7. **Notification & Monitoring**

   * Inform teams of build/test results
   * Monitor pipeline health

---

### **Pipeline Triggers**

8. **Event-Based Triggers**

   * On push, PR creation, tag creation, scheduled (cron)

9. **Manual Triggers**

   * Allow manual execution of pipeline stages

---

### **Best Practices**

10. **Keep Pipelines Fast and Reliable**

    * Optimize build and test speed
    * Avoid flaky tests

11. **Fail Fast**

    * Stop pipeline early on errors to save resources

12. **Use Stages and Jobs**

    * Break pipeline into logical units for parallelism and clarity

13. **Manage Secrets Securely**

    * Use encrypted variables or secret managers

---

### Suggested Learning Path

1. Understand basic CI/CD concepts and goals
2. Explore a simple pipeline YAML (GitHub Actions, GitLab CI, Jenkins)
3. Create a pipeline that builds, tests, and deploys a simple app
4. Learn to configure triggers and notifications
5. Practice debugging pipeline failures
