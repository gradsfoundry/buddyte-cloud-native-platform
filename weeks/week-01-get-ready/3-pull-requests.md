# Part 3: Pull requests, and your buddy

[Week 1](README.md) › Part 3 of 6

**In this part:** Send your branch to GitHub, open a pull request, get it reviewed, merge it, and bring the result back to your laptop.

---

## 7. Send your branch to GitHub: push

📖 **Official docs:** [*Pro Git*: working with remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes).

**What it is:** *"To push means to send your committed changes to a remote repository on GitHub.com."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**Simply:** your commits stay on your laptop until you push them. **Push** sends your work to GitHub; **pull** brings everyone else's work down to you.

```
git push -u origin start-my-notes
```
`origin` is *"the default name Git gives to the server you cloned from"*: your repo on GitHub. `-u origin start-my-notes` sends your new branch there. You only need it the first time you push a branch; after that, `git push` is enough.

You signed in with `gh auth login` in step 4 ([Part 1](1-your-tools.md)), so it just works. (If it ever asks for a password, run `gh auth login` again.)

---

## 8. Pull request, review, merge

📖 **Official docs:** [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), and [About pull request reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews).

**What it is:** *"Pull requests are proposals to merge code changes into a project."* ([GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)) *"Reviews allow collaborators to comment on the changes proposed in pull requests, approve the changes, or request further changes before the pull request is merged."* ([GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews))

**Simply:** a pull request says *"here's my change, please check it and put it into `main`"*. Someone **reviews** it first. Only once it's **approved** can it be **merged** into `main`.

### Open the pull request

1. Open https://github.com/gradsfoundry/buddyte-cloud-native-platform. A yellow bar says **start-my-notes had recent pushes**. Click **Compare & pull request**.
2. In the description, say what you changed and why, in a sentence or two: *"Started my week 1 notes, with what I learned about Git."*
3. Click **Create pull request**.
4. Open the **Files changed** tab. This is what a reviewer sees: every line you added.

### Your buddy reviews it

You're never on your own here: **grad-buddy**, your buddy on the team, reviews every pull request you open, any time of day, usually within a minute. It's a bot that checks your change, explains anything that needs fixing, and approves it when it's right.

Go back to the **Conversation** tab and wait a moment. You'll see one of these:

- ✅ **grad-buddy approved these changes**, with a short note on what it checked. Go ahead and merge.
- ❌ **grad-buddy requested changes**, with what's wrong and how to fix it. Fix it on your laptop, then `git add`, `git commit` and `git push` again (on the same branch). The pull request updates by itself, and your buddy reviews it again.

Until it's approved, GitHub shows **Merging is blocked**. That's `main`'s protection at work.

### Merge it

1. Click **Merge pull request**, then **Confirm merge**.
2. Click **Delete branch**. Its work is in `main` now.

---

## 9. Bring your laptop up to date: fetch and pull

`main` on GitHub has just changed: your merge is on it. `main` on your laptop doesn't know yet. Switch back to it:
```
git checkout main
```
Ask GitHub what's new:
```
git fetch
git status
```

**You'll see something like:**
```text
Your branch is behind 'origin/main' by 3 commits, and can be fast-forwarded.
```
`git fetch`: *"Download objects and refs from another repository"*. Simply: it downloads what's new on GitHub, **without changing your files**. Now Git knows two versions:
- `main`: the branch, as it is on your laptop
- `origin/main`: the same branch, as it is on GitHub

**See what's coming, before you take it:**
```
git diff main origin/main
```

**You'll see:** your notes, each line with a `+`: "this line will be added". (Press **q** to close it if it fills the screen.)

**Now take it:**
```
git pull
```

**You'll see something like:**
```text
Fast-forward
 notes.md | 2 ++
```
`git pull` is **fetch, then bring the changes into your files**. Your notes are on `main` now, on GitHub and on your laptop.

The branch on your laptop isn't needed any more:
```
git branch -d start-my-notes
```
`git branch`: *"List, create, or delete branches"*. With `-d`, it deletes one, but only a branch whose work is already merged, so you can't lose anything this way.

Most days you'll run `git pull` on `main` before you start new work: your team's changes arrive this way.

---

## Do it again, on your own

That's the loop engineers use every day: **branch → change → commit → push → pull request → review → merge → pull**. Go round it once more, on your own:

```
git checkout -b add-about-me
```
Create `about-me.md` with a few lines about you: where you studied, what you'd like to build. Then:
```
git add about-me.md
git commit -m "Add about me"
git push -u origin add-about-me
```
Open the pull request, wait for your buddy's review, merge it, and delete the branch. Then:
```
git checkout main
git pull
git log --oneline
```
"Add about me" is on `main`, on GitHub and on your laptop.

---

✅ **Part 3 done.** Next: **[Part 4: Docker](4-docker.md)** →
