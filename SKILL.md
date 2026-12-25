# Conclusion Gate — 结论先过审

A mandatory fresh-context review step before stating a failure-cause conclusion
that would send someone to do work.

## When to use

- Any "why it failed" conclusion that would make the user (or you) act:
  change a password, edit config, re-register, switch services, delete data.
  Run this gate before the conclusion reaches the user.
- Skip it for read-only lookups and small direct actions (renaming,
  formatting) where no cause is being asserted.

## Why

An agent that diagnosed a failure carries its own assumptions into the
conclusion. Written rules alone do not stop that: the same context that
formed the hypothesis will happily confirm it. The fix is structural —
separate the evidence from the conclusion, and let a fresh context judge
the evidence on its own.

## Steps

1. **Deterministic pre-check (no model judgment).** Before any review,
   scan your draft conclusion mechanically:
   - Every factual claim carries a source reference (file:line, log line,
     command output) or is explicitly marked *unverified / guess / unknown*.
   - Live-state claims (window open, logged in, service up) carry a
     just-checked marker from an actual fresh check, or are marked
     unverified.
   - Subjective quality words ("stable", "fast", "clean") come with an
     observable metric.
   - Count/status/step claims come with a measured marker, not memory.
   - Completeness claims ("that's all of them", "exactly N") are counted
     against the authoritative list, not recalled.
   - Step-by-step instructions for the user to perform carry rehearsal
     evidence (you ran it yourself) or mark each untested step explicitly.
     A true citation does not prove the procedure works.
   Fix every failure and re-run until the draft passes. Only then continue.

2. **Match wording strength to evidence strength.** A precursor signal
   supports "possibly"; only the outcome itself supports "confirmed".
   A button being present, a page loading, conditions looking complete —
   these are necessary, not sufficient (medicine calls them surrogate
   endpoints: tumor shrinkage is not longer life). Clicked, started,
   paid, returned 200, credential in hand — those are decisive evidence.
   Before saying "not found", confirm the source really lacks it.
   Otherwise downgrade to "possibly X, pending Y", or run the
   discriminating test: the one observation where the competing
   hypotheses disagree.

3. **Package the raw evidence.** Command output, verbatim error text,
   screenshots, logs. Evidence only — not your conclusion.

4. **Fresh-context review.** Hand the raw evidence to a sub-agent (or a
   separate session) with no access to your reasoning, and let it judge
   the cause independently.

5. **Different model if possible.** A reviewer on a different model has
   different blind spots; same-model fresh context is the fallback, not
   the ideal.

6. **Wait for the verdict.** Until the reviewer returns, the conclusion
   does not exist and is not sent.

7. **Report the reviewer's conclusion.** If it disagrees with yours,
   report the disagreement — not your own conclusion.

## Checklist outputs go through a different gate

Lists (options, todos, report items) are pointers, not assertions. Every
item needs an anchor: a message id, or at least two of from/date/subject,
or a just-run verification hit. A one-line summary in a log is not a
source. Items with a label but no anchor do not go on the list; verify
first, and delete zero-hit items outright. Ghost todos are born from
unanchored list items.

## Rules

- The deterministic pre-check is step one. If it fails, the conclusion
  never reaches the reviewer.
- Never send your own failure-cause conclusion directly.
- The reviewer must see raw evidence, never only your retelling.
- This is a process, not a hard block. The only hard blocks are enforced
  tool ordering and runtime approval cards — wire those where you can.

## Origin

Born from a real incident: an agent concluded "wrong password" without
running the verbose diagnostic, and the user changed the password twice
for nothing. The hypothesis traveled with the conclusion, and no written
rule stopped it. Hence: evidence first, fresh eyes, then speak.
