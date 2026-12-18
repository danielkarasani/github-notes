# Git, GitHub and CI, for a beginner

What each word means, what happens to a file on its way into a project, how GitHub Actions runs the checks, and which steps cost money.

> Checked on 17 December 2026 against GitHub's documentation. GitHub changes prices and menus from time to time; the links under [Sources](#sources) always show the current state.
>
> For all of this applied to one real project, see [Example project: Octapse](example-project-octapse.md).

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
13. [A checklist for a repository owner](#a-checklist-for-a-repository-owner)
14. [Sources](#sources)

## The path of one change

In a project that protects its `main` branch, every change goes through the same steps, in this order.

1. **Commit.** Save your edits as a snapshot on your own branch.
2. **Push.** Upload the branch to GitHub.
3. **Pull request.** Ask for the branch to join `main`.
4. **CI.** GitHub runs the checks. Green means all of them passed.
5. **Merge.** The branch is added to `main`, by a person or by a bot.
6. **Check on `main`.** Many projects check `main` once more after the merge.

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

| Word | What it is | Example |
|---|---|---|
| Repository | The project folder with its whole history. | `your-name/your-project` |
| Working tree | The files as they are on disk right now, including unsaved edits. | The folder you edit in. |
| Staging area (index) | The list of changes that will go into the next commit. | Filled by `git add`. |
| Commit | One saved snapshot of changes, with a short message. | "docs: explain the release steps" |
| Commit hash (SHA) | The unique ID of a commit, made from its contents. | `476054b` |
| Branch | A separate line of work, so changes don't touch the real version yet. | `docs/release-steps` |
| `main` | The real, current version. | Usually protected. |
| Remote (`origin`) | The copy of the repository on GitHub. | You push to and fetch from `origin`. |
| Clone | Downloading a copy of the repository. | `git clone …` |
| Push | Uploading your commits to GitHub. | `git push` |
| Pull / fetch | Downloading the newest commits from GitHub. | `git fetch origin main` |
| Pull request (PR) | A request to merge a branch into `main`, with a description and the checks. | #42 |
| Draft PR | A PR marked "not ready". It cannot merge. | Work in progress. |
| Merge | Adding a branch's commits to `main`. | The green **Merge** button, or a bot. |
| Conflict | Two branches changed the same lines, and Git can't choose. | Someone has to pick the right version. |
| Label | A tag on a PR. | `bug`, `docs`, `hold` |
| Branch protection / ruleset | Rules on `main`, such as "checks must pass before merging". | Nobody can push to `main` directly. |
| Required check | A check that must be green before a PR may merge. | `tests` |
| `[skip ci]` | Words in a commit message that tell GitHub not to start CI for that push. | "wip: half done [skip ci]" |
| Dependabot | A GitHub bot that proposes library updates. | "Bump lodash from 4.17.20 to 4.17.21" |
| Revert | A new commit that undoes an earlier one. | The safe way to undo something already in `main`. |
| Rebase | Replaying a branch's commits on top of the newest `main`. | One way to bring a branch up to date. |
| Issue | A to-do or bug report on GitHub. | Issues and pull requests share one numbering. |
| Fork | Someone's own copy of a whole repository on GitHub. | How strangers contribute to open-source projects. |
| Tag / release | A name on one commit, such as `v1.0`; a release adds notes and downloads. | `v1.2.0` |
| `.gitignore` | A file listing what Git should never track. | `.env`, `node_modules/`, build output |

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
| Reusable workflow | A workflow that another workflow calls like a job. |

## What happens to a file, step by step

Follow one file, say `notes.md`, from the moment it is edited until it is part of `main`.

### 1. Clone and branch

You download the repository (`git clone`), fetch the newest `main` (`git fetch origin main`) and start a new branch from it (`git switch -c docs/update-notes origin/main`).

At this point `notes.md` is exactly as it is on `main`. Nothing has changed, and nothing has cost anything.

### 2. Edit

You change `notes.md` on disk. Git notices the file is **modified**, but has saved nothing yet. The edit exists only in your folder: if the computer died now, the edit would be lost.

### 3. Stage

`git add notes.md` copies the file's current content into Git's own database and puts it on the list for the next commit. Git names that copy by a hash of its content, so two identical files are stored only once.

### 4. Commit

`git commit -m "docs: update notes"` saves a snapshot. Git records:

- the contents of every file (unchanged files are just pointers to copies it already has),
- the commit before this one (its parent),
- the author, the time and the message.

The branch now points to this new commit. Everything is still only on your machine. Committing is free.

### 5. Push

`git push origin docs/update-notes` sends the new commits to GitHub. Git sends only what GitHub doesn't already have, so a push is usually small and fast.

Now the branch, with the new `notes.md`, is on GitHub and anyone with access can see it. Whether this costs anything depends on the workflows: if one listens for `push`, it starts now; if they only listen for pull requests, a push is free. Adding `[skip ci]` to the commit message skips CI for that push either way.

### 6. Open a pull request

You open a pull request (on the website, or with `gh pr create`). GitHub then:

1. compares the branch with `main` and shows the difference (the "diff"),
2. checks whether the branch can be merged without conflicts,
3. sends a `pull_request` event to GitHub Actions.

Opening it as a **draft** says "not ready yet". Workflows can be written to skip drafts and to start when the pull request is marked **Ready** (the `ready_for_review` event), so a draft can cost nothing until then.

Because every push to an open pull request starts CI again, it often pays to open the pull request only after the last push.

### 7. CI runs

GitHub Actions reads the workflow files, finds those that listen for pull requests, and starts a run. For each job:

1. GitHub starts a fresh virtual machine (a runner). **The billing clock starts.**
2. The job copies the repository onto the runner. For a pull request, GitHub tests a trial merge of the branch into the current `main`, so CI checks what `main` *would* look like after the merge.
3. The steps run one after another. If a step fails, the job fails, and later steps are skipped unless the workflow says otherwise.
4. The result and the logs are sent back to GitHub, and the runner is deleted. **The billing clock stops**, and the time is rounded up to the next whole minute.

The results appear on the pull request as checks: green ticks, red crosses, or yellow dots for jobs still running.

### 8. Fix and push again (if red)

If a check is red, you read the log, fix the problem, commit and push again. Every push to an open pull request starts a new CI run, and every run costs minutes. Steps 4, 5 and 7 repeat until everything is green.

### 9. Merge

When the pull request is green, someone clicks **Merge**, or a bot or GitHub's own auto-merge does it. `main` now includes the commit, and the new `notes.md` is officially part of the project. The branch can be deleted; its commits stay in `main`'s history.

### 10. After the merge

- A merge made by a person is a push to `main`, so any workflow that listens for pushes to `main` runs now.
- A merge made by a workflow with its built-in token does **not** start other workflows (GitHub prevents endless loops). Projects with a merge bot work around this on purpose.
- The next person or tool that fetches `main` gets the new `notes.md`.

### The whole journey in one picture

```mermaid
sequenceDiagram
    participant Y as You
    participant G as GitHub
    participant A as GitHub Actions
    Y->>Y: clone, branch, edit, add, commit
    Y->>G: push branch
    Y->>G: open pull request
    G->>A: pull_request event
    A->>A: start runners, run jobs (costs minutes)
    A-->>G: checks: green or red
    alt red
        Y->>G: push a fix
        G->>A: run CI again (costs minutes)
    end
    Y->>G: merge into main (or a bot does)
    G->>A: push event on main
    A->>A: check on main (costs minutes)
```

### Where the file is at each step

| Step | Where the change is | Who can see it | Costs Actions minutes? |
|---|---|---|---|
| Edit | Your folder only | You | No |
| Stage and commit | Your local Git database | You | No |
| Push | GitHub, on the branch | Anyone with repository access | Only if a workflow listens for pushes |
| Draft pull request | GitHub, with a diff | Anyone with repository access | Only if workflows run on drafts |
| Ready pull request | GitHub, with a diff | Anyone with repository access | Yes, CI runs |
| Each new push to the PR | GitHub, on the branch | Anyone with repository access | Yes, CI runs again |
| Merge | GitHub, on `main` | Everyone with access | Yes, if a check runs on `main` |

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

**CI** (continuous integration) is the set of those scripts that checks every pull request: does it build, do the tests pass, is it fast enough.

### What a workflow file looks like

```yaml
name: CI

on:                          # when to run
  pull_request:              # every new or updated pull request
    types: [opened, synchronize, reopened, ready_for_review]
  push:
    branches: [main]         # and every push to main

concurrency:                 # if a newer push arrives, cancel the older run
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  changes:                   # job 1: decide what needs checking
    if: github.event.pull_request.draft != true   # drafts run nothing
    runs-on: ubuntu-latest   # a GitHub Linux runner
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
- `if:` lets a job be skipped. A skipped job costs nothing.
- `runs-on:` says which kind of computer the job uses. This decides the price per minute.
- `timeout-minutes:` limits how long a job may run. Without it, GitHub's limit is 6 hours.
- `steps:` are the commands, run in order.

A common pattern, used above: a small first job (`changes`) looks at which files changed and lets the expensive jobs skip when they aren't needed, for example when only documents changed. A careful version "fails closed": if it can't tell what changed, it runs everything.

### What happens inside one run

1. **Event.** Something happens: a pull request is opened, or a branch is pushed.
2. **Match.** GitHub reads the workflow files in that commit and picks those whose `on:` matches the event.
3. **Queue.** GitHub creates a run and puts its jobs in a queue. Waiting in the queue is not billed.
4. **Start.** A runner picks up a job. A fresh machine starts and the billing clock starts.
5. **Steps.** The steps run in order. A step that ends with an error fails the job.
6. **Finish.** Logs, results and any artifacts are uploaded, the machine is deleted, and the clock stops.
7. **Next jobs.** Jobs that were waiting (`needs:`) now start.
8. **Result.** The run is green if every job passed or was skipped, and red if any job failed.

### What the check marks mean

| Mark | Status | Meaning |
|---|---|---|
| Yellow dot | Queued or in progress | Waiting for a runner, or running. |
| Green tick | Success | The job passed. |
| Red cross | Failure | A step failed. Open the job to read the log. |
| Grey circle or slash | Cancelled or skipped | Stopped early, or not needed. A skipped job does not block a merge. |

**Green** means every job that ran passed. **Red** means one failed. With branch protection, a pull request merges only when its required checks are green and it is not a draft.

To see the details: open the pull request → **Checks** tab, or the repository → **Actions** tab. Click a job, then a step, to read its log.

## Cost and pricing

GitHub bills Actions by the minute for private repositories. Each plan includes some usage every month; beyond that you pay, up to the budget you set. When a budget set to "stop usage" is used up, CI stops: nothing turns green and nothing merges until the next billing month or until the budget is raised.

### The rules

- **Public repositories:** GitHub's standard runners are free, with no monthly limit.
- **Private repositories:** each plan includes a monthly amount, given in dollars. Usage is taken from that first; after it, you pay per minute.
- **Always free, even for private repositories:** your own (self-hosted) runners, Dependabot's own update jobs, and GitHub Pages builds.
- **Per job, rounded up.** Each job's time is rounded up to the next whole minute. A job that takes 10 seconds counts as 1 minute.
- **Skipped jobs cost nothing**, because no runner starts.
- **Failed and cancelled runs still cost** the time they used. A re-run costs again.
- **The repository owner pays**, not the person or bot that started the run.
- **The free amount resets** at the start of each billing cycle. Unused minutes do not carry over.
- **When the money runs out:** with no payment method, or with a budget set to "stop usage", runs are blocked until the next cycle.

### What each plan includes

| Plan | Plan price | Included Actions usage per month | Same, in Linux minutes | Artifact storage | Cache storage |
|---|---|---|---|---|---|
| Free | US$0 | US$12 | 2,000 | 500 MB | 10 GB per repository |
| Pro (personal) | about US$4 a month (shown on the upgrade page, no longer on the pricing page) | US$18 | 3,000 | 1 GB | 10 GB per repository |
| Team | US$4 per user per month | US$18 | 3,000 | 2 GB | 10 GB per repository |
| Enterprise | US$21 per user per month | US$300 | 50,000 | 50 GB | 10 GB per repository |

The "Linux minutes" column is the included dollar amount divided by the standard Linux price (US$0.006). Using Windows or macOS runners uses up the same dollars faster.

### Price per minute (standard runners)

| Runner | `runs-on:` label | Price per minute | Compared with Linux |
|---|---|---|---|
| Linux, 1 core | `ubuntu-slim` | US$0.002 | ⅓× |
| Linux, 2 cores | `ubuntu-latest`, `ubuntu-22.04`, `ubuntu-24.04` | US$0.006 | 1× |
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
| Plan seats | Paying for Pro, Team or Enterprise. | Pro about US$4 a month; Team US$4 or Enterprise US$21 per user per month. |
| Codespaces | Development computers in the cloud. | From US$0.18 an hour, plus US$0.07 per GB of storage a month. Personal accounts get some hours free each month. |
| Git LFS | Storage for very large files. | 10 GB included; then US$5 a month per 50 GB. |
| Packages | Publishing libraries or containers. | Shares the artifact storage allowance. Free for public repositories. |
| Copilot | GitHub's AI assistant. | A separate subscription. Each Copilot code review in a private repository also uses Actions minutes. |
| Advanced Security | Extra security scanning for private repositories. | A separate subscription. |

Tools outside GitHub, such as AI coding assistants, bill separately.

### Worked examples

The job times below are made up to show the arithmetic. Real times are in the Actions tab of each run.

**What US$15 of budget buys**, beyond the included amount:

| Runner | Minutes for US$15 |
|---|---|
| Linux (2 cores) | 2,500 |
| Windows (2 cores) | 1,500 |
| macOS | about 240 |

**A whole month.** On the Free plan, US$12 included plus a US$15 budget is US$27, about 4,500 Linux minutes. On Pro or Team, US$18 plus US$15 is US$33, about 5,500 Linux minutes.

**Rounding.** Five jobs that each take 10 seconds are billed as 5 minutes (5 × US$0.006 = US$0.03), not as 50 seconds.

**A documents-only pull request** where a first job lets everything else skip: about 1 minute, US$0.006 per run.

**A code pull request.** Five jobs on Linux, say 1 + 8 + 10 + 6 + 5 = 30 minutes: US$0.18 per run. Opened (1 run), 3 fix-up pushes (3 runs), one check on `main` after the merge (1 run): 5 runs × US$0.18 = **US$0.90**.

**The same pull request with one job on macOS.** If the 6-minute job ran on macOS instead: 24 × US$0.006 + 6 × US$0.062 = US$0.52 per run, almost three times as much.

**A failure and a re-run.** A job fails after 5 minutes; the fixed re-run takes 10 minutes. You pay for 15 minutes.

**A stuck job with no time limit** runs until GitHub stops it after 6 hours: 360 minutes, US$2.16 on Linux, or US$22.32 on macOS. That is why `timeout-minutes:` matters.

### Free, and what usually costs Actions minutes

What is free depends partly on how the workflows are written. Typically:

**Free**
- Commits on your own computer.
- Pushes, if no workflow listens for `push` on that branch, or if the commit carries `[skip ci]`.
- Running the tests on your own computer.
- Reading logs, adding labels, writing comments, closing a pull request (unless a workflow runs on those events).
- Opening a draft, if the workflows skip drafts.

**Costs Actions minutes**
- Opening a ready pull request.
- Marking a draft **Ready**, if workflows listen for `ready_for_review`.
- Each push to an open pull request.
- A check on `main` after a merge.
- Re-running a job or a whole run.
- Scheduled workflows (for example a nightly check).
- Artifacts and caches beyond the included storage.

### Ways to keep the bill low

- **Push less often to an open pull request**, or open it only after the last push. Several commits pushed together start one CI run, not several.
- **Use `[skip ci]` on in-between pushes**, but never on the last one (see the warning below).
- **Check before pushing.** Running the tests on your own computer catches problems for free.
- **Skip what isn't needed.** A first job that looks at the changed files can let expensive jobs skip.
- **Cancel outdated runs.** A `concurrency:` block with `cancel-in-progress: true` stops the old run when a newer push arrives.
- **Use Linux** unless a job really needs Windows or macOS. Use `ubuntu-slim` for tiny jobs.
- **Re-run only failed jobs**, and only with a reason.
- **Set `timeout-minutes:`** on every job, so a stuck job can't run for 6 hours.
- **Cache downloads**, so jobs don't fetch the same libraries every time.
- **Keep artifacts for a short time**, so they don't fill the storage.

> [!WARNING]
> GitHub reads `[skip ci]` in the newest commit for every push and pull-request event, **including marking a draft ready**. A pull request whose newest commit carries `[skip ci]` (even inside a sentence that only mentions it) gets no CI when marked ready, so with required checks it can never merge. Fix it by pushing a next real commit without it.

### Watching the budget

- **Usage:** GitHub → your picture → Settings → Billing and licensing → Usage. Actions usage is shown in dollars. Group by SKU to see Linux, Windows and macOS apart.
- **Budgets:** Billing and licensing → Budgets and alerts. Tick **Stop usage when budget limit is reached**; without it, GitHub only emails and keeps billing. Keep exactly one Actions budget, and never delete it: that can remove the limit.
- **A budget counts only from the day it is created**, so a new budget starts at zero.
- **Alerts:** emails at 75%, 90% and 100% of a budget, and at 90% and 100% of the included usage.

## When something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| Red cross on a pull request | A job failed. | Read the log, push a fix. The new run costs minutes again. |
| "Waiting for status to be reported" for a long time | CI did not start, most often because of a merge conflict. | Bring the newest `main` into the branch and push. |
| "This branch has conflicts" | `main` changed the same lines since the branch started. | Merge the newest `main` into the branch, settle the conflict, push. |
| Marked ready, but no CI ran | The newest commit carries `[skip ci]`. | Push a next real commit without it. |
| Checks stay yellow ("Queued") for a long time | No runner is free yet, or Actions is blocked. | Usually it starts by itself. If it never does, check the budget. |
| Runs don't start, or fail at once with a billing message | The budget is used up. | Wait for the next month, or raise the budget. Don't re-run. |
| Green, but not merged | It is a draft, has a `hold`-style label, a required check hasn't reported, or nobody clicked Merge. | Mark it ready, remove the label, or merge it. |
| Everything is slow, or no runs start anywhere | GitHub itself is having problems. | Check [githubstatus.com](https://www.githubstatus.com) and wait. Nothing on your side fixes it. |
| A password or key was committed | It is in the history, even if a later commit deletes the file. | Change the password or key first. See [Keeping things safe](#keeping-things-safe). |
| Emergency: Actions is down and `main` must change | No required check can pass. | Settings → Rulesets → your ruleset → Enforcement status **Disabled** → Save, make the change, then set it back to **Active** → Save. While disabled, `main` is unprotected. |

## Undoing things

Git keeps old commits, so most things can be undone. The rule of thumb: **once something is pushed, fix it with a new commit; don't rewrite history.**

| Situation | Safe way to undo it | Note |
|---|---|---|
| A bad change is already in `main` | A **revert**: a new commit that does the opposite. A merged pull request has a **Revert** button that opens a new pull request. | The history stays complete. The revert goes through CI like any other change. |
| A pull request should not go in | Close it without merging. | It can be reopened later. |
| A branch was deleted by mistake | On its closed or merged pull request, click **Restore branch**. | Merged work is safe anyway: its commits are in `main`. |
| The last commit is wrong and not pushed yet | Change it locally (`git commit --amend`, or `git reset`). | Only before pushing. |
| Someone wants to "force push" | Avoid it. | It overwrites GitHub's copy of the branch. On a protected `main`, it is usually blocked. |

## How a branch joins `main`

GitHub has three ways to merge. The repository's settings decide which are allowed. The files in `main` end up the same either way; only the history looks different.

| Method | What happens | History afterwards |
|---|---|---|
| Merge commit | All the branch's commits are kept, plus one extra commit that joins the two lines. | Complete, but busier. |
| Squash and merge | All the branch's commits become one single commit on `main`. | Tidy: one commit per pull request. The small fix-up commits disappear from `main`. |
| Rebase and merge | The branch's commits are copied onto the end of `main` one by one, with no joining commit. | A straight line. |

```mermaid
gitGraph
    commit id: "main before"
    branch docs-update-notes
    checkout docs-update-notes
    commit id: "edit notes.md"
    commit id: "fix typo"
    checkout main
    commit id: "another PR merged"
    merge docs-update-notes id: "merge commit"
```

To bring a pushed branch up to date, merging `main` into it is the safe choice; rebasing a pushed branch rewrites its history.

## Keeping things safe

- **Never commit passwords, API keys or tokens.** Git keeps every version, so deleting the file in a later commit does not remove it from the history. In a public repository, bots find leaked keys within minutes.
- **If a secret was pushed:** first change or cancel it at the service that issued it. That is the only real fix. Removing it from the history is a second, harder step.
- **Push protection** makes GitHub refuse a push that contains a known kind of secret. It is free for public repositories.
- **Store secrets in GitHub**, under the repository's Settings → Secrets and variables → Actions. Workflows can use them, and logs show `***` instead of the value.
- **`.gitignore`** lists files Git should never track, such as `.env` files with passwords, or build output.
- **Public means everything is public:** the code, the full history, pull requests, comments and Actions logs. A private repository is visible only to invited people.
- **Turn on two-factor authentication** for your GitHub account. Whoever controls the account controls the repository, including any tools that act through it.
- **Workflows run code with access to the repository and its secrets.** Changes to `.github/workflows/` deserve the most careful look. Give each job only the `permissions:` it needs, and pin outside actions to a fixed version.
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
| A failed scheduled run is emailed only to whoever last changed its schedule | Others won't hear about it unless the workflow opens an issue or similar. |
| Scheduled and manual workflows use the files on `main` | `schedule:` and the "Run workflow" button only see workflow files on the default branch. |
| Changes made by a workflow's built-in token don't start new runs | If a workflow pushes, merges or opens a pull request with `GITHUB_TOKEN`, other workflows are not triggered. This prevents endless loops. Bots that must trigger CI use a different token, a GitHub App, or start the next workflow on purpose. |
| `[skip ci]` also blocks "Ready" | See the warning under [Ways to keep the bill low](#ways-to-keep-the-bill-low). |
| A required check must have run in the last 7 days | Otherwise GitHub won't offer it when you add it to a ruleset. |
| "Require branches to be up to date before merging" | When ticked, a pull request behind `main` must bring in `main` and pass CI again before it may merge. Safer, but it costs more runs. |
| A pull request that edits a workflow runs the edited version | So a broken workflow change shows up as a red pull request, not as a broken `main`. |
| Draft pull requests need a paid plan for private repositories | On the Free plan, drafts are available only in public repositories. |

## Checking things yourself

**On the GitHub website**

| To see | Go to |
|---|---|
| Open pull requests and their checks | Repository → Pull requests |
| Every CI run, newest first | Repository → Actions |
| Only one workflow's runs | Repository → Actions → pick it in the left list |
| Why a job failed | Open the run → click the red job → open the red step |
| What a pull request changes | Pull request → Files changed |
| The history of one file | Open the file → History |
| Who last changed each line | Open the file → Blame |
| This month's spending | Settings → Billing and licensing → Usage |
| The protection of `main` | Repository → Settings → Rulesets (the badge must say **Active**) |

**From a terminal**, with Git and GitHub's `gh` tool:

```sh
git status                      # what has changed and isn't committed yet
git log --oneline -n 10         # the last 10 commits
gh pr list                      # open pull requests
gh pr view 42                   # one pull request
gh pr checks 42                 # its checks: pass, fail or pending
gh run list --limit 10          # the last 10 runs of any workflow
gh run view <run-id> --log-failed   # only the log lines of the failed steps
gh run cancel <run-id>          # stop a run (you pay only for the time used)
```

## Common questions

**Does deleting a branch delete the work?** Not if it was merged: the commits are in `main`. An unmerged branch can be restored from its closed pull request.

**Is the code safe if GitHub goes down?** Mostly. Every clone holds the full history, so any computer with a clone has a complete copy. Keeping one clone on your own computer is a free backup.

**Does CI run on my computer?** No. It runs on GitHub's machines. Your computer can be switched off.

**Can I stop a run that is wasting money?** Yes. Open the run and click **Cancel workflow**. You pay only for the minutes already used.

**Why did CI pass on the pull request but fail on `main`?** Usually another pull request was merged in between, so `main` changed after the pull request was tested. That is what a check on `main` is there to catch.

**Do comments, reviews and labels cost anything?** No, unless a workflow is set up to run when they happen.

**What is the difference between a tag and a release?** A tag is a name stuck on one commit, such as `v1.0`. A release is a tag plus notes and downloadable files, shown on GitHub's Releases page.

## A checklist for a repository owner

- Protect `main` with a ruleset: pull requests only, required checks, no force push, no deletion. Check the badge says **Active**.
- If the repository is private, set one Actions budget with **Stop usage when budget limit is reached**, and turn on the alerts.
- Look at Settings → Billing and licensing → Usage once a week.
- Give every job a `timeout-minutes:`.
- Turn on two-factor authentication.
- Keep secrets in GitHub's secret store, never in the code.
- Keep one clone on your own computer as a backup.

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
