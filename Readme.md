# Git & GitHub Learning Repository

This repository documents my hands-on learning and practice of **Git** and **GitHub** version control systems.  
The goal of this project is to understand how developers manage source code, collaborate using branches, and safely merge changes using industry-standard workflows.

---

## Objective

- To learn the fundamentals of Git and GitHub
- To practice version control commands in a real repository
- To understand branching, merging, and pull request workflows
- To gain confidence in handling merge conflicts

---
## Terminologies
→ Stage meaning → Alright, my changes are ready – They can move to the next step. Staging is the 2nd step in our “Local Git’s Workflow”. Thinking of the staging area as a middle ground where
  all the files are saved and sits between the working directory and the local repository. 
→ Local Repository: Once we are confident about our work, we commit it. Committing means permanently storing and saving those changes to our local repository. Locking up about the recorded
  version of our project’s history.
→ Repository: A Repository is a place where all the versions of your files and their complete change history are stored.

→ Local to Remote → Store code to Remote
→ Remote to Local → Pull code to Local

→ What is .gitignore? 
  It is used to ignore files that Git should not track.
  Example: node_modules/, .env, .log files
→ git push: Sending local changes to the remote
→ git fetch: Bringing remote changes into your local repository, but not merging them yet.
→ git pull: Fetching + merging - so, your working directory immediately reflects the remote changes.
→ git pull = git fetch + git merge
→ git stash: used to temporarily save changes you've made in your working directory without committing them.
→ git revert: git revert is a command used to undo the changes made by a specific commit, without deleting that commit from the project history.  
→ git rebase: git rebase is a command used to integrate changes from one branch onto another by moving or combining a sequence of commits. 
→ git status: Only shows current repository state
→ git reset: Moves HEAD and can unstage changes
→ git fork: A Fork is a copy of someone else’s repository that is created under your own GitHub account.
  It allows you to experiment or make changes without affecting the original project.
  After making changes, we can push or pull a request to suggest updates to the original repository.
→ Star: A Star is like bookmarking a repository on GitHub.
  It shows appreciation for our project.
  Helps us save and quickly find useful repositories.
  Publicly shows that we are interested in that project.
→ Issues: Issues are used to track tasks, bugs, improvements, or discussions in a repository.
  Used for reporting bugs
  Requesting features
  Assigning tasks to contributors
  Managing project workflow
  Each issue can include:
   → Title
   → Description
   → Labels
   → Assignees
   → Comments
→ README.md: A README.md file is the main documentation file of a repository.
  It usually contains: 
  Project Name
  Description
  Installation Steps
  Usage instructions
  Technologies used
  Author information
  It helps anyone understand:
  What does the project do?
  How to run it?
  How to contribute?


## Tools & Technologies Used

- **Git** – Distributed Version Control System  
- **GitHub** – Remote repository hosting and collaboration platform  
- **Git Bash (Windows)** – Command-line interface for Git  

---

## Topics Covered

### 1. Git Configuration
- Installed Git on local machine
- Configured global username and email
- Verified configuration using Git commands

### 2. Repository Creation & Cloning
- Created a new GitHub repository
- Cloned the remote repository to the local system
- Understood the meaning of an “empty repository” warning

### 3. Staging and Committing Changes
- Created files locally
- Used `git add` to stage changes
- Used `git commit` to save snapshots with meaningful messages

### 4. Branching
- Created multiple branches for different tasks
- Switched between branches using Git commands
- Maintained isolation of changes per branch

### 5. Merging
- Merged feature branches into the `main` branch
- Understood fast-forward merges
- Cleaned up branches after merging

### 6. Pull Request Workflow
- Pushed branches to GitHub
- Created Pull Requests
- Reviewed and merged Pull Requests
- Learned how GitHub handles collaborative workflows

### 7. Merge Conflict Resolution
- Encountered real merge conflicts during `git pull`
- Identified conflict markers in files
- Manually resolved conflicts
- Completed merge by committing resolved changes

---

## Repository Structure
learning-github/
│
├── README.md 
├── notes.md 
├── text-1.txt 


---

## Key Learnings

- Git tracks **changes**, not just files
- Branches allow safe and independent development
- Git merges **branches**, not individual files
- Pull Requests help review and manage changes
- Merge conflicts are normal and solvable
- Always pull before pushing when working with remote repositories

---

## Sample Git Commands Practiced

```bash
git clone
git status
git add
git commit
git branch
git checkout
git merge
git pull
git push
git init
git reset
git rm <file-name>
git log
ls
cd <dir-name>
mkdir <dir-name>
touch <file-name>


