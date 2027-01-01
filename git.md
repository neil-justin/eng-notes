# Git notes

## Git model

- Git stores a snapshot of tracked files for each commit. Diffs and log output are derived from snapshots.
- A commit contains a unique hash, author, message, root tree snapshot, and zero or more parent commit hashes.
- Commit hashes depend on content, metadata, and parents. Amending or rebasing a commit produces a new hash.
- History is a directed acyclic graph of commits. A merge commit has two parents.
- `HEAD` points to the current commit. A branch is a movable pointer to a commit, and committing moves the current branch pointer.
- Working tree: the files on disk.
- Index or staging area: the snapshot planned for the next commit.
- `git add <file>` copies the current file content into the index. `git commit` records the index, so unstaged edits made after `add` are left out of the commit.
- `git status` reports staged changes, unstaged modifications, and untracked files.
- `.gitignore` hides untracked paths from status and accidental `add`. It has no effect on files already tracked.

## Local workflow

- `git diff` shows working tree changes against the index.
- `git diff --staged` shows index changes against `HEAD`.
- `git log --oneline --graph --all` shows commit history across branches.
- `git show <commit>` shows one commit and its diff.
- `git restore <file>` discards unstaged edits to the file by copying the index version.
- `git restore --staged <file>` un-stages the file and leaves the working tree unchanged.
- `git stash` shelves tracked modifications and restores the working tree. `git stash pop` reapplies them and drops the stash entry.

## Branching and merging

- `git switch -c <branch>` creates a branch at the current commit and switches to it.
- `git switch <branch>` changes the working tree to that branch. Uncommitted changes can block the switch if they conflict.
- `git branch -d <branch>` deletes a merged branch.
- Fast-forward merge: the current branch is an ancestor of the branch being merged, so Git moves the current branch pointer forward without a merge commit.
- Three-way merge: diverged branches merge using their common ancestor and both tips. Git creates a merge commit with two parents.
- Conflict: both branches changed the same lines differently, or one deleted what the other edited. Edit the marked files, `git add` the resolution, then commit.
- Conflict markers are `<<<<<<<`, `=======`, and `>>>>>>>`. `git merge --abort` restores the pre-merge state.
- `git rebase <base>` replays the current branch's commits onto `<base>`. Replayed commits get new hashes and history becomes linear.
- A rebase conflict is resolved per commit: edit, `git add`, then `git rebase --continue`. `git rebase --abort` cancels and restores the original branch.
- `git cherry-pick <commit>` applies the changes from one commit onto the current branch as a new commit.

## Remotes and sync

- A remote is a named URL for another repository. `origin` is the default name assigned by `git clone`.
- `git fetch` downloads new commits and updates remote-tracking refs such as `origin/main`. It leaves local branches and the working tree unchanged.
- Remote-tracking refs are local snapshots of the remote from the last fetch. They do not update until the next fetch.
- `git pull` runs fetch, then integrates the upstream branch using merge or rebase according to configuration.
- `git push` uploads local commits and advances the remote branch when the update is a fast-forward.
- A push is rejected when the remote branch has commits missing from local history. Fetch and merge or rebase, then push again.
- `git push -u origin <branch>` sets the upstream branch so later `pull` and `push` use it by default.
- A tag names a commit, usually a release. Normal push does not send tags; push them explicitly with `git push origin <tag>`.

## Undo, rewrite, and recovery

- `git revert <commit>` creates a new commit that reverses the changes of an earlier commit. It keeps shared history intact.
- `git reset --soft <commit>` moves the current branch pointer back and keeps the index and working tree.
- `git reset --mixed <commit>` moves the pointer back and resets the index, keeping working tree changes.
- `git reset --hard <commit>` moves the pointer, resets the index, and overwrites tracked working tree files. Uncommitted changes are lost.
- Resetting a shared branch rewrites history for everyone using it. Reserve reset for local or private branches.
- `git commit --amend` replaces the last commit with a new one. Do not amend commits others have already pulled unless the branch is private and will be force-pushed.
- Do not rebase commits others have based work on. They must reapply their work onto the rewritten history.
- `git reflog` records local `HEAD` movements. Use it to find a commit lost by reset, amend, or rebase, then reset or cherry-pick that hash.
- Reflog is local and entries are eventually pruned. It cannot recover commits that were never fetched to another copy.
- `git push --force-with-lease` rewrites a remote branch only if its current tip matches the last fetched tip. It prevents overwriting commits someone else pushed after your fetch.

## Collaboration safety

- Keep shared branches fast-forward only from reviewed merges. Rewrite history on private feature branches.
- Deleting a secret in a later commit does not remove it from earlier commits. Rotate the secret and purge it from history if the repository was shared.
- Use `--force-with-lease` for rewritten feature branches, and never force-push a protected shared branch.
