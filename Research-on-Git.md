# **Git**

## **What is Git?**

Git is a **version control system (VCS)** — basically software for tracking changes, managing versions, and keeping your files organized. What sets Git apart is that, unlike older VCS tools like CVS, which track changes **file by file**, Git tracks changes **at the data level**.

It keeps track of edits, stages them, and once you’re ready, commits them into the hidden .git repository. This gives you a permanent record of your project’s history.

---

## **How It Works**

Git runs **totally locally** — no internet needed. A Git repository lives inside a directory, which usually holds your code, wiki, research notes, or whatever you’re working on.

Here’s the flow:

- Git creates a **repository** — a kind of database for your project.
    
- Changes are first **staged**, then **committed**.
    
- Every commit is a snapshot of your project at that moment.
    
- Git stores only **differences**, not full file copies, so it’s fast and efficient.
    

---

## **Is Git Only for Software Development?**

  

Nope. Git is perfect wherever you need version control:

- **Academia** → TeX, LaTeX, Markdown notes, research papers.
    
- **Documentation** → Wikis, blogs, knowledge bases.
    
- **Creative work** → SVGs, configuration files, text-based design.
    

⚠️ Proprietary binary files like Word or Excel **technically work**, but diffs aren’t meaningful — Git can’t show line-by-line changes. Stick with plain text whenever possible.

---

## **Why Git is Good**

- Tracks every change and lets you **revert** if needed.
    
- Gives a complete **timeline** of your project.
    
- **Branching** lets you test ideas without touching the main project, then merge successful experiments.
    
- Makes **collaboration** easy via cloning, pushing, and merging.
    
- Works **offline** — no central server required.
    

---

## **What is GitHub?**

GitHub is a **hub for Git repositories**. It’s not Git itself — just a platform that hosts repos and adds extra tools:

- Web interface for issues, pull requests, and project boards.
    
- Easy collaboration over the internet.
    
- Integrations with CI/CD pipelines.
    

You **don’t need GitHub** to collaborate; Git works locally or over a network. But GitHub makes things super easy all the cool kids use it.

---

## **Glossary**

|**Term**|**What it means**|
|---|---|
|**Repository (repo)**|Your project tracked by Git|
|**Commit**|A snapshot of changes|
|**Branch**|A parallel line of development|
|**Merge**|Combine branches|
|**Remote**|Version of the repo hosted somewhere else (like GitHub)|
|**Staging area**|Where changes wait before committing|
|**HEAD**|The current branch or commit you’re working on|

---

## **Basic Git Commands**

```
git init                 # Create a new repo
git clone <url>          # Copy a repo
git add <file>           # Stage changes
git commit -m "msg"      # Save staged changes
git status               # Check current repo state
git branch               # List/create branches
git checkout <branch>    # Switch branches
git merge <branch>       # Merge branch into current
git pull                 # Get latest from remote
git push                 # Send commits to remote
```

---

## **Quick Tips**

- **Commit often**, small changes are easier to manage.
- **Use branches** always keep main clean.
- **Write clear commit messages** (readable by humans)
- **Pull regularly** stay in sync with teammates.
- **Use .gitignore**  exclude logs, configs, build artifacts.
    
---
## **Set Up Your Own Remote Git Server**


You don’t need GitHub. Host your own Git remote using SSH:

```
git init --bare project.git
```

- Share access via SSH accounts.
- Teammates push/pull over SSH.
---
## **Bonus: Advanced Git Tips**

- **Interactive Rebase** → clean up messy commit history:


```
git rebase -i HEAD~5
```

- **Stash** → save work temporarily without committing:
    

```
git stash
git stash pop
```

- **Cherry-pick** → apply a single commit from another branch:
    

```
git cherry-pick <commit-hash>
```

- **Bisect** → debug by finding which commit introduced a bug:
    

```
git bisect start
```

---

