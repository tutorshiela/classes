# GitHub Practice: Your First Pull Request

**Time:** about 30 minutes · **Goal:** add a short profile to this repository using a branch and a pull request.

This is the same loop you will use all semester in your team repository: **branch → change → commit → push → pull request → review → merge.**

## Before you start

- A GitHub account
- Git installed (see [guides/01-github-basics.md](../guides/01-github-basics.md), "One-time setup")

## Steps

### 1. Fork the repository
Click **Fork** (top right of this page). GitHub makes your own copy under your account.

> If your tutor added you as a **collaborator**, you can skip the fork. Clone this repository directly and use your own branch.

### 2. Clone your copy to your laptop
```
git clone https://github.com/<your-username>/comp602-s1-2027.git
cd comp602-s1-2027
```

### 3. Make a branch
```
git switch -c add-<your-username>
```

### 4. Add your profile
Copy `practice/students/_example.md` to `practice/students/<your-username>.md` and fill it in.

> Share only what you're comfortable with. A preferred first name is enough. **Do not add your phone number or address.**

### 5. Commit and push
```
git status
git add practice/students/<your-username>.md
git commit -m "Add <your-username> profile"
git push -u origin add-<your-username>
```

### 6. Open a pull request
Go to your fork on GitHub. Click **Compare & pull request**. Fill in the template and click **Create pull request**.

### 7. Respond to review
Your tutor may ask for a small change. Edit the file, commit and `git push` again. The pull request updates itself.

### 8. After it's merged
On your fork, click **Sync fork**. Then on your laptop:
```
git switch main
git pull
```

## Done when

- [ ] My pull request has been merged
- [ ] I can say what a branch is and why we don't work directly on `main`

## Stretch levels (optional)

1. **Review a classmate.** Open a classmate's pull request. On **Files changed**, leave one helpful comment.
2. **Raise an issue.** Use the **Question** template to ask something you're unsure about.
3. **Fix something.** Find a typo or unclear step in a guide and fix it with a pull request. Mention the issue number with `Closes #<number>`.
