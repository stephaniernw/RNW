# Shopify Theme Repository

Custom Shopify theme codebase managed via GitHub and synced directly to Shopify's Staging (Dev/Test) and Live environments.

---

## Branching & Store Environments

| Branch | Connected Shopify Environment | Purpose |
| :--- | :--- | :--- |
| `staging` | **Dev / Test Store** | Active development, QA testing, and client review before release |
| `main` | **Live Store** | Production theme; updated only after `staging` changes are verified and approved |

> **Source of Truth Rule:** Always treat GitHub as the single source of truth. Changes made directly inside Shopify Admin (**Edit code** or **Customize**) do not automatically sync back to GitHub and will be overwritten on the next push to the connected branch.

---

## Prerequisites

* **Git** configured with SSH or a GitHub Personal Access Token (PAT)
* **Shopify CLI** (`shopify version` to verify):
  ```bash
  brew tap shopify/shopify
  brew install shopify-cli


Git Commands Quick Reference
Branching & Switching
Bash
git branch -a                    # List local and remote branches
git checkout staging             # Switch to staging branch
git checkout main                # Switch to main branch
git checkout -b feature/name     # Create and switch to a new branch
Checking Changes & Committing
Bash
git status                       # Check modified, staged, and untracked files
git diff                         # View unstaged line changes
git add .                        # Stage all changes
git add path/to/file.liquid      # Stage a single specific file
git commit -m "Fix layout issue" # Commit staged changes with a message
Pulling, Pushing & Merging
Bash
git pull origin staging          # Pull latest remote commits into staging
git push origin staging          # Push local staging commits to GitHub
git push -u origin feature/name  # Push a new branch and set upstream tracking
git merge staging                # Merge staging into the currently checked-out branch
git log -n 5 --oneline           # View recent commits
Handling Conflicts & Local Mistakes
Bash
git merge --abort                # Abort an in-progress merge if needed
git checkout -- path/to/file     # Discard unstaged changes in a single file
git reset --soft HEAD~1          # Undo last commit while keeping changes staged