# Version Control Plan

This fork uses a strict upstream/fork workflow so personal extension work stays separate from the original Search-R1 project.

## Repository Roles

- `upstream`: original project, `PeterGriffinJin/Search-R1`.
- `origin`: personal fork, `coolboy592/Search-R1`.
- `main`: clean mirror branch aligned with upstream/fork main.
- `my/hybrid-retrieval-extension`: personal development branch for future hybrid retrieval and evaluation work.

Do not push to `upstream`. It is configured as a read-only remote in this local checkout.

## Daily Workflow

Check the current branch and local changes:

```powershell
git status --short --branch
git remote -v
git branch -vv
```

Sync the clean base from upstream:

```powershell
git checkout main
git fetch upstream --prune
git merge --ff-only upstream/main
git push origin main
```

Update the personal development branch:

```powershell
git checkout my/hybrid-retrieval-extension
git rebase main
git push origin my/hybrid-retrieval-extension
```

## Commit Rules

Keep commits small and source-boundary aware:

- `docs:` contribution boundary, limitations, runbooks, audit notes.
- `test:` toy data tests and low-cost reproducibility checks.
- `feat(retrieval):` hybrid retrieval, RRF fusion, Search-R1 retrieval server compatibility.
- `fix(retrieval):` bug fixes in personal retrieval extension code.
- `chore:` dependency, packaging, or repository maintenance.

Avoid commits that mix personal extension work with unrelated upstream code churn.

## Migration Rules

The old local reference project lives outside this repository:

```text
G:\agentic_rl_agent\references\source_projects\Search-R1-reference
```

Only migrate code after manual review. The initial migration priority is:

1. RRF/fusion logic from the hybrid retrieval reference.
2. Minimal toy retrieval/evaluation tests.
3. Compatibility layer for the original Search-R1 retrieval endpoint.
4. Documentation that clearly separates upstream work from personal extension work.

Do not migrate duplicate files, generated reports, Feishu-link documents, cache files, or scripts that only contain simulated claims without verification.

## Resume Boundary

This branch must not imply that the fork author implemented the original Search-R1 training framework, GRPO/PPO pipeline, or reported upstream benchmarks.

Safe future wording should be limited to work that is actually committed, tested, and reproducible in this fork.
