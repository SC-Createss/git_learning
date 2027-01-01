# git_learning

Git and GitHub study notes, workflow guides, and repository hygiene templates built for data analytics projects (Python, SQL, Excel, and Power BI).

## Workflow Guides & Templates

- [Data-Safe `.gitignore` Template](./notes/gitignore.template) — Ignores environments, secrets, OS junk, large raw datasets (`*.csv`, `*.xlsx`, `*.parquet`), and Power BI temporary artifacts, with notes on when Git LFS is warranted.
- [Branching, PRs & Conflict Resolution](./docs/branching-and-conflicts.md) — Branch naming conventions (`feat/`, `fix/`, `docs/`), pull request flow, merge conflict marker resolution, and merge vs. rebase guidance.
- [Safe Undo & Recovery Cheat Sheet](./docs/undo-and-recovery.md) — Quick reference for `git restore`, `git stash`, `git revert`, `git reset`, and safe force-pushing (`--force-with-lease`).
- [Commit Message Convention](./templates/COMMIT_CONVENTION.md) — Standard `<type>: <short imperative summary>` format with analytics examples.
- [Pull Request Checklist](./templates/PR_CHECKLIST.md) — Pre-merge checks for secrets, data/query verification, relative paths, and commit formatting.
- [Mistake & Fix Log](./troubleshooting.md) — Practical recovery notes for untracking already-committed files and fixing broken relative asset paths.

## Repository Structure

```text
git_learning/
├── docs/
│   ├── branching-and-conflicts.md
│   └── undo-and-recovery.md
├── notes/
│   └── gitignore.template
├── templates/
│   ├── COMMIT_CONVENTION.md
│   └── PR_CHECKLIST.md
├── README.md
└── troubleshooting.md
