# Part 2: Save your work

[Week 1](README.md) › Part 2 of 6

**In this part:** Make your own branch, and save snapshots of your work on it with Git.

---

## 5. Your own branch

📖 **Official docs:** [*Pro Git*: branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell).

**What it is:** *"A branch is a parallel version of a repository. It is contained within the repository, but does not affect the primary or main branch allowing you to work freely without disrupting the "live" version."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**Simply:** `main` is the team's real version of the code. You never change it directly: you make a **branch**, your own copy, and work there. At Grads Foundry `main` is **protected**: GitHub won't let anyone push to it, not even Kavya. Your work gets into `main` through a pull request (Part 3).

Make a branch for your notes, and switch to it:
```
git checkout -b start-my-notes
```
`git checkout`: *"Switch branches or restore working tree files"*. With `-b`, it makes a new branch and switches you onto it.

**You'll see:**
```text
Switched to a new branch 'start-my-notes'
```
The bottom-left corner of VS Code shows which branch you're on.

---

## 6. Save a change: status, diff, add, commit

📖 **Official docs:** [*Pro Git*: recording changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository), and [writing Markdown on GitHub](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

**What it is:** *"A commit, or "revision", is an individual change to a file (or set of files)."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**Simply:** a saved snapshot of your work, with a short message. Saving a file isn't enough: it only goes into the history when you commit it.

This is what you'll do many times a day: **change → add → commit**. Two commands help you along the way: `git status` (what has changed?) and `git diff` (exactly which lines?).

**Make a new file.** In VS Code, create a file called `notes.md` in your repo (right-click in the panel on the left → **New File**). Type this, and save (**Ctrl+S**):
```
# My notes for week 1
```
`.md` files are **Markdown**: *"an easy-to-read, easy-to-write language for formatting plain text"* ([GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github)). A line starting with `#` is a heading. Your repo's `README.md` is written in Markdown too.

**See what changed:**
```
git status
```

**You'll see:**
```text
Untracked files:
        notes.md
```
**Untracked** means "Git sees this file, but it isn't in the history yet".

**Save a snapshot:**
```
git add notes.md
git commit -m "Start my week 1 notes"
```
- `git add`: *"Add file contents to the index"*. The **index** is Git's list of changes for your next snapshot, so `git add` picks which changes go in.
- `git commit`: *"Record changes to the repository"*. It saves the snapshot, with a short message saying **what** you changed.

**Change it, and see exactly what changed.** Add a new line at the end of `notes.md`, and save:
```
- Git saves snapshots of my work.
```
(A line starting with `- ` is a list item. In Markdown, lines next to each other are joined into one, so start each note with `- ` to keep it on its own line.)

Then:
```
git status
git diff
```
`git status` now says `modified: notes.md`. `git diff` shows exactly which lines changed: `+` for added, `-` for removed. (Press **q** to close it if it fills the screen.)
```
git add notes.md
git commit -m "Add what I learned about Git"
```

**See your history:**
```
git log --oneline
```

**You'll see something like:**
```text
4f2a91c (HEAD -> start-my-notes) Add what I learned about Git
9b1c3e0 Start my week 1 notes
a03b7de (origin/main, main) Welcome
```
Newest first. Each line is a commit. Your two are on `start-my-notes`; `main` hasn't changed. The oldest one is ours: it's how your repo was made.

(If Git ever prints a warning about **LF** or **CRLF**, ignore it. It's about how Windows ends lines of text.)

**A good commit message** says what the change does, in a few words: "Add about me", "Fix the order total". Not "update", "changes" or "stuff". Your team reads these messages to understand the history.

Your commits are only on your laptop so far. Next, you'll send them to GitHub, and get them reviewed.

---

✅ **Part 2 done.** Next: **[Part 3: Pull requests, and your buddy](3-pull-requests.md)** →
