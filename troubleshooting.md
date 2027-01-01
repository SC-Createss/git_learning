# Mistake & Fix Log

## 1. Committed a File Before Adding It to `.gitignore`
- **Symptom:** A generated or local file kept showing up in `git status` after updating `.gitignore`.
- **Fix:** Remove it from the Git index while keeping the local copy:
  `git rm --cached <path/to/file>` then commit.

## 2. Broken Relative Image Path in `README.md`
- **Symptom:** Profile or repo README showed a broken image icon after moving assets.
- **Fix:** Confirm the file exists on the target branch (`main`) and use a path relative to the `README.md` location (for example, `./assets/streak.svg`).
