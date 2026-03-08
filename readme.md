# Lab 2 : Git Branching and Tagging

This repository contains the documentation and workflow for Lab 2, focusing on advanced Git operations including branch management, merging, stashing, and version tagging.

## 🛠 Lab Objectives

- Initialize local repositories and sync with remote servers.
- Manage parallel development using dev and test branches.
- Implement version control using Annotated Tags.
- Handle uncommitted changes using the Stash utility.

## 🚀 Step-by-Step Implementation

### 1. Project Initialization
Setting up the local environment and linking it to the remote repository.

```bash
git init
echo "Lab 2" > README.md
git add .
git commit -m "Readme"
git remote add origin git@github.com:Roumaysaa/Git-Lab2-ITI.git
git push origin main
```

### 2. Branching & Feature Development

Creating isolated environments for development and testing.

#### Dev Branch:

```bash
git checkout -b dev
echo "Hello from dev branch" > dev.txt
git add dev.txt
git commit -m "dev commit"
git push origin dev
```

#### Test Branch:

```bash
git checkout main
git checkout -b test
echo "Hello from test branch" > test.txt
git add test.txt
git commit -m "test commit"
git push origin test
```

### 3. Merging & Cleanup

Integrating features back into the main branch and removing stale branches.

#### Merge process

```bash
git checkout main
git merge dev
git merge test
git push origin main
```

#### Remote Cleanup

```bash
git push origin --delete dev
git push origin --delete test
```

### 4. Advanced Git Utilities

Switching Branches without Committing (Stashing)
I use git stash , If I need to switch branches but aren't ready to commit my work :

```bash
git stash             # Temporarily hide changes
git checkout -b new   # Move to new branch
git stash pop         # Bring changes back
```

### 5.Tagging Versions
Creating and managing release points.

```bash
git tag -a v1.7 -m "Version 1.7"  # Create annotated tag
git push origin v1.7                      # Push tag to remote
git tag                                   # List all tags
```

#### Deleting tags
```bash
git tag -d v1.7                           # Delete locally
git push origin --delete v1.7             # Delete remotely
```

### 6. Media Integration
To include screenshots of the lab results in this documentation:

📝 upload Images in readme.md
To display your lab screenshot directly in the README, use this syntax:

![Tag Commands](./tag.png)

#### Add the image file and update README
```bash
git add tag.png README.md
git commit -m "Update documentation with lab results"
git push origin main
```

