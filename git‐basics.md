## Topics to Study: *Git Fundamentals*

---

### **Getting Started with Git**

1. **What is Git?**

   * Distributed version control system
   * Difference between Git and GitHub/GitLab/Bitbucket

2. **Installing Git**

   * Installation for Windows, macOS, Linux
   * Basic setup: `git config`

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

3. **Creating a Repository**

   * `git init` for a new project
   * `git clone` to copy a remote repo

---

### **Basic Git Commands**

4. **Staging and Committing**

   * `git add .` / `git add <file>`
   * `git commit -m "Meaningful message"`

5. **Checking Status and History**

   * `git status`
   * `git log`
   * `git diff`

6. **Pushing and Pulling**

   * `git push` to upload changes
   * `git pull` to download latest changes

7. **Branching**

   * `git branch` / `git checkout -b <branch-name>`
   * `git switch` (modern alternative to `checkout`)
   * `git merge <branch-name>`

8. **.gitignore**

   * Ignoring unnecessary files (e.g., `node_modules/`, `.env`)
   * Creating and managing a `.gitignore` file

---

### **Remote Collaboration**

9. **Working with Remotes**

   * `git remote -v`
   * `git remote add origin <url>`

10. **Handling Merge Conflicts**

    * What causes them?
    * How to resolve them using:

      * Git CLI
      * Visual tools (VSCode, GitKraken)

11. **Pull Requests (PRs) / Merge Requests (MRs)**

    * How to create a PR on GitHub/GitLab
    * Importance of code reviews

---

### **Good Practices & Workflow**

12. **Commit Message Guidelines**

    * Write meaningful, concise messages (e.g., `"Fix: typo in login logic"`)

13. **Branching Strategy**

    * `main`, `dev`, `feature/*`, `bugfix/*` naming conventions

14. **Reverting and Resetting**

    * `git revert <commit>`
    * `git reset --soft` / `--mixed` / `--hard` (use cautiously)

15. **Stashing Changes**

    * Temporarily save work with `git stash`
    * `git stash pop` to reapply

---

### **Optional Advanced Topics**

16. **Interactive Rebase**

    * Rewriting commit history: `git rebase -i`
    * Squashing and cleaning up commits before pushing

17. **Tags & Releases**

    * `git tag v1.0.0`
    * Lightweight vs. annotated tags

18. **Git Hooks (Intro Only)**

    * Running scripts pre-commit, pre-push, etc.

---

### Suggested Learning Path

1. Practice local Git commands (`init`, `add`, `commit`, `log`)
2. Connect to remote repositories on GitHub
3. Create branches and understand merge workflows
4. Simulate merge conflicts and resolve them
5. Submit PRs, get code reviewed, and merge
6. Follow proper commit guidelines and use `.gitignore` effectively


