# AGENTS.md

Working agreement for coding agents in this repository. Releasing is
`RELEASING.md`.

- **A user-facing change adds a changeset (`pnpm changeset`) in the same pull
  request.** User-facing means someone using the package would notice it: a
  new option, a changed snippet, a fix they would feel. Running
  `pnpm changeset version` turns the changesets into `CHANGELOG.md`
  (`RELEASING.md`), which is never edited by hand. Refactors, tests, CI and
  docs-only changes add none.

## Delivery loop

Every change, by every agent (a Mac session, ABS_Bot, any later one): design
first, small slices, one review beside CI (Fable's verdict, accepted by Leo,
30 Oct). In the backend copilot build's first phase, 16 of 34 first-round
review findings were real defects, all 7 High among them, and all 18 Low or
Info were churn that cost a push each; a slice took 3 h 48 min because nine
design decisions were made inside its pull request, while an 11k-line pull
request whose design was settled merged in 9 min.

1. **Design before code.** An open design question (a new option, a changed
   snippet, what the CLI prints) is decided and merged as a docs change
   (`README.md`, a doc of its own) before the code slice starts. A code pull
   request never decides design; a design question met mid-slice stops the
   slice (rule 5).
2. **Small slices.** About 400 changed lines or fewer, tests included; at most
   8 files and 1 new seam (an exported type or option, an enum's value set, a
   CLI command). A registry file is touched by one slice only, never by two at
   once: `package.json`'s `exports`, `pnpm-lock.yaml`.
3. **Before the push, narrow.** Merge `main` in (a merge, not a rebase), then
   `pnpm typecheck`, `pnpm lint`, `pnpm format` and the tests of what changed
   (`pnpm test <path>`), and `pnpm crap` when a source function changed.
   `pnpm e2e` and `pnpm test:prod` stay in CI. CRAP is at most 6 for every
   function in `src/`, a design target read locally: `pnpm crap`
   (`scripts/crap.mjs`) is a local command that fails above it, and CI does
   not run it. Aim for the limit by keeping functions simple.
4. **One review, beside CI.** Open the pull request as a draft, then one fresh
   reviewer reviews it, security included, against the brief's acceptance
   criteria and safety rules, not an open-ended hunt, while CI runs. Each
   finding carries a severity. A High, or a Medium that is a real defect (it
   would reach a user, a published version or `main`), blocks: it is fixed
   once, with a test that fails without the fix. A Low or Info goes on the
   issue's follow-up list and never triggers a push to the open pull request.
   There is no second review round: the author or the orchestrator reads the
   fix diff. A security judgement pass joins the review only when the slice
   touches what a production build ships, what the page sends to the dev
   route (`./next/route`) or the CLI, input parsing, or the files it reads or
   writes; CI's checks always run.
5. **Stop rules.** 30 min on a slice without a pull request open, a second red
   CI run on one pull request, or any design question: stop and hand back to
   whoever briefed the slice. A pull request never gets a third CI run. A
   High finding in the same area twice means a redesign, briefed anew by an
   oracle or senior reviewer, not another patch.
6. **Measure.** Each slice's pull request body records t0 (start), t1 (pull
   request open), t2 (review posted), t3 (CI done), t4 (merged), the red CI runs
   and their class (test, CRAP, lint, flake, infrastructure), and the lines and
   files changed.

## Linear is the record

Every piece of work whose status matters to another agent or to a person is
logged in Linear, and kept up to date. Linear is the history of decisions and
outcomes: someone starting cold must be able to read there what was decided,
why, and what came of it, without the chat or the session that did it.

- **Status follows the work.** An issue moves to In Progress when its work
  starts, to Done when its PR merges (with the PR linked), and back to Todo or
  Backlog when it is parked. A status that no longer matches the work is fixed
  as soon as it is seen.
- **Decisions are written down.** A decision (what, who made it, why, the date)
  goes on the issue as a comment, including one made in chat, in a review or on
  a status page.
- **Outcomes and findings too.** What shipped, what a review or a check found,
  and anything that blocks the work go on the issue. New follow-up work gets its
  own issue, linked from the one it came from.
- **No work without an issue.** Work another agent or a person may need to
  know about has an issue before it starts. Changing an issue someone else owns
  (its scope, dates or assignee) is asked first, not done.

## Finish the work, waiting, subagents

How a session works, on top of the rules above (backend
`docs/specs/2026-12-09-unhobbling-the-harness.md`, decisions 2 to 5; backend's
own text is `docs/agents/working.md`). It adds no gate and loosens none: where
the delivery loop says stop or hand back (rule 5), a session does, a design
question still stops the slice (rules 1 and 5), and anything that reaches
backend keeps backend's Hard stops and approvals.

- **Finish the work.** A session finishes the task it was given. It does not
  end a turn with an offer ("Should I…?", "Want me to…?") for a step that
  needs nobody's yes; it does the step and says afterwards what it did. Those
  steps: filing or updating a Linear issue for work found on the way; merging
  `main` into its own branch (rule 3); opening its draft pull request; fixing
  a blocking review finding on its own pull request; starting the next slice
  of a merged design once the fleet no longer holds it; correcting a page or
  document it published. Each step stays under the rule that governs it
  (backend's delivery loop rules 4, 4a and 5); this list says only that no
  question comes before it.
- **A slice the fleet may hold.** Slices are filed `agent-ready`, and the
  fleet holds an `agent-ready` issue whether or not a lease has claimed it
  yet, so a second builder beside the fleet's is two owners of one slice
  (backend's delivery loop rule 4a). Before starting any `agent-ready` slice,
  claimed or not, a session removes `agent-ready` and comments why
  (`fleet-handoff`, "Taking it back"), then checks that the issue is not In
  Progress and that `gh pr list --search RIF-n` finds no pull request. A
  claimed slice, one that is In Progress or that a pull request carries, is
  left to its owner or taken back as `fleet-handoff` describes.
- **Two readings.** A request with two readings: pick the one the repository
  supports, say which, and continue; ask only when a wrong guess is costly to
  undo. An ask that is more than a chat reply to the person watching goes
  through backend's delivery loop rule 5's one door: on a Mac, the
  `needs-<person>` label and a `Decision needed:` comment; in a fleet session,
  `POST /ask`.
- **Waiting.** Wait on an event, not a timer. From a backend checkout, start
  `backend/scripts/dev/wait-for.sh pr <number> -R Riffle-ai/grab-me --until
merged|checks [--timeout <minutes>]` in the background and end the turn; its
  exit wakes the session. No `Review` status is posted here, so `--until
reviewed` is never reached. Exit 0: reached. Exit 3: it can no longer be
  reached, with the reason on its one line. Exit 4: timeout, default 360
  minutes. Exit 2: bad arguments or `gh` cannot read the pull request. Create
  no recurring task or schedule to check status. Where a timer is the only
  way, use 20 minutes or more. In a fleet session nothing waits: the script
  refuses to run there (`FLEET_SIDECAR` set, exit 2), and CI, the review and
  the queue come back through the lease.
- **Subagents.** A subagent starts cold and reads again what the session
  already knows. Use one for separable work of some size: a research path, a
  component with a clean interface, a long check run. Do a lookup whose target
  is known in the session itself. This sets no cap and bans nothing.
