For Experiment 2 – GitHub Version Control and Collaboration, it will take approximately:


Objective: To create a GitHub repository, connect it to a local Git repository, push commits, clone, fetch, pull, create branches, merge using a Pull Request, and perform stash, tag and revert operations.

We will use Git Bash + GitHub + VS Code.

Step 1: Create a local project
Open Git Bash.

Execute:

mkdir my-website
cd my-website
3. Create an HTML file:

echo "<h1>My Personal Website</h1>" > index.html
4. Initialize Git:

git init -b main
5. Add and commit the file:

git add .
git commit -m "Initial commit"
Step 2: Create a remote repository on GitHub
Open https://github.com

Login to your account.

Click the + icon.

Select New repository.

Repository name: my-website

Select Public.

Do not initialize with README (we already have a local commit).

Click Create repository.

Step 3: Connect local repository to GitHub
Copy your repository HTTPS URL from GitHub.

It will look like:

https://github.com/USERNAME/my-website.git
Execute:

git remote add origin https://github.com/USERNAME/my-website.git
Rename the branch to main if necessary:

git branch -M main
Push your code:

git push -u origin main
Expected result
Your index.html file should appear on GitHub.

Step 4: Push another commit
Make a change:

echo "<p>Welcome to my website</p>" >> index.html
Execute:

git add .
git commit -m "Update website"
git push
This uploads your latest commit to GitHub.

Step 5: Clone the repository
Cloning means creating a local copy of a remote repository.

Go outside the original project folder:

cd ..
Execute:

git clone https://github.com/USERNAME/my-website.git
Enter the cloned folder:

cd my-website
You now have a second local copy.

Step 6: Perform Fetch and Pull operations
We will simulate a second team member using the cloned folder.

A. Make a change from the second copy

echo "<h2>Team Member Update</h2>" >> index.html
git add .
git commit -m "Team member update"
git push
B. Return to your original project

Open another Git Bash window and enter the original folder:

cd my-website
Fetch changes:

git fetch origin
Fetch downloads information about remote changes but does not merge them into your current branch.

Pull changes:

git pull origin main
Pull downloads and integrates remote changes into your current branch.

Step 7: Create a feature branch
A branch allows developers to work on a new feature without directly modifying the main branch.

Execute:

git checkout -b feature/about
Create a new file:

echo "<h1>About Us</h1>" > about.html
Add and commit:

git add .
git commit -m "Add about page"
Push the feature branch:

git push -u origin feature/about
Step 8: Create and merge a Pull Request
Open your GitHub repository.

Click Compare & pull request (if displayed).

Base: main.

Compare: feature/about.

Click Create pull request.

Click Merge pull request.

Click Confirm merge.

Expected result
Your feature branch changes are now merged into the main branch.

Update your local main branch:

git checkout main
git pull origin main
Step 9: Perform Git Stash operation
Stash temporarily saves uncommitted changes.

First create a change:

echo "<p>Temporary work</p>" >> index.html
Save the changes:

git stash
View saved stash:

git stash list
Restore the changes:

git stash pop
Your temporary changes will be restored.

Step 10: Perform Git Tag operation
Tags are used to mark important versions of a project.

Create a tag:

git tag v1.0
View tags:

git tag
Push the tag to GitHub:

git push origin v1.0
Step 11: Perform Git Revert operation
Revert is used to undo a previous commit by creating a new commit.

First, view commit history:

git log --oneline
Copy the commit ID of the commit you want to undo.

Execute:

git revert COMMIT_ID
Replace COMMIT_ID with the actual commit hash.

If a text editor opens, save and close it to complete the revert.

Push the changes:

git push origin main
Important: After testing git stash pop, clean up the temporary change before proceeding:

git restore index.html
This prevents an uncommitted change from interfering with the revert operation.

Step 12: Verify all operations
Execute:

git status
git branch
git remote -v
git log --oneline
git tag
These commands help verify your repository, branches, remote connection, commits and tags.

Quick revision – Commands to remember
Operation

Command

Initialize

git init -b main

Add files

git add .

Commit

git commit -m "message"

Connect GitHub

git remote add origin URL

Push

git push -u origin main

Clone

git clone URL

Fetch

git fetch origin

Pull

git pull origin main

Create branch

git checkout -b branch-name

Stash

git stash

Restore stash

git stash pop

Create tag

git tag v1.0

Revert

git revert COMMIT_ID

What to remember for your practical
Push: Upload local changes to GitHub.

Clone: Download a repository for the first time.

Fetch: Check/download remote updates without merging.

Pull: Download and integrate remote changes.

Branch: Work on a separate version of the project.

Pull Request: Request to merge branch changes.

Stash: Temporarily save uncommitted changes.

Tag: Mark a particular version.

Revert: Undo a commit safely by creating another commit.

My suggestion: Practice Steps 1–8 first, then Steps 9–11. The most important part is understanding the GitHub connection, push/pull and Pull Request workflow.
