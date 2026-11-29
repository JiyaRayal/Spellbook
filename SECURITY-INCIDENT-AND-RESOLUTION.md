### GitHub Security Incident: Exposed API Key & Repository Cleanup

**Problem I faced:**

While auditing my public GitHub repository, Spellbook, I discovered that my `.env` file containing an API key had accidentally been pushed to GitHub. I also found that my Python virtual environment (`venv/`) was being tracked by Git, resulting in thousands of unnecessary files in the repository.

**How I solved it:**

1. Created a `.gitignore` file to exclude `.env`, virtual environments, Python cache files, and IDE-related files.
2. Used `git rm -r --cached` to remove `.env` and `venv/` from Git tracking without deleting my local files.
3. Committed the cleanup changes.
4. Created a backup of the repository before modifying Git history.
5. Installed `git-filter-repo` and used it to remove `.env` from all historical commits.
6. Restored the GitHub remote and verified that `.env` was absent from the rewritten local history.
7. Compared the local and remote branches and prepared for a controlled force push to replace the exposed GitHub history.

**What I learned:**

- Never commit API keys, passwords, or environment files.
- Use `.gitignore` from the beginning of a project.
- Removing a sensitive file in a new commit does not remove it from previous Git history.
- Understand the difference between `git rm` and `git rm --cached`.
- Always back up a repository before rewriting Git history.
- Use `git-filter-repo` carefully and verify changes before force pushing.

**Tools and concepts:** Git, GitHub, Python, `.gitignore`, Git history rewriting, `git-filter-repo`, API key security.