# Example project: Octapse

How the concepts in [Git, GitHub and CI, for a beginner](git-github-ci-for-a-beginner.md) work in one real project: `danielkarasani/octapse`, where Claude sessions write changes and a workflow merges them into `main`.

This file lives in its own repository (`github-notes`), apart from Octapse, so no Octapse workflow, pipeline or Claude session reads it.

> Checked on 17 December 2026 against Octapse's workflow files (`.github/workflows/`) and process documents (`docs/process/ci.md`, `docs/process/pull-requests.md`, `docs/GITHUB_PRO_SETUP.md`).

## Contents

1. [Octapse at a glance](#octapse-at-a-glance)
2. [How a session's change reaches `main`](#how-a-sessions-change-reaches-main)
3. [Octapse's workflows](#octapses-workflows)
4. [Octapse's CI jobs](#octapses-ci-jobs)
5. [How Auto-merge keeps `main` green](#how-auto-merge-keeps-main-green)
6. [Who must click what](#who-must-click-what)
7. [Octapse's costs in numbers](#octapses-costs-in-numbers)
8. [Octapse-specific problems and how to check them](#octapse-specific-problems-and-how-to-check-them)
9. [What you need to do](#what-you-need-to-do)
10. [Sources](#sources)

## Octapse at a glance

| Fact | Value |
|---|---|
| Repository | `danielkarasani/octapse`, **private** (so Actions minutes are billed) |
| GitHub plan | **Pro**, about US$4 a month, with US$18 of Actions usage included each month (about 3,000 Linux minutes) and 1 GB artifact storage |
| Actions budget | **US$80 for December 2026** (owner's decision O-239, 7 December; before that US$15), with "Stop usage when budget limit is reached" turned on |
| Protection of `main` | Ruleset "Protect main": changes only through pull requests, required checks `changes`, `verify` and `perf-gates`, no force push, no deletion, nobody may bypass it |
| Who merges | The repository's own **Auto-merge** workflow, with a merge commit; GitHub's built-in auto-merge is off |
| Computers used by CI | Linux only for everyday work (`ubuntu-22.04`, `ubuntu-latest`, `ubuntu-slim`); Windows only when building a release; no macOS |
| Recent use | 1–5 December 2026: 4,327 billed minutes, about US$26 |

## How a session's change reaches `main`

1. **Clone and branch.** Every Claude session clones a fresh copy, fetches `main` and starts one short-lived branch per slice (`feat/…`, `fix/…` or `docs/…`). Nobody pushes directly to `main`.
2. **Edit, check locally and commit.** The session edits files and runs `tools/verify.sh` inside the session (this uses Claude usage, not GitHub Actions minutes).
3. **Push early, with `[skip ci]` in between.** Plain branch pushes don't start `ci.yml`, so pushing is free. Interim pushes carry `[skip ci]` in their commit message; the final push never does (see the warning below).
4. **Open a pull request after the last push.** Because every push to an open, ready pull request starts a billed CI run, sessions wait until the last push before opening it:
   - **Ready:** ordinary changes. CI runs at once.
   - **Draft:** risky changes still missing an answer or a yes. `ci.yml` skips drafts (only the Android emulator's 1-minute check looks at them). Marking it **Ready** later starts CI.
   - **Ready with the `hold` label:** risky changes that already have every yes. CI runs once right away, and Auto-merge waits until someone removes `hold` (avoiding the second CI run a draft → ready cycle would cost).
5. **CI runs.** `changes` decides which other jobs are needed.
6. **Auto-merge merges into `main`.** Once green (and not a draft or on `hold`), Auto-merge adds a merge commit to `main` and deletes the branch.
7. **CI on `main`, only when needed.** Because Auto-merge uses GitHub's workflow token, its merge does not trigger workflows by itself. If `main`'s new state was not already tested by the pull request, Auto-merge starts **CI on main**.

```mermaid
sequenceDiagram
    participant S as Claude session
    participant G as GitHub
    participant A as GitHub Actions
    participant M as Auto-merge
    S->>S: clone, branch, edit, tools/verify.sh, commit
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

## Octapse's workflows

| Workflow (file) | Starts when | What it does |
|---|---|---|
| **CI** (`ci.yml`) | A pull request is opened, updated, reopened or marked ready. Not on plain pushes. | The main checks. Drafts run nothing. |
| **Auto-merge** (`auto-merge.yml`) | CI on a pull request ends green; a pull request is marked ready or loses `hold`; CI on main passes. | Merges what is ready, green and not on hold, and starts CI on main when needed. |
| **CI on main** (`main-ci.yml`) | Auto-merge asks for it, or someone pushes/merges to `main` by hand. | Runs `ci.yml` on `main`'s newest commit; when green, wakes Auto-merge for pull requests that waited. |
| **Android emulator** (`android-emulator.yml`) | A pull request touches Android code, or by hand. | Starts the app on an Android emulator, types in a note and checks the saved file. About 15 minutes. |
| **Advisories** (`advisories.yml`) | Every day at 04:23 UTC, or by hand. | Looks for known security problems in the app's libraries; opens an issue if one appears. Also warms the caches for `real-app` and `platforms`. About 8 billed minutes a day. |
| **Release** (`release.yml`) | A version tag, or a push on any branch that changes `release/REQUEST`. | Runs every check, then builds Android, Linux and (unless `without: windows` is set) Windows packages and publishes a pre-release. |

## Octapse's CI jobs

`changes` runs first and decides which of the others are needed. It "fails closed": if it can't tell what a change touches, everything runs.

| Job | Runs when | What it checks, in plain words | Computer, time limit | Typical billed time |
|---|---|---|---|---|
| `changes` | Every CI run except a draft's | Decides which jobs are needed. Also checks things documents can break: no source file over 350 lines, the word budget of process documents, the measurement record, and the tests of the checks themselves. | Linux (`ubuntu-22.04`), 5 min | 1 min |
| `verify` | Unless only documents (and a few files that no build reads) changed | Formatting, library licences and known security problems, the contract is up to date, the frontend type check and unit tests, the start-up size budget, Rust lints (also for Windows when needed), Rust tests, browser tests in a headless Chromium, timed typing tests. | Linux (`ubuntu-22.04`), 45 min | 11 min |
| `quick` | Instead of `verify`, when the pull request carries proof that `tools/verify.sh` already passed on its newest commit | Formatting and lints of the touched Rust crates. The full `verify` then runs in CI on main. | Linux (`ubuntu-22.04`), 15 min | not yet measured |
| `perf-gates` | When code the speed gates measure changed | Builds a 100,000-note test vault and measures the app's paths against the ceilings in `tools/perf/gates.json`. | Linux (`ubuntu-22.04`), 30 min | 6 min |
| `real-app` | When saving, closing, the shell, the contract or the app's internal messaging changed | Starts the real Linux app in a virtual screen: saving, a failed save, closing the window, pasting and dropping files. | Linux (`ubuntu-22.04`), 40 min | varies |
| `platforms` | When Rust that also builds for Android changed | Lints the code that only Android compiles. | Linux (`ubuntu-22.04`), 30 min | about 4 min |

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

## How Auto-merge keeps `main` green

Auto-merge merges only onto a `main` known to be green, so untested merges never pile up:

- **Holds `main`'s newest commit and passed `verify` and `perf-gates`:** merges at once. `main`'s new state is exactly what CI tested, so no CI on main is needed.
- **Behind `main`:** merges only onto a green `main`, and then starts **CI on main** to test the result. The next merge waits for that result.
- **Batches:** while CI on main has to run anyway, up to 8 ready pull requests that don't touch the same files are merged together, so one CI on main run checks them all. If that run fails, Auto-merge comments on each member of the batch.
- **`main` is red:** only a pull request that fixes it may merge.
- **Safety:** Auto-merge only ever checks out and runs `main`'s own copy of its merge script, never a pull request's code, and it never merges pull requests from forks.
- **Anything unexpected** (an error from GitHub, an answer it doesn't understand): it merges nothing and the run ends red. Only a GitHub server error (5xx) is retried once.
- **Auto-merge runs one at a time**, on the cheapest runner (`ubuntu-slim`, a third of the Linux price): about 13 seconds, billed as 1 minute.

```mermaid
flowchart LR
    CI["CI on a pull request ends green"] --> AM["Auto-merge"]
    AM -->|"tested state = main's new state"| DONE["Merged, no more CI"]
    AM -->|"main moved since the test"| MC["CI on main"]
    MC -->|"green"| AM
    MC -->|"red"| FIX["Only the fix may merge"]
```

## Who must click what

| Change touches | Who marks it ready or removes `hold` |
|---|---|
| Ordinary code and documents | Nobody: it merges by itself when green. |
| Risky paths such as the contract, a dependency (`Cargo.toml`, `package.json`, lock files), Tauri config or capabilities, `tools/check-*` | The session itself, once the owner (or the delegation) has said yes to each risky item. |
| `.github/`, `release/`, `AGENTS.md`, `CLAUDE.md`, `.claude/` | **The owner** (or the planner, outside these paths). |

This is a process rule, not a security wall: sessions act through the owner's account, so GitHub sees their clicks as the owner's too.

## Octapse's costs in numbers

These use Octapse's measured medians (`docs/process/ci.md`).

| What | Billed minutes | Cost |
|---|---|---|
| A documents-only pull-request run | 1 Linux min | US$0.006 |
| A frontend-only pull-request run | 13 Linux min | US$0.08 |
| A full pull-request run (all four main jobs) | 30 Linux min | US$0.18 |
| The Android emulator, when Android code changed | 15 Linux min | US$0.09 |
| One Auto-merge run | 1 `ubuntu-slim` min | US$0.002 |
| CI on main after a documents-only merge | 1 Linux min | US$0.006 |
| The daily advisory and cache-warming run, per month | about 240 Linux min | about US$1.44 |
| A release | about 29 Linux + 7 Windows min | about US$0.24 |

- **What the money buys.** US$18 included with Pro plus the US$80 December budget is US$98, about 16,300 Linux minutes, or about 540 full pull-request runs. In the first five days of December, Octapse used 4,327 minutes (about US$26), already past the included 3,000; on 7 December the budget went from US$15 to US$80.
- **Breakdown in early December:** `verify` used 52% of all minutes, `perf-gates` 13%, `real-app` 12%, and `platforms`, Auto-merge and `changes` 6% each.
- **A typical code pull request.** Opened ready after the last push (one 30-minute run), one fix pushed (another 30 minutes), merged behind `main` (part of a batch's CI on main): about 60–90 minutes, US$0.36–0.54.
- **Time limits protect the budget.** A stuck `verify` stops after 45 minutes (US$0.27) instead of GitHub's 6-hour default (US$2.16).
- **Caches:** Octapse's two biggest caches (`real-app` and `platforms`) are about 434 MB and 280 MB, kept warm by the daily `advisories.yml` run and well within the free 10 GB per repository.
- **Octapse's rule:** **"fewer pushes, never fewer checks."** No re-runs without a stated cause, and if the budget runs out, stop pushing and report it rather than re-running.

> [!WARNING]
> **The `[skip ci]` draft trap:** GitHub reads `[skip ci]` in the newest commit for every pull-request event, including marking a draft ready. A draft whose last commit carries `[skip ci]` (even inside a sentence that only mentions it) runs no CI when marked ready, so it can never merge. The fix is to push a next real commit without it, never an empty commit.

## Octapse-specific problems and how to check them

| What you see | What it means | What happens next |
|---|---|---|
| "Waiting for status to be reported" for a long time | CI did not start, most often because of a merge conflict. | Tell the session that owns it; it merges `main` into the branch. |
| Marked ready, but no CI ran | The newest commit carries `[skip ci]`. | The session pushes a next real commit without it. |
| Green, but not merged | It is a draft, has `hold`, touches a risky path waiting for a person's step, or `main` is red. | Mark it ready or remove `hold` if it's yours to decide; click **Merge pull request** by hand only if none of these applies. |
| Auto-merge commented on your pull request about a failed CI on main | CI on main failed for a batch your pull request was merged in; the comment names the run. | The session finds which member broke it, and the fix for `main` goes first. |
| Runs don't start, or fail at once with a billing message | The budget is used up. | No re-run, no push. Wait for the next month, or raise the budget. |
| Emergency: GitHub Actions is down and `main` must change | No required check can pass. | Settings → Rulesets → Protect main → Enforcement status **Disabled** → Save, make the change, then set it back to **Active** → Save, and check the badge says Active. While disabled, `main` is unprotected. |

**Quick places to look for Octapse:**
- **What Auto-merge did and why:** Actions → Auto-merge → pick a run → read its summary.
- **Run CI on `main` by hand:** Actions → CI on main → Run workflow (leave `since` empty for a full run).
- **From a terminal:** `gh run list -R danielkarasani/octapse --workflow auto-merge.yml --limit 5`

## What you need to do

- Mark a draft **Ready**, or remove `hold`, when a session says "click now". Changes to `.github/`, `release/`, `AGENTS.md`, `CLAUDE.md` or `.claude/` always wait for your own click.
- Add the label `hold` to any pull request you want to stop from merging.
- Answer the questions in the decision list at the end of a manager's reply.
- Once a week, look at GitHub → Settings → Billing and licensing → Usage to see how much of the budget is left (group by SKU to separate Linux and Windows).
- Before 1 January, decide January's Actions budget: US$80 was decided for December only.
- Keep **exactly one** Actions budget with "Stop usage when budget limit is reached" ticked (never delete it), and keep the ruleset "Protect main" **Active** (and GitHub's built-in "Allow auto-merge" off).

Everything else (branches, commits, pushes, pull requests, merges) is done for you by the sessions and Auto-merge.

## Sources

Checked on 17 December 2026 in `danielkarasani/octapse` (private repository):

- [`.github/workflows/`](https://github.com/danielkarasani/octapse/tree/main/.github/workflows): `ci.yml`, `auto-merge.yml`, `main-ci.yml`, `android-emulator.yml`, `advisories.yml`, `release.yml`, `real-app.yml`, `platforms.yml`. Their header comments explain every rule.
- [`docs/process/ci.md`](https://github.com/danielkarasani/octapse/blob/main/docs/process/ci.md): measured run times and costs.
- [`docs/process/pull-requests.md`](https://github.com/danielkarasani/octapse/blob/main/docs/process/pull-requests.md): pushes, drafts, risky paths, the budget rule.
- [`docs/GITHUB_PRO_SETUP.md`](https://github.com/danielkarasani/octapse/blob/main/docs/GITHUB_PRO_SETUP.md): the plan, the budget and the ruleset, click by click.
