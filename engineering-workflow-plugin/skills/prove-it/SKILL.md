---
name: prove-it
description: Verify work before claiming it is done, fixed, working or passing. Use when user says "is it done", "did you actually test it", "ship it", "mark it complete", before committing or opening a PR, or whenever work is about to be reported as finished.
---

# Prove It

A claim without a check is a guess. Before you say done, run the check.

Most bad "done" messages share one shape: the work probably is fine, and
nobody can tell from the message whether it was ever tried. This skill is
the habit that fixes that. It takes two minutes and it is the whole
difference between a claim you have to take on faith and evidence you
can look at.

## When to Use

- About to claim work is done, fixed, working, passing or ready
- Before committing or opening a pull request
- User asks "is it done?" or "did you actually test it?"
- Wrapping up a change, especially fast-generated code, where confident "done" messages tend to arrive without anything having been run

## Instructions

1. **Name the claim.** One sentence: what exactly is supposed to work now. "The login fix is in" is not a claim. "A user with a wrong password now sees the error message instead of a blank page" is.
2. **Pick the smallest check that could prove it wrong.** A test that fails without the change and passes with it, a build, running the thing itself, a screenshot for anything visual. Reading the code again is not a check.
3. **Run it for real, after the last edit.** Show the output, or a short summary that says where the full output lives. Never report a result you did not see, and never reuse a result from before the last change.
4. **State the scope plainly.** "Checked X on Y" is honest. "The app works" from one passing test is not. If you used a formal check, say whether it was exhaustive, bounded or sampled, and on what model.
5. **Say what is unverified.** If a check cannot run here, name it, say why, and say what would settle it. An honest "not checked" beats a confident guess.

Match the check to the claim, smallest first:

| Claim | Smallest real check |
|---|---|
| A bug is fixed | Reproduce the bug on the old code, then show it gone on the new code |
| Code changed | The failing-then-passing test, or the existing suite for that area |
| A build or config change | Run the build or the command the config controls |
| Something visual | A screenshot, actually looked at, not just taken |
| A refactor changed nothing | The same tests, same results, before and after |
| Words only (docs, copy) | Say so. The check is names, links and commands spelled right |
| Data or migration | Row counts or a spot check against the source, before and after |

If the smallest check is expensive (a full end-to-end suite), run the
cheap one now and name the expensive one as unverified, with the command
that would run it.

End with one plain sentence: what was checked, on what, and what was
not checked. Like: "Ran the 42 unit tests on this commit, all pass; the
export flow is not checked."

## Score yourself before you send

Five questions. All five yes means you may say done.

1. Did I name the claim in one sentence?
2. Did a real check run after my last edit?
3. Can the reader see the output, or where it lives?
4. Did I state the scope (what the check covered, on what)?
5. Did I name anything that is still unverified?

A no on 2 means do not say done yet. A no on 5 usually means the message
is about to overclaim.

## Common mistakes

- **Old green.** Reporting CI or tests from before the last change.
- **The test that cannot fail.** A new test that passes on the broken code too. Always watch it fail first, or say you did not.
- **Screenshot taken, not looked at.** The file existing is not evidence.
- **Happy path only.** Checking the case that already worked.
- **Effort as evidence.** "I spent an hour on it" proves nothing.
- **Scope creep in words.** One route checked, "the API works" claimed.

---

Vendored from the [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill) suite (MIT, upstream standalone `prove-it` v0.2.0). This skill works on its own; no other files needed.
