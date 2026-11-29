# intent: 0015 checks on pull requests

**Author:** the repository owner
**Status:** Draft
**Date:** 2026-11
**Scope:** A GitHub Actions workflow that runs the repository's deterministic checks on every pull request: `npm run check` in one job, the browser test in another. Plus whatever the first run on a clean Linux machine shows needs fixing. No product change, no model, no new measurement.

---

## In plain words

Today nothing runs when a pull request is opened. GitHub has no workflows for this repository, `main` has no branch protection, and the latest merged PR (0014's) shows "no checks reported". The only gate is a habit: `npm run check && git commit ...`, run by hand on the owner's Mac.

That habit has slipped before. "Letting a failed check through to a commit" is in `CLAUDE.md`'s list of mistakes made twice. And some promises the repository makes have never been tested anywhere but that one machine. The main one: "Nothing under `tests/` reads a gitignored file, so `npm test` passes from a fresh clone."

This slice adds a workflow that, on every pull request, checks out the branch on a fresh Ubuntu machine and runs two jobs:
1. `npm run check`: typecheck, lint, the unit tests and the boundary test.
2. `npm run test:e2e`: the browser test, against the page in scripted mode (`--fake`).

Evals, `npm run screenshots` and anything that needs a model or a key stay off GitHub.

**What would make it not worth doing.** A workflow that's red for reasons that have nothing to do with the change: a flaky browser test, a slow or broken Playwright install, a check that only fails on Linux and gets ignored. A check people learn to ignore is worse than none. So if the browser job can't be made reliable, it comes out, and the slice ships the first job alone.

## Problem

**The checks run only where the owner runs them.**
- `npm run check` exits 0 on a Mac with `local/`, `.env` (if any), `node_modules/` and `e2e/.out/` present. Nothing shows it passes without them.
- The boundary test holds the repository's three main lines: no model call outside `src/models/`, no network call outside the named exceptions, and the browser test's server held to `--fake`. It runs only when someone runs it.
- The browser test (`npm run test:e2e`, 10 cases since 0011) is "never part of `npm test`" (`CLAUDE.md`), so it runs even less often. It's the only test of the page and the server together.

**The repository is public now** (checked 2026-11 with `gh repo view`; slice 0013 found it private and left visibility to the owner). Anyone can open a pull request from a fork, and a visitor can see whether a project's checks run. Actions minutes are free for public repositories.

**Carried in:**
- **The product intent rules out "cloud deployment" and "production deployment"** (`work/0000-product/intent.md`, §"Deliberately not touched" and §"Out of scope"), and `CLAUDE.md`'s constraints say "No cloud deployment surface. No hosting config, no infrastructure code." A workflow that only runs tests on a throwaway machine deploys nothing, hosts nothing and serves nobody. This intent reads it as outside that rule, and says so here so the reading can be argued with.
- **`tests/` and `evals/` are kept apart** (`CLAUDE.md`, Conventions): `tests/` is "deterministic, fast, and runs on every commit"; `evals/` "runs on a schedule and before release". This slice puts the first in CI and leaves the second off it.
- **The browser test is already built to run anywhere:** `playwright.config.ts` starts `npm run app -- --fake` on port 5035 with its own emptied settings folder under `e2e/.out/`, one worker, no retries ("a flaky browser test is a bug to fix, not to retry"), and no screenshot comparisons, so Linux font rendering can't fail it. `tests/boundary.test.ts` holds its server command to `--fake`.
- **The screenshots are a different case.** `npm run screenshots` writes the README's images and the demo loop (0014). On Linux they'd render differently and wouldn't match the committed ones. They stay a local command.
- **Node.** `engines.node` is `>=24`; the owner's machine runs Node 26.
- **Slice 0012 is open** on `0012-breast-cancer`, its candidate mapping paused. This slice is built in its own worktree off `main` and touches none of that work.

## Proposed outcome

At the end of this slice:

1. **A workflow file** under `.github/workflows/` that runs on every pull request to `main`, with two jobs:
   - **check:** Ubuntu, Node 24, `npm ci`, `npm run check`.
   - **browser:** Ubuntu, Node 24, `npm ci`, Chromium installed through Playwright, `npm run test:e2e`, with Playwright's report and traces kept as an artifact when it fails.
2. **No secrets and least permission:** the workflow reads the repository and nothing else. No key, no `.env`, no `--spend`, no model, no network beyond what `npm ci` and the browser install already fetch.
3. **Both jobs green on the slice's own PR,** with whatever the first Linux run turned up fixed in the code, not by loosening a test: macOS-only paths or commands, a test that reads a file it shouldn't, timing assumptions.
4. **The boundary test unchanged in what it allows.** If the workflow needs holding to something (no secrets, `--fake` only), a test says so, the way the screenshot config is held.
5. **`CLAUDE.md`** says what runs on a PR and what doesn't, and the README gets one line (or a badge, OQ 5). The roadmap gains this slice's row.

## Affected users and systems

- **The owner:** a PR shows red or green without anything run by hand, and a failure says which job.
- **Claude, working here:** the "failed check let through to a commit" mistake is caught at the PR even when it slips past the local gate.
- **A visitor or contributor:** sees the checks run, and a fork's PR is checked the same way.
- **Files:** a new `.github/workflows/` file; possibly `tests/boundary.test.ts` (a block for the workflow); whatever the first Linux run shows needs fixing, under `tests/`, `e2e/` or `scripts/`; `CLAUDE.md`; `README.md`; `work/ROADMAP.md`.
- **Not touched:** `src/` (unless a Linux failure is in product code, which goes to the owner first), `evals/`, `data/`, every committed result, the 0012 branch.

## Constraints

- **Test-only.** The workflow builds and tests. It deploys nothing, publishes nothing, hosts nothing and comments on nothing.
- **No secrets.** None are created in the repository's settings, and the workflow reads none. Fork PRs get the same run.
- **No model, no spend.** Nothing in CI reaches oMLX or a frontier host. The browser test runs on `--fake` only, as the boundary test already holds.
- **Fix the code, not the test.** A test that fails on Linux is fixed so it passes for the right reason, or the failure is recorded and taken to the owner. It isn't skipped on CI or loosened.
- **No PHI, no real data.** Nothing new enters the repository but a workflow file and fixes.
- **Dependencies stay small.** No new npm dependency. GitHub's own actions (`actions/checkout`, `actions/setup-node`, `actions/upload-artifact`) are pinned in the workflow; which actions and how they're pinned is a plan-level decision.
- **No branch protection in this slice** (OQ 4). Settings on GitHub are the owner's to change.
- **Months, not days.** No tool attribution in commits or the PR.

## Open questions

1. **Which Node, and one version or two?**
   - `engines` says `>=24`, the owner runs 26. Testing 24 checks the floor the repository promises; testing 26 checks what's actually used.
   - **Leaning:** Node 24 only, the floor. A matrix doubles the runs for little: the owner's 26 is already tested on every local commit.
2. **When does it run?**
   - Options: pull requests only; also every push to `main`; also a push to any branch.
   - **Leaning:** pull requests to `main`, and pushes to `main` (so a direct push or a merge result is checked too). Not every branch push: slices push often mid-work and a PR is where the answer matters.
3. **Is the browser job in from the start?**
   - It costs a Chromium install and a `vite build` (a few minutes) and has never run on Linux. A flaky first week would teach everyone to ignore the red.
   - **Leaning:** yes, as its own job, so its result never hides the main check's. If it can't be made to pass reliably within the slice, it's taken out and recorded as a follow-up, rather than retried or marked "allowed to fail".
4. **Required status checks on `main`?**
   - With one author who merges their own PRs, a required check mostly blocks the owner. It would also block Claude's sessions from merging red work, but Claude is already told never to merge.
   - **Leaning:** not in this slice. Report the result on the PR; turning on protection later is a setting the owner can flip, not code.
5. **A badge in the README?**
   - A "checks passing" badge tells a visitor the tests run. It's also a moving claim at the top of a README that reports no findings by design.
   - **Leaning:** no badge. One line under "How to run it" saying the PR checks run `npm run check` and the browser test, and that evals don't.
6. **Does a test hold the workflow?**
   - The boundary test already holds the Playwright configs to `--fake`. A workflow could quietly grow a step that reads a secret or runs an eval.
   - **Leaning:** yes, a small block in `tests/boundary.test.ts`: the workflow names no `secrets.`, no `--spend`, no `--model`, and runs only `npm ci`, `npm run check`, the browser install and `npm run test:e2e`. Read as text, no YAML parser (no new dependency).
7. **What does the gate look at?**
   - The first green run on GitHub is the evidence; it costs nothing to rerun, so a gate before it guards little. What's worth the owner's eye is any fix to code outside `tests/` and `e2e/` that the Linux run forced, since product behaviour shouldn't change in a CI slice.
   - **Leaning:** no gate before the first run. One gate only if a Linux failure needs a change under `src/` or a test's meaning changes; otherwise straight to the PR.
