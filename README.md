# 1.3-Git-GitHub-Introduction
1. GitHub Account, Profile Picture, and Bio
To set up your profile on GitHub:

Go to [https://github.com](https://github.com), sign up for a free account (or sign in), and verify your email.

Click your profile icon in the top-right corner → Settings → Public profile.

Upload a profile picture under Avatar, then enter a bio in the Bio box—for example:

Aspiring Data Scientist exploring Python, data analysis, machine learning, and real-world datasets.

Click Update profile.

2. Local Git Repository: InstaCloneDemo
Run these commands in your terminal to create the folder, initialize Git, add readme.txt, and make your first commit:
mkdir InstaCloneDemo
cd InstaCloneDemo
echo "Demo repository for Instagram clone experiments." > readme.txt
git init
git add readme.txt
git commit -m "Initial commit for InstaCloneDemo"

3. Public Repo PlaylistTracker & Pushing playlist.txt
On GitHub, click + (top-right) → New repository.

Name it PlaylistTracker, select Public, leave Add a README file unchecked (optional, avoids merge conflicts on first push), and click Create repository.

Copy your repository HTTPS URL ([https://github.com/](https://github.com/)<your-username>/PlaylistTracker.git), then run:

mkdir PlaylistTracker
cd PlaylistTracker
cat << 'EOF' > playlist.txt
1. Blinding Lights - The Weeknd
2. Levitating - Dua Lipa
3. Kesariya - Pritam, Arijit Singh
4. As It Was - Harry Styles
5. Tum Se Hi - Mohit Chauhan, Pritam
EOF
git init
git add playlist.txt
git commit -m "Add top 5 Spotify songs in playlist.txt"
git branch -M main
git remote add origin https://github.com/<your-username>/PlaylistTracker.git
git push -u origin main

4. Exploring Data Science Repository Structure
Many data science repositories organize work into standard folders depending on how the project is structured (some repos group files into topic subfolders or notebooks directly instead of using every folder below):

Folder Name,Typical Purpose in a Data Science Repo
data/,"Stores raw input files (CSV, JSON, Parquet), processed/cleaned datasets, or scripts/links to download datasets."
notebooks/,"Holds Jupyter or Colab notebooks (.ipynb) for exploratory data analysis (EDA), charts, and model prototyping."
src/,"Contains reusable Python modules/scripts for data cleaning, feature engineering, training, or evaluation."
docs/,"Stores documentation, project notes, architecture explanations, methodology guides, or reference materials."
When you browse a public repo on GitHub (such as a dataset analysis or notebook collection), open the Code tab to inspect its top-level directories, check the README.md for project scope, and note which folders are present in that specific repository.

5. Cloning a Repo and Viewing Commit History
To clone a public repository and inspect its commit log on your machine:

git clone https://github.com/donnemartin/data-science-ipython-notebooks.git
cd data-science-ipython-notebooks
git log -n 5

Clone command: git clone [https://github.com/donnemartin/data-science-ipython-notebooks.git](https://github.com/donnemartin/data-science-ipython-notebooks.git)
History command: git log (or git log -n 5 to view the 5 most recent commits, and git log -n 1 --format=%ad to print only the latest commit date).

Latest commit date: Because a live repository's latest commit depends on when you pull from GitHub—and I do not run live shell sessions on your machine—run git log -n 1 in your cloned folder and copy the Date: line shown for the top commit into your submission.


