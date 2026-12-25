# Git & GitHub Learning Notes

A personal reference repository created while learning Git and GitHub fundamentals—covering version control concepts, collaboration workflows, and core CLI commands.

## Repository Structure

* `desc.txt` — Notes on Git as a distributed version control system (DVCS), commits, branching, collaboration, and Git vs. GitHub concepts.
* `commands/Basic_commands.txt` — Starter reference for essential Git commands.
* `README.md` — Project overview and navigation.

## Key Concepts Covered

* **Version Control & History:** Tracking file changes over time and rolling back to earlier snapshots (commits).
* **Branching & Collaboration:** Isolating feature work in branches and merging changes without overwriting teammates' progress.
* **Distributed Workflow:** Keeping local copies of project history for offline work and remote syncing.

## Git Commands Quick Reference

### Setup & Initialization
| Command | Purpose |
| :--- | :--- |
| `git config --global user.name "Your Name"` | Sets the author name attached to your commits. |
| `git config --global user.email "you@example.com"` | Sets the author email attached to your commits. |
| `git init` | Turns your current local folder into a new, empty Git repository. |
| `git clone <url>` | Downloads an existing remote repository and its full history onto your computer. |

### Daily Workflow (Tracking Changes)
| Command | Purpose |
| :--- | :--- |
| `git status` | Lists which files are modified, staged, or untracked in your working directory. |
| `git add <file>` / `git add .` | Moves specific files or all changed files into the staging area to prepare them for a snapshot. |
| `git commit -m "Description"` | Saves a permanent snapshot of your staged changes with a short message explaining what changed. |
| `git diff` | Shows the exact line-by-line changes made to files that have not been staged yet. |
| `git log` | Displays the chronological history of commits in the repository. |

### Branching & Merging
| Command | Purpose |
| :--- | :--- |
| `git branch` | Lists all local branches in your repository and highlights the current branch. |
| `git checkout -b <branch-name>` / `git switch -c <branch-name>` | Creates a new branch and immediately switches your working directory to it. |
| `git checkout <branch-name>` / `git switch <branch-name>` | Switches from your current branch to another existing branch. |
| `git merge <branch-name>` | Combines the changes from the specified branch into your current active branch. |

### Syncing with Remote Repositories
| Command | Purpose |
| :--- | :--- |
| `git remote add origin <url>` | Connects your local repository to a remote server such as GitHub or GitLab. |
| `git pull` | Fetches the latest changes from the remote repository and merges them into your local branch. |
| `git push -u origin <branch-name>` | Uploads local commits to the remote repository for the first time; afterward you can run `git push`. |

### Undoing Mistakes
| Command | Purpose |
| :--- | :--- |
| `git restore <file>` | Discards uncommitted local changes in a file and reverts it back to the last commit. |
| `git reset HEAD <file>` | Removes a file from the staging area while keeping your edits intact on disk. |

## How to Use This Repo

1. Clone the repository to your machine:
   ```bash
   git clone [https://github.com/SC-Createss/git_learning.git](https://github.com/SC-Createss/git_learning.git)
