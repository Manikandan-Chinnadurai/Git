# Git
What is Git?

Git is a free, open-source, distributed version control system (DVCS) used to track changes in files, most notably source code during software development. It allows individuals and teams to collaborate efficiently on projects of any size by managing and recording a complete history of modifications

VCS = version control system

CVCS = Centralized Version Control System

DVCS = Distributed Version Control System

CVCS vs DVCS (Quick Comparison)

| Feature                 | **CVCS (Centralized VCS)**    | **DVCS (Distributed VCS)**               |
| ----------------------- | ----------------------------- | ---------------------------------------- |
| Repository location     | Single **central server**     | **Full copy** on every developer machine |
| Example tools           | SVN, CVS                      | Git, Mercurial                           |
| Network required        | ✅ Always required             | ❌ Not required for local work         |
| Offline work            | ❌ Not possible                | ✅ Fully possible                      |
| Speed                   | Slower (server-dependent)     | Faster (local operations)                |
| Single point of failure | ❌ Yes (server down = no work) | ✅ No (multiple copies exist)          |
| Branching & merging     | Limited, complex              | Easy and powerful                        |
| Collaboration           | Central control               | Flexible, distributed collaboration      |
| Backup & recovery       | Harder                        | Easy (every clone is a backup)           |

**This comparison image visually shows:**

**CVCS**

**CVCS** → One central server → all developers depend on it

One central repository

If server is down → no work

Example: SVN

**DVCS (Git)**

**DVCS** (Git) → Each developer has a full repository copy → faster, offline, resilient

Every developer has a full local copy

Can work offline

No single point of failure

👉 Git = DVCS

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/e85f7e6b-5de9-4d9e-9667-a534d1c6cda1" />

**Git Architecture**

Git has 3 areas:

**Working Directory** – where you edit files

**Staging Area** – files ready to commit

**Local Repository** – committed history

**Remote Repository** – GitHub / GitLab

**Flow:**

Edit → **git add** → **git commit** → **git push**

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/1b38ee5a-fd8c-4f60-891f-365bbae4eef4" />

**Basic Git Commands**

**Check Git version**  =  git --version

**Initialize Git** =  git init

**Check file status**  =  git status (or) git status -s (Shows only status)

**Add files to staging** = git add file.txt  (or)  git add . (add full directory)

**Commit changes** =  git commit -m "first commit"

**Git Configuration (One Time)**

|  git config --global user.name "Mani"  |
|  git config --global user.email "mani@gmail.com"  |

**Git Logs (History)**

git log

git log --oneline

git show <commit-id>

**Git Branch Basics (From multiple pages)**

Check branches = git branch

Create new branch = git branch dev

Switch branch = git checkout dev

Create & switch together = git checkout -b dev

👉 master/main is created automatically after first commit


