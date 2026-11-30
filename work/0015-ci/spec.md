# spec: 0015 checks on pull requests

**Status:** Draft
**Date:** 2026-11
**Intent:** [intent.md](intent.md), committed as `0015 intent`.

One GitHub Actions workflow, `.github/workflows/checks.yml`, runs on every pull request to `main` and every push to `main`. It has two jobs on Ubuntu with Node 24: **check** runs `npm ci` then `npm run check`, and **browser** runs `npm ci`, installs Chromium through Playwright, then runs `npm run test:e2e`, keeping Playwright's report when it fails. The workflow reads the repository and nothing else: no secrets, no model, no `--spend`. A new block in `tests/boundary.test.ts` holds it to that. Whatever the first run on Linux shows is broken gets fixed in the code, not by loosening a test. Evals and `npm run screenshots` stay local.

---

## 1. What exists at the end

- **`.github/workflows/checks.yml`:** the workflow (§2).
- **`tests/boundary.test.ts`:** one `describe` block holding the workflow to what it may run (§4).
- **Fixes the first Linux run calls for,** if any, each as its own commit and listed in the plan's records (§5).
- **`CLAUDE.md`:** what runs on a PR, under "Verifying your work", and a line under the boundary list, "Since slice 0015" (§6).
- **`README.md`:** one sentence under "Run it" (OQ 5).
- **`work/ROADMAP.md`:** a 0015 row.

Not changed: `src/` (unless §5 says otherwise, through the gate), `evals/`, `data/`, both Playwright configs, `package.json`'s scripts and dependencies, every committed result. No setting on GitHub is changed.

## 2. The workflow

```yaml
name: checks

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: checks-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@<sha>       # vN.N.N
      - uses: actions/setup-node@<sha>     # vN.N.N
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run check

  browser:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@<sha>       # vN.N.N
      - uses: actions/setup-node@<sha>     # vN.N.N
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run test:e2e
      - if: failure()
        uses: actions/upload-artifact@<sha>  # vN.N.N
        with:
          name: playwright-report
          path: e2e/.out/
          retention-days: 7
```

What each choice is for:

- **Triggers (OQ 2).** Pull requests to `main`, and pushes to `main` so a merge result and any direct push are checked too. Not every branch push: a slice pushes often mid-work, and the PR is where the answer is read. No `pull_request_target`, which would run a fork's code with the base repository's rights; plain `pull_request` gives a fork's PR a read-only token and no secrets, which is what's wanted (§3).
- **`permissions: contents: read`.** The token can read the repository and nothing else: it can't comment, push, label or touch releases.
- **`concurrency`.** A new push to a PR cancels that PR's run still in progress, so only the latest commit's result shows.
- **`ubuntu-24.04`, not `ubuntu-latest`.** A runner image that changes under the workflow is a failure that has nothing to do with the change. The plan moves it on deliberately.
- **Node 24 (OQ 1).** The floor `engines.node` promises. The owner's machine runs 26 and tests that on every local commit; a matrix doubles the runs for little. If the floor moves, the workflow moves with it.
- **`npm ci`,** from the committed lockfile, as a fresh clone would. `cache: npm` caches npm's download folder, not `node_modules/`.
- **The browser job (OQ 3).** Its own job, so a slow or broken browser install never hides the main check's result. `--with-deps` installs the system libraries Chromium needs on Ubuntu. `npm run test:e2e` runs unchanged: the config builds the page and starts `npm run app -- --fake` on port 5035 itself. Playwright browsers aren't cached in this slice; the install takes about a minute, and a cache keyed on the Playwright version is a plan-level optimisation if it proves slow.
- **The failure artifact.** `e2e/.out/` holds the HTML report and the traces kept on failure (`trace: "retain-on-failure"`). Only failed runs upload it, kept seven days. It holds made-up patients' answers on a scripted page, nothing else.
- **Timeouts.** A hung job stops at 10 or 15 minutes rather than GitHub's six hours.
- **Actions pinned by full commit SHA,** with the version as a comment (Concern 2). A tag like `v4` can be moved to different code by whoever controls it; a SHA can't. The plan looks up the current release of each of the three actions, all GitHub's own (`actions/checkout`, `actions/setup-node`, `actions/upload-artifact`). No third-party action.

**What a run costs.** Nothing: Actions minutes are free for public repositories. Expected time, check about a minute and browser about three to four, both after `npm ci`.

## 3. What it never does

- **No secrets.** The workflow names no `secrets.` and none are created in the repository's settings. There is no key for it to read, so a fork's PR, a compromised dependency or a mistaken step has nothing to leak.
- **No model, no spend.** `npm run check` reaches no model (the boundary test already holds `src/` and `tests/`), and the browser test's server is held to `--fake`. Nothing in CI reaches oMLX or a frontier host.
- **No eval, no screenshots, no registry fetch.** None of `evals/`, `npm run screenshots`, `npm run demo`, `snapshot:fetch`, `fetch:trials` or `geo:fetch` runs.
- **No write.** No commit, comment, label, release, deployment or published package. The token can't.
- **No `continue-on-error`,** no retries, no step skipped on CI. A red job means something is wrong.

## 4. The test that holds it (OQ 6)

A block in `tests/boundary.test.ts`, "the PR checks run only the deterministic checks", reads `.github/workflows/checks.yml` as text, comments stripped, with no YAML parser (no new dependency):

- every `run:` line is one of exactly four commands: `npm ci`, `npm run check`, `npx playwright install --with-deps chromium`, `npm run test:e2e`;
- the file names no `secrets.`, no `pull_request_target`, no `continue-on-error`, and no `--spend`, `--model` or `.env`;
- `permissions:` is `contents: read` and nothing more;
- every `uses:` is one of the three `actions/` actions, pinned to a 40-character SHA.

A "would catch" case beside it, in the style of the existing blocks: a workflow with `run: npm run check:eval`, one with `secrets.ANTHROPIC_API_KEY`, and one with `uses: actions/checkout@v4` each fail.

The test reads a committed file, so it runs on every commit, on the owner's machine and in CI alike. Widening what CI runs becomes a visible change to this test, as widening a network exception is.

## 5. The first Linux run

The checks have only ever passed on macOS. The first run may fail for reasons that are real but not yet known. What's expected, and how each is handled:

- **A test that reads a gitignored file** (`local/`, `.env`, `e2e/.out/`, a cached parse): breaks `CLAUDE.md`'s "nothing under `tests/` reads a gitignored file". Fixed so the test uses a committed fixture or a temp folder.
- **macOS-only assumptions:** a case-insensitive filename, `/private/tmp`, a BSD command in a script a test calls, a locale's sort order or number format. Fixed in the test or the code it exercises, so it's right on both.
- **Timing:** a test with a tight timeout on a slower runner. Raised only with a reason recorded; not wrapped in a retry.
- **The browser test:** the server not up within Playwright's 120 s, a missing system library, a font difference that moves a click target. Fixed in the config or the test, or, if it can't be made reliable within the slice, the browser job comes out and a follow-up is recorded (OQ 3). Never "allowed to fail".

Each fix is its own commit, `0015 step N: <what Linux showed>`, and the plan's records list them. A fix under `src/`, or one that changes what a test asserts rather than how, goes to the owner at the gate first (§7).

The first run happens on the slice's own PR. A `pull_request` workflow runs from the PR's branch, so the workflow tests itself before it lands. Opening the PR, as a draft, needs the owner's go-ahead (`CLAUDE.md`: push only when asked).

## 6. Docs

- **`CLAUDE.md`, "Verifying your work":** one sentence under the table: "Every pull request to `main`, and every push to it, runs `npm run check` and `npm run test:e2e` on GitHub (`.github/workflows/checks.yml`), Node 24 on Ubuntu, with no secrets and no model. Evals, screenshots and fetches don't run there. Running `npm run check` before a commit is still the rule; CI is the backstop."
- **`CLAUDE.md`, the layout block:** `.github/workflows/  the PR checks; tests only, no secrets` added.
- **`CLAUDE.md`, the boundary list:** "Since slice 0015, it also holds the PR workflow to four commands, read-only permission, no secrets and SHA-pinned `actions/` actions."
- **`README.md`, "Run it" (OQ 5):** after the code block, "Each pull request runs the same check and the browser test on GitHub; the measurements, which need a model, run only locally." **No badge:** the README reports no findings by design, and a badge is a moving claim at its top.
- **The roadmap:** a 0015 row.

## 7. Requirements

**It does:**
- R1. A pull request to `main` triggers both jobs; both report on the PR.
- R2. The check job runs `npm ci` then `npm run check` on Node 24, Ubuntu 24.04, and fails the PR on any failure.
- R3. The browser job runs the browser test against `--fake` and, on failure, uploads `e2e/.out/`.
- R4. Both jobs are green on the slice's own PR, with every Linux fix in the code and listed in the records.
- R5. `tests/boundary.test.ts` fails if the workflow runs a fifth command, names a secret, widens permission, or uses an unpinned or non-`actions/` action.

**It never does:**
- R6. Read a secret, reach a model, run an eval or `--spend`.
- R7. Write to the repository or GitHub: the token is read-only.
- R8. Skip, retry or mark allowed-to-fail any step or test on CI.
- R9. Change product behaviour: no `src/` change without the owner at the gate.

**Measured by:** the two jobs' results on the slice's PR (R1–R4), the boundary block and its would-catch case under `npm test` (R5–R8), and `git diff --stat main` for R9. No model, no `--spend`, nothing to report in `evals/results/`.

## 8. Design and boundaries

- **A new top-level `.github/`.** `CLAUDE.md`'s layout has none; it's added to the layout block (§6). No other new directory.
- **`tests/boundary.test.ts` gains a rule, widens none.** The network exceptions, the model rules and the `--fake` holds are unchanged. The new block reuses `stripComments` and the "would catch" pattern already there.
- **No dependency.** No YAML parser, no new action beyond GitHub's three, no npm package.
- **`package.json` unchanged.** CI calls the existing scripts; no `ci` script is added, so there's one way to run the check, the same locally and on GitHub.

## 9. Gates (OQ 7)

**No gate before the first run.** A run costs nothing and can be repeated, so a gate in front of it guards nothing downstream.

**One conditional gate: a Linux fix that reaches `src/` or changes a test's meaning.** If the first runs need either, work stops and the owner sees the failure, the fix, and why it's right on both systems.
- **What's decided:** whether the change belongs in this slice or is a finding for its own.
- **What being wrong costs:** product behaviour changed under a slice that promised none, or a test that no longer guards what it did.

If no such fix is needed, the gate doesn't happen, and the PR says it wasn't reached.

## Concerns for the owner

1. **The constraint reading (from the intent, accepted).** `CLAUDE.md` says "No cloud deployment surface. No hosting config, no infrastructure code." This spec treats a test-only workflow as outside that, and adds a `.github/` folder the layout doesn't have. The boundary block (§4) is what keeps it test-only. **Deciding:** nothing new; flagged because it's the first file in the repository GitHub acts on.
2. **Actions pinned by SHA.** Safer than a tag, but SHAs don't update themselves, and nothing here bumps them (Dependabot would be a new GitHub-side config and a source of PRs). **Deciding:** SHA pins updated by hand when an action's major version is retired, or tag pins (`@v4`) that update themselves but trust the tag's owner. Proposed: SHA.
3. **A fork's PR runs code on GitHub's machines.** With `pull_request`, a read-only token and no secrets, a fork's PR can't reach anything of the owner's, but it does run whatever it contains. GitHub's default for public repositories asks the owner to approve the first run from a new contributor. **Deciding:** keep that default (proposed), or loosen it, which is a setting, not code.
4. **The failure artifact is public.** On a public repository anyone can download a run's artifacts. `e2e/.out/` holds only the scripted page's made-up patients and committed trials, plus the Settings test's made-up key `test-key-00000000` (`e2e/settings.spec.ts`), which a trace may show being typed. No real key is ever in it, since CI has none, but it's a new place where the repository's output is published. **Deciding:** keep it (proposed; it's what makes a browser failure debuggable), or drop it and debug by rerunning locally.
