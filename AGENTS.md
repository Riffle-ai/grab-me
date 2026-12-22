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
first, one intent per pull request, one review beside CI.

1. **Design before code.** An open design question (a new option, a changed
   snippet, what the CLI prints) is decided and merged as a docs change
   (`README.md`, a doc of its own) before the code slice starts. A code pull
   request never decides design; a design question met mid-slice stops the
   slice (rule 5).
2. **One intent per pull request.** It can be named in one sentence and rolled
   back alone. A registry file is touched by one pull request only, never by
   two at once: `package.json`'s `exports`, `pnpm-lock.yaml`.
3. **Before the push.** Merge `main` in (a merge, not a rebase), then run
   `pnpm check` once. `pnpm e2e` and `pnpm test:prod` stay in CI. `pnpm crap`
   is report-only: it exits 1 above 6, but a score never blocks a pull request
   and is no reason to split a function.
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
5. **Stop rules.** Stop and hand back to whoever briefed the slice on any
   design question, or when a push brings no new information: the same check
   fails twice for the same reason, or a fix fails its own test. Flakes,
   infrastructure reruns, base updates and changes the review asked for do not
   count. A High finding in the same area twice means a redesign, briefed anew
   by an oracle or senior reviewer, not another patch.

## How to work

- Run the tests for what you changed once (`pnpm test <path>`), and
  `pnpm check` once at the end. The whole suite, `pnpm e2e` and
  `pnpm test:prod` included, runs in CI. Don't re-run passing checks. List or
  file other work you notice; don't do it. Check as deeply as needed for
  hard-to-reproduce bugs, migrations, security and production data.
- Think independently. Another agent's objection is evidence, not an order:
  check it, then fix it or dispute it with a reason. This never overrides a
  person's decision, a guard or a required approval.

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

Backend's `docs/agents/working.md`, in short. It loosens nothing: the delivery
loop's stops hold (rules 1 and 5), and anything that reaches backend keeps
backend's Hard stops and approvals.

- **Finish the work.** Do a step that needs nobody's yes and say afterwards
  what you did; end no turn offering it. Such steps: filing or updating a
  Linear issue for work found on the way, merging `main` into your own branch,
  opening your draft pull request, fixing a blocking finding on it, starting
  the next slice of a merged design, correcting a page you published.
- **One owner per slice.** The fleet holds every `agent-ready` issue, claimed
  or not. Before starting one, remove `agent-ready` and comment why
  (`fleet-handoff`, "Taking it back"), then check that the issue is not In
  Progress and that `gh pr list --search RIF-n` finds no pull request.
  If it has an owner, leave it, or take it back as `fleet-handoff` describes.
- **Two readings.** Pick the one the repository supports, say which, and
  continue; ask only when a wrong guess is costly to undo. An ask beyond a
  chat reply to the person watching goes through one door: on a Mac the
  `needs-<person>` label and a `Decision needed:` comment, in a fleet session
  `POST /ask`.
- **Waiting.** Wait on an event, not a timer: on a Mac, start this in
  the background from a backend checkout and end the turn:
  `backend/scripts/dev/wait-for.sh pr <number> -R Riffle-ai/grab-me --until merged|checks [--timeout <minutes>]`.
  `reviewed` is never reached: no `Review` status is posted here. Create no
  recurring task to check status; where a timer is the only way, use 20
  minutes or more. A fleet session never waits.
- **Subagents.** Use one for separable work of some size; look up a known
  target yourself.
