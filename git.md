# Git

## Undo commits safely

- Undo an unpushed commit with a soft reset so changes stay staged.
```bash
git reset --soft HEAD~1
```
- Never reset commits others have pulled; use a revert commit instead.
- For merge commits, pass `-m 1` to keep the first parent as mainline.
```bash
git revert -m 1 <merge-sha>
```

## Rebase only private work

- Rebase commits that exist only on your machine or an unshared branch.
- Never rebase commits others may have pulled.
- Update an already-pushed rewritten branch with `--force-with-lease`, not `--force`.
```bash
git push --force-with-lease origin topic/example
```

## Recover lost commits

- After a bad reset, rebase, or deleted branch, find the previous tip in `git reflog`.
- Reset the branch to that reflog entry; reflog cannot restore uncommitted changes.
```bash
git reflog
git reset --hard HEAD@{1}
```

## Find the breaking commit

- Use `git bisect run <command>` when a reliable test flips once between good and bad.
- A flaky or non-monotone test points to a wrong culprit.
```bash
git bisect start
git bisect bad HEAD
git bisect good v1.4.0
git bisect run npm test
git bisect reset
```

## Resolve conflicts

- During a rebase conflict, `ours` is the branch receiving commits and `theirs` the commit replayed.
- Merge conflicts reverse those sides.

## Choose a branching strategy

- Use trunk-based development with short-lived branches and feature flags for a continuously deployed single version.
- Use release and hotfix branches when users stay on multiple released versions such as mobile, on-prem, or libraries.
