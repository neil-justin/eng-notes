# Git

> **In short:** commits are snapshots in a graph. Branches are movable pointers. Add stages content; commit records the index.

## Git model

- **Commit:** snapshot of tracked files plus hash, author, message, tree, and parent commit hashes.
- Hashes depend on content, metadata, and parents. Amend or rebase produces new hashes.
- History is a DAG. A merge commit has two parents.
- `HEAD` points to the current commit. A branch is a movable pointer to a commit. Committing moves the current branch pointer.
- **Working tree:** files on disk. Index or staging area: snapshot planned for the next commit.

## Merging

- **Fast-forward merge:** current branch is an ancestor of the merged branch. Git moves the pointer forward without a merge commit.
- **Three-way merge:** diverged branches merge using common ancestor and both tips. Git creates a merge commit with two parents.
