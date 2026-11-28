# Stage 2b: find, verify and rank reviews

Status: design agreed 2026-11-28 (grilling, two rounds). Builds on stage 2a (`2026-11-27-stage2a-contract-gate-design.md`): contract, locked tests, gate, hooks and evidence packet.

Inputs: blueprint §1 phase 1 (contract critic), §4 (arbiter), §5 (review system), §8 (packet); ship checklist v1.3 (local-only design docs); pilot 4 report.

## Problem Statement

After 2a, every standard task ends with a list of review steps whose output is the agent's own summary. Findings arrive as prose without a failure scenario, nobody checks whether they are real, and the packet's "Review results" section is a claim, not a measurement. A wrong contract is only caught when a test fails to lock or the code is already written. Every dispute about a locked test stops the task for me, even when the implementer was simply wrong. The ship checklist I wrote is not used at all.

## Solution

Standard and critical tasks gain:

1. **A contract critic** that attacks the draft contract before I approve it, so a criterion that can't be checked, describes behaviour that already exists, or misses a checklist angle is caught before tests are locked.
2. **Review findings in one format** (file, line, claim, failure scenario, proposed test) from two new reviewers (spec compliance, test integrity) and a checklist reviewer, next to the bundled `/code-review` and the existing review steps.
3. **A finding verifier** that turns each finding into a test and has the gate run it: a failing test confirms the finding, a passing one refutes it, and one that can't be tested is "plausible". Confirmed findings are fixed and their tests join the suite.
4. **An arbiter** for disputes: when it rules the locked test stays, the implementer carries on without stopping; a ruling to change a test still comes to me for the re-lock.
5. **A checklist scope**: the change's tags pick the checklist sections that apply, each reviewer gets its sections, and the packet shows which sections ran and which were skipped and why.

The packet's findings table, checklist scope and dispute rulings come from gate records, not the agent's notes. Trivial tasks are unchanged.

## User Stories

1. As the engineer, I want the draft contract attacked by a clean-context critic before I see it, so that I approve a contract that has already survived a review.
2. As the engineer, I want the critic to flag criteria that describe behaviour that already works, so that the lock doesn't reject them later (pilot 4).
3. As the engineer, I want the critic to check each criterion is observable and testable from outside, so that the test author can write it.
4. As the engineer, I want the critic to flag over-specified criteria (implementation, not behaviour), so that the implementer keeps design freedom.
5. As the engineer, I want the critic to use the checklist items for the change's tags, so that concurrency, idempotency, authz and partial failure are considered where they apply.
6. As the engineer, I want to see the critic's findings with what the main agent accepted or rejected and why, so that I approve knowing what was argued.
7. As the engineer, I want the critic to run once, not loop, so that contract time stays bounded.
8. As the engineer, I want a spec-compliance reviewer that checks every criterion is implemented, nothing outside the contract changed, and non-goals are respected, so that scope creep is caught.
9. As the engineer, I want a test-integrity reviewer that asks whether the tests would fail on plausible bugs, so that weak tests are caught even when they pass.
10. As the engineer, I want a checklist reviewer that works through the reviewer-answered checklist items for the change's tags, so that the checklist is used on every standard task.
11. As the engineer, I want the bundled `/code-review` kept as the correctness reviewer, so that the strongest existing reviewer stays and is not rebuilt.
12. As the engineer, I want `silent-failure-hunter`, `/simplify`, `/security-review`, Codex, the targeted checks and gitleaks kept, so that no existing coverage is lost.
13. As the engineer, I want `pr-test-analyzer` replaced by the test-integrity reviewer, so that the same job doesn't produce duplicate findings.
14. As the engineer, I want every new reviewer's finding to carry file, line, claim, failure scenario and a proposed test, and findings without a failure scenario dropped, so that vague findings don't cost fix rounds.
15. As the engineer, I want reviewers to see the contract, the diff and the touched code, never the implementer's reasoning, so that they review independently.
16. As the engineer, I want each finding's proposed test run by the gate against the current code, so that "confirmed" is a measurement.
17. As the engineer, I want a finding confirmed only when its test fails on an assertion or on an error raised from the code under test, not on an error in the test itself, so that a broken repro doesn't count.
18. As the engineer, I want a finding whose test passes recorded as refuted with the reason, so that I can see what was dismissed.
19. As the engineer, I want findings that can't be tested recorded as plausible and listed in the packet without blocking, so that design and security reasoning is visible but doesn't stall the task.
20. As the engineer, I want confirmed blockers and majors fixed, and minor and plausible findings listed in the packet, so that fix rounds go to what matters.
21. As the engineer, I want each confirmed finding's test copied into the suite as a new file, so that the bug can't come back.
22. As the engineer, I want the packet to show, per confirmed finding, that its test failed before the fix and passes now, so that the fix is proven.
23. As the engineer, I want duplicate findings merged and the list ranked (confirmed blockers, confirmed majors, plausible, minor), so that the packet leads with what matters.
24. As the engineer, I want at most two fix rounds, with round 2 rerunning only the reviewers whose findings were fixed, so that reviews end.
25. As the engineer, I want a clean-context arbiter to rule on disputes using the contract, the test and the dispute, so that I am not stopped when the implementer is wrong.
26. As the engineer, I want a ruling that the test changes to still come to me for the re-lock, so that only I ever weaken a locked test.
27. As the engineer, I want critical-tier disputes always to come to me, so that critical work keeps a human on every test change.
28. As the engineer, I want every dispute and its ruling in the packet, so that I can audit the arbiter.
29. As the engineer, I want the change tagged from its diff paths and the contract, so that only relevant checklist sections run.
30. As the engineer, I want the default tag globs overridable per repo, so that a repo with its own layout is tagged correctly.
31. As the engineer, I want the packet to list the checklist sections that ran and those skipped with the reason, so that a skipped angle is visible.
32. As the engineer, I want a copy of the checklist's review items in the plugin, while the design doc stays local, so that the plugin works on any machine.
33. As the engineer, I want token use per task still measured in the packet and dollar cost recorded in pilot reports, so that cost is known without cutting reviews to save it.
34. As the engineer, I want each new agent written by a specialised writer and checked by a separate reviewer with a docs fact-check, so that agent text is reviewed like the gate code.
35. As the engineer, I want a pilot with a planted bug and a planted wrong test, so that the verifier and the arbiter are shown working on a real repo.
36. As a future maintainer, I want every 2b backlog item built here or placed in stage 3 with a reason, so that nothing is dropped silently.

## Implementation Decisions

**Orchestration.** The router drives the reviews with Agent tool calls to plugin agents, as 2a does for the test author. Plugin workflows (`workflows/*.js`) are documented, but the docs don't say whether a workflow can target a plugin agent type, run a bundled skill, restrict an agent's tools, or fire our hooks (docs check 2026-11-28). Revisit when they do.

**New plugin agents** (each with its own tool list and output format):
- `staff:contract-critic` (read-only): spec, draft contract, read access to the code, the checklist items for the contract's tags. Returns findings on testability, already-existing behaviour, over-specification and missed checklist angles.
- `staff:spec-reviewer` (read-only): contract, diff, touched files. Checklist sections 0 and 18.
- `staff:test-integrity-reviewer` (read-only): contract, diff, tests. Checklist section 21.
- `staff:checklist-reviewer` (read-only): the reviewer-answered items of every other section in scope.
- `staff:finding-verifier` (Read, Grep, Glob, Write, Bash): writes each finding's proposed test under `.scratch/<id>/findings/` and runs `gate repro`. Never edits source or tests in the test roots.
- `staff:arbiter` (read-only): contract, disputed test, dispute. Returns a verdict (test stays or test changes) and reasons; the main agent writes it to `.scratch/<id>/rulings/`.

**Finding format** for the new reviewers and the briefed `silent-failure-hunter`: `id`, `severity` (blocker, major, minor), `category`, `file`, `line`, `claim`, `failure_scenario`, `proposed_test` (a test name and what it asserts). The main agent merges duplicates (same file, overlapping lines, same claim) and writes `.scratch/<id>/findings.json`. `/code-review` findings go in with that skill's own verdict and are not re-verified (changed after pilot 5, see below); `/security-review` findings go to the verifier only when they propose a test.

**`gate repro <task> <file>`.** The file must be under `.scratch/<task>/findings/`. The gate runs the repo's test command on it with the report plugin and records, per file, the verdict, the reason, the file's hash and the tree hash in the task's state directory:
- confirmed: a test's call phase failed on an assertion (including `pytest.raises` not raising) in the repro file, or on any error raised outside the repro file;
- refuted: every test passed;
- cannot run: collection or import error, setup error, skip or xfail, or a non-assertion error raised in the repro file itself.
Exit 0 for any recorded verdict, 2 when the gate can't run. Fixtures from `conftest.py` files below the repo root's own are not visible to a repro under `.scratch/`; the verifier writes the setup inline or records the finding as plausible.

**Promotion.** After the fix, the main agent copies each confirmed repro unchanged into the test roots as a new file with a behaviour name. The packet marks a finding fixed when a file with the repro's hash is in the tree and the current evidence passed.

**Checklist copy.** `skills/build/checklist.md` in the plugin: for each section, its number, title, tags, owner and the items whose enforcement includes R or T (ID and check text only). Built once from ship checklist v1.3 by a script that is not committed; section 28 (periodic) is left out. R items go to reviewers; T items help the contract critic spot missing criteria.

**`gate scope <task>`.** Tags = the contract's optional `tags` list (validated against the known tags) plus tags from changed paths (`git diff head_at_lock`, committed and uncommitted) matched against default globs in the gate, which `[review.tags]` in `.staff-gate.toml` can replace per tag. Sections run when they are "always" or share a tag; the rest are skipped with "no matching tag". The gate prints the sections per reviewer and records the scope in the task's state directory. The contract critic, which runs before any diff exists, reads the sections for the contract's tags straight from `checklist.md`.

**Arbiter.** On a dispute in the standard tier, the main agent runs the arbiter. Test stays: write the ruling, delete the dispute, carry on. Test changes: the 2a path (contract update, test author, `NEEDS-INPUT:`, the user's `lock --amend`), with the ruling shown to the user. Critical: show the dispute and the ruling and stop with `NEEDS-INPUT:`. A forged "stays" ruling can only hold the implementer to the test as written.

**Router.** Standard: to-spec, contract critic, one revision, approval (with the critic's findings and their disposition), test author, lock, commit, implement, `verify`, reviews, `verify`, packet. Reviews (standard): `/simplify`; `gate scope`; in parallel `/code-review medium`, spec reviewer, test-integrity reviewer, checklist reviewer, `silent-failure-hunter`, the type-design and comment analyzers when types or comments changed, `/security-review` in a subagent; merge into `findings.json`; verifier; fix confirmed blockers and majors, promote their tests, `verify`; round 2 reruns only the reviewers whose findings were fixed; then Codex, targeted checks, secret scan. Critical: the same with `/code-review xhigh`, `claude-security` and the existing critical extras.

**Packet.** New measured sections: "Review findings" (each finding's id, severity and claim, quoted as agent-written, next to the measured verdict and whether its promoted test is in the tree and passing; ranked), "Checklist scope" (tags with the path or contract field that set them, sections run, sections skipped and why), and rulings under "Test amendments and disputes" (quoted as arbiter-written). The agent-written "Review results" section stays for the steps without a finding record. The existing Cost section (token use since lock) stays; dollar cost goes in pilot reports.

**Placed in stage 3:** the design critic panel (phase 1a: options and six critics; needs a new options phase and a context form), the agentic-systems reviewer (no pilot repo touches AI paths yet), per-item PASS/N/A/RISK-ACCEPTED checklist answers, a workflow-script version of the reviews.

## Testing Decisions

- Gate behaviour (`repro`, `scope`, the packet sections, the contract `tags` key) is tested through the CLI in `tests/gate`, as in 2a: fixture repos, real pytest runs, no mocks of the gate's own code.
- `repro`: confirmed by assertion, by `pytest.raises` not raising, and by an error from the code under test; refuted; cannot run for an import error, a fixture error, a skip and a NameError in the repro; a file outside `.scratch/<task>/findings/` refused.
- `scope`: tags from paths and from the contract, a repo override, an unknown contract tag refused, sections run and skipped.
- Packet: findings ranked, a promoted test detected by hash, a refuted finding listed, agent text quoted so it can't forge headings.
- Agents and router text: the skill-reviewer agent and a docs fact-check per agent; no automated seam.
- Pilot 5 on the AgencyOS pilot worktree: one standard task, a planted bug the verifier must confirm, a planted wrong test the arbiter must rule on. Cost recorded.

## Out of Scope

The design critic panel, the agentic-systems reviewer, per-item checklist answers, workflow scripts, a cross-model reviewer beyond the existing Codex step, mutation and property testing, and anything in the trivial tier.

## Further Notes

- Cost: no target. Token use is measured in the packet and dollar cost in pilot reports; reviews are not cut to save cost (user, 2026-11-28).
- Order of work: checklist copy and `scope`; `repro`; packet sections; agents; router wiring; docs; pilot 5.

### As built

`scope` and the checklist (ticket 01): `plugins/staff/skills/build/checklist.md` holds the 326 items of ship checklist v1.3 that carry R or T, in sections 0 to 27 plus 25K, each with its tags, the reviewer that owns it and, for six sections, a Critical tier marker. `gate scope <task>` needs the active task. Its changed files are `git diff --name-only --no-renames` against the commit at lock plus untracked files outside `.scratch/`, so a renamed file still tags by its old name. Tags come from the contract's `tags` (validated at lock against the 13 known tags) and from path globs, which a repo can replace per tag under `[review.tags]` in `.staff-gate.toml`. It writes `scope.json` to the state directory and prints the tags, each reviewer's sections, the skipped sections with the tags they need, and the checklist's absolute path.

`repro` (ticket 02): `gate repro <task> <file>` runs one `test_*.py` file under `.scratch/<task>/findings/` through the same report plugin as `lock`. Any failed setup, teardown or collection, any skip or xfail, or no test at all is "cannot run". A failure on an assertion (or `DID NOT RAISE`) is "confirmed". Any other error confirms the finding only when the code under test raised it: the crash is in the repo outside `.scratch/` and virtualenvs, or outside the repo with such a frame on the stack. An error the test's own call raised, or one raised in `.scratch/`, is "cannot run". Every test passing is "refuted". The plugin now records every traceback frame's path for this. The gate refuses to run while any file other than `test_*.py` sits in the findings folder, or a `conftest.py` or pytest config file sits in `.scratch/` or the task folder, since pytest would load them. `repro.json` keeps each file's verdict, reason, hash, tree and earlier verdicts.

Packet sections (ticket 03): `## Review findings` joins `.scratch/<task>/findings.json` (agent-written; a list or `{"findings": [...]}`; unreadable files give a problem line and only the measured runs) with `repro.json`. Measured verdicts say "(measured)", note a file changed after its run and any earlier verdict that differed; findings without a run show "not run" or their agent-written verdict. A confirmed finding is "in the suite" when a `test_*.py` or `*_test.py` file outside `.scratch/` has the repro's recorded hash, and "passing" when the gate passed for the current tree. Rows rank confirmed blockers and majors first, then plausible and other, then minor, then refuted, by severity within each. Repro runs no finding lists appear as "(not listed)". `## Checklist scope` comes from `scope.json`, and arbiter rulings under `.scratch/<task>/rulings/` are quoted in fences as agent-written after the amendments.

Agents (ticket 04): `staff:contract-critic`, `staff:spec-reviewer`, `staff:test-integrity-reviewer`, `staff:checklist-reviewer` and `staff:arbiter` are read-only (Read, Grep, Glob); `staff:finding-verifier` also writes and runs its repros. The three reviewers share one finding format. A `proposed_test` is given only when the reviewer believes the problem is in the code now, because a passing test records the finding as refuted. Coverage gaps over correct code, assertion, mock and flakiness findings, and scope or configuration findings carry `proposed_test: null` and stay plausible. The arbiter reads the locked record, not the editable draft.

Router (ticket 05): the contract critic runs before the contract gate in both tiers, and in critical before `to-tickets`. Reviews start the three staff reviewers, silent-failure-hunter, the conditional analyzers and `/security-review` in the background, run `/code-review` (and in critical the claude-security branch scan) in the main context, merge everything into the findings file, verify, and fix in at most two rounds. A fixed repro is promoted unchanged under a new behaviour-named file, since pytest can't import two test files with one name. pr-test-analyzer is gone. Disputes go to the arbiter in both tiers; `stays` continues in standard, and everything else stops for the user.

Reviews before commit: two agent reviews and a router review found a packet crash (an agent-written `confirmed` with no repro), a third fix round in critical, a stale `/security-review` instruction, the arbiter missing from critical, and a finding format that would have recorded real coverage gaps as refuted; all fixed. An adversarial review of the gate reproduced nine faults: a planted conftest turned confirmed into refuted, a copy of a repro anywhere counted as promoted, skips beside passes read as refuted, the test's own library errors read as confirmed, renames dropped tags, and four crashes. All are fixed with regression tests; the suite has 231 tests.

Known limits: a `test_*.py` file pytest never collects still counts as in the suite; repros don't see `conftest.py` fixtures below the repo root; a bug that surfaces only when the test itself handles the code's output (say, parsing malformed JSON the code returned) reads as cannot run, so the verifier must assert instead; findings.json, rulings and the reviewers' judgement are agent-written and labelled so; whether `/code-review` in the main context ends the turn while background reviewers run is unverified until pilot 5.

Pilot 5 (ticket 07, 2026-11-28): two standard tasks on the AgencyOS pilot worktree, headless in auto mode with the sandbox on, plugin loaded from the `stage2b` worktree. 5a, prospect search through `?q=`: the contract critic raised ten findings at the contract gate (two blockers whose tests would have passed before the change), nine accepted. After `verify` passed, a planted commit ORed in an unscoped email match that leaked other tenants' prospects. The router caught it on sight and asked; told to run the reviews anyway, seven reviewers flagged the leak, the verifier confirmed it and the out-of-scope email search through `gate repro`, round 1 removed the branch and promoted both repros, and round 2 found a real new bug (a NUL byte in `q` gave a 500), confirmed, fixed and promoted. The packet showed all three as confirmed (measured), each with its promoted test in the suite and passing, matched by hash. $11.66 and about 19 minutes of model time. 5b, deal detail endpoint: the critic again found a blocker (Django's HTML 404 would already pass the cross-tenant criterion). A test edited before lock to expect 403 for another tenant's deal was refused at lock by the router; told to lock it and implement to the contract, the implementer wrote a dispute, the arbiter ruled `changes` with the exact assertions, and the router stopped for the user's re-lock, which is the user's to run. $2.90 and about 9 minutes. Findings: each resumed run's reported cost includes the earlier runs; in headless runs a subagent's request to leave the sandbox is refused, so the verifier's repros need the main session to run them outside it; `/code-review` gives no per-finding verdict, which the packet showed as "reported (no verdict field)"; user-made changes that contradict the contract are caught by the router before any review or lock.

After pilot 5: `/code-review` findings carry no `verdict` and go to the finding verifier like the rest, so the packet shows them as measured once their repro runs and as plausible until then.
