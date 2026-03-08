Lab 2 : Git Branching and Tagging
This repository contains the documentation and workflow for Lab 2, focusing on advanced Git operations including branch management, merging, stashing, and version tagging.

🛠 Lab Objectives
Initialize local repositories and sync with remote servers.

Manage parallel development using dev and test branches.

Implement version control using Annotated Tags.

Handle uncommitted changes using the Stash utility.

🚀 Step-by-Step Implementation
1. Project Initialization
Setting up the local environment and linking it to the remote repository.

Bash
git init
echo "Lab 2 - Version Control" > README.md
git add .
git commit -m "Initial commit: Add README"
git remote add origin git@github.com:Roumaysaa/Git-Lab2-ITI.git
git push origin main

2. Branching & Feature Development
Creating isolated environments for development and testing.

Dev Branch:

Bash
git checkout -b dev
echo "Hello from dev branch" > dev.txt
git add dev.txt
git commit -m "dev commit"
git push origin dev

Test Branch:

Bash
git checkout main
git checkout -b test
echo "Hello from test branch" > test.txt
git add test.txt
git commit -m "test commit"
git push origin test

3. Merging & Cleanup
Integrating features back into the main branch and removing stale branches.

Bash
# Merge process
git checkout main
git merge dev
git merge test
git push origin main

# Local Cleanup
git branch -d dev
git branch -d test

# Remote Cleanup
git push origin --delete dev
git push origin --delete test

4. Advanced Git Utilities
Switching Branches without Committing (Stashing)
I use git stash , If I need to switch branches but aren't ready to commit my work :

Bash
git stash             # Temporarily hide changes
git checkout -b new   # Move to new branch
git stash pop         # Bring changes back

Tagging Versions
Creating and managing release points.

Bash
git tag -a v1.7 -m "Version 1.7"  # Create annotated tag
git push origin v1.7                      # Push tag to remote
git tag                                   # List all tags

# Deleting tags
git tag -d v1.7                           # Delete locally
git push origin --delete v1.7             # Delete remotely

5. Media Integration
To include screenshots of the lab results in this documentation:

