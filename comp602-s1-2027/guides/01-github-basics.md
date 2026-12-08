# GitHub Basics for COMP602

You will use GitHub for every assessment milestone. This guide covers just what you need.

## The five words you need

| Word | Meaning |
| --- | --- |
| **Repository (repo)** | A project folder, with its full history, stored on GitHub |
| **Commit** | A saved snapshot of your changes, with a short message |
| **Branch** | A separate line of work, so `main` stays safe |
| **Pull request (PR)** | A request to merge your branch into `main`. It is also where teammates review your work |
| **Issue** | A task, question or bug that someone needs to look at |

## One-time setup (about 10 minutes)

1. **Create a GitHub account.** Choose a username you'd be happy to show an employer.
2. **Install Git for Windows** from [git-scm.com](https://git-scm.com). It includes a credential manager, so your first push opens a browser window to sign in.
3. **Tell Git who you are:**
   ```
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
   Use the email on your GitHub account, or the private "no-reply" address shown in your GitHub email settings.
4. **Check it works:**
   ```
   git --version
   ```

*Prefer clicking to typing?* VS Code and GitHub Desktop both do the same things with buttons. The ideas are identical.

## The everyday loop

```
git switch main                   # start from main
git pull                          # get the latest changes
git switch -c short-branch-name   # make a new branch

# ... edit your files ...

git status                        # what changed?
git add path/to/file              # choose what to save
git commit -m "Add sitemap"       # save a snapshot
git push -u origin short-branch-name
```

Then open a **pull request** on GitHub. After the first push, later pushes on the same branch only need `git push`.

## Good commit messages

Say what you did, in a few words, starting with a verb.

| Good | Not helpful |
| --- | --- |
| `Add user journey for ordering` | `update` |
| `Fix contrast on error message` | `stuff` |
| `Write README setup steps` | `final final 2` |

## Good pull request habits

- **One pull request, one purpose.** Small ones are easier to review.
- **Say what and why** in the description.
- **A teammate reviews before merging.** Don't merge your own work without a second pair of eyes.
- **Delete the branch** after it is merged.

## Things that go wrong

| What you see | What to do |
| --- | --- |
| `rejected ... fetch first` when pushing | Someone else pushed first. Run `git pull`, then `git push` again |
| "I committed on `main` by mistake" | Don't panic. Nothing is lost. Ask your tutor before trying to undo it |
| **"I committed a password or API key"** | **Tell your tutor straight away and change the password or key.** Deleting the file does not remove it from the history |
| A merge conflict (`<<<<<<<` in a file) | You and a teammate changed the same lines. Open the file, keep the right version, delete the marker lines, then `git add` and `git commit` |

## Never commit

- `.env` files, passwords, API keys, tokens
- `node_modules/` (large and can be rebuilt)

Put these in a file called `.gitignore` so Git skips them.

## Quick reference

| I want to... | Command |
| --- | --- |
| Copy a repo to my laptop | `git clone <url>` |
| See what changed | `git status` |
| Switch branch | `git switch <name>` |
| Make a new branch | `git switch -c <name>` |
| Save a snapshot | `git add <file>` then `git commit -m "..."` |
| Send my commits to GitHub | `git push` |
| Get teammates' changes | `git pull` |
