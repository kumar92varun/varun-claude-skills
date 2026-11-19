---
name: git-flow
description: Required git branching/merge workflow for any project with a development environment and a production branch, plus optional QA and staging environments. Feature branches are cut from a freshly-pulled main and promoted independently through dev → (qa) → (staging) → main. Also covers checking promotion status and syncing main back down. Use before starting ANY new code change (feature or hotfix), before merging/promoting a branch, or when asked what's pending for any environment, or to sync branches.
---

# git-flow (generic)

A promotion-based branching workflow. `main` is the source of truth (production). Every project has a
**development** environment and a **production** environment. **QA** and **staging** are optional.

```
feature branch ──► dev ──► qa (optional) ──► staging (optional) ──► main (production)
```

The **same feature branch** is merged into each environment independently, one at a time, each after approval.
Environment branches are never merged into each other to promote a feature.

## Project setup (do this once, before first use)

Confirm or fill in these values for the current project. If they aren't obvious from the repo, ask the user once, then use them consistently.

| Setting | Default | This project |
|---|---|---|
| Production branch | `main` (or `master`, whichever exists) | |
| Development branch (required) | `dev` | |
| QA branch (optional) | `qa` — skipped if it doesn't exist | |
| Staging branch (optional) | `staging` — skipped if it doesn't exist | |
| Remote name | `origin` | |
| Host CLI | `gh` (GitHub) | |
| Merge method | detect (see below) | |
| Repos covered | the current repo | |

Detect them with:

```
git remote -v
git branch -a
gh repo view --json nameWithOwner,defaultBranchRef
```

**Building the promotion chain**: start with `dev`, add `qa` if the branch exists, add `staging` if it exists, finish with `main`. Examples:

- dev + main → `dev → main`
- dev + staging + main → `dev → staging → main`
- dev + qa + main → `dev → qa → main`
- all four → `dev → qa → staging → main`

If only one of `qa`/`staging` exists, don't invent the other. If the branch exists on the remote but not locally, create a tracking branch (`git checkout -b qa origin/qa`). If it is unclear whether an environment is meant to exist, ask the user rather than creating a branch.

Deploy mechanics (auto-deploy on push vs. manual deploy) don't change the branching discipline. Follow the same flow regardless. If the project has several repos on this flow, apply it to each.

## Starting new work (feature or hotfix — no shortcuts for either)

1. `git status`. If there is unrelated uncommitted work, `git stash push -u -m "<description>"` first. Never discard it.
2. `git checkout main` then `git pull origin main` — get the real latest **before** branching. Never branch off a possibly-stale local `main`.
3. Cut a new branch from that freshly-updated `main`: `git checkout -b <type>/<short-name>` (e.g. `feature/user-export`, `fix/login-redirect`).
4. **Say the new branch's name and its base out loud** and confirm it is now checked out, before starting any work.
5. Do the work and commit on that branch.
6. Promote through the chain (see below), one environment at a time, **only after approval at each step**.
7. Once it is fully merged into `main` (verified), delete the feature branch locally and on the remote (see Cleanup). Not before.

### Default base is `main`; a different base only on request

Feature branches **always** start from freshly-pulled `main` unless the developer explicitly names another base branch (e.g. "branch this off `feature/payments`"). Never choose a different base on your own initiative. When a custom base is named:

- State it out loud: "Cutting `feature/x` from `feature/payments`, not `main`."
- Pull that base first (`git checkout <base> && git pull origin <base>`).
- Warn that promoting the new branch will also carry the base branch's unmerged commits into each environment, so the base should be promoted first or together.

Even with a custom base, never branch from `dev`, `qa` or `staging` unless the developer names one explicitly, and then confirm once, because those branches hold unapproved work.

### Never

- branch from `dev`, `qa` or `staging` on your own initiative
- branch from a local `main` that hasn't just been pulled
- skip an environment in the chain (e.g. `dev` straight to `main` when `qa`/`staging` exist)
- commit directly onto an environment branch without a dedicated feature branch
- merge one environment branch into another to promote a feature (the sync-down below is the only exception)
- force-push, or reset, an environment branch

Always surface the current branch state. Don't switch branches silently. If it's ambiguous which branch is checked out going into a task, state it before proceeding rather than assuming.

## Promotion

For each environment in the chain, in order:

1. Merge the feature branch into that environment.
2. Wait for deploy and testing (developer on `dev`, QA team on `qa`, stakeholders on `staging`).
3. Get explicit approval **for the next environment** before continuing. Approval for one environment never implies approval for the next.

### Choosing direct merge vs. pull request (detect from the repo)

Use a **pull request** if any of these is true for the target branch:

- the branch is protected: `gh api repos/<owner>/<repo>/branches/<env>/protection` returns rules rather than 404
- the repo has `.github/pull_request_template.md` or a `CODEOWNERS` file
- the user says PRs are required

Otherwise **merge directly**. If you can't tell, ask once and remember the answer for the session.

**Direct merge:**

```
git fetch origin
git checkout <env>
git pull origin <env>
git merge --no-ff <feature-branch>      # one merge commit per environment
git push origin <env>
```

**Pull request:**

```
git push -u origin <feature-branch>
gh pr create --base <env> --head <feature-branch> --title "<title>" --body "<summary>"
```

A human merges it (or you, only if the user asks). Then repeat for the next environment with a new PR from the same feature branch.

Resolve merge conflicts on the feature branch where possible (`git merge origin/<env>` into the feature branch is allowed for conflict resolution only when the user agrees, since it pulls that environment's other work into the feature). Otherwise resolve on the environment branch. Re-test after resolving, and tell the user what conflicted and how you resolved it.

### Confirm before outward-facing steps

Pushing to an environment branch, opening PRs and deleting branches affect shared state, and `main` usually means production. Get an explicit go-ahead for each promotion step unless the user has said to proceed without asking.

## Checking what's pending for any environment

Don't maintain a hand-written changelog. It drifts. Derive it live, **from the remote host, not local git state** (local branches can be stale if a fetch was missed):

```
git fetch origin
gh api repos/<owner>/<repo>/compare/main...dev        # also ...qa, ...staging
gh pr list --state merged --base main
```

Without `gh`: `git log origin/main..origin/dev --oneline`.

**Gotcha: merge-commit SHAs differ per environment.** The same feature branch is merged into each environment independently, so each merge produces its own distinct merge-commit SHA for identical content. Seeing a feature's merge commit in the `main...dev` ahead-list does **not** mean it's unmerged into `main`. Before declaring something unmerged, verify with:

```
git merge-base --is-ancestor <feature-commit-sha> origin/main
```

or diff the actual trees (`git diff origin/main origin/dev --stat`). Never trust the presence or absence of a *merge* commit alone.

When reporting pending work, list per environment what is ahead of the next one in the chain (dev vs qa, qa vs staging, staging vs main), skipping environments the project doesn't have.

## Syncing main back down

Do this periodically (e.g. right after a promotion, or whenever environments look drifted from `main`) so they don't silently diverge from production. Proactively suggest it when drift is noticeable.

Walk the chain **in reverse**, skipping environments that don't exist: `main → staging → qa → dev`. Each branch receives the one above it.

```
git fetch origin
git checkout staging && git pull origin staging && git merge main    --no-edit && git push origin staging
git checkout qa      && git pull origin qa      && git merge staging --no-edit && git push origin qa
git checkout dev     && git pull origin dev     && git merge qa      --no-edit && git push origin dev
```

With a shorter chain, merge from whichever branch is directly above. For `dev + main` only: `git checkout dev && git merge main`.

Notes:
- This is the only time one environment branch is merged into another.
- Diverged merge histories with identical trees are expected (see the SHA gotcha). If `git diff main staging --stat` is empty, the merge commit is a formality.
- Run `git status` before switching branches. If there's unrelated uncommitted work, stash it and pop it once back. Never discard it.
- If the project has several repos on this flow, sync all of them unless the user names one.
- On conflict, stop and report. Don't force-push or reset to make it go away.
- If an environment is protected and requires PRs, open a sync PR instead of pushing.

## Cleanup (delete feature branches once fully merged into main)

A feature branch is deleted **only when it is fully merged all the way to `main`**, meaning it has been promoted through every environment in the chain. Never delete it while it is still pending in any environment, since you may need it for the next promotion or a fix.

1. Verify it is in `main`:

```
git fetch origin
git merge-base --is-ancestor <feature-branch> origin/main && echo "fully merged"
```

If this fails, the branch still has commits not in `main`. Stop and report which environment it is still waiting on. (If the host squash-merged or rebased it, the ancestor check can fail even though the content is in `main`. In that case compare trees or check the merged PR, and confirm with the user before deleting.)

2. Delete it locally and on the remote (this is the final step of the promotion; announce it, and get a go-ahead unless the user already said to proceed):

```
git checkout main                       # never delete the branch you're on
git branch -d <feature-branch>          # -d refuses if not merged into the current branch
git push origin --delete <feature-branch>
```

3. Optionally sweep for other leftovers: list remote branches already merged into `main` and offer to delete them, never touching `main`, `dev`, `qa`, `staging` or any other protected/long-lived branch.

```
git branch -r --merged origin/main | grep -vE 'origin/(main|master|dev|qa|staging|HEAD)'
```

Show the list to the user and delete only what they confirm.

If the remote delete fails (e.g. the host returns a 5xx), retry through the API, e.g. for GitHub:

```
gh api -X DELETE repos/<owner>/<repo>/git/refs/heads/<feature-branch>
```

Use `-D` (force delete) only if the user confirms the branch is abandoned and unmerged work can be lost.

## Quick checklist

- [ ] Project settings confirmed; promotion chain built from the branches that exist
- [ ] `main` freshly pulled; branch cut from it (or from a base the developer named); name and base stated
- [ ] Work committed on the feature branch only
- [ ] Promoted one environment at a time (dev → qa? → staging? → main), approval at each step
- [ ] Merge method matched to the repo (direct vs PR)
- [ ] Verified fully merged into `main`, then feature branch deleted (local + remote)
- [ ] `main` synced back down the chain
