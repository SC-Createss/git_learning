# Safe Undo & Recovery

| Goal | Command | Risk Level |
| --- | --- | --- |
| Discard unstaged edits in one file | `git restore <file>` | Low |
| Unstage a file without losing edits | `git restore --staged <file>` | Low |
| Pause work to switch branches | `git stash push -m "wip"` / `git stash pop` | Low |
| Undo a public commit safely | `git revert <commit-sha>` | Low (safe on shared branches) |
| Move local branch pointer back | `git reset --soft HEAD~1` | Medium (local only) |
| Rewrite published history | `git push --force-with-lease` | High (coordinate with team) |
