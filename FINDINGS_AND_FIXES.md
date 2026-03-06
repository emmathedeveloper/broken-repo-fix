# Findings and Fixes

## TASK 1: Inspect the History

### Commits found

1. Commit: 2ee27fa
    This commit contains three unrelated changes (README.md , config.txt, notes.txt)

2. Commit: 4a0530f
    This commit included the file todo.txt which contains a text the reads "This line should not be here - it was added by mistake."
3. Commit: f6cd227
    This commit added the secrets.txt file which contained sensitive API key


## TASK 2: Clean Up Commit History

The "quick fix" commit touch 3 files: README.md, config.txt and notes.txt which are unrelated.

The commands i used split it into three cleaner commits:

```bash
git rebase -i 2ee27fa~1        # This opens interactive mode where i mark the commit '2ee27fa' as edit
git reset HEAD~1             # unstage everything
git add README.md  && git commit -m "docs: add Features section to README"
git add config.txt && git commit -m "feat: add project configuration file"
git add notes.txt  && git commit -m "chore: update project status notes"
git rebase --continue
```

## TASK 3: 

## Task 3: Fixing the Incorrect Content

todo.txt had a stray line: "This line should not be here - it was added by mistake."

I used git revert, not git reset or amend.

Why revert?
- git reset rewrites history by removing the commit. If the branch has been pushed or shared, this breaks collaborators' local copies and requires a force-push.
- git revert creates a new commit that undoes the change. The original commit stays in history, the fix is visible and auditable, and no force-push is needed.


Rewrite history only on private/local branches. Use revert for anything that's already been shared.

## TASK 4: Resolve a Merge Conflict

Merged and fixed conflicts in note.txt

## TASK 5: Removing the Leaked Secret

`secrets.txt` contained a live API key: `sk_live_1234567890abcdefghijklmnopqrstuvwxyz`

I removed the secret key from the secrets file and added the file to gitignore. Then, Below is the command i ran for an immediate fix

```bash
# Replace hardcoded key with environment variable reference
# API_KEY=sk_live_... → API_KEY=${API_KEY}
git add secrets.txt .gitignore
git commit -m "fix: remove hardcoded API key from secrets.txt"
```

What I would do in a real production scenario:

1. Rotate the key immediately — Assume it's compromised from the moment it touched history, even on a private repo. Revoke the old key and issue a new one before anything else.

2. Treat it as a security incident — Notify the security team, open an incident ticket, and document the timeline.

3. Add `.env`, `.env.*`, and `*.secret` to `.gitignore` before the very first commit

## TASK 6: Rebase and Sync


Approach: Used Rebase

```bash
git checkout feature/login
git rebase main
```

### Why rebase for this case?

- History shape: Rebase gives a linear history that's easy to read and bisect; merge preserves the fork/join topology
- Best for: Rebase suits private feature branches and keeping history clean; merge is better for long-lived shared branches where you want to record when work converged
- Risk: Rebase rewrites commit hashes — never on a pushed, shared branch; merge is always safe
- PR review: Rebase gives a cleaner diff with no extraneous merge commits; merge shows parallel tracks explicitly

`feature/login` is a local feature branch I'm working on alone. Rebasing onto `main` gives a clean linear history and makes the eventual merge into `main` a fast-forward with no extra merge commit.