#git commands
CASE STUDY 1: Setup Git Project
📌 Commands + Meaning
1.mkdir library-project --- Creates a new folder

2.cd library-project
Moves into that folder

3.git init
➡️ Initializes Git (starts version control)

4.touch app.py
➡️ Creates a Python file

5.git add app.py
➡️ Stages file (tells Git: track this file)

6.git commit -m "Initial commit"
➡️ Saves snapshot of your project
CASE STUDY 2: Track Changes
1.git status
➡️ Shows current state (modified files, staged files)

2.git diff
➡️ Shows what changes you made in code

3.git add .
➡️ Adds all changed files

4.git commit -m "Updated student module"
➡️ Saves changes

5.git log
➡️ Shows commit history
CASE STUDY 3: Branching (VERY IMPORTANT)
1.git branch login-feature
➡️ Creates a new branch

2.git checkout login-feature
➡️ Switches to that branch

👉 OR shortcut:

git checkout -b login-feature
git branch
➡️ Shows all branches
CASE STUDY 4: Merge Branch
1.git checkout main
➡️ Switch to main branch

2.git merge login-feature
➡️ Merges login feature into main
CASE STUDY 5: GitHub (Remote Repo)
1.git remote add origin https://github.com/your-username/repo.git
➡️ Connects your local project to GitHub

2.git push -u origin main

➡️ Uploads code to GitHub
CASE STUDY 6: Undo Mistakes
1git diff
➡️ Check changes

2.git checkout -- app.py
➡️ Discards changes (resets file)
CASE STUDY 7: Merge Conflicts
1.git merge login-feature
➡️ Try merging

👉 If conflict happens:

Open file
Fix manually
Then:
git add .
git commit -m "Resolved conflict"
CASE STUDY 8: Ignore Files
1.touch .gitignore
➡️ Create ignore file

Inside .gitignore:

*.log
*.tmp
__pycache__/

➡️ Git will ignore these files
CASE STUDY 9: Team Collaboration
1.git fetch
➡️ Gets latest updates (does NOT merge)

2.git pull
➡️ Fetch + merge updates
CASE STUDY 10: Final Release
1.git log
➡️ Check history

2.git push
➡️ Push final code

Workflow you’ll use MOST:

git add .
git commit -m "message"
git push

👉 Branch workflow:

git checkout -b feature
git add .
git commit -m "feature added"
git checkout main
git merge feature

1. Set GLOBAL (for all projects)
git config --global user.name "Your Name"

➡️ Sets your name for all repositories

git config --global user.email "your@email.com"

➡️ Sets your email globally
FULL WORKING FLOW (copy this)
git init
git add .
git commit -m "first commit"

git branch -M main

git remote add origin https://github.com/username/repo.git

git push -u origin main
🔍 Check if remote added
git remote -v

➡️ Shows connected repo

💥 If you already added wrong remote
git remote remove origin

Then add again:

git remote add origin https://github.com/username/repo.git
