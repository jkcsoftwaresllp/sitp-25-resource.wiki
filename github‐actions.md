## Topics for Interns to Study: *GitHub Actions & CI/CD*


### **Introduction to CI/CD**

1. **What is CI/CD?**

   * Continuous Integration (CI): Automatically testing and integrating code changes frequently
   * Continuous Deployment/Delivery (CD): Automatically deploying code to production or staging environments

2. **Benefits of CI/CD**

   * Faster feedback on code changes
   * Reduced manual errors
   * Reliable and consistent deployments

---

### **Getting Started with GitHub Actions**

3. **What are GitHub Actions?**

   * Built-in automation and workflow engine in GitHub
   * Define workflows triggered by GitHub events (push, pull request, schedule, etc.)

4. **Workflow Basics**

   * YAML syntax for defining workflows (`.github/workflows/`)
   * Key concepts: jobs, steps, runners, triggers

5. **Common Triggers**

   * `push`, `pull_request`, `schedule` (cron), `workflow_dispatch` (manual)

---

### **Writing and Using Workflows**

6. **Creating a Simple Workflow**

   * Example: Run tests on every push
   * Steps: checkout code, install dependencies, run tests

7. **Using Marketplace Actions**

   * Reuse existing actions (e.g., `actions/checkout`, `actions/setup-node`)
   * How to find and integrate marketplace actions

8. **Environment Variables & Secrets**

   * Using secrets to store sensitive data (API keys, tokens)
   * Accessing environment variables in workflows

---

### **Advanced CI/CD Concepts**

9. **Matrix Builds**

   * Run tests/builds in parallel across multiple OS or Node versions

10. **Deployments**

    * Automate deployments to services like AWS, Heroku, Vercel
    * Using deploy actions and custom scripts

11. **Artifacts & Caching**

    * Cache dependencies to speed up builds
    * Upload and download build artifacts

12. **Workflow Security Best Practices**

    * Limit write permissions for tokens
    * Use least privilege principles for secrets

---

### **Monitoring & Troubleshooting**

13. **Viewing Workflow Runs**

    * Check logs and statuses on GitHub Actions tab

14. **Debugging Failed Jobs**

    * Interpret logs
    * Rerun jobs or workflow with debugging enabled

15. **Notifications**

    * Set up alerts for failed or successful runs

---

### Suggested Learning Path

1. Understand CI/CD concepts and why they matter
2. Write a simple GitHub Actions workflow for testing
3. Use environment variables and secrets safely
4. Explore matrix builds and caching techniques
5. Automate a simple deployment (e.g., deploy static site to GitHub Pages)
6. Learn to monitor and debug workflows on GitHub
