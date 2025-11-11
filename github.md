🧠 What is Git?

Git is a version control system — it helps you track changes in your code, collaborate with others, and revert to previous versions when needed.

🗂️ Keeps a history of every change in your project.

👨‍💻 Helps multiple developers work together without overwriting each other’s work.

🔄 You can easily roll back to older versions if something breaks.

🌐 What is GitHub?

GitHub is a cloud platform that hosts Git repositories online.
It lets you:

Store your code safely in the cloud.

Collaborate with others (like team members).

Contribute to open-source projects.

Use CI/CD, project management tools, and more.

Think of Git as your local tool, and GitHub as the remote home for your code.


🏗️ Basic Git Workflow

Here’s how a normal Git workflow looks:

1. Initialize a repository (or clone one)

2. Make changes to files

3. Stage changes

4. Commit changes

5. Push to GitHub



1. Initialize a Repository
git init


🔹 2. Clone a Repository
git clone <repo_url>


3. Check Repository Status
git status

🔹 4. Add Files to Staging Area
git add filename        # add a specific file
git add .               # add all files


🔹 5. Commit Changes
git commit -m "Your commit message"


🔹 6. Connect Local Repo to GitHub
git remote add origin https://github.com/yourusername/reponame.git



🔹 7. Push Changes to GitHub
git push -u origin main


🔹 8. Pull Latest Changes from GitHub
git pull origin main