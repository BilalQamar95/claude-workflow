# Reviews before the PR

Run these after the tier's implement step and its passing `gate verify <id>`, on committed work. `<base>` is the default branch, `<id>` the task id and `gate` the command from the router's gate section. Run the tier's whole list through to the secret scan in one go: a review's report is input for the next step, never the end of your turn, so don't stop to ask whether to continue. Stop only where a step says to ask the user, and start every such question with `NEEDS-INPUT:`, or the Stop hook blocks it.

## standard

1. `/simplify` with target `<base>...HEAD`. Commit what it changes, then `gate verify <id>` until it passes.
2. Review inputs: `git diff <base>...HEAD > .scratch/<id>/review.diff`, then `gate scope <id>`. Keep its output: it lists the checklist sections for each staff reviewer.
3. Find, all at once: start these Agent calls in one message, in the background, then run `/code-review medium` with target `<base>...HEAD` while they work, and wait for every agent to report.
   - `staff:spec-reviewer`, `staff:test-integrity-reviewer` and `staff:checklist-reviewer`, each briefed with the task id, `.scratch/<id>/contract.json`, the spec path, `.scratch/<id>/review.diff`, the `checklist:` path the scope output printed, and its own sections from that output.
   - `pr-review-toolkit:silent-failure-hunter`, briefed "review only `git diff <base>...HEAD`; return each finding as JSON with `severity` (blocker, major or minor), `category`, `file`, `line`, `claim`, `failure_scenario` and `proposed_test` (a behaviour-named test that fails if the finding is real, or null)".
   - `pr-review-toolkit:type-design-analyzer` if types changed and `pr-review-toolkit:comment-analyzer` if comments or docstrings changed, each briefed "review only `git diff <base>...HEAD`".
   - `/security-review`, in a subagent (below).
4. Findings file: write `.scratch/<id>/findings.json`, a JSON array with one object per finding from step 3: `id` (unique), `source` (`spec-reviewer`, `code-review` and so on), `severity`, `category`, `file`, `line`, `claim`, `failure_scenario`, `proposed_test`, and for `security-review` and `claude-security` findings the `verdict` those reviews gave (`/code-review` gives none, so its findings have no `verdict` and go to the verifier like the rest: write their `failure_scenario` and `proposed_test` from each finding's description). Drop findings without a failure scenario. Merge duplicates (same file, overlapping lines, same claim), keeping the most severe. Findings from the type-design and comment analyzers go in with `proposed_test: null`.
5. Verify: `staff:finding-verifier`, briefed with the task id, the findings file, the repro command in full (`uv run --script "<plugin path>/scripts/staff_gate.py" repro <id> <file>`, the plugin path written out) and `test_command` from `.staff-gate.toml`. Its verdicts come from the gate: confirmed, refuted or cannot run. A finding with no test, or whose test can't run, is plausible. For each finding it reports as blocked by the sandbox, run the repro command yourself, from the repo root, outside the sandbox through the normal permission prompt. If that is refused too, the finding stays `not run` in the packet; say so under `## Not verified and assumptions` in the packet notes.
6. Fix round 1: fix confirmed blockers and majors. For each confirmed finding you fixed, copy its repro file into the test roots as a new `test_*.py` file named after the behaviour (never the repro's own file name: pytest can't import two test files with one name), with the Write tool and the content unchanged (the packet matches it by hash). Commit the fixes and tests with plain-prose messages, then `gate verify <id>` until it passes. Fix minor and plausible findings only when the fix is small and clearly right; a coverage gap from the test-integrity reviewer is fixed by adding the missing test. The rest go in the packet. Refuted findings need nothing.
7. Fix round 2, only if round 1 changed behaviour: rewrite `.scratch/<id>/review.diff`, rerun only the reviewers whose findings you fixed, add their new findings to the findings file, verify them (step 5) and fix confirmed blockers and majors as in step 6. Then stop fixing: what is still open goes in the packet.
8. Codex, targeted checks, then the secret scan (below).

The packet lists every finding with its measured verdict, the checklist scope and the promoted tests. In the packet notes' `## Review results`, cover only the steps without a finding record: `/simplify`, Codex, the targeted checks and the secret scan.

## critical

As standard, with these changes:

- Step 3 runs `/code-review xhigh` (the design's `ultra` level no longer exists; `max` only when the user asks).
- Step 3 also runs `/claude-security:claude-security scan my branch --base <base>` in the main context, after `/code-review`. It scans committed changes only and asks before spending: let it ask. Its `CLAUDE-SECURITY-<timestamp>/` report folder is excluded by `stack.sh` (checked in step 3 of the router); never `git add` it. Its findings go into the findings file in step 4 with its own verdicts, and are fixed in the two rounds like the rest.
- Step 8 also offers `/insecure-defaults:audit` (see the targeted checks).

## /security-review

Its prompt makes the report your final reply, which ends the turn. So run it through the Agent tool: a `general-purpose` subagent briefed "Call the Skill tool with `security-review` and return its report verbatim. Change no files." Its findings go into the findings file in step 4.

## Codex

Codex is off user-wide; a repo enables it with `claude plugin enable codex@openai-codex --scope local` (see the template README). Run only if the project's `CLAUDE.local.md` has the exact line `Codex review: allowed` (the client permits sending code to OpenAI): `grep -sqxF 'Codex review: allowed' CLAUDE.local.md`. Then ask the user to run `/codex:adversarial-review --base <base>` and to tell you when its findings are in. Otherwise print this exact line on its own, not a paraphrase: `codex skipped: not allowed for this repo`

## Targeted checks

Read `git diff --stat <base>...HEAD` and the touched paths. If a named plugin is not installed, say so and skip that check. Then print four lines verbatim, one per check, not merged into prose: `targeted checks: supply-chain <ran|not triggered>`, then the same for `sharp-edges`, `insecure-defaults` and `thermo-nuclear`.

- Dependency manifests or lockfiles touched (`package.json`, `*.lock`, `*-lock.*`, `requirements*.txt`, `pyproject.toml`, `go.mod`, `go.sum`, `Cargo.toml`, `Gemfile`, ...): run the `supply-chain-risk-auditor:supply-chain-risk-auditor` skill. Give it `~/.local/share/staff/supply-chain/<repo>/` as its output dir, never a path in the repo. It queries public package registries and GitHub over the network: if the repo uses a private package index, skip it and ask.
- Settings, config, auth, crypto, deserialization or risky calls touched: run the `sharp-edges:sharp-edges` skill on those files if the diff touches `[tool.*]`, `[build-system]` or `[project.optional-dependencies]` in `pyproject.toml`, `settings.py` or `settings/*.py`, `docker-compose*` or `compose*.y*ml`, `Dockerfile`, `*.ini`, `*.cfg`, `.env.example`, CI workflows, auth or crypto code, or a risky call (shell exec, `eval`, `pickle`, unsafe YAML load, TLS verify off, ...). Any repro code goes under `$TMPDIR`, never in the repo.
- Critical tier, or a new service or config surface: offer `/insecure-defaults:audit <path>`. It runs many agents, so run it only if the user says yes.
- Refactor task, more than 400 changed lines in the diff, any touched file over 1000 lines, or the user asks: run `staff:thermo-nuclear-code-quality-review` on `<base>...HEAD` and the touched files. Report its findings. Restructure beyond the diff only with the user's OK.

## Secret scan

Before any push or PR, if `gitleaks` is on PATH: `gitleaks git --no-banner --redact --log-opts="<base>..HEAD"`. A non-zero exit means findings: stop and show them to the user. Write no report file into the repo. If `gitleaks` is missing, say `gitleaks not installed: secret scan skipped`.
