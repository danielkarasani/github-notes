# Git, GitHub and CI, for a beginner

What each word means, what happens to a file when a Claude session works on Octapse, how GitHub Actions runs the checks, and which steps cost money.

This file lives in its own repository, apart from Octapse, so no Octapse workflow, pipeline or Claude session reads it.

> Checked on 17 December 2026. GitHub's prices come from GitHub's documentation; the Octapse facts come from Octapse's own workflow files (`.github/workflows/`) and process documents (`docs/process/ci.md`, `docs/process/pull-requests.md`, `docs/GITHUB_PRO_SETUP.md`). Both change over time; the links under [Sources](#sources) always show the current state.

## Contents

1. [Octapse at a glance](#octapse-at-a-glance)
2. [The path of one change](#the-path-of-one-change)
3. [The pieces](#the-pieces)
4. [What happens to a file, step by step](#what-happens-to-a-file-step-by-step)
5. [GitHub Actions in more depth](#github-actions-in-more-depth)
6. [Octapse's pipeline](#octapses-pipeline)
7. [Cost and pricing](#cost-and-pricing)
8. [When something goes wrong](#when-something-goes-wrong)
9. [Undoing things](#undoing-things)
10. [How a branch joins `main`](#how-a-branch-joins-main)
11. [Keeping things safe](#keeping-things-safe)
12. [Limits and rules that surprise people](#limits-and-rules-that-surprise-people)
13. [Checking things yourself](#checking-things-yourself)
14. [Common questions](#common-questions)
15. [What you need to do](#what-you-need-to-do)
16. [Sources](#sources)

## Octapse at a glance

| Fact | Value |
|---|---|
| Repository | `danielkarasani/octapse`, **private** (so Actions minutes are billed) |
| GitHub plan | **Pro**, about US$4 a month, with US$18 of Actions usage included each month (about 3,000 Linux minutes) |
| Actions budget | **US$80 for December 2026** (owner's decision O-239, 7 December; before that US$15), with "Stop usage when budget limit is reached" turned on |
| Protection of `main` | Ruleset "Protect main": changes only through pull requests, required checks `changes`, `verify` and `perf-gates`, no force push, no deletion, nobody may bypass it |
| Who merges | The repository's own **Auto-merge** workflow, with a merge commit; GitHub's built-in auto-merge is off |
| Computers used by CI | Linux only for everyday work (`ubuntu-22.04`, `ubuntu-latest`, `ubuntu-slim`); Windows only when building a release; no macOS |
| Recent use | 1–5 December 2026: 4,327 billed minutes, about US$26 |

## The path of one change

Every change to Octapse goes through the same steps, in this order.

1. **Commit.** A session saves its edits as a snapshot on its own branch.
2. **Push.** It uploads the branch to GitHub. Free: CI does not run on plain pushes.
3. **Pull request.** It asks for the branch to join `main`, after its last push. A risky change waits as a draft or with the `hold` label.
4. **CI.** GitHub runs the checks. Green means all of them passed.
5. **Merge.** The Auto-merge workflow adds the branch to `main` and deletes the branch.
6. **CI on main, when needed.** If `main`'s new state was not already tested, it is checked once more.

```mermaid
flowchart LR
    A["Edit files"] --> B["Commit"]
    B --> C["Push"]
    C --> D["Pull request"]
    D --> E{"CI green?"}
    E -- "no: fix and push again" --> B
    E -- "yes" --> F["Auto-merge into main"]
    F --> G["CI on main, if needed"]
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
| Branch | A separate line of work, so changes don't touch the real version yet. | `feat/…`, `fix/…` or `docs/…`, one per slice of work. |
| `main` | The real, current version. | Protected: nobody may change it directly. |
| Remote (`origin`) | The copy of the repository on GitHub. | Sessions push to and fetch from `origin`. |
| Clone | Downloading a copy of the repository. | Every Claude session clones a fresh copy. |
| Push | Uploading your commits to GitHub. | Sessions push their branch. |
| Pull / fetch | Downloading the newest commits from GitHub. | Sessions fetch `main` before they start. |
| Pull request (PR) | A request to merge a branch into `main`, with a description and the checks. | #141, #142, … |
| Draft PR | A PR marked "not ready". It cannot merge. | Runs no CI. Marking it **Ready** starts CI. |
| Merge | Adding a branch's commits to `main`. | Done by the Auto-merge workflow once CI is green. |
| Conflict | Two branches changed the same lines, and Git can't choose. | The session merges `main` into its branch and settles it. |
| Label | A tag on a PR. | `hold` stops a merge. |
| Risky path | A file whose change needs a person's step before it merges. | `.github/`, `Cargo.toml`, `release/`, `AGENTS.md`, `CLAUDE.md`, `.claude/` and others. |
| Branch protection / ruleset | Rules on `main`, such as "checks must pass before merging". | The ruleset "Protect main". |
| Required check | A check that must be green before a PR may merge. | `changes`, `verify`, `perf-gates`. |
| `[skip ci]` | Words in a commit message that tell GitHub not to start CI for that push. | Used on a session's in-between pushes. |
| Dependabot | A GitHub bot that proposes library updates. | #70 |
| Revert | A new commit that undoes an earlier one. | The safe way to undo something already in `main`. |
| Rebase | Replaying a branch's commits on top of the newest `main`. | Not used on pushed branches: sessions merge `main` in instead. |
| Issue | A to-do or bug report on GitHub. | Issues and pull requests share one numbering. |
| Fork | Someone's own copy of a whole repository on GitHub. | Not needed when you own the repository; Auto-merge never merges one. |
| Tag / release | A name on one commit, such as `v1.0`; a release adds notes and downloads. | Versions such as `v0.1.0-m2.16`. |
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
| Reusable workflow | A workflow that another workflow calls like a job. Octapse's `real-app` and `platforms` work this way. |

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

Now the branch, with the new `notes.md`, is on GitHub and anyone with access can see it. Octapse's CI does not listen for plain pushes, so this is free. Sessions push early so no work is lost, and put `[skip ci]` in the message of in-between pushes.

### 6. Open a pull request

The session opens a pull request (`gh pr create`) **after its last push**, because every push to an open, ready pull request starts a billed CI run. GitHub then:

1. compares the branch with `main` and shows the difference (the "diff"),
2. checks whether the branch can be merged without conflicts,
3. sends a `pull_request` event to GitHub Actions.

How it is opened decides what happens next:

| Opened as | What CI does | Why |
|---|---|---|
| Ready | CI runs now. | Ordinary changes. |
| Draft | Octapse's CI skips every job (only the Android emulator's one-minute check looks at it). Marking it **Ready** starts CI. | A risky change still missing an answer or a yes. |
| Ready with the `hold` label | CI runs now, but Auto-merge won't merge it until someone removes `hold`. | A risky change that already has every yes. This avoids a second full CI run that a draft → ready cycle would cost. |

From this step on, things cost Actions minutes.

### 7. CI runs

GitHub Actions reads the workflow files, sees that they listen for pull requests, and starts a run. For each job:

1. GitHub starts a fresh virtual machine (a runner). **The billing clock starts.**
2. The job copies the repository onto the runner. For a pull request, GitHub tests a trial merge of the branch into the current `main`, so CI checks what `main` *would* look like after the merge.
3. The steps run one after another. In Octapse's `verify`, every check runs even if an earlier one failed, so one run shows every problem at once.
4. The result and the logs are sent back to GitHub, and the runner is deleted. **The billing clock stops**, and the time is rounded up to the next whole minute.

For `notes.md`, a documents-only change, only the job `changes` runs: about 10 seconds, billed as 1 minute. See [Octapse's CI jobs](#octapses-ci-jobs) for the rest.

### 8. Fix and push again (if red)

If a check is red, the session reads the log, fixes the problem, commits and pushes again. Every push to an open pull request starts a new CI run, and every run costs minutes. A newer push cancels the older run of `changes`, `verify` and `perf-gates`, so you don't pay for both to the end.

### 9. Merge

When CI ends green, the **Auto-merge** workflow wakes up and tries every open pull request into `main`, oldest first. It merges one only if:

- it is not a draft and has no `hold` label,
- it comes from the Octapse repository itself, not from a fork,
- if it touches a risky path, a person marked it ready or removed `hold` after its newest commit's CI started,
- the commit CI tested is still the newest commit of the branch,
- `main` stays green (see [How Auto-merge keeps `main` green](#how-auto-merge-keeps-main-green)).

It merges with a **merge commit** and deletes the branch. The new `notes.md` is now officially part of Octapse.

### 10. After the merge

- A merge made by Auto-merge **does not** start any workflow by itself: that is a GitHub rule for changes made with a workflow's built-in token.
- Instead, Auto-merge decides whether `main`'s new state still needs testing. If it does, it starts **CI on main**. For a documents-only merge, that run is only the job `changes` (1 minute).
- If `main` is red, Auto-merge merges nothing except the fix for it.
- A merge you make by hand on GitHub's page is a normal push to `main`, so it starts a **full** CI on main run.
- The next session that fetches `main` gets the new `notes.md`.

### The whole journey in one picture

```mermaid
sequenceDiagram
    participant S as Claude session
    participant G as GitHub
    participant A as GitHub Actions
    participant M as Auto-merge
    S->>S: clone, branch, edit, add, commit
    S->>G: push branch (free)
    S->>G: open pull request after the last push
    G->>A: pull_request event
    A->>A: CI: changes, then the jobs it calls for (costs minutes)
    A-->>G: checks: green or red
    alt red
        S->>G: push a fix
        G->>A: CI again (costs minutes)
    end
    A->>M: CI ended green
    M->>G: merge commit into main, delete branch
    opt main's new state not yet tested
        M->>A: start CI on main (costs minutes)
    end
```

### Where the file is at each step

| Step | Where the change is | Who can see it | Costs Actions minutes? |
|---|---|---|---|
| Edit | Session's folder only | The session | No |
| Stage and commit | Session's local Git database | The session | No |
| Push | GitHub, on the branch | Anyone with repository access | No |
| Draft pull request | GitHub, on the branch, with a diff | Anyone with repository access | Almost none (one 1-minute check) |
| Ready pull request | GitHub, on the branch, with a diff | Anyone with repository access | Yes, CI runs |
| Each new push to a ready PR | GitHub, on the branch | Anyone with repository access | Yes, CI runs again |
| Merge by Auto-merge | GitHub, on `main` | Everyone, and every future session | A tiny amount for Auto-merge itself, plus CI on main if needed |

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
    InPullRequest --> OnMain: Auto-merge
    OnMain --> [*]
```

## GitHub Actions in more depth

GitHub Actions runs scripts on GitHub's computers. The scripts live in `.github/workflows/` in the repository, written in a format called YAML.

**CI** (continuous integration) is the set of those scripts that checks every pull request: does it build, do the tests pass, is it fast enough.

### What a workflow file looks like

This is a small example to show the shape. It is **not** Octapse's real file, which is much longer; that one is `.github/workflows/ci.yml` in Octapse.

```yaml
name: CI

on:                          # when to run
  pull_request:              # every new or updated pull request

concurrency:                 # if a newer push arrives, cancel the older run
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  changes:                   # job 1: decide what needs checking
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

### What the check marks mean

| Mark | Status | Meaning |
|---|---|---|
| Yellow dot | Queued or in progress | Waiting for a runner, or running. |
| Green tick | Success | The job passed. |
| Red cross | Failure | A step failed. Open the job to read the log. |
| Grey circle or slash | Cancelled or skipped | Stopped early, or not needed. A skipped job does not block a merge. |

**Green** means every job that ran passed. **Red** means one failed. A pull request merges only when it is green and is not a draft.

To see the details: open the pull request → **Checks** tab, or the repository → **Actions** tab. Click a job, then a step, to read its log.

## Octapse's pipeline

### Octapse's workflows

| Workflow (file) | Starts when | What it does |
|---|---|---|
| **CI** (`ci.yml`) | A pull request is opened, updated, reopened or marked ready. Not on plain pushes. | The checks. Drafts run nothing. |
| **Auto-merge** (`auto-merge.yml`) | CI on a pull request ends green; a pull request is marked ready or loses `hold`; CI on main passes. | Merges what is ready, green and not on hold, and starts CI on main when needed. |
| **CI on main** (`main-ci.yml`) | Auto-merge asks for it, or someone pushes to `main` by hand. | Runs `ci.yml` on `main`'s newest commit; when green, wakes Auto-merge for pull requests that waited. |
| **Android emulator** (`android-emulator.yml`) | A pull request touches Android code, or by hand. | Starts the app on an Android emulator, types in a note and checks the saved file. About 15 minutes. |
| **Advisories** (`advisories.yml`) | Every day at 04:23 UTC, or by hand. | Looks for known security problems in the app's libraries; opens an issue if one appears. Also warms the caches. About 8 billed minutes a day. |
| **Release** (`release.yml`) | A version tag, or a push that changes `release/REQUEST`. | Runs every check, then builds Android, Linux and (optionally) Windows packages and publishes a pre-release. |

### Octapse's CI jobs

`changes` runs first and decides which of the others are needed. It "fails closed": if it can't tell what a change touches, everything runs.

| Job | Runs when | What it checks, in plain words | Computer, time limit | Typical billed time |
|---|---|---|---|---|
| `changes` | Every CI run except a draft's | Decides which jobs are needed. Also checks things documents can break: no source file over 350 lines, the word budget of process documents, the measurement record, and the tests of the checks themselves. | Linux, 5 min | 1 min |
| `verify` | Unless only documents (and a few files that no build reads) changed | Formatting, library licences and known security problems, the contract is up to date, the frontend type check and unit tests, the start-up size budget, Rust lints (also for Windows when needed), Rust tests, browser tests in a headless Chromium, timed typing tests. | Linux, 45 min | 11 min |
| `quick` | Instead of `verify`, when the pull request carries proof that `tools/verify.sh` already passed on its newest commit | Formatting and lints of the touched Rust crates. The full `verify` then runs in CI on main. | Linux, 15 min | not yet measured |
| `perf-gates` | When code the speed gates measure changed | Builds a 100,000-note test vault and measures the app's paths against the ceilings in `tools/perf/gates.json`. | Linux, 30 min | 6 min |
| `real-app` | When saving, closing, the shell, the contract or the app's internal messaging changed | Starts the real Linux app in a virtual screen: saving, a failed save, closing the window, pasting and dropping files. | Linux, 40 min | varies |
| `platforms` | When Rust that also builds for Android changed | Lints the code that only Android compiles. | Linux, 30 min | about 4 min |

What a pull-request run costs in practice: **1 minute** for documents only, **13 minutes** for a frontend-only change, **30 minutes** when all four main jobs run. In early December, `verify` was 52% of all minutes, `perf-gates` 13%, `real-app` 12%, and `platforms`, Auto-merge and `changes` 6% each.

```mermaid
flowchart TD
    E["Pull request opened, updated or marked ready"] --> D{"Draft?"}
    D -- "yes" --> X["Nothing runs"]
    D -- "no" --> C["changes: what was touched?"]
    C -- "documents only" --> OK["Done: 1 minute"]
    C -- "code" --> V["verify, or quick with proof"]
    C -- "measured code" --> P["perf-gates"]
    C -- "saving, shell, IPC" --> R["real-app"]
    C -- "Android Rust" --> PL["platforms"]
```

### How Auto-merge keeps `main` green

Auto-merge merges only onto a `main` known to be green, so untested merges never pile up:

- **Holds `main`'s newest commit and passed `verify` and `perf-gates`:** merges at once. `main`'s new state is exactly what CI tested, so no CI on main is needed.
- **Behind `main`:** merges only onto a green `main`, and then starts **CI on main** to test the result. The next merge waits for that result.
- **Batches:** while CI on main has to run anyway, up to 8 ready pull requests that don't touch the same files are merged together, so one CI on main run checks them all. If that run fails, Auto-merge comments on each member of the batch.
- **`main` is red:** only a pull request that fixes it may merge.
- **Anything unexpected** (an error from GitHub, an answer it doesn't understand): it merges nothing and the run ends red. Only a GitHub server error is retried once.
- **Auto-merge runs one at a time**, on the cheapest runner (`ubuntu-slim`, a third of the Linux price): about 13 seconds, billed as 1 minute.

```mermaid
flowchart LR
    CI["CI on a pull request ends green"] --> AM["Auto-merge"]
    AM -->|"tested state = main's new state"| DONE["Merged, no more CI"]
    AM -->|"main moved since the test"| MC["CI on main"]
    MC -->|"green"| AM
    MC -->|"red"| FIX["Only the fix may merge"]
```

### Who must take which step

| Change touches | Who marks it ready or removes `hold` |
|---|---|
| Ordinary code and documents | Nobody: it merges by itself when green. |
| The contract, a dependency, a capability | The session itself, once the owner (or the delegation) has said yes to each risky item. |
| `.github/`, `release/`, `AGENTS.md`, `CLAUDE.md`, `.claude/` | **The owner** (or the planner, outside these paths). |

This is a process rule, not a security wall: sessions act through the owner's account, so GitHub sees their clicks as the owner's too.

## Cost and pricing

GitHub bills Actions by the minute. Octapse's plan (Pro) includes US$18 of usage each month, and the Actions budget pays for use beyond it: **US$80 for December 2026** (it was US$15 until 7 December). When the budget is used up, GitHub refuses new runs, so nothing turns green and nothing merges until the next billing month or until the budget is raised.

### The rules

- **Public repositories:** GitHub's standard runners are free, with no monthly limit. (Octapse is private.)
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
| **Pro (Octapse's)** | about US$4 a month (shown on the upgrade page, no longer on the pricing page) | US$18 | 3,000 | 1 GB | 10 GB per repository |
| Team | US$4 per user per month | US$18 | 3,000 | 2 GB | 10 GB per repository |
| Enterprise | US$21 per user per month | US$300 | 50,000 | 50 GB | 10 GB per repository |

The "Linux minutes" column is the included dollar amount divided by the standard Linux price (US$0.006). Using Windows or macOS runners uses up the same dollars faster.

### Price per minute (standard runners)

| Runner | `runs-on:` label | Price per minute | Compared with Linux | Used by Octapse |
|---|---|---|---|---|
| Linux, 1 core | `ubuntu-slim` | US$0.002 | ⅓× | Auto-merge, small helper jobs |
| Linux, 2 cores | `ubuntu-22.04`, `ubuntu-latest` | US$0.006 | 1× | All checks |
| Linux, 2 cores, Arm | `ubuntu-24.04-arm` | US$0.005 | about 0.8× | No |
| Windows, 2 cores | `windows-latest` | US$0.010 | about 1.7× | Release builds only |
| macOS | `macos-latest` | US$0.062 | about 10× | No |

Bigger, faster runners ("larger runners") cost more, for example US$0.012 a minute for 4-core Linux and US$0.022 for 8-core Linux. They are only available on Team and Enterprise, and they are charged even in public repositories.

### Storage prices

Storage beyond the included amount is billed by how much you keep and for how long.

| What | Price beyond the included amount |
|---|---|
| Artifacts (shared with GitHub Packages) | US$0.25 per GB per month |
| Cache | US$0.07 per GB per month |

Logs do not count towards storage. Deleting an artifact stops future charges, but does not refund the time it was already stored. Octapse's two biggest caches (for `real-app` and `platforms`) are about 434 MB and 280 MB of the free 10 GB.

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

Claude usage is a separate bill from all of these.

### Octapse's costs in numbers

These use Octapse's measured medians (`docs/process/ci.md`).

| What | Billed minutes | Cost |
|---|---|---|
| A documents-only pull-request run | 1 | US$0.006 |
| A frontend-only pull-request run | 13 | US$0.08 |
| A full pull-request run (all four main jobs) | 30 | US$0.18 |
| The Android emulator, when Android code changed | 15 | US$0.09 |
| One Auto-merge run | 1 on `ubuntu-slim` | US$0.002 |
| CI on main after a documents-only merge | 1 | US$0.006 |
| The daily advisory check, per month | about 240 | about US$1.44 |
| A release | about 29 Linux + 7 Windows | about US$0.24 |

**What the money buys.** US$18 included plus the US$80 December budget is US$98, about 16,300 Linux minutes, or about 540 full pull-request runs. In the first five days of December, Octapse used 4,327 minutes (about US$26), already past the included 3,000; on 7 December the budget went from US$15 to US$80.

**A typical code pull request.** Opened ready after the last push (one 30-minute run), one fix pushed (another 30 minutes), merged behind `main` (part of a batch's CI on main): about 60–90 minutes, US$0.36–0.54.

**Rounding.** Five jobs that each take 10 seconds are billed as 5 minutes (5 × US$0.006 = US$0.03), not as 50 seconds.

**A failure and a re-run.** A job fails after 5 minutes; the fixed re-run takes 10 minutes. You pay for 15 minutes.

**Time limits protect the budget.** Without `timeout-minutes:`, a stuck job runs for GitHub's maximum of 6 hours: US$2.16 on Linux, US$22.32 on macOS. Octapse's limits keep the worst case small: a stuck `verify` stops after 45 minutes (US$0.27).

### Free, and what costs Actions minutes

**Free**
- A commit inside a Claude session.
- Pushing a branch, with or without `[skip ci]`: Octapse's CI doesn't run on plain pushes.
- `tools/verify.sh` run inside a session (it uses Claude usage, not GitHub minutes).
- Reading logs, adding labels, writing comments, closing a pull request.
- Opening a draft: almost free (only the Android emulator's one-minute check looks at it).

**Costs Actions minutes**
- Marking a draft **Ready**: this starts CI.
- Opening a pull request that is ready.
- Each push to a ready pull request.
- CI on main after a merge, when Auto-merge needs it (1 minute for documents only).
- A merge made by hand: it starts a **full** CI on main.
- Re-running a job or a whole run.
- The daily advisory check, Auto-merge runs and releases.
- Artifacts and caches beyond the included storage.

### Ways to keep the bill low

Octapse's rule is **"fewer pushes, never fewer checks"**.

- **Open the pull request after the last push.** Pushes before that are free.
- **Use `[skip ci]` on in-between pushes**, but never on the last one (see the trap below).
- **Check before pushing.** Running `tools/verify.sh` in the session catches problems before they cost minutes.
- **A risky change with every yes opens ready with `hold`,** not as a draft that is later marked ready: that would cost a second full CI run.
- **No re-run without a stated cause**, and when the budget runs out: no re-run and no further push; report it to the owner.
- **Skip what isn't needed.** The `changes` job already does this.
- **Cancel outdated runs.** A newer push cancels the older run.
- **Use Linux** unless a job really needs Windows or macOS.
- **Set `timeout-minutes:`** on every job.
- **Cache downloads**, so jobs don't fetch the same libraries every time.

> [!WARNING]
> GitHub reads `[skip ci]` in the newest commit for every pull-request event, **including marking it ready**. A draft whose last commit carries `[skip ci]` (even inside a sentence that only mentions it) runs no CI when marked ready, so it can never merge. The fix is to push a next real commit without it, not an empty commit.

### Watching the budget

- **Usage:** GitHub → your picture → Settings → Billing and licensing → Usage. Actions usage is shown in dollars. Group by SKU to see Linux and Windows apart.
- **Budgets:** Billing and licensing → Budgets and alerts. There must be exactly **one** Actions budget, with "Stop usage when budget limit is reached" ticked. Without that box, GitHub only emails and keeps billing. Never delete the budget: that can remove the limit.
- **Alerts:** emails at 75%, 90% and 100% of the budget, and at 90% and 100% of the included usage.
- **A budget counts only from the day it is created**, so a new or replaced budget starts at zero.

## When something goes wrong

| What you see | What it means | What happens next |
|---|---|---|
| Red cross on a pull request | A job failed. | The session reads the log and pushes a fix. The new run costs minutes again. |
| "Waiting for status to be reported" for a long time | CI did not start, most often because of a merge conflict. | Tell the session that owns it; it merges `main` into the branch. |
| "This branch has conflicts" | `main` changed the same lines since the branch started. | The session merges the newest `main`, settles the conflict and pushes. |
| Marked ready, but no CI ran | The newest commit carries `[skip ci]`. | The session pushes a next real commit without it. |
| Checks stay yellow ("Queued") for a long time | No runner is free yet, or Actions is blocked. | Usually it starts by itself. If it never does, check the budget. |
| Runs don't start, or fail at once with a billing message | The budget is used up. | No re-run, no push. Wait for the next month, or raise the budget. |
| Green, but not merged | It is a draft, has `hold`, touches a risky path still waiting for a person's step, or `main` is red. | Mark it ready or remove `hold` if it's yours to decide; click **Merge pull request** by hand only if none of these applies. |
| Auto-merge commented on your pull request about a failed CI on main | CI on main failed for a batch your pull request was merged in; the comment names the run. | The session finds which member broke it, and the fix for `main` goes first. |
| Everything is slow, or no runs start anywhere | GitHub itself is having problems. | Check [githubstatus.com](https://www.githubstatus.com) and wait. Nothing on your side fixes it. |
| A password or key was committed | It is in the history, even if a later commit deletes the file. | Change the password or key first. See [Keeping things safe](#keeping-things-safe). |
| Emergency: GitHub Actions is down and `main` must change | No required check can pass. | Settings → Rulesets → Protect main → Enforcement status **Disabled** → Save, make the change, then set it back to **Active** → Save, and check the badge says Active. While disabled, `main` is unprotected. |

## Undoing things

Git keeps old commits, so most things can be undone. The rule of thumb: **once something is pushed, fix it with a new commit; don't rewrite history.**

| Situation | Safe way to undo it | Note |
|---|---|---|
| A bad change is already in `main` | A **revert**: a new commit that does the opposite. A merged pull request has a **Revert** button that opens a new pull request. | The history stays complete. The revert goes through CI like any other change. |
| A pull request should not go in | Add `hold` to pause it, or close it without merging. | A closed pull request can be reopened later. |
| A branch was deleted by mistake | On its closed or merged pull request, click **Restore branch**. | Merged work is safe anyway: its commits are in `main`. Auto-merge deletes merged branches on purpose. |
| The last commit is wrong and not pushed yet | The session can change it locally (amend or reset). | Only before pushing. |
| Someone wants to "force push" | Avoid it. | It overwrites GitHub's copy of the branch. On `main`, the ruleset blocks it. |

## How a branch joins `main`

GitHub has three ways to merge. The files in `main` end up the same either way; only the history looks different. **Octapse uses merge commits**: Auto-merge needs "Merge" to stay allowed in the ruleset, and "Require linear history" stays off.

| Method | What happens | History afterwards |
|---|---|---|
| **Merge commit (Octapse)** | All the branch's commits are kept, plus one extra commit that joins the two lines. | Complete, but busier. |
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

Sessions bring a branch up to date by merging `main` into it, never by rebasing a pushed branch, and only right before opening the pull request or when there is a conflict.

## Keeping things safe

- **Never commit passwords, API keys or tokens.** Git keeps every version, so deleting the file in a later commit does not remove it from the history. In a public repository, bots find leaked keys within minutes.
- **If a secret was pushed:** first change or cancel it at the service that issued it. That is the only real fix. Removing it from the history is a second, harder step.
- **Push protection** makes GitHub refuse a push that contains a known kind of secret. It is free for public repositories.
- **Store secrets in GitHub**, under the repository's Settings → Secrets and variables → Actions. Workflows can use them, and logs show `***` instead of the value.
- **`.gitignore`** lists files Git should never track, such as `.env` files with passwords, or build output.
- **Public means everything is public:** the code, the full history, pull requests, comments and Actions logs. A private repository, like Octapse, is visible only to invited people.
- **Turn on two-factor authentication** for your GitHub account. Whoever controls the account controls the repository, and Claude sessions act through it.
- **Workflows run code with access to the repository and its secrets.** That is why `.github/` changes wait for the owner. Octapse's workflows give each job only the permissions it needs, and pin outside actions to an exact version.
- **Auto-merge only ever runs `main`'s own copy of its script**, never a pull request's code, so a pull request can't change the merge rules for itself.
- **Pull requests from forks** (copies made by other people) do not get your secrets, and Auto-merge never merges them.

## Limits and rules that surprise people

| Rule | What it means |
|---|---|
| A job stops after 6 hours | On GitHub's runners, a job that runs longer is stopped and fails. Set `timeout-minutes:` much lower. |
| Only so many jobs at once | Free: 20 jobs at a time (at most 5 on macOS). Pro: 40. Team: 60. Extra jobs wait in the queue, which is not billed. |
| A run can be re-run at most 50 times | After that, push a new commit instead. |
| Logs and artifacts are deleted after 90 days | That is the default. Download anything you need to keep. |
| Unused caches are deleted after 7 days | And the oldest go first when a repository's 10 GB is full. Octapse's daily advisory run keeps its main caches warm. |
| Scheduled workflows stop in quiet public repositories | After 60 days with no activity, GitHub turns off `schedule:` workflows until they are turned back on. |
| GitHub mails a failed scheduled run only to whoever last changed its schedule | That's why Octapse's advisory check opens an issue instead of relying on the email. |
| Scheduled and manual workflows use the files on `main` | `schedule:` and the "Run workflow" button only see workflow files on the default branch. |
| Changes made by a workflow's built-in token don't start new runs | If a workflow pushes, merges or opens a pull request with `GITHUB_TOKEN`, other workflows are not triggered. This prevents endless loops. Octapse works around it: Auto-merge and CI on main start each other on purpose. |
| `[skip ci]` also blocks "Ready" | See the warning under [Ways to keep the bill low](#ways-to-keep-the-bill-low). |
| A required check must have run in the last 7 days | Otherwise GitHub won't offer it when you add it to a ruleset. |
| "Require branches to be up to date" must stay off in Octapse | If ticked, a pull request behind `main` would need a fresh CI run before merging, and Auto-merge doesn't do that, so it would stay open. |
| A pull request that edits a workflow runs the edited version | So a broken workflow change shows up as a red pull request, not as a broken `main`. |
| Draft pull requests need a paid plan for private repositories | On the Free plan, drafts are available only in public repositories. Octapse has them through Pro. |

## Checking things yourself

**On the GitHub website**

| To see | Go to |
|---|---|
| Open pull requests and their checks | Repository → Pull requests |
| Every CI run, newest first | Repository → Actions |
| Only one workflow's runs (e.g. Auto-merge) | Repository → Actions → pick it in the left list |
| Why a job failed | Open the run → click the red job → open the red step |
| What Auto-merge did and why | Actions → Auto-merge → a run → its summary |
| What a pull request changes | Pull request → Files changed |
| The history of one file | Open the file → History |
| Who last changed each line | Open the file → Blame |
| This month's spending | Settings → Billing and licensing → Usage |
| The protection of `main` | Repository → Settings → Rulesets → Protect main (badge must say **Active**) |
| Run CI on `main` by hand | Actions → CI on main → Run workflow (leave `since` empty) |

**From a terminal**, with Git and GitHub's `gh` tool:

```sh
git status                      # what has changed and isn't committed yet
git log --oneline -n 10         # the last 10 commits
gh pr list                      # open pull requests
gh pr view 141                  # one pull request
gh pr checks 141                # its checks: pass, fail or pending
gh run list --limit 10          # the last 10 runs of any workflow
gh run list --workflow auto-merge.yml --limit 5   # only Auto-merge
gh run view <run-id> --log-failed   # only the log lines of the failed steps
gh run cancel <run-id>          # stop a run (you pay only for the time used)
```

## Common questions

**Does deleting a branch delete the work?** Not if it was merged: the commits are in `main`. An unmerged branch can be restored from its closed pull request.

**Is the code safe if GitHub goes down?** Mostly. Every clone holds the full history, so any computer with a clone has a complete copy. A session's copy may not outlive the session, so keeping one clone on your own computer is a free backup.

**Does CI run on my computer?** No. It runs on GitHub's machines. Your computer can be switched off.

**Can I stop a run that is wasting money?** Yes. Open the run and click **Cancel workflow**. You pay only for the minutes already used.

**Why did CI pass on the pull request but fail on `main`?** Usually another pull request was merged in between, so `main` changed after the pull request was tested. That's exactly what CI on main is there to catch.

**Why doesn't every merge start CI on main?** If the pull request was tested on `main`'s newest state, the merged result is exactly what CI already checked. Running it again would cost minutes and prove nothing new.

**Should I merge pull requests by hand?** Normally no. Auto-merge does it. A hand merge also starts a full CI on main run. Do it only when a pull request is green and none of the reasons in [When something goes wrong](#when-something-goes-wrong) explain why it waits.

**Do comments, reviews and labels cost anything?** No, unless a workflow is set up to run when they happen. In Octapse, removing `hold` wakes Auto-merge (about US$0.002).

**Are Claude costs and GitHub costs the same bill?** No. Claude sessions use your Claude usage. GitHub charges separately for its plan and for Actions minutes beyond the included amount.

**What is the difference between a tag and a release?** A tag is a name stuck on one commit, such as `v0.1.0-m2.16`. A release is a tag plus notes and downloadable files, shown on GitHub's Releases page. Octapse publishes test builds as pre-releases.

## What you need to do

- Mark a draft **Ready**, or remove `hold`, when a session says "click now". Changes to `.github/`, `release/`, `AGENTS.md`, `CLAUDE.md` or `.claude/` always wait for your own click.
- Add the label `hold` to any pull request you want to stop from merging.
- Answer the questions in the decision list at the end of a manager's reply.
- Once a week, look at GitHub → Settings → Billing and licensing → Usage to see how much of the budget is left.
- Before 1 January, decide January's Actions budget: US$80 was decided for December only.
- Keep "Stop usage when budget limit is reached" ticked, and keep the ruleset "Protect main" **Active**.

Everything else (branches, commits, pushes, pull requests, merges) is done for you by the sessions and Auto-merge.

## Sources

Checked on 17 December 2026.

**GitHub**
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

**Octapse** (private repository)
- [`.github/workflows/`](https://github.com/danielkarasani/octapse/tree/main/.github/workflows): `ci.yml`, `auto-merge.yml`, `main-ci.yml`, `android-emulator.yml`, `advisories.yml`, `release.yml`, `real-app.yml`, `platforms.yml`. Their header comments explain every rule.
- [`docs/process/ci.md`](https://github.com/danielkarasani/octapse/blob/main/docs/process/ci.md): measured run times and costs.
- [`docs/process/pull-requests.md`](https://github.com/danielkarasani/octapse/blob/main/docs/process/pull-requests.md): pushes, drafts, risky paths, the budget rule.
- [`docs/GITHUB_PRO_SETUP.md`](https://github.com/danielkarasani/octapse/blob/main/docs/GITHUB_PRO_SETUP.md): the plan, the budget and the ruleset, click by click.
