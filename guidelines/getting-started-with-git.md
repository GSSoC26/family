# Getting Started with Git - A Guide for GSSoC'26 Contributors

If you've never used Git before (or have used it a bit but things still feel shaky), this is where you start. This covers everything you need to go from zero to raising your first pull request.

---

## What is Git and why does it matter here?

Git is a version control system. It keeps track of changes to files over time and lets multiple people work on the same project without stepping on each other's code.

GitHub is the platform that hosts Git repositories online. When you contribute to a GSSoC project, you're working with a repo hosted on GitHub, using Git to manage your changes locally.

---

## Before you start - set up Git

**1. Install Git**

Download and install from [git-scm.com](https://git-scm.com/downloads). If you're on Linux, run:

```bash
sudo apt install git
```

**2. Configure your name and email**

This links your commits to your identity. Use the email associated with your GitHub account.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**3. Verify the setup**

```bash
git config --list
```

---

## Step 1 - Fork the project

Go to the project's GitHub page and click **Fork** in the top right corner. This creates a copy of the repo under your own GitHub account. You'll be making all your changes on this copy.

---

## Step 2 - Clone your fork locally

Once forked, click the green **Code** button on your fork and copy the URL. Then clone it to your machine:

```bash
git clone https://github.com/<your-username>/<forked-repo>.git
```

Move into the project folder:

```bash
cd <forked-repo>
```

---

## Step 3 - Add the original repo as an upstream remote

This lets you pull in updates from the main project later so your fork stays up to date.

```bash
git remote add upstream https://github.com/<original-org>/<original-repo>.git
```

Check that both remotes are set:

```bash
git remote -v
```

You should see both `origin` (your fork) and `upstream` (the original).

---

## Step 4 - Sync your fork before starting work

Always pull the latest changes from upstream before you create a new branch. This avoids merge conflicts later.

```bash
git pull upstream main
```

---

## Step 5 - Create a branch for your work

Never work directly on `main`. Create a new branch with a name that reflects what you're doing.

```bash
git checkout -b fix/typo-in-readme
```

Or for a feature:

```bash
git checkout -b feature/add-dark-mode
```

---

## Step 6 - Make your changes

Open the project in your editor and make the changes related to the issue you picked. Keep things focused - one issue, one branch.

---

## Step 7 - Stage and commit your changes

Check what changed:

```bash
git status
```

Stage all changed files:

```bash
git add .
```

Or stage specific files only:

```bash
git add path/to/file.js
```

Commit with a clear, descriptive message:

```bash
git commit -m "fix: correct typo in contributing guide"
```

Good commit messages are short but specific. Avoid things like `fix stuff` or `update`.

---

## Step 8 - Push to your fork

```bash
git push -u origin fix/typo-in-readme
```

---

## Step 9 - Open a Pull Request

Go to your fork on GitHub. You'll see a banner saying your branch is ahead with a **Compare and pull request** button - click that.

Fill in the PR title and description. Reference the issue you're fixing by adding `Closes #<issue-number>` in the description. This links the PR to the issue automatically.

Submit the PR and wait for a review.

---

## Common things that go wrong

**"I made changes on main by mistake"**

You can move uncommitted changes to a new branch:

```bash
git stash
git checkout -b your-new-branch
git stash pop
```

**"My fork is behind the original repo"**

Pull from upstream and push to your fork:

```bash
git pull upstream main
git push origin main
```

**"I have a merge conflict"**

Open the conflicting files, look for the `<<<<<<`, `======`, and `>>>>>>` markers, and manually resolve the conflict. Then stage the file and commit.

```bash
git add path/to/conflicted-file
git commit -m "resolve merge conflict"
```

---

## Useful commands to keep around

| Command | What it does |
|---------|--------------|
| `git status` | Shows what is staged, unstaged, or untracked |
| `git log --oneline` | Shows recent commits in a compact format |
| `git diff` | Shows changes not yet staged |
| `git branch` | Lists your local branches |
| `git checkout <branch>` | Switches to a different branch |
| `git stash` | Temporarily saves uncommitted changes |
| `git stash pop` | Restores stashed changes |

---

If you get stuck or something breaks, drop it in the [discussions](https://github.com/orgs/GSSoC26/discussions/new/choose) and someone will help you sort it out.
