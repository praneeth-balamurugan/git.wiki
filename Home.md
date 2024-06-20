
Add and commit the changes:
```bash
git add readme.md
git commit -m "commit from branch 1"
```

Push the branch to the remote repository:
```bash
git push origin branch-1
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


Add and commit the changes:
```bash
git add readme.md
git commit -m "commit from branch 1"
```

Push the branch to the remote repository:
```bash
git push origin branch-1
```

###Git Practise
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

![Screenshot 2024-06-20 214242](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/b44af3f3-0771-4e5c-8a5c-649487aa6cf6)


Add and commit the changes:
```bash
git add readme.md
git commit -m "commit from branch 1"
```

Push the branch to the remote repository:
```bash
git push origin branch-1
```

![Screenshot 2024-06-20 214315](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/e989eb40-dc03-4847-9ed9-fdb90fc54ea8)
![Screenshot 2024-06-20 214315](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/d3f5147d-22b1-4088-8254-97be6ffcf2af)
![Screenshot 2024-06-20 214349](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/a9d708ab-2f9b-4335-bb1c-d5399d082c10)
![Screenshot 2024-06-20 214349](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/6ed80e64-d127-4446-a773-de04acfbe5cc)
![Screenshot 2024-06-20 214416](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/10c17bb4-8e18-48ee-a315-a38671a49ce4)
![Screenshot 2024-06-20 214416](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/1f250b73-fc56-41f5-b381-3bca0876f8ad)
![Screenshot 2024-06-20 214437](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/ed6c3c74-4dfa-4281-b44c-f92ebbf6da75)
![Screenshot 2024-06-20 214437](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/cf298366-8981-45ce-b03a-ea31c447502c)
![Screenshot 2024-06-20 214457](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/e0e00823-12d3-4296-972b-efbebbef7088)
![Screenshot 2024-06-20 214457](https://github.com/praneeth-balamurugan/git-practise/assets/142014147/92edaa54-ed85-4982-b54d-c730a71c199f)
x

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