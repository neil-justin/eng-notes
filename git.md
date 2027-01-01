# Git

> **In short:** commits are snapshots in a graph. Branches are movable pointers. Add stages content; commit records the index.

## Git model

- **Commit:** snapshot of tracked files plus hash, author, message, tree, and parent commit hashes.
- Hashes depend on content, metadata, and parents. Amend or rebase produces new hashes.
- History is a DAG. A merge commit has two parents.
- `HEAD` points to the current commit. A branch is a movable pointer to a commit. Committing moves the current branch pointer.
- **Working tree:** files on disk. Index or staging area: snapshot planned for the next commit.
- `git add <file>` copies current file content into the index. `git commit` records the index. Later unstaged edits are left out.
- `git status` shows staged changes, unstaged modifications, and untracked files.
- `.gitignore` hides untracked paths from status and accidental `add`. It has no effect on already tracked files.

## Local workflow

- `git diff`: working tree against index.
- `git diff --staged`: index against `HEAD`.
- `git log --oneline --graph --all`: history across branches.
- `git show <commit>`: one commit and its diff.
- `git restore <file>`: discard unstaged edits by copying the index version.
- `git restore --staged <file>`: unstage, keep working tree unchanged.
- `git stash`: shelf tracked modifications and restore working tree. `git stash pop`: reapply and drop the stash entry.

## Branching and merging

- `git switch -c <branch>`: create branch at current commit and switch.
- `git switch <branch>`: switch working tree. Uncommitted changes can block it if they conflict.
- `git branch -d <branch>`: delete a merged branch.
- **Fast-forward merge:** current branch is an ancestor of the merged branch. Git moves the pointer forward without a merge commit.
- **Three-way merge:** diverged branches merge using common ancestor and both tips. Git creates a merge commit with two parents.
- **Conflict:** both branches changed the same lines differently, or one deleted what the other edited. Edit marked files, `git add` resolution, then commit.
- **Conflict markers:** `<<<<<<<`, `=======`, `>>>>>>>`. `git merge --abort` restores the pre-merge state.
- `git rebase <base>`: replay current branch commits onto `<base>`. Replayed commits get new hashes and history becomes linear.
- Rebase conflict resolves per commit: edit, `git add`, `git rebase --continue`. `git rebase --abort` restores the original branch.
- `git cherry-pick <commit>`: apply one commit's changes onto the current branch as a new commit.

## Remotes and sync

- **Remote:** named URL for another repo. `origin` is the default name from `git clone`.
- `git fetch`: download new commits and update remote-tracking refs such as `origin/main`. Local branches and working tree stay unchanged.
- Remote-tracking refs are local snapshots from the last fetch. They update on the next fetch.
- `git pull`: fetch, then integrate upstream using merge or rebase per configuration.
- `git push`: upload local commits and advance the remote branch when the update is a fast-forward.
- Push is rejected when the remote has commits missing locally. Fetch, merge or rebase, then push.
- `git push -u origin <branch>`: set upstream so later `pull` and `push` default to it.
- **Tag:** names a commit, usually a release. Normal push does not send tags. Use `git push origin <tag>`.

## Undo, rewrite, and recovery

- `git revert <commit>`: new commit that reverses an earlier commit. Keeps shared history intact.
- `git reset --soft <commit>`: move branch pointer back, keep index and working tree.
- `git reset --mixed <commit>`: move pointer back, reset index, keep working tree changes.
- `git reset --hard <commit>`: move pointer, reset index, overwrite tracked working tree files. Uncommitted changes are lost.
- Shared branch reset rewrites history for everyone. Use reset on local or private branches.
- `git commit --amend`: replace the last commit with a new one. Do not amend commits others pulled unless the branch is private and will be force-pushed.
- Do not rebase commits others based work on. They must reapply work onto rewritten history.
- `git reflog`: local record of `HEAD` movements. Find a commit lost by reset, amend, or rebase, then reset or cherry-pick its hash.
- Reflog is local and eventually pruned. It cannot recover commits never fetched to another copy.
- `git push --force-with-lease`: rewrite a remote branch only if its tip matches the last fetched tip. Prevents overwriting commits pushed after your fetch.

## Collaboration safety

- **Shared branches:** fast-forward only from reviewed merges. Rewrite history on private feature branches.
- Deleting a secret in a later commit leaves it in earlier commits. Rotate the secret and purge it from history if the repo was shared.
- Use `--force-with-lease` on rewritten feature branches. Never force-push a protected shared branch.
