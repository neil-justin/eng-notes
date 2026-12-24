# Git

## Undo commits safely

- To undo an unpushed commit, soft-reset the branch one commit back so its changes stay staged; never reset commits that others have already pulled.
```bash
git reset --soft HEAD~1
```
- To undo a pushed commit, add a revert commit instead of rewriting history; for a merge commit, pass `-m 1` to keep the first parent as the mainline.
```bash
git revert -m 1 <merge-sha>
```
- Use `git cherry-pick <sha>` to port a single fix to another branch by creating a fresh commit.
```bash
git cherry-pick <fix-sha>
```

## Rebase only private work

- Rebase commits that exist only on your machine or an unshared branch; never rebase commits others may have pulled. If a rewritten branch is already pushed, update it with `--force-with-lease` rather than `--force`.
```bash
git push --force-with-lease origin feature/checkout-retry
```
- Squash or reword unpushed commits with interactive rebase before review; open the last few commits for editing.
```bash
git rebase -i HEAD~3
```

## Recover lost commits

- After a bad reset, rebase, or deleted branch, find the previous tip in `git reflog` and reset the branch back to that entry; the reflog is local and cannot restore uncommitted changes.
```bash
git reflog
git reset --hard HEAD@{1}
```

## Find the breaking commit

- Use `git bisect run <command>` between a known-good and known-bad commit when a reliable test flips once; a flaky or non-monotone test can point to a wrong culprit.
```bash
git bisect start
git bisect bad HEAD
git bisect good v1.4.0
git bisect run npm test
git bisect reset
```

## Resolve conflicts

- During a rebase conflict, `ours` refers to the branch receiving the commits and `theirs` to the commit being replayed; check both sides before choosing because the labels are reversed from a merge conflict.
- Enable `rerere` to reuse recorded conflict resolutions across repeated rebases and merges.
```bash
git config --global rerere.enabled true
```

## Choose a branching strategy

- Use trunk-based development with short-lived branches and feature flags for a continuously deployed single version; use GitFlow-style release and hotfix branches when users stay on multiple released versions such as mobile apps, on-prem software, or libraries.
