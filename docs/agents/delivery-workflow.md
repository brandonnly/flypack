# Delivery workflow

How agents deliver a change, from a one-line fix to a whole spec, and the checkpoints where the
developer decides. Between checkpoints, agents run every step themselves. For a spec, the
`/implement-spec` skill supplies the orchestration (the frontier of unblocked tickets,
implementers in the background, a merger subagent); where the skill and this doc differ, this doc
wins.

## Checkpoints

A **checkpoint** is a decision that belongs to the developer. When they are in the session, stop
at it and ask. In an unattended run, carry on with the work it does not block, and list every
checkpoint reached in the final report (step 6). A checkpoint the developer settled in advance is
passed: a plan they grilled and approved settles Scope.

- **Scope.** When the request leaves a behaviour open and no issue, ADR or `docs/PRODUCT.md`
  section decides it, ask before building it (the `grilling` skill). An unattended run builds what
  is written and lists the open question in the PR body.
- **Look.** While the developer is in the session, show them each change they can see, and open
  the PR once they approve the logic and the UI. In an unattended run, the PR's screenshots stand
  in ("Evidence" in [pull-requests.md](pull-requests.md)).
- **Hold.** A change stops for the developer when a required regression review lacks a
  second provider, when a lens stalls twice, when a guarded change still has a lens holding after
  round 3, or when a P0 or P1 finding remains unfixed (step 3).

Landing is the developer's too: "Landing" in [pull-requests.md](pull-requests.md).

## Risk tiers

A change's tier is the highest tier anything it changes reaches, whoever wrote it. The tier picks
the review lenses (step 3).

| Tier   | The change touches               | Lenses                                                                                                                                                                                            |
| ------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| High   | Any High tier area below         | Every lens at `xhigh`                                                                                                                                                                             |
| Normal | Any other code                   | Security and exposure, regressions, and performance and sync at `xhigh`; spec and maintainability at `high`. Performance and sync only when the diff touches a query, realtime sync or the canvas |
| Low    | Only docs, copy, styles or tests | Spec and maintainability at `high`                                                                                                                                                                |

At every tier, add the licensing lens at `high` when the diff adds a dependency or copies code
from outside the repo.

High tier areas. No application code exists yet, so each is named by what it does; replace each
with its paths in the PR that adds the code:

- **Auth**: sign-in, sessions, tokens, and the check that decides what a caller may read or do,
  for a person or for an agent through the MCP server.
- **Scoping**: the code that limits a read or a write to the caller's project and organization.
- **Agent writes**: every MCP tool that changes data.
- **Secrets**: the config module that reads environment variables, and `.env.example`.
- **Schema and migrations**: the data schema and any migration.
- **CI and deploys**: workflow files and deploy configuration.
- **License**: `LICENSE` and [ADR 0001](../adr/0001-agpl-license.md).

A **sensitive** change is a High tier change that touches auth, scoping, secrets, or a migration
that rewrites stored data.

A **one-way door** is a change that reverting its squash commit leaves standing: stored data
rewritten or dropped, a secret or personal detail published to this public repository, or outside
code taken in under a license ADR 0001 rules out.

A **guarded** change is a sensitive change or a one-way door.

## PR labels

Labels let the developer scan open PRs. A PR's labels are **current** when it carries exactly:

- one tier label, `tier: high`, `tier: normal` or `tier: low`, for its risk tier;
- `sensitive` when it is a sensitive change;
- `one-way door` when it is a one-way door;
- `carried` when it has carried findings (step 3);
- `ui` when it changes what a user sees;
- `needs: developer` while it waits on the developer: at the Hold checkpoint, or on a question
  only they can answer.

Set them with `gh pr edit <number> --add-label` and `--remove-label`. Check they are current when
the PR opens, after every push, and when it starts or stops waiting on the developer.

## 1. Orient

- Read each ticket and its parent spec (`gh issue view <n> --comments`), then the ADRs and
  `docs/PRODUCT.md` sections they name, from `origin/main` (`git show origin/main:<path>`), since
  they may have landed after your branch was cut.
- Read `GLOSSARY.md`, and the docs `AGENTS.md` points to for what you will touch.
- Note the risk tier from what the work will touch.

Orienting is done when you can name every requirement in the ticket and the issue, ADR or doc
that decides each one.

## Delegation roles

Use the model and effort assigned to each role in your account's delegation instructions.
Where a setting is missing, use these defaults. The review tier and verifier rules below
always set review effort.

- **Implementation** uses the parent agent's model and effort.
- **Standard reviewer** uses the parent agent's model for every lens except regressions.
- **Regression reviewer** uses a model from a different provider than the standard reviewer.
  If the tier requires both and no second provider is available, follow the
  [Hold checkpoint](#checkpoints).
- **Bug reader** uses a separate agent at `high` effort on the standard reviewer's provider
  unless configured separately. Follow the round 1 exclusions below.

## 2. Build

- **One change:** build it on a branch named `<issue-number>-<short-slug>`, or for the change
  when it has no issue, cut from a fresh `origin/main`.
- **A spec:** each ticket becomes one PR. When tickets depend on each other, stack the PRs with the
  `gh-stack` skill, and start a ticket only once all its blockers are in the stack.
- Run each implementer in the background in its own worktree. Use the implementation
  role from [Delegation roles](#delegation-roles). Give it the ticket number, the spec number,
  the branch to start from, and this section. It builds test-first with the `tdd` skill,
  commits locally, and reports its branch, its commits,
  and anything the next ticket needs. The orchestrator does all pushing.
- Deliver each ticket as written. When a dependency it names has not merged, build against that
  dependency's documented contract and say so in the PR body.
- Take before and after screenshots of UI changes ("Evidence" in
  [pull-requests.md](pull-requests.md)).
- Nothing is pushed until step 4.

The build is done when every requirement in every ticket is implemented, the tests the tickets list
exist and pass, and the repository's checks pass locally.

Docs that land straight on `main` ("Where a change lands" in [pull-requests.md](pull-requests.md))
go there as that section says and skip steps 3 to 5 unless the developer asks for a PR.

## 3. Review rounds

A **round** is one pass: the reviewers read the diff, the author filters each finding, fixes or
declines what survives, and validates the fixes together. Run rounds on the local branches before
anything is pushed: over the whole diff against `origin/main` for one change, or on each layer's
diff (`git diff <layer below>..<layer>`) in parallel for a PR stack. Commit every file the change
needs before each round, new files included, since `git diff` leaves out untracked files. Note
the commit each round reviews; the next round's diff starts there.

### Launching a round

Launch one reviewer per lens the tier names as a separate agent (in T3, use `delegate_task`).
Use [Delegation roles](#delegation-roles) to select each model and the tier to set its effort.

Title each launch `<issue number> r<N> <lens>`, such as `#19 r2 regressions`, so rounds can be
counted later; a change with no issue uses its branch name. Each round is a new launch, and uses
only the lenses below, plus the bug reader in round 1 of a sensitive change; a narrower question
about one fix goes to the lens that owns it, in its pack.

Every reviewer's prompt is the round's **review pack** followed by its lens, so the reviewers
share one prompt prefix. Write the pack to `.tmp/review/<branch>-r<N>.md`, stable parts first:

1. The reviewer rules: read the local branches and make no edits, commits or pushes; read every
   file the pack names in one parallel batch on the first turn; review and report as
   [REVIEW.md](../../REVIEW.md) says.
2. The ticket and parent spec text from GitHub, and the paths of the ADRs and `docs/PRODUCT.md`
   sections they name.
3. The paths of `AGENTS.md`, `GLOSSARY.md` and, for UI, `brand/tokens/README.md`.
4. The diff under review: the whole diff in round 1, the fix diff after that.
5. From round 2, each blocking finding the fixes answer, with the commit that fixes it, so its
   lens can confirm the fix. Declined findings and the author's reasons stay out, so a reviewer
   judges the code and not the argument.

The regressions lens stays **blind** every round: its pack skips item 5.

The lenses:

1. **Security and exposure**: authorization on every query, mutation and MCP tool; identity taken
   from the session, never from arguments; project and organization scoping; agent writes limited
   to what the caller may change; input validation; and the "Public repository" rules in
   `AGENTS.md` across code, fixtures, logs, client bundles and PR text.
2. **Licensing**: every new dependency and every copied line checked against
   [ADR 0001](../adr/0001-agpl-license.md).
3. **Performance and sync**: realtime fan-out, unbounded reads, query and index shape, behaviour
   on a large show (hundreds of devices, thousands of connections), canvas rendering and layout
   shift.
4. **Regressions**: every path the diff touches behaves as on `main` unless the spec changes it.
   Compare old and new code side by side, and run or add probes for paths no test covers.
5. **Spec and maintainability**: the diff against the ticket, the spec, `docs/PRODUCT.md`, the
   ADRs, the glossary, and `brand/tokens/README.md` for UI; duplicated logic, module boundaries,
   dead code, and tests that cover the rules the ticket lists. Flag every deviation from the spec
   and every glossary term used wrong.

On a sensitive change, add the **bug reader** once, alongside the tier's lenses in round 1.
Use the [bug reader role](#delegation-roles) and title the launch `<issue number or branch> r1 bugs`.
If the provider cannot run a child task or the diff adds or removes a credential, skip the
launch and record it in the PR body's Review section.

Redact credentials from the round-1 review pack and omit other reviewers' findings. Ask the
reader to check the whole diff for bugs and report each as [REVIEW.md](../../REVIEW.md) says
with a failure scenario, file and line. Omit the `SAFE TO MERGE` / `HOLD` verdict line.

### Stalled reviewers

Every launch, relaunches included, starts its own 25-minute timer (a background `sleep 1500`)
that names the tasks it watches. When a timer fires, check only those tasks: one still working
has stalled. Cancel it and relaunch it once with the same pack. A lens that stalls twice reaches
the Hold checkpoint.

The bug reader takes a 50-minute timer (a background `sleep 3000`) in place of the 25-minute one.
When that timer fires while it is still working, cancel it with no relaunch and carry on with the
lenses (it never causes a Hold); record in the PR body's Review section that it was cancelled
after its timeout. The verifier for its findings keeps the 25-minute timer and is likewise
cancelled with no relaunch.

### Filtering findings

Before fixing anything, sort every finding. A finding that is none of these is **live**:

- **Unreachable**: its failure scenario isn't reachable ("Reporting" in
  [REVIEW.md](../../REVIEW.md)). Decline it with a one-line reason; that reason is its whole record,
  with no follow-up issue even when it is also pre-existing.
- **Pre-existing**: its failure scenario happens the same way on `origin/main`. It is
  non-blocking whatever its verdict said: file it as a follow-up issue, and name any P0 or P1 one
  in the final report.
- **Repeat**: it restates a finding already fixed or declined. Drop it, unless its failure
  scenario still happens at HEAD, which means the fix did not work and the finding is live.
- **Doubtful**: a blocking finding whose failure scenario you cannot trace through the code. Ask
  one verifier, a new launch at `high` in the other review role, given the
  finding and the files it names, to confirm or refute it with file and line. A confirmed finding
  is live; a refuted one is declined with the verifier's reason.

A lens whose blocking findings the filter removes in full passes that round, with no rerun. Its
filtered findings go in the PR body's Review section: each pre-existing one with its follow-up
issue number, each refuted one with the verifier's reason.

The bug reader's findings take this filter in place of the sort above:

- **Blocking:** use the standard reviewer unless it shares the bug reader's provider. In that
  case, use the regression reviewer so verification runs on a different provider. Send all
  blocking findings, even those you can trace yourself, to one fresh verifier at `high`.
  Ask it to confirm or refute each with file and line and to say which happen the same way
  on `origin/main`. A refuted one is declined with the verifier's reason, a confirmed
  pre-existing one is handled as **Pre-existing** above, and any other confirmed one is live. Trace
  any finding that launch leaves unsettled (it fails, stalls or skips one) yourself: one that
  happens the same way on `origin/main` is handled as **Pre-existing** above, any other you trace to
  a file and line is live, and the rest go in the table below as unverified.
- **Non-blocking:** trace its failure scenario through the code to a file and line. One you cannot
  trace is declined with a one-line reason, one that happens the same way on `origin/main` is
  handled as **Pre-existing** above, and any other is live.

List its live findings in the PR body's Review section like any other lens's, and every refuted or
unverified one in a collapsed `<details>` table there, as plain text with no links: a one-line
summary in your words, file, and either who refuted it with their reason or `unverified`.

A follow-up issue is a GitHub issue labelled `needs-triage`
([issue-tracker.md](issue-tracker.md)).

### Between rounds

Fix every live blocking finding, at every instance of its bug class, with the smallest change that
clears it: delete or narrow code before adding a lock, cache, helper, option, table, scheduled
function or retry chain, since late machinery is where the next round's findings come from. Agree
with a finding because its evidence holds, never to end the loop. Settle each live non-blocking
finding within the round: fix it, or decline it with a one-line reason kept for the PR body. In a
PR stack, fix bottom-up and replay the layers above with `gh stack rebase --upstack`.

The next round reruns only these lenses, each reading the fix diff
(`git diff <commit the last round reviewed>..HEAD`, per layer in a stack) and the wider diff only
where a fix reaches into it:

- every lens that returned `HOLD` and still has a live blocking finding;
- regressions, whenever the fixes change runtime code;
- any other lens whose description above names something the fixes touch.

A **simple fix** is a few lines in files the PR already changes, or a missing required test in any
test file, with no new design and no schema, index or API change. From round 3, decline live
non-blocking findings by filing them as follow-up issues, with each issue number and a one-line
reason in the PR body.

Round 3 is the last round. A lens still holding after it usually means the approach is wrong, not
the line: write down what its held findings share, and fix each one a simple fix clears. Then:

- **A guarded change** reaches the Hold checkpoint: report the findings, what they share, and the
  approach you would change.
- **Any other change** goes on to step 4 with its **carried findings**: each live blocking finding
  left unfixed, and each fix made after round 3. File a follow-up issue for each one left unfixed.
  The PR body's Review section opens with them under "Carried findings": for each, the lens,
  severity, file and line, the failure scenario, and the commit that fixes it or its follow-up
  issue number; then what they share. The bot rounds (step 5) are their review.

Round 1 also waits for a bug reader that was launched: it ends once the reader has reported or been
cancelled and its findings are filtered. Later rounds do not rerun it; its silence means nothing,
and rounds end on the lenses' verdicts alone once every live blocking finding is fixed.

Rounds end when every lens's latest verdict is `SAFE TO MERGE` or the filter has cleared it, or
when round 3 ends with findings carried.

## 4. Push

- Open one PR per ticket with `gh pr create` once its rounds have ended (step 3) and the
  repository's checks pass locally; in a stack, submit the layers with the `gh-stack` skill.
- Title, body and evidence follow [pull-requests.md](pull-requests.md). The body carries what the
  PR delivers, any unmerged contract it targets, declined findings with reasons, and the
  validation run with its results.
- Its labels are current ("PR labels").

## 5. Bot rounds

A **bot round** starts with a push and ends when the checks have finished and every bot on that
push has posted: CodeRabbit, cubic and Codex review each push on GitHub. A bot that reports a rate
limit of 30 minutes or more, or has not posted 30 minutes after the push, sits the round out, and
the PR body and the final report say so. When the round ends, filter all its findings as step 3
says, commit each fix as you go, and push once, when every fix is done and the checks pass
locally. Every push starts another bot review, so each push carries a whole round.

Fix every live finding that blocks under [REVIEW.md](../../REVIEW.md) and every live Codex P0 and
P1 finding. Fix any other live finding in the same round when it takes a simple fix (step 3). File
the rest as follow-up issues.

Answer every bot comment with a fix or a one-line reason. In a PR stack, commit each fix on the
layer that owns it, replay the layers above with `gh stack rebase --upstack`, then push every
changed layer together.

## 6. Land and report

When the review rounds have ended (step 3), the checks are green and every bot comment is
answered, land as "Landing" in [pull-requests.md](pull-requests.md) says, if no checkpoint stops
the PR; otherwise it stays open for the developer. A lower layer that is done may land early with
the layers below it.

End with a report: the PR links, the verdicts and round count per lens, what was fixed, what was
declined and why, every carried finding, the follow-up issues filed, every checkpoint reached, and
what the next wave needs to know. The run is done when every ticket has landed, is open for the
developer, or is reported as held with its reason.
