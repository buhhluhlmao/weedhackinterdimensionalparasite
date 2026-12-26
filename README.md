# Weedhack Interdimensional Parasite

Welcome to the **Weedhack Interdimensional Parasite** project! This repository contains the source code and assets for the project. Below is a quick guide on how to push the entire folder to the GitHub repository at:

**https://github.com/buhhluhlmao/weedhackinterdimensionalparasite**

## Prerequisites

- Git installed on your machine (`git --version` should show a version).
- A GitHub account (optional, but needed to push to a remote repo).
- If you haven't set up SSH keys or a personal access token, follow GitHub's instructions for authentication.

## Step‑by‑step guide

1. **Check the current Git status**  
   Open a terminal in the root folder of this project and run:

   ```bash
   git status
   ```

   The output should indicate that the folder is already a Git repository (i.e., there is a `.git` directory). If you see an error like "not a git repository", you need to initialize one:

   ```bash
   git init
   ```

2. **Add the GitHub remote**  
   Set the `origin` remote to point at the GitHub repository:

   ```bash
   git remote add origin https://github.com/buhhluhlmao/weedhackinterdimensionalparasite.git
   ```

   You can verify the remote with:

   ```bash
   git remote -v
   ```

   You should see both `origin fetch` and `origin push` URLs.

3. **Choose (or confirm) the branch name**  
   By default most modern repos use `main`. Check the current branch:

   ```bash
   git branch
   ```

   - If you are already on `main` (or `master`), you can skip this step.  
   - If you are on another branch, you can either:
     - **Create a new `main` branch** and switch to it:

       ```bash
       git checkout -b main
       ```

     - **Rename the current branch** (if you prefer to keep the existing name):

       ```bash
       git branch -m <old‑branch‑name> main
       ```

4. **Stage all files**  
   Add every file and sub‑directory in the current folder to the staging area:

   ```bash
   git add .
   ```

5. **Commit the changes**  
   Create an initial commit (or add to an existing commit history). For a fresh repo, a typical message is:

   ```bash
   git commit -m "Initial commit – add full project source"
   ```

   If there are already commits, you can simply add new changes with `git add` and then `git commit`.

6. **Push to GitHub**  
   Push the `main` branch (or whatever branch you are on) to the remote repository and set the upstream tracking:

   ```bash
   git push -u origin main
   ```

   - The first time you push, `-u` is useful because it links your local branch to the remote one, so future `git push` / `git pull` commands can be run without specifying the branch name.

7. **Verify on GitHub**  
   Open your browser and navigate to the repository URL. You should see all the files you just pushed.

## Common Issues & Tips

- **Authentication errors** – If you get a permission denied error, make sure you are using an SSH key or a personal access token (PAT) with the `repo` scope. You can test authentication with:

  ```bash
  git ls-remote https://github.com/buhhluhlmao/weedhackinterdimensionalparasite.git
  ```

- **Changing the default branch name** – If the upstream repository already uses `master` instead of `main`, replace `main` in the commands above with `master`.

- **Large files** – If your project contains files larger than 100 MB, you may need to enable Git LFS (Large File Storage). Follow GitHub's LFS setup guide if you encounter “file too large” errors.

- **Frequent pushes** – After the initial push, you can simply run:

  ```bash
  git add .
  git commit -m "Your commit message"
  git push
  ```

  to update the remote repository.

---

That's it! Your entire folder is now safely stored on GitHub. Happy coding! 🚀