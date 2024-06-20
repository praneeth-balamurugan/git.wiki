# Git Practice Guide

## Introduction
This guide will walk you through the basic Git operations, including creating a repository, initializing it, pushing code, creating branches, and merging branches back into the main branch.

## Steps

### 1. Creating and Initializing a Git Repository
First, create a new directory for your project and navigate into it:
```bash
mkdir git-practice
cd git-practice
```

Initialize an empty Git repository:
```bash
git init
```

### 2. Adding a File and Committing
Create a new file and add some content to it:
```bash
echo "praneeth" >> readme.md
```

Check the status of your repository to see the new file:
```bash
git status
```

Add the file to the staging area:
```bash
git add readme.md
```

Commit the file to the repository:
```bash
git commit -m "first commit"
```

### 3. Creating and Switching to a Branch
Rename the current branch to `main`:
```bash
git branch -M main
```

Set the remote repository URL and push the code to the remote repository:
```bash
git remote add origin https://github.com/praneeth-balamurugan/git-practice.git
git push -u origin main
```

### 4. Creating a New Branch and Adding a File
Create and switch to a new branch `branch-1`:
```bash
git checkout -b branch-1
```

Add content to the `readme.md` file in `branch-1`:
```bash
echo "Praneeth It" >> readme.md
```


Add and commit the changes:
```bash
git add readme.md
git commit -m "commit from branch 1"
```

Push the branch to the remote repository:
```bash
git push origin branch-1
```

### 5. Creating Another Branch and Adding Another File
Create and switch to a new branch `branch-2`:
```bash
git checkout -b branch-2
```

Create a new file and add some content to it:
```bash
echo "Another file content" >> anotherfile.txt
```

Add and commit the new file:
```bash
git add anotherfile.txt
git commit -m "added anotherfile.txt in branch-2"
```

Push the branch to the remote repository:
```bash
git push origin branch-2
```

### 6. Pulling Changes to the Main Branch
Switch back to the main branch:
```bash
git checkout main
```

Pull the changes from `branch-1` into `main`:
```bash
git merge branch-1
```

Push the updated `main` branch to the remote repository:
```bash
git push origin main
```

## Conclusion
Practiced the basic Git operations including repository initialization, committing changes, creating branches, pushing to a remote repository, and merging branches. This is a fundamental workflow that you will use frequently in real-world projects.

---