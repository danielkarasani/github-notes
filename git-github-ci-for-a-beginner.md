# Git, GitHub and CI, for a beginner

What each word means, what happens when a Claude session works on Octapse, and which steps cost money.

This file lives in its own repository, apart from Octapse, so no Octapse workflow, pipeline or Claude session reads it.

## The path of one change

Every change to Octapse goes through the same five steps, in this order.

1. **Commit.** A session saves its edits as a snapshot on its own branch.
2. **Push.** It uploads the branch to GitHub.
3. **Pull request.** It asks for the branch to join `main`.
4. **CI.** GitHub runs the checks. Green means all of them passed.
5. **Merge.** A bot adds the branch to `main`.

## The pieces

Git is the program that keeps the history of every file. GitHub is the website that stores that history online and runs the checks.

| Word | What it is | In Octapse |
|---|---|---|
| Repository | The project folder with its whole history. | `danielkarasani/octapse` |
| Commit | One saved snapshot of changes, with a short message. | "records: manager hand-over after task 018" |
| Branch | A separate line of work, so changes don't touch the real version yet. | `docs/records-task-018` |
| `main` | The real, current version. | Protected: nobody may change it directly. |
| Clone | Downloading a copy of the repository. | Every Claude session clones a fresh copy. |
| Push | Uploading your commits to GitHub. | Sessions push their branch. |
| Pull / fetch | Downloading the newest commits from GitHub. | Sessions fetch `main` before they start. |
| Pull request (PR) | A request to merge a branch into `main`, with a description and the checks. | #141, #142, … |
| Draft PR | A PR marked "not ready". It cannot merge. | Risky changes wait as drafts until you click Ready. |
| Merge | Adding a branch's commits to `main`. | A bot merges once the checks pass. |
| Conflict | Two branches changed the same lines, and Git can't choose. | Why #108, #105 and #106 are waiting. |
| Label | A tag on a PR. | `hold` stops a merge while a session is still pushing. |
| Dependabot | A GitHub bot that proposes library updates. | #70 |

## CI and GitHub Actions

**GitHub Actions** runs scripts on GitHub's computers. The scripts live in `.github/workflows/` in the repository.

**CI** (continuous integration) is the set of those scripts that checks every pull request: does it build, do the tests pass, is it fast enough. Octapse's CI has five jobs: `changes`, `verify`, `real-app`, `platforms` and `perf-gates`.

`changes` runs first and decides which of the others are needed. A pull request that only changes documents runs `changes` alone.

**Green** means every job that ran passed. **Red** means one failed. A pull request merges only when it is green and is not a draft.

## What costs money

GitHub bills Actions by the minute. Your plan includes some free minutes each month, and the US$15 budget pays for use beyond them. When the budget is used up, CI stops, so nothing turns green and nothing merges until the budget resets on the 1st of the month.

**Free**
- A commit inside a Claude session.
- Pushing a branch that has no pull request.
- Clicking Ready on a draft.
- `tools/verify.sh` run inside a session (it uses Claude usage, not GitHub minutes).

**Costs Actions minutes**
- Opening a pull request.
- Each push to an open pull request.
- A merge into `main` (a check runs after it).

A documents-only pull request costs a little, because only `changes` runs. A code pull request costs the most, because all five jobs run.

## What you need to do

- Click **Ready** on a draft pull request when a manager session says "click now".
- Answer the questions in the decision list at the end of a manager's reply.
- Once a week, look at GitHub → Settings → Billing → Usage to see how much of the budget is left.

Everything else (branches, commits, pushes, pull requests, merges) is done for you by the sessions and the bot.
