# Visualizing-Git

Open in Browser [Visualizing Git](https://git-school.github.io/visualizing-git/). 

> [!Tip]
> Type Clear to reset your visualization.
> 
---

## 1. Basic Commit History

```sh
git commit
```

*What to say:*
“I just created my first commit—this is a snapshot of my project.”

```sh
git commit
```

*What to say:*
“Now there are two commits. Each new commit moves HEAD forward in the history.”

```sh
git commit
```

*What to say:*
“Every commit adds to our timeline, making it easy to track progress and changes.”

**ProTip:**
The yellow `HEAD` label always shows your current position in the history!

---

## 2. Branching and Merging

```sh
git commit
```

*What to say:*
“Let’s start with a commit on `master`.”

```sh
git branch feature
```

*What to say:*
“I just created a new branch called `feature`. It points to the same commit as `master` right now.”

```sh
git checkout feature
```

*What to say:*
“Switching to the `feature` branch—now any new commits will happen here.”

```sh
git commit
```

*What to say:*
“I made a commit on `feature`. Notice how `master` stays where it was.”

```sh
git checkout master
```

*What to say:*
“Switching back to `master` so I can work there too.”

```sh
git commit
```

*What to say:*
“Added a commit on `master`. Now our history has split—we’ve got two lines of development.”

```sh
git merge feature
```

*What to say:*
“Now I’m merging `feature` into `master`. You’ll see a merge commit with two parents—this combines the work from both branches.”

**ProTip:**
Merges help you bring different lines of work back together. Try making more branches to see how Git handles lots of changes!

---

## 3. Fast-Forward Merge vs. True Merge Commit

**Fast-Forward Example:**

```sh
git commit
```

*What to say:*
“Let’s start with a couple of commits.”

```sh
git commit
```

*What to say:*
“One more commit to build our base.”

```sh
git branch bugfix
```

*What to say:*
“I’ll make a `bugfix` branch—right now it matches `master`.”

```sh
git checkout bugfix
```

*What to say:*
“Switching to the `bugfix` branch to make a fix.”

```sh
git commit
```

*What to say:*
“Now, `bugfix` is one commit ahead.”

```sh
git checkout master
```

*What to say:*
“Back to `master`—no new commits here since branching.”

```sh
git merge bugfix
```

*What to say:*
“This is a fast-forward merge. `master` simply catches up to `bugfix`—no merge commit needed.”

**Now for a true merge commit:**

```sh
git branch another-feature
```

*What to say:*
“Let’s try a different scenario with more activity.”

```sh
git checkout another-feature
```

*What to say:*
“Switching to `another-feature` to do some work.”

```sh
git commit
```

*What to say:*
“Adding a commit to `another-feature`.”

```sh
git checkout master
```

*What to say:*
“Back to `master` to make a commit in parallel.”

```sh
git commit
```

*What to say:*
“Now both branches have their own commits.”

```sh
git merge another-feature
```

*What to say:*
“Merging now creates a real merge commit with two parents, because both branches have unique changes.”

**ProTip:**
Fast-forward merges move the pointer; true merges record where changes joined up, which is great for complex projects!

---

## 4. Reset vs. Revert

```sh
git commit
```

*What to say:*
“Let’s build up some history.”

```sh
git commit
```

*What to say:*
“Another commit, just to see how changes stack up.”

```sh
git commit
```

*What to say:*
“One more for good measure.”

```sh
git reset HEAD~1
```

*What to say:*
“I used `reset` to move the branch pointer back by one. The last commit has disappeared! Be careful with this on shared branches.”

```sh
git commit
```

*What to say:*
“Adding a new commit after the reset. The previous ‘future’ commit is lost.”

```sh
git revert HEAD
```

*What to say:*
“Now, I’ll use `revert`. Instead of deleting history, it adds a new commit that undoes the last one. This is a safer way to roll back changes.”

**ProTip:**
Use `revert` for undoing things on shared branches, and `reset` only for cleaning up local work!

---

## 5. Cherry-Pick Demo

### **Scenario:**

You want to bring over more than one commit from a feature branch to `master`—without merging the entire branch.

### **Step-by-Step Walkthrough**

```sh
git commit
```

*What to say:*
“Let’s start with a base commit on `master`.”

```sh
git branch feature
```

*What to say:*
“I’m creating a `feature` branch to do some work.”

```sh
git checkout feature
```

*What to say:*
“Switching to the `feature` branch.”

```sh
git commit
```

*What to say:*
“Adding a first commit on `feature`.”

```sh
git commit
```

*What to say:*
“Now I’ll add a second commit—imagine this is another small improvement.”

```sh
git commit
```

*What to say:*
“One more commit, maybe a bugfix.”

```sh
git checkout master
```

*What to say:*
“Back to `master`. Suppose I only want the second and third commits from `feature`.”

---

#### **Option 1: Cherry-pick Commits One by One**

*(Cherry-pick the second commit from feature branch—replace `<hash>` with the actual commit hash as shown in the tool. In the Visualizing Git tool, the commit hashes will appear as `C1`, `C2`, etc.)*

```sh
git cherry-pick <hash-of-second-commit>
```

*What to say:*
“I’ll cherry-pick just the second commit from `feature`. You can do this with any individual commit hash.”

```sh
git cherry-pick <hash-of-third-commit>
```

*What to say:*
“Now I cherry-pick the third commit the same way. These changes are now in `master`, but I skipped the first commit.”

---

#### **Option 2: Cherry-pick a Range of Commits (Advanced)**

*If the tool supports it, you can cherry-pick a range like this:*

```sh
git cherry-pick <hash-of-first-commit>^..<hash-of-third-commit>
```

*What to say:*
“This command cherry-picks all commits from just after the first commit up to and including the third commit, all in one go.”

*(You may need to enter this as separate cherry-pick commands in the tool if it doesn’t support the range syntax. If so, just do them one by one as in Option 1.)*

---

**ProTip:**

* `git cherry-pick` is not just for single commits. You can pick any number of specific commits, in any order you like!
* If you cherry-pick out of order or with lots of branch divergence, you might get conflicts—this is a chance to demo conflict resolution!

---

### **Extra Talking Points:**

* Cherry-pick is useful for hotfixes, code promotion, and patching specific features without merging full branches.
* You can see each cherry-picked commit gets a new hash but retains the original commit message (plus a note about being cherry-picked).

---

If you want a copy-paste version **with sample hashes filled in** (like `git cherry-pick C2`), let me know after you try the demo—you can read the commit IDs right in the tool’s visual!

**ProTip:**
`cherry-pick` is perfect for grabbing just the change you want from another branch, without all the other work that might be in progress.

---
