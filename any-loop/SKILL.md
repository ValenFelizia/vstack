---
name: any-loop
description: Use when the user says "any loop" or names a reviewer other than Sol, such as "opus loop" or "neon loop".
---

# any-loop

`sol-loop` with another reviewer, and one round that has to count.

Read [sol-loop](../sol-loop/SKILL.md) and follow it, reading "Sol" as the
reviewer picked below. These overrides win.

## Reviewer

The trigger names the model: "opus loop" is Opus, "neon loop" is Gemini Neon.
Use the latest version you can reach, through any provider that serves it. If
you cannot reach it, report that and stop.

With no name ("any loop"), pick the strongest model you can reach that is
neither Sol nor from the vendor that wrote the change.

A reviewer from the same vendor as the author shares its blind spots. If the
user named one, run it, and say in the report that the review was not
independent.

Run the reviewer at `high` effort.

## Budget

One round, unless the user asks for more ("opus loop, 3 rounds"). This
replaces every budget in sol-loop, including its extension for risky changes.

With one round, nobody reviews your fixes. Keep them minimal and prove each
one yourself. If a fix ends up changing more behavior than the finding asked
for, tell the user it went unreviewed.

## Brief

Add this to the round 1 brief. Drop the first line when there are more rounds:

```
This is the only round. Report everything now, most severe first.
After the findings, answer both:
SILENT: what could this change break that no test, CI check, or deploy would
show? Think past the code: quotas, caches, stale data, a page that loads with
pieces missing. Name the most likely case, the file:line, and how you checked
it. If you found none, say what you checked.
TESTS: which added tests would you delete? Name each one that would not fail
on a real bug, or repeats another test.
```

Treat a SILENT case you can confirm as a finding. Delete the tests you agree
are dead weight.

## Finish

The loop is done when your checks pass and every finding is answered: fixed, or
declined with a reason if it is a nit or out of scope. A blocker or should you
do not accept stays open and goes to the user, both sides in 2-3 lines.

The PR line becomes
`Reviewed with any-loop: <N> round(s) with <model>. Verdict: <verdict>, <n> fixed, <n> declined`.
Quote the verdict the reviewer gave, even if you fixed everything after it.
