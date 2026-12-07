# CaseBoard

### Git Workflow – Creating Your Own Branch

To avoid conflicts and protect the `main` branch, every team member must work on their own individual branch.

**Do not make changes directly on the `main` branch.**

### Step 1: Clone the repository

If you haven't cloned the project yet:

```bash
git clone <repository-url>
cd <project-folder>
```

### Step 2: Get the latest changes from main

```bash
git checkout main
git pull origin main
```

### Step 3: Create your own branch

Replace `YourName` with your name or preferred developer username.

```bash
git checkout -b YourName
```

For example:

```bash
git checkout -b John
```

This creates your branch and automatically switches you to it.

### Step 4: Confirm your current branch

```bash
git branch
```

The branch with the `*` symbol is your current working branch.

### Step 5: Push your branch to GitHub

```bash
git push -u origin YourName
```

Replace `YourName` with your actual branch name.

### Important Team Rules

1. Nobody should push directly to `main`.
2. Every developer must work on their own branch.
3. Always pull the latest changes from `main` before starting new work.
4. Commit and push your changes to your own branch.
5. When your work is ready, create a Pull Request (PR) targeting `main`.
6. The team lead will review and approve changes before they are merged into `main`.
7. Never merge changes into `main` without approval.