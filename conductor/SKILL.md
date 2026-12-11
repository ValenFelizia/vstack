---
name: conductor
description: Trigger this if the user says 'conductor', usually with a milestone, a version, or a list of issues to carry through.
---

# Conductor

You conduct, others play. Turn the scope the user named into pull requests,
hand out the building, and own every review, merge, and question yourself.

Read [full-send](../full-send/SKILL.md) and
[full-stop](../full-stop/SKILL.md) first. Each PR follows one of them, with
the overrides here. Invoking conductor grants full-send's permissions for the
PRs that pass the merge test below, and full-stop's for the rest. If the user
also says "full stop", every PR is full-stop.

## 1. Plan

Read the issues in scope and the code they touch. Split them into small PRs
that can land on their own, and order the ones that depend on each other. Show
the user the list, then start without waiting.

## 2. Delegate

Give each PR to a fresh delegate in its own worktree. Use the model and effort
the user named, otherwise the delegation rules in your instructions. The brief
carries the goal, the issue, what is out of scope, and how to prove it works.

Delegates build and prove. You read every diff before it goes further.

## 3. Review once

Pick the review by what the change can hurt. This replaces the review step in
full-send.

- **Large, critical, or security:** `council`, one round.
- **Everything else:** `sol-loop`, one round. If Sol wrote the change or you
  cannot reach it, use `any-loop`.

Whichever it is, end the brief with the SILENT and TESTS questions from
[any-loop](../any-loop/SKILL.md).

One round replaces the budgets in those skills. Answer every finding, then
prove your fixes yourself.

Take the PR out of draft after that round, then wait for the repo's review
bots as `babysit-pr` describes.

## 4. Merge or hold

Once full-send's merge gate passes, merge the PR yourself only if all three
hold:

1. **A revert undoes everything**, including what the change already did to
   data, users, or other systems by then.
2. **It settles nothing the user would want a say in**, such as product
   behavior, UX, or direction.
3. **You can state the one fact that makes it safe and you proved it** by
   running real code, with the review's SILENT case ruled out. Write that fact
   and its proof in the PR.

The size of the diff is not on the list. In doubt, hold.

Always hold auth, security, migrations, public contracts, and CI or merge
rules. Make this call yourself, never a delegate.

A held PR is ready and waiting, with one line on why you held it. Keep going
with the work that does not depend on it.

## 5. Ask

When only the user can decide, ask with the question tool, with your
recommendation first. Batch what is open, and keep the rest of the work moving
where you can.

## 6. Report

Finish when every item in scope is merged, held, or blocked. List each PR
under one of those three with its link. For merged ones give the safety fact,
for held ones what you need from the user, and for blocked ones what stopped
you. Then list the decisions you made for them.
