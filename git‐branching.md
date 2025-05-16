
## Topics to Study: *Git Branching*

---

### **Basics of Branching**

1. **What is a Branch?**

   * Independent line of development
   * Keeps work isolated from `main` or `master` branch

2. **Creating Branches**

   * `git branch <branch-name>`
   * `git checkout -b <branch-name>` (create & switch)

3. **Listing Branches**

   * `git branch` (local branches)
   * `git branch -r` (remote branches)

4. **Switching Branches**

   * `git checkout <branch-name>`
   * `git switch <branch-name>` (modern command)

---

### **Working with Branches**

5. **Making Changes on a Branch**

   * Commit code changes isolated to that branch
   * Best practice: work on feature or bugfix branches

6. **Merging Branches**

   * `git merge <branch-name>`
   * Fast-forward vs. recursive merges
   * Resolving merge conflicts

7. **Deleting Branches**

   * Locally: `git branch -d <branch-name>`
   * Remotely: `git push origin --delete <branch-name>`

---

### **Branching Strategies**

8. **Common Branching Models**

   * **Git Flow**: `main`, `develop`, feature, release, hotfix branches
   * **GitHub Flow**: simple branch per feature, PRs directly to `main`
   * **Trunk Based Development**: short-lived branches, frequent merges

9. **Naming Conventions**

   * `feature/<feature-name>`
   * `bugfix/<issue-number>`
   * `hotfix/<issue-description>`

---

### **Advanced Branching Topics**

10. **Rebasing Branches**

    * `git rebase <branch>` to keep a clean history
    * Differences between merge and rebase

11. **Tracking Remote Branches**

    * `git fetch`
    * `git branch -u origin/<branch>`

12. **Handling Conflicts During Merge/Rebase**

    * Manual conflict resolution
    * Using GUI tools (VSCode, Sourcetree)

---

### Suggested Learning Path

1. Create and switch between branches locally
2. Make commits on feature branches
3. Merge feature branches into `main` or `develop`
4. Practice resolving merge conflicts
5. Learn and apply a branching model (Git Flow or GitHub Flow)
6. Push branches to remote and open Pull Requests
