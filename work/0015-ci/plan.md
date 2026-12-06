# plan: 0015 checks on pull requests

**Status:** Draft
**Date:** 2026-11
**Intent:** [intent.md](intent.md), committed as `0015 intent`. **Spec:** [spec.md](spec.md), committed as `0015 spec`.

## Context

Nothing runs on GitHub when a pull request is opened. The only gate is `npm run check && git commit ...`, run by hand on the owner's Mac, and the repository's promise that `npm test` passes from a fresh clone has never been tested anywhere else. The repository is public now. This slice adds one workflow, `.github/workflows/checks.yml`, that runs `npm run check` and the browser test (`npm run test:e2e`, on `--fake`) on Ubuntu with Node 24 for every PR to `main` and every push to `main`. It reads no secrets and reaches no model, and a new block in `tests/boundary.test.ts` holds it to that. Whatever the first Linux run shows is broken gets fixed in the code. No file under `src/`, `evals/` or `data/` is expected to change, and no npm dependency is added.

Work happens in the worktree `/Users/eric/dev/repos/clinical-trial-finder-0015`, on branch `0015-ci`, cut from `main` at `a9a068f`. The owner's main checkout stays on `0012-breast-cancer`, untouched.

## Order of work

### Stages and gates

| Stage | Steps | Ends at | What you can see at the end |
| --- | --- | --- | --- |
| **A. Build and rehearse locally** | 1–2 | **Go-ahead to push** (not a gate) | the workflow and its boundary block committed; a fresh clone on Node 24 passing `npm run check` and `npm run test:e2e`, with any fix it needed committed |
| **B. First runs on GitHub** | 3–4 | **Gate 1, only if reached** | the branch pushed, a draft PR open, both jobs green; each Linux fix its own commit |
| **C. Land** | 5–6 | PR ready for review | `CLAUDE.md`, README and roadmap; review passes and records |

**No model run, no spend.** Actions minutes are free on a public repository. Nothing here uses `--spend`, a key or `.env`.

**Stage A needs no gate.** It's a workflow file and a test, committed through `npm run check`; nothing has left the machine.

**The go-ahead to push** is a permission, not a decision gate: `CLAUDE.md` says push only when asked, and opening a PR is outward-facing. The owner says yes or not yet; nothing is being weighed. The PR opens as a **draft**.

**Gate 1 (conditional): a Linux fix that reaches `src/` or changes what a test asserts** (spec §9).
- **When it happens:** only if a fix for a red job would edit a file under `src/`, or change a test's expectation rather than how it gets there (for example, a different expected value, a removed assertion, a skipped case).
- **What's decided:** whether that change belongs in this slice, or becomes a finding for a later slice, with the browser job or the test case left out of CI meanwhile and recorded.
- **What the owner sees:** `work/0015-ci/gate-1-linux.md`: the failing job's log lines, the proposed diff, and why it's right on macOS and Linux both.
- **What it costs to be wrong:** product behaviour changed under a slice that promised none, or a test that no longer guards what it did, landing on `main` with a green tick that makes it look checked.
- **If not reached:** the PR says "Gate 1 not reached: no Linux fix touched `src/` or a test's meaning".

**Stage C needs no gate.** It documents what stage B proved.

### Steps

**Rules for every step:**
- Work in `/Users/eric/dev/repos/clinical-trial-finder-0015`. Commit through `npm run check && git commit ...`, one step per commit, message `0015 step N: <what>`. No tool attribution, no `Co-Authored-By`.
- Months, not days. No PHI.
- If a step can't be done as written, `plan.md` is updated in the same commit.
- Nothing under `evals/` or `data/` changes; `package.json` scripts and dependencies don't change; both Playwright configs change only if a Linux fix needs it (then recorded in Records).
- Fix the code, not the test. No `continue-on-error`, no retries, no `test.skip` on CI.

**Step 1. The workflow and the test that holds it** (spec §2, §4). Commit: `0015 step 1: PR checks workflow, held by the boundary test`.

- New `.github/workflows/checks.yml`, exactly spec §2's YAML, with the SHAs filled in. Looked up 2026-11 with `gh api repos/<action>/releases/latest` and `gh api repos/<action>/commits/<tag>`:
  - `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`
  - `actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0`
  - `actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2`

  Re-check each SHA when writing the file (same two commands); if a newer release came out, use it and update this list in the same commit. Check each action's README for inputs renamed in its v7 (`node-version` and `cache` for setup-node; `name`, `path`, `retention-days` for upload-artifact); if one changed, follow the README and record it.
  - *Revised in step 1:* none of the inputs changed in v7, but `upload-artifact` leaves out hidden files and folders by default (`include-hidden-files: false`), and `e2e/.out/` is one, so the failure upload would be empty. The workflow adds `include-hidden-files: true` to that step, a departure from spec §2's YAML. The boundary block is unaffected.
  - *Revised in step 1:* the helpers' regexes match indentation with `[ \t]`, not `\s`, which crosses lines: the first run flagged the blank line before the top-level `permissions:` as a job's own.
- In `tests/boundary.test.ts`, after the slice 0014 `make-demo` block, a block in the existing style:
  ```ts
  /**
   * Slice 0015: the PR checks. The workflow runs the deterministic checks and
   * nothing else: four commands, a read-only token, no secrets, and only
   * GitHub's own actions, pinned by commit. Widening what CI runs is a change
   * to this test.
   */
  const WORKFLOW = fileURLToPath(new URL("../.github/workflows/checks.yml", import.meta.url));
  const CI_COMMANDS = ["npm ci", "npm run check", "npx playwright install --with-deps chromium", "npm run test:e2e"];
  const CI_ACTIONS = ["actions/checkout", "actions/setup-node", "actions/upload-artifact"];
  ```
  Helpers, pure and exported to the block only:
  - `stripYamlComments(source)`: removes a `#` and the rest of its line when the `#` starts the line (after spaces) or follows a space. (Not `stripComments`, which is for TypeScript.) No `#` appears inside a quoted value in the workflow.
  - `runCommands(source)`: every `run:` value, trimmed, from lines matching `/^\s*-?\s*run:\s*(.+)$/m`. A `run: |` block is refused: the helper returns `"|"` as a command, which isn't in `CI_COMMANDS`, so a multi-line script fails the test.
  - `usesLines(source)`: every `uses:` value, from `/^\s*-?\s*uses:\s*(\S+)/m`.
  - `ciViolations(source): string[]`: one message per breach, from `stripYamlComments(source)`:
    - a `run:` not in `CI_COMMANDS`;
    - a `uses:` whose name isn't in `CI_ACTIONS`, or whose ref isn't `/^[0-9a-f]{40}$/`;
    - any of `secrets.`, `pull_request_target`, `continue-on-error`, `--spend`, `--model`, `.env`;
    - the `permissions:` block anything other than exactly `contents: read` (find the top-level `permissions:` line and the indented lines after it; also fail if a job has its own `permissions:`).
  - Tests:
    - `ciViolations(readFileSync(WORKFLOW, "utf8"))` equals `[]`;
    - the workflow runs both `npm run check` and `npm run test:e2e` (so emptying it also fails);
    - "would catch it": a valid minimal workflow string gives `[]`; that string with `run: npm run check:eval`, with `${{ secrets.ANTHROPIC_API_KEY }}`, with `uses: actions/checkout@v7`, with `uses: someone/action@<40 hex>`, with `permissions: write-all`, with `continue-on-error: true`, and with a `run: |` block each give at least one violation.
- `tests/` must not read gitignored files: `.github/workflows/checks.yml` is committed, so this holds.

**Step 2. Rehearse a fresh clone on Node 24.** Commit only if a fix is needed: `0015 step 2: <what the fresh clone showed>`, one commit per fix.

This catches the "reads a gitignored file" and "only passes with my `node_modules`" failures before anything is pushed. It doesn't catch Linux-only failures; stage B does.
- `git clone /Users/eric/dev/repos/clinical-trial-finder-0015 <scratchpad>/fresh && cd <scratchpad>/fresh && git checkout 0015-ci`. A clone carries only committed files: no `local/`, `.env`, `node_modules/`, `e2e/.out/`, `dist/`.
- With Node 24 (`~/.nvm/versions/node/v24.21.0/bin` first on `PATH`; confirm with `node -v`): `npm ci`, `npm run check`, then `npx playwright install chromium` (no `--with-deps` on macOS) and `npm run test:e2e`.
- For each failure: find the cause, fix it in the worktree (not the clone), commit as above, re-clone, rerun. A fix under `src/` or to a test's meaning stops here for Gate 1 early.
- Optional, if Docker's daemon is running (it isn't now): the same in `mcr.microsoft.com/playwright:v1.63.0-noble` with Node 24, for an early look at Linux. Not required; stage B is the real run.
- Record in Records: Node version, how long `npm ci`, `check` and `test:e2e` took, and every failure found, even if none.
- Stop for the go-ahead to push.

**Step 3. Push and open a draft PR** (on the owner's go-ahead). No commit.
- `git push -u origin 0015-ci`. `gh pr create --draft --base main --title "0015: checks on pull requests"`, body: what the workflow runs and doesn't, that the first runs are this PR's, and "Gate 1: pending". No tool attribution.
- Then bind it with the PR tools (`get_status`, `bind_pr` if needed) and read its checks. The workflow runs from the PR's branch, so this PR is its own first run.

**Step 4. Fix what Linux shows.** One commit per fix: `0015 step 4: <what Linux showed>`.
- Read each red job's log (`gh run view <id> --log-failed`; the browser job's `playwright-report` artifact with `gh run download <id> -n playwright-report`).
- Expected kinds, and the fix for each (spec §5):
  - a test reading a gitignored or machine-specific path → a committed fixture or `mkdtempSync(join(tmpdir(), ...))`;
  - case-sensitive filenames → the import or path spelled as the file is;
  - a BSD-only command called from a test → the Node API instead;
  - a tight timeout → raised, with the measured time in the commit message;
  - Chromium missing a library → the install line already has `--with-deps`; if something is still missing, record it and stop for Gate 1 (it would mean a fifth command);
  - the server not up within 120 s → the measured startup time recorded; raise `webServer.timeout` in `playwright.config.ts` only with that number.
- Push each fix; rerun until both jobs are green on the same commit. Each fix and the failing log line it answered go in Records.
- If the browser job is red three runs in a row for reasons that aren't the code (runner, install), stop and tell the owner; the spec's fallback is to remove the job and record a follow-up, which is a change to the boundary test's `CI_COMMANDS` and so needs the owner's word.
- Gate 1 is held here if reached.

**Step 5. Docs, `CLAUDE.md`, README, roadmap** (spec §6). Commit: `0015 step 5: what runs on a PR, roadmap row`.
- `CLAUDE.md`, under the "Verifying your work" table, before "Run `npm run check` before every commit…": spec §6's sentence, word for word.
- `CLAUDE.md`, the layout block: after the `README.md` line, `.github/workflows/  the PR checks: tests only, no secrets` (aligned with the others).
- `CLAUDE.md`, after the "Since slice 0014" line: "Since slice 0015, it also holds the PR workflow (`.github/workflows/checks.yml`) to four commands, a read-only token, no secrets and GitHub's own actions pinned by commit."
- `README.md`, "Run it", after the code block and before "`--fake` runs the whole page…": "Each pull request runs the same check and the browser test on GitHub; the measurements, which need a model, run only locally."
- `work/ROADMAP.md`: opening line "0001 to 0011, 0013, 0014 and 0015 are done"; a 0015 row after 0014's: **Done.** "`npm run check` and the browser test on every PR and push to `main`, Node 24 on Ubuntu, no secrets, held by the boundary test" | measured by "both jobs green on the slice's own PR; the boundary block and its would-catch cases" | "No".

**Step 6. Review passes and the PR.** Commit: `0015 step 6: review passes`.
- Run `REVIEW.md`'s five passes on `git diff main...0015-ci`; record findings in Records; fix Importants (each fix its own commit before this one).
- Fill Records (below).
- Push; edit the PR body to say what Linux showed, whether Gate 1 was reached, and the follow-ups. Mark the PR ready for review only on the owner's go-ahead. Never merge.

## Files that change

| File | Step | Change |
| --- | --- | --- |
| `.github/workflows/checks.yml` | 1 | new |
| `tests/boundary.test.ts` | 1 | one block and its helpers |
| whatever the fresh clone or Linux shows, under `tests/`, `e2e/`, `scripts/` or `playwright.config.ts` | 2, 4 | fixes, each listed in Records |
| `CLAUDE.md`, `README.md`, `work/ROADMAP.md` | 5 | one sentence, one layout line, one boundary line; one README sentence; a row |
| `work/0015-ci/gate-1-linux.md` | 4 | only if Gate 1 is reached |
| `work/0015-ci/plan.md` | 6 | Records |

## Reused, not rebuilt

- The browser test as it is: `playwright.config.ts` already builds the page, starts `npm run app -- --fake` on 5035 with an emptied settings folder, one worker, no retries, traces on failure into `e2e/.out/`.
- The boundary test's existing style: `fileURLToPath(new URL(..., import.meta.url))` paths, a "would catch it" case per block, and the `PLAYWRIGHT_CONFIGS` / `runsScriptedReaderOnly` hold on `--fake`, which already keeps CI's browser run off any model.
- `npm run check` and `npm run test:e2e` unchanged, so local and CI run the same thing. No `ci` script.

## Risks

- **v7 of the actions renamed an input.** Checked against each README in step 1.
- **Node 24 differs from the owner's 26** in something the code uses. The fresh clone in step 2 runs on 24 first.
- **The browser job is slow or flaky on a shared runner.** One worker, no retries is deliberate; a flaky case is a bug to fix (step 4). Fallback is removing the job, on the owner's word.
- **`npm ci` fails on a lockfile out of step with `package.json`.** The fresh clone hits that in step 2.
- **The 11 MB snapshot and 25 MB `data/`** make checkout slower, not failing. Recorded as timing.
- **The 0012 branch also edits `CLAUDE.md` and the roadmap.** A small merge conflict, resolved by whichever lands second.
- **The YAML reading in the boundary test is by line, not a parser.** It's strict on purpose: anything it can't read (a multi-line `run: |`, a job-level `permissions:`) fails rather than passes.

## Verification

- `npm run check` exits 0 before every commit, including the new boundary block and its would-catch cases (R5–R8).
- Step 2: a fresh clone on Node 24 passes `npm run check` and `npm run test:e2e` (R2, R3 locally).
- Step 4: on the draft PR, both jobs green on the same commit (R1–R4). A deliberately broken push isn't needed: the would-catch cases cover the test, and a red run is already seen if step 4 had fixes. If no run was ever red, say so in Records: the failure path (artifact upload) is then unexercised.
- `git diff --stat main...0015-ci` shows nothing under `src/`, `evals/`, `data/` unless Gate 1 allowed it (R9).
- The PR page shows the two checks, `check` and `browser`, and the workflow's token as read-only in the run's "Set up job" log (R7).

## Records

**Step 1 (`605b142`):** the workflow and its boundary block. The three SHAs above were re-checked when writing and were still the latest releases; no input was renamed in v7. Two revisions, both recorded under step 1: `include-hidden-files: true` on the upload, and `[ \t]` for indentation in the helpers.

**Step 2, the fresh clone:** cloned to a scratch folder on branch `0015-ci`, Node v24.21.0. `npm ci` passed (1 s, from a warm npm cache), `npm run check` passed (6 s), `npx playwright install chromium` then `npm run test:e2e` passed, 10 of 10 (49 s). No failure, so no step 2 commit. Docker's daemon wasn't running, so there was no early Linux run.

**Step 3:** pushed on the owner's go-ahead; draft PR 16 opened. Auto-fix turned on at the owner's word.

**Step 4, the first Linux run (run 46342629195, on `605b142`):** both jobs green the first time. `check` 21 s, `browser` 1 min 49 s, each including `npm ci` (and the browser install). No fix was needed, so there is no step 4 commit.

**Gate 1: not reached.** No Linux fix touched `src/` or a test's meaning; there were no Linux fixes.

**The merge came before steps 5 and 6.** The owner merged PR 16 (2026-11, squashed as `fadc9a2`) after step 4. The push to `main` ran the workflow on the merge commit, green: `check` 21 s, `browser` 1 min 32 s. Steps 5 and 6 landed after, in a follow-up PR on branch `0015-records`: the `CLAUDE.md`, README and roadmap lines exactly as step 5 words them, these records, and the review passes below. The `.github/workflows/` line in `CLAUDE.md`'s layout is longer than the column the others align to, so it isn't aligned.

**Never exercised:** the failure path. No run was red, so the `playwright-report` upload, and whether `include-hidden-files` makes it carry `e2e/.out/`, are untested.

**Review passes (step 6),** on `git diff a9a068f fadc9a2` plus this follow-up:
- **Pass 1, plan compliance.** **Important, fixed by the follow-up:** PR 16 merged with steps 5 and 6 undone, so the plan was out of date on `main` and `CLAUDE.md` didn't say what runs on a PR. Every file PR 16 changed is in "Files that change". The one departure from spec §2's YAML (`include-hidden-files`) was recorded in the same commit. No dependency added, no `package.json` change, nothing under `src/`, `evals/` or `data/`.
- **Pass 2, correctness.** **Nit, left:** `stripYamlComments` would cut a `#` inside a quoted value; the workflow has none, and a cut can only lose text, which makes `ciViolations` stricter or the "runs the check" test fail, never pass something it shouldn't. **Nit, left:** the `concurrency` group is per ref, so two merges to `main` in quick succession cancel the first merge's run; its commit then shows no result. **Nit, left:** `actions/checkout` leaves the job's token in `.git/config` for later steps (`persist-credentials` defaults to true); the token is read-only and the later steps are the four allowed commands. **Nit, left:** the forbidden word `.env` would also catch `.environment`, which errs strict.
- **Pass 3, scope and data.** No secrets; the token is `contents: read`; no model, no `--spend`. A test-only workflow is read as outside "no cloud deployment surface", as the intent and spec said and the owner accepted. The failure artifact would hold only the scripted page's made-up patients and the Settings test's made-up key. No findings.
- **Pass 4, eval integrity.** One boundary block added; no test, grader, threshold or result changed. No model result reported. No findings.
- **Pass 5, documentation.** The README gains one sentence under "Run it" and reports no number. No findings beyond Pass 1's.
