# Homework #1: Git Workflow and History Management

## Tasks Completed
### 1. History Management
- Initialized the repository and simulated a messy development history.
- Performed an **Interactive Rebase** to squash and reword commits into a clean, professional history.
- **Tag v1.0** was applied to the final cleaned version of the `master` branch.

### 2. Disaster Recovery
- Simulated a "lost" commit by performing a `git reset --hard`.
- Used `git reflog` to locate the lost commit hash.
- Successfully recovered the work into a dedicated branch named `recovered-work`.

### 3. Custom Workflow
- Created a custom Git alias for better visualization:
  ```bash
  git config --global alias.visual "log --graph --oneline --all --decorate"
