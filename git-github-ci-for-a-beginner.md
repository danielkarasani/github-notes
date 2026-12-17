# Git, GitHub and CI, for a beginner

What each word means, what happens to a file when a Claude session works on Octapse, how GitHub Actions runs the checks, and which steps cost money.

This file lives in its own repository, apart from Octapse, so no Octapse workflow, pipeline or Claude session reads it.

> Prices in this guide were checked against GitHub's documentation on 17 December 2026. GitHub changes them from time to time; the links under [Sources](#sources) always show the current numbers.

## Contents

1. [The path of one change](#the-path-of-one-change)
2. [The pieces](#the-pieces)
3. [What happens to a file, step by step](#what-happens-to-a-file-step-by-step)
4. [GitHub Actions in more depth](#github-actions-in-more-depth)
5. [Cost and pricing](#cost-and-pricing)
6. [When something goes wrong](#when-something-goes-wrong)
7. [Undoing things](#undoing-things)
8. [How a branch joins `main`](#how-a-branch-joins-main)
9. [Keeping things safe](#keeping-things-safe)
10. [Limits and rules that surprise people](#limits-and-rules-that-surprise-people)
11. [Checking things yourself](#checking-things-yourself)
12. [Common questions](#common-questions)
13. [What you need to do](#what-you-need-to-do)
14. [Sources](#sources)

## The path of one change

Every change to Octapse goes through the same five steps, in this order.

1. **Commit.** A session saves its edits as a snapshot on its own branch.
2. **Push.** It uploads the branch to GitHub.
3. **Pull request.** It asks for the branch to join `main`.
4. **CI.** GitHub runs the checks. Green means all of them passed.
5. **Merge.** A bot adds the branch to `main`.

```mermaid
flowchart LR
    A["Edit files"] --> B["Commit"]
    B --> C["Push"]
    C --> D["Pull request"]
    D --> E{"CI green?"}
    E -- "no: fix and push again" --> B
    E -- "yes" --> F["Merge into main"]
    F --> G["Check on main"]
```

## The pieces

Git is the program that keeps the history of every file. GitHub is the website that stores that history online and runs the checks.

### Git and GitHub words

| Word | What it is | In Octapse |
|---|---|---|
| Repository | The project folder with its whole history. | `danielkarasani/octapse` |
| Working tree | The files as they are on disk right now, including unsaved edits. | The folder a session edits in. |
| Staging area (index) | The list of changes that will go into the next commit. | Filled by `git add`. |
| Commit | One saved snapshot of changes, with a short message. | "records: manager hand-over after task 018" |
| Commit hash (SHA) | The unique ID of a commit, made from its contents, e.g. `476054b`. | Shown next to every commit and CI run. |
| Branch | A separate line of work, so changes don't touch the real version yet. | `docs/records-task-018` |
| `main` | The real, current version. | Protected: nobody may change it directly. |
| Remote (`origin`) | The copy of the repository on GitHub. | Sessions push to and fetch from `origin`. |
| Clone | Downloading a copy of the repository. | Every Claude session clones a fresh copy. |
| Push | Uploading your commits to GitHub. | Sessions push their branch. |
| Pull / fetch | Downloading the newest commits from GitHub. | Sessions fetch `main` before they start. |
| Pull request (PR) | A request to merge a branch into `main`, with a description and the checks. | #141, #142, … |
| Draft PR | A PR marked "not ready". It cannot merge. | Risky changes wait as drafts until you click Ready. |
| Merge | Adding a branch's commits to `main`. | A bot merges once the checks pass. |
| Conflict | Two branches changed the same lines, and Git can't choose. | Why #108, #105 and #106 are waiting. |
| Label | A tag on a PR. | `hold` stops a merge while a session is still pushing. |
| Branch protection | Rules on `main`, such as "checks must pass before merging". | Why nothing reaches `main` without green CI. |
| Dependabot | A GitHub bot that proposes library updates. | #70 |
| Revert | A new commit that undoes an earlier one. | The safe way to undo something already in `main`. |
| Rebase | Replaying a branch's commits on top of the newest `main`. | One way a session brings its branch up to date. |
| Issue | A to-do or bug report on GitHub. | Issues and pull requests share one numbering. |
| Fork | Someone's own copy of a whole repository on GitHub. | Not needed when you own the repository; branches do the job. |
| Tag / release | A name on one commit, such as `v1.0`; a release adds notes and downloads. | Marks versions. |
| `.gitignore` | A file listing what Git should never track. | Keeps secrets and build output out of the history. |

### GitHub Actions words

| Word | What it is |
|---|---|
| Workflow | A script file in `.github/workflows/` that says when to run and what to do. |
| Event (trigger) | The thing that starts a workflow: a push, a pull request, a schedule, a button click. |
| Run | One execution of a workflow, started by one event. |
| Job | A group of steps that runs on one computer. Jobs can run side by side or wait for each other. |
| Step | One command, or one ready-made action, inside a job. |
| Action | A reusable step someone else wrote, e.g. `actions/checkout`, which copies the repository onto the runner. |
| Runner | The computer that runs a job. GitHub's runners are brand-new virtual machines that are thrown away after each job. |
| Check | The result of a job, shown on the PR as a tick, a cross or a dot. |
| Log | The text output of every step, kept so you can see why a job failed. |
| Artifact | A file a job saves for later, e.g. a test report. It uses storage. |
| Cache | Saved downloads (libraries, build output) reused by the next run to save time. |
| Secret | A password or key stored in GitHub that workflows can use without showing it. |

## What happens to a file, step by step

Follow one file, say `notes.md`, from the moment a session edits it until it is part of `main`.

### 1. Clone and branch

The session downloads the repository (`git clone`), fetches the newest `main` (`git fetch origin main`) and starts a new branch from it (`git switch -c docs/records-task-018 origin/main`).

At this point `notes.md` is exactly as it is on `main`. Nothing has changed, and nothing has cost anything.

### 2. Edit

The session changes `notes.md` on disk. Git notices the file is **modified**, but has saved nothing yet. The edit exists only in that session's folder: if the session crashed now, the edit would be lost.

### 3. Stage

`git add notes.md` copies the file's current content into Git's own database and puts it on the list for the next commit. Git names that copy by a hash of its content, so two identical files are stored only once.

### 4. Commit

`git commit -m "records: …"` saves a snapshot. Git records:

- the contents of every file (unchanged files are just pointers to copies it already has),
- the commit before this one (its parent),
- the author, the time and the message.

The branch now points to this new commit. Everything is still only on the session's machine. Committing is free.

### 5. Push

`git push origin docs/records-task-018` sends the new commits to GitHub. Git sends only what GitHub doesn't already have, so a push is usually small and fast.

Now the branch, with the new `notes.md`, is on GitHub and anyone with access can see it. In Octapse, CI does not run for a branch that has no pull request, so this is still free.

### 6. Open a pull request

The session opens a pull request (`gh pr create`). GitHub then:

1. compares the branch with `main` and shows the difference (the "diff"),
2. checks whether the branch can be merged without conflicts,
3. sends a `pull_request` event to GitHub Actions.

From this step on, things start to cost Actions minutes.

### 7. CI runs

GitHub Actions reads the workflow files, sees that they listen for pull requests, and starts a run. For each job:

1. GitHub starts a fresh virtual machine (a runner). **The billing clock starts.**
2. The job copies the repository onto the runner. For a pull request, GitHub tests a trial merge of the branch into the current `main`, so CI checks what `main` *would* look like after the merge.
3. The steps run one after another. If any step fails, the job fails and its remaining steps are skipped.
4. The result and the logs are sent back to GitHub, and the runner is deleted. **The billing clock stops**, and the time is rounded up to the next whole minute.

The results appear on the pull request as checks: green ticks, red crosses, or yellow dots for jobs still running. See [GitHub Actions in more depth](#github-actions-in-more-depth).

### 8. Fix and push again (if red)

If a check is red, the session reads the log, fixes the problem, commits and pushes again. Every push to an open pull request starts a new CI run, and every run costs minutes. Steps 4, 5 and 7 repeat until everything is green.

### 9. Merge

When the pull request is green, is not a draft and has no `hold` label, the bot merges it. `main` now includes the commit, and the new `notes.md` is officially part of Octapse.

### 10. After the merge

- Merging is itself a push to `main`, so a check runs on `main` once more (this costs minutes too).
- The branch is no longer needed and can be deleted. The commits stay in `main`'s history forever.
- The next session that fetches `main` gets the new `notes.md`.

### The whole journey in one picture

```mermaid
sequenceDiagram
    participant S as Claude session
    participant G as GitHub
    participant A as GitHub Actions
    participant B as Merge bot
    S->>S: clone, branch, edit, add, commit
    S->>G: push branch (free)
    S->>G: open pull request
    G->>A: pull_request event
    A->>A: start runners, run jobs (costs minutes)
    A-->>G: checks: green or red
    alt red
        S->>G: push a fix
        G->>A: run CI again (costs minutes)
    end
    B->>G: merge into main when green
    G->>A: push event on main
    A->>A: check on main (costs minutes)
```

### Where the file is at each step

| Step | Where the change is | Who can see it | Costs Actions minutes? |
|---|---|---|---|
| Edit | Session's folder only | The session | No |
| Stage and commit | Session's local Git database | The session | No |
| Push | GitHub, on the branch | Anyone with repository access | No (no pull request yet) |
| Pull request | GitHub, on the branch, with a diff | Anyone with repository access | Yes, CI starts |
| Each new push to the PR | GitHub, on the branch | Anyone with repository access | Yes, CI runs again |
| Merge | GitHub, on `main` | Everyone, and every future session | Yes, a check runs on `main` |

### The states of a file

```mermaid
stateDiagram-v2
    [*] --> Unchanged
    Unchanged --> Modified: edit
    Modified --> Staged: git add
    Staged --> Committed: git commit
    Committed --> Pushed: git push
    Pushed --> InPullRequest: open PR
    InPullRequest --> InPullRequest: push a fix, CI runs again
    InPullRequest --> OnMain: merge
    OnMain --> [*]
```

## GitHub Actions in more depth

GitHub Actions runs scripts on GitHub's computers. The scripts live in `.github/workflows/` in the repository, written in a format called YAML.

**CI** (continuous integration) is the set of those scripts that checks every pull request: does it build, do the tests pass, is it fast enough. Octapse's CI has five jobs: `changes`, `verify`, `real-app`, `platforms` and `perf-gates`.

### What a workflow file looks like

This is a small example to show the shape. It is **not** Octapse's real file; that one is in Octapse's `.github/workflows/` folder.

```yaml
name: CI

on:                          # when to run
  pull_request:              # every new or updated pull request
  push:
    branches: [main]         # and every merge into main

concurrency:                 # if a newer push arrives, cancel the older run
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  changes:                   # job 1: decide what needs checking
    runs-on: ubuntu-latest   # a GitHub Linux runner (the cheapest kind)
    outputs:
      code: ${{ steps.filter.outputs.code }}
    steps:
      - uses: actions/checkout@v4
      - id: filter
        uses: dorny/paths-filter@v3
        with:
          filters: |
            code:
              - 'src/**'

  tests:                     # job 2: only if code changed
    needs: changes           # wait for job 1
    if: needs.changes.outputs.code == 'true'
    runs-on: ubuntu-latest
    timeout-minutes: 20      # stop a stuck job after 20 minutes
    steps:
      - uses: actions/checkout@v4
      - run: ./run-tests.sh
```

The parts to look for in any workflow:

- `on:` says which events start it.
- `jobs:` lists the jobs. Without `needs:`, jobs start at the same time; with `needs:`, a job waits for another.
- `if:` lets a job be skipped.
- `runs-on:` says which kind of computer the job uses. This decides the price per minute.
- `timeout-minutes:` limits how long a job may run. Without it, GitHub's limit is 6 hours.
- `steps:` are the commands, run in order.

### What happens inside one run

1. **Event.** Something happens: a pull request is opened, or a branch is pushed.
2. **Match.** GitHub reads the workflow files in that commit and picks those whose `on:` matches the event.
3. **Queue.** GitHub creates a run and puts its jobs in a queue. Waiting in the queue is not billed.
4. **Start.** A runner picks up a job. A fresh machine starts and the billing clock starts.
5. **Steps.** The steps run in order. A step that ends with an error fails the job.
6. **Finish.** Logs, results and any artifacts are uploaded, the machine is deleted, and the clock stops.
7. **Next jobs.** Jobs that were waiting (`needs:`) now start.
8. **Result.** The run is green if every job passed or was skipped, and red if any job failed.

### Octapse's five jobs

`changes` runs first and decides which of the others are needed. A pull request that only changes documents runs `changes` alone.

```mermaid
flowchart TD
    E["Pull request opened or updated"] --> C["changes: what was touched?"]
    C -- "documents only" --> D["Done: only changes ran"]
    C -- "code touched" --> V["verify"]
    C -- "code touched" --> R["real-app"]
    C -- "code touched" --> P["platforms"]
    C -- "code touched" --> Q["perf-gates"]
```

The exact order and what each job runs are in Octapse's workflow file. That file is also where to look for `runs-on:`, because a job on a macOS or Windows runner costs much more per minute than one on Linux.

### What the check marks mean

| Mark | Status | Meaning |
|---|---|---|
| Yellow dot | Queued or in progress | Waiting for a runner, or running. |
| Green tick | Success | The job passed. |
| Red cross | Failure | A step failed. Open the job to read the log. |
| Grey circle or slash | Cancelled or skipped | Stopped early, or not needed. A skipped job does not block a merge. |

**Green** means every job that ran passed. **Red** means one failed. A pull request merges only when it is green and is not a draft.

To see the details: open the pull request → **Checks** tab, or the repository → **Actions** tab. Click a job, then a step, to read its log.

## Cost and pricing

GitHub bills Actions by the minute. Your plan includes some free usage each month, and the US$15 budget pays for use beyond it. When the budget is used up, CI stops, so nothing turns green and nothing merges until the budget resets at the start of the next billing month.

### The rules

- **Public repositories:** GitHub's standard runners are free, with no monthly limit.
- **Private repositories:** each plan includes a monthly amount, given in dollars. Usage is taken from that first; after it, you pay per minute.
- **Always free, even for private repositories:** your own (self-hosted) runners, Dependabot's own update jobs, and GitHub Pages builds.
- **Per job, rounded up.** Each job's time is rounded up to the next whole minute. A job that takes 10 seconds counts as 1 minute.
- **Failed and cancelled runs still cost** the time they used. A re-run costs again.
- **The repository owner pays**, not the person or bot that started the run.
- **The free amount resets** at the start of each billing cycle. Unused minutes do not carry over.
- **When the money runs out:** with no payment method, or with a budget set to "stop usage", runs are blocked until the next cycle.

### What each plan includes

| Plan | Plan price | Included Actions usage per month | Same, in Linux minutes | Artifact storage | Cache storage |
|---|---|---|---|---|---|
| Free | US$0 | US$12 | 2,000 | 500 MB | 10 GB per repository |
| Pro (personal) | paid personal plan | US$18 | 3,000 | 1 GB | 10 GB per repository |
| Team | US$4 per user per month | US$18 | 3,000 | 2 GB | 10 GB per repository |
| Enterprise | US$21 per user per month | US$300 | 50,000 | 50 GB | 10 GB per repository |

The "Linux minutes" column is the included dollar amount divided by the standard Linux price (US$0.006). Using Windows or macOS runners uses up the same dollars faster.

### Price per minute (standard runners)

| Runner | `runs-on:` label | Price per minute | Compared with Linux |
|---|---|---|---|
| Linux, 1 core | `ubuntu-slim` | US$0.002 | ⅓× |
| Linux, 2 cores | `ubuntu-latest` | US$0.006 | 1× |
| Linux, 2 cores, Arm | `ubuntu-24.04-arm` | US$0.005 | about 0.8× |
| Windows, 2 cores | `windows-latest` | US$0.010 | about 1.7× |
| macOS | `macos-latest` | US$0.062 | about 10× |

Bigger, faster runners ("larger runners") cost more, for example US$0.012 a minute for 4-core Linux and US$0.022 for 8-core Linux. They are only available on Team and Enterprise, and they are charged even in public repositories.

### Storage prices

Storage beyond the included amount is billed by how much you keep and for how long.

| What | Price beyond the included amount |
|---|---|
| Artifacts (shared with GitHub Packages) | US$0.25 per GB per month |
| Cache | US$0.07 per GB per month |

Logs do not count towards storage. Deleting an artifact stops future charges, but does not refund the time it was already stored.

### Other things on GitHub that can cost money

None of these cost anything unless someone turns them on, but it helps to know they exist when reading the bill.

| Product | What it is | Price |
|---|---|---|
| Plan seats | Paying for Team or Enterprise. | US$4 (Team) or US$21 (Enterprise) per user per month. |
| Codespaces | Development computers in the cloud. | From US$0.18 an hour, plus US$0.07 per GB of storage a month. Personal accounts get some hours free each month. |
| Git LFS | Storage for very large files. | 10 GB included; then US$5 a month per 50 GB. |
| Packages | Publishing libraries or containers. | Shares the artifact storage allowance. Free for public repositories. |
| Copilot | GitHub's AI assistant. | A separate subscription. Each Copilot code review in a private repository also uses Actions minutes. |
| Advanced Security | Extra security scanning for private repositories. | A separate subscription. |

Claude usage is a separate bill from all of these.

### Worked examples

The job times below are made up to show the arithmetic. Octapse's real times are in the Actions tab of each run.

**What US$15 buys**, beyond the included amount:

| Runner | Minutes for US$15 |
|---|---|
| Linux (2 cores) | 2,500 |
| Windows (2 cores) | 1,500 |
| macOS | about 240 |

**A whole month.** On the Free plan, US$12 included plus the US$15 budget is US$27, about 4,500 Linux minutes. On Pro or Team, US$18 plus US$15 is US$33, about 5,500 Linux minutes.

**Rounding.** Five jobs that each take 10 seconds are billed as 5 minutes (5 × US$0.006 = US$0.03), not as 50 seconds.

**A documents-only pull request.** Only `changes` runs, say for under a minute: 1 minute, US$0.006 per push.

**A code pull request.** All five jobs run on Linux, say 1 + 8 + 10 + 6 + 5 = 30 minutes: US$0.18 per push. Over its life the pull request is opened (1 run), gets 3 fix-up pushes (3 runs) and is merged (1 check on `main`): 5 runs × US$0.18 = **US$0.90**. The US$15 budget covers about 16 such pull requests after the included amount is used.

**The same pull request with one job on macOS.** If the 6-minute job ran on macOS instead: 24 × US$0.006 + 6 × US$0.062 = US$0.52 per push, almost three times as much.

**A failure and a re-run.** A job fails after 5 minutes; the fixed re-run takes 10 minutes. You pay for 15 minutes.

**A stuck job with no time limit** runs until GitHub stops it after 6 hours: 360 minutes, US$2.16 on Linux, or US$22.32 on macOS. That is more than the whole US$15 budget, which is why `timeout-minutes:` matters.

### Free, and what costs Actions minutes

**Free**
- A commit inside a Claude session.
- Pushing a branch that has no pull request.
- Clicking Ready on a draft.
- `tools/verify.sh` run inside a session (it uses Claude usage, not GitHub minutes).
- Reading logs, adding labels, writing comments, closing a pull request.

**Costs Actions minutes**
- Opening a pull request.
- Each push to an open pull request.
- A merge into `main` (a check runs after it).
- Re-running a job or a whole run.
- Artifacts and caches beyond the included storage.

A documents-only pull request costs a little, because only `changes` runs. A code pull request costs the most, because all five jobs run.

### Ways to keep the bill low

- **Push less often.** Several commits pushed together start one CI run, not several.
- **Check before pushing.** Running `tools/verify.sh` in the session catches problems before they cost minutes.
- **Skip what isn't needed.** The `changes` job already does this for documents.
- **Cancel outdated runs.** A `concurrency:` block with `cancel-in-progress: true` stops the old run when a newer push arrives.
- **Use Linux** unless a job really needs Windows or macOS.
- **Re-run only failed jobs**, not the whole run.
- **Set `timeout-minutes:`** on every job, so a stuck job can't run for 6 hours.
- **Cache downloads**, so jobs don't fetch the same libraries every time.
- **Keep artifacts for a short time**, so they don't fill the storage.

### Watching the budget

- **Usage:** GitHub → your picture → Settings → Billing and licensing → Usage. Actions usage is shown in dollars.
- **Budgets:** Billing and licensing → Budgets and alerts. A budget with "Stop usage when budget limit is reached" turned on is what stops CI at US$15 instead of charging more.
- **Alerts:** GitHub can email you when the included usage reaches 90% and 100%.

## When something goes wrong

| What you see | What it means | What happens next |
|---|---|---|
| Red cross on a pull request | A job failed. | The session reads the log and pushes a fix. The new run costs minutes again. |
| "This branch has conflicts" | `main` changed the same lines since the branch started. | The session brings in the newest `main`, settles the conflict and pushes. |
| Checks stay yellow ("Queued") for a long time | No runner is free yet, or Actions is blocked. | Usually it starts by itself. If it never does, check the budget. |
| Runs fail at once with a billing or spending-limit message | The budget is used up. | Nothing turns green until the next billing month, unless you raise the budget. |
| Green, but not merged | It is still a draft, has the `hold` label, or a required check hasn't reported. | Click Ready if a manager session says so; otherwise wait for the session. |
| Everything is slow, or no runs start anywhere | GitHub itself is having problems. | Check [githubstatus.com](https://www.githubstatus.com) and wait. Nothing on your side fixes it. |
| A password or key was committed | It is in the history, even if a later commit deletes the file. | Change the password or key first. See [Keeping things safe](#keeping-things-safe). |

## Undoing things

Git keeps old commits, so most things can be undone. The rule of thumb: **once something is pushed, fix it with a new commit; don't rewrite history.**

| Situation | Safe way to undo it | Note |
|---|---|---|
| A bad change is already in `main` | A **revert**: a new commit that does the opposite. A merged pull request has a **Revert** button that opens a new pull request. | The history stays complete. The revert goes through CI like any other change. |
| A pull request should not go in | Close it without merging. | It can be reopened later. |
| A branch was deleted by mistake | On its closed or merged pull request, click **Restore branch**. | Merged work is safe anyway: its commits are in `main`. |
| The last commit is wrong and not pushed yet | The session can change it locally (amend or reset). | Only before pushing. |
| Someone wants to "force push" | Avoid it. | It overwrites GitHub's copy of the branch. On `main`, branch protection blocks it. |

## How a branch joins `main`

GitHub has three ways to merge. The repository's settings decide which are allowed, and the bot uses one of them. The files in `main` end up the same either way; only the history looks different.

| Method | What happens | History afterwards |
|---|---|---|
| Merge commit | All the branch's commits are kept, plus one extra commit that joins the two lines. | Complete, but busier. |
| Squash and merge | All the branch's commits become one single commit on `main`. | Tidy: one commit per pull request. The small fix-up commits disappear from `main`. |
| Rebase and merge | The branch's commits are copied onto the end of `main` one by one, with no joining commit. | A straight line. |

```mermaid
gitGraph
    commit id: "main before"
    branch docs-records-task-018
    checkout docs-records-task-018
    commit id: "edit notes.md"
    commit id: "fix typo"
    checkout main
    commit id: "another PR merged"
    merge docs-records-task-018 id: "merge commit"
```

## Keeping things safe

- **Never commit passwords, API keys or tokens.** Git keeps every version, so deleting the file in a later commit does not remove it from the history. In a public repository, bots find leaked keys within minutes.
- **If a secret was pushed:** first change or cancel it at the service that issued it. That is the only real fix. Removing it from the history is a second, harder step.
- **Push protection** makes GitHub refuse a push that contains a known kind of secret. It is free for public repositories.
- **Store secrets in GitHub**, under the repository's Settings → Secrets and variables → Actions. Workflows can use them, and logs show `***` instead of the value.
- **`.gitignore`** lists files Git should never track, such as `.env` files with passwords, or build output.
- **Public means everything is public:** the code, the full history, pull requests, comments and Actions logs. A private repository is visible only to invited people.
- **Turn on two-factor authentication** for your GitHub account. Whoever controls the account controls the repository.
- **Workflows run code with access to the repository and its secrets.** Changes to `.github/workflows/` deserve the most careful look. Prefer actions from known publishers, such as GitHub's own `actions/…`, pinned to a fixed version.
- **Pull requests from forks** (copies made by other people) do not get your secrets, and in public repositories GitHub can ask you to approve a newcomer's run before it starts.

## Limits and rules that surprise people

| Rule | What it means |
|---|---|
| A job stops after 6 hours | On GitHub's runners, a job that runs longer is stopped and fails. Set `timeout-minutes:` much lower. |
| Only so many jobs at once | Free: 20 jobs at a time (at most 5 on macOS). Pro: 40. Team: 60. Extra jobs wait in the queue, which is not billed. |
| A run can be re-run at most 50 times | After that, push a new commit instead. |
| Logs and artifacts are deleted after 90 days | That is the default. Download anything you need to keep. |
| Unused caches are deleted after 7 days | And the oldest go first when a repository's 10 GB is full. |
| Scheduled workflows stop in quiet public repositories | After 60 days with no activity, GitHub turns off `schedule:` workflows until they are turned back on. |
| Scheduled and manual workflows use the files on `main` | `schedule:` and the "Run workflow" button only see workflow files on the default branch. |
| Changes made by a workflow's built-in token don't start new runs | If a workflow pushes or opens a pull request with `GITHUB_TOKEN`, other workflows are not triggered. This prevents endless loops. Bots that must trigger CI use a different token or a GitHub App. |
| A pull request that edits a workflow runs the edited version | So a broken workflow change shows up as a red pull request, not as a broken `main`. |
| Draft pull requests need a paid plan for private repositories | On the Free plan, drafts are available only in public repositories. |

## Checking things yourself

**On the GitHub website**

| To see | Go to |
|---|---|
| Open pull requests and their checks | Repository → Pull requests |
| Every CI run, newest first | Repository → Actions |
| Why a job failed | Open the run → click the red job → open the red step |
| What a pull request changes | Pull request → Files changed |
| The history of one file | Open the file → History |
| Who last changed each line | Open the file → Blame |
| This month's spending | Settings → Billing and licensing → Usage |

**From a terminal**, with Git and GitHub's `gh` tool:

```sh
git status                      # what has changed and isn't committed yet
git log --oneline -n 10         # the last 10 commits
gh pr list                      # open pull requests
gh pr view 141                  # one pull request
gh pr checks 141                # its checks: pass, fail or pending
gh run list --limit 10          # the last 10 CI runs
gh run view <run-id> --log-failed   # only the log lines of the failed steps
gh run cancel <run-id>          # stop a run (you pay only for the time used)
```

## Common questions

**Does deleting a branch delete the work?** Not if it was merged: the commits are in `main`. An unmerged branch can be restored from its closed pull request.

**Is the code safe if GitHub goes down?** Mostly. Every clone holds the full history, so any computer with a clone has a complete copy. A session's copy may not outlive the session, so keeping one clone on your own computer is a free backup.

**Does CI run on my computer?** No. It runs on GitHub's machines. Your computer can be switched off.

**Can I stop a run that is wasting money?** Yes. Open the run and click **Cancel workflow**. You pay only for the minutes already used.

**Why did CI pass on the pull request but fail on `main`?** Usually another pull request was merged in between, so `main` changed after the pull request was tested.

**Do comments, reviews and labels cost anything?** No, unless a workflow is set up to run when they happen.

**Are Claude costs and GitHub costs the same bill?** No. Claude sessions use your Claude usage. GitHub charges separately for its plan and for Actions minutes beyond the included amount.

**What is the difference between a tag and a release?** A tag is a name stuck on one commit, such as `v1.0`. A release is a tag plus notes and downloadable files, shown on GitHub's Releases page.

## What you need to do

- Click **Ready** on a draft pull request when a manager session says "click now".
- Answer the questions in the decision list at the end of a manager's reply.
- Once a week, look at GitHub → Settings → Billing and licensing → Usage to see how much of the budget is left.
- Once, turn on the 90% and 100% email alerts under Budgets and alerts, so you hear about the budget before CI stops.

Everything else (branches, commits, pushes, pull requests, merges) is done for you by the sessions and the bot.

## Sources

Checked on 17 December 2026.

- [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions): rules, included usage, storage prices, examples.
- [Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing): price per minute for every runner.
- [Product usage included with each plan](https://docs.github.com/en/billing/reference/product-usage-included): what each plan includes.
- [GitHub plans and pricing](https://github.com/pricing): plan prices.
- [Billing and usage for GitHub Actions](https://docs.github.com/en/actions/concepts/billing-and-usage): what is free.
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax): `on:`, `jobs:`, `needs:`, `if:`, `timeout-minutes:`.
- [Actions limits](https://docs.github.com/en/actions/reference/limits): time limits, how many jobs can run at once, re-run limits.
- [About merge methods on GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github): merge commit, squash, rebase.
- [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository): what to do after a secret was pushed.
- [GitHub Status](https://www.githubstatus.com): whether GitHub or Actions is having problems right now.
