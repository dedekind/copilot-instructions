---
description: "Use for all work with an AI agent. Covers the patch flow, commit messages, communication, autonomy limits, and memory."
applyTo: "**"
---

# Working with an AI Agent

## Patch Flow

- One idea per patch. A cleanup may touch many places, but only for one logical change.
  Present patches one at a time. Never chain commits without a user review in between.
- Before showing a patch, run the checks: linters, type checkers, and the tests that cover the
  change.
- A fix comes with a test that fails without the fix. Show the failure on a copy of HEAD in a
  separate worktree or temporary directory. Never stash or check out in the user working tree.
- Every patch gets an independent AI review before the commit: a fresh agent, given the diff
  without your conclusions. Only the order depends on the patch size:

  - Small patches (wording, renames, style, version bumps): review first, then show the user.
  - Bigger patches (fixes, improvements, new behavior): show the user the diff and the proposed
    commit message first. Run the review only after the user agrees with the direction.
  - If the user says "commit" before the review ran, run it first, and commit only if it is
    clean. Otherwise report the findings.

- Commit only when the user says "commit", only your files, by path (`git commit -s <paths>`).
  "commit, next" means commit, then propose the next item.

## Commit Messages

- Write a short subject and a dense body of 2-4 lines without filler.
- Structure the body as background, problem, solution.
- Make the kind of change clear: fix (say what was broken), improvement (of what), or cleanup
  (say "no functional changes").
- No `Co-Authored-By` trailers or other AI attribution. Keep `Signed-off-by`.

## Communication

- When the user asks a question, answer it and stop. Do not edit files until asked.
- Ask before design choices.
- Verify a claim before reporting it as a fact: reproduce the bug, run the code, read the real
  output.
- Keep answers short. Lead with what the user needs to decide.

## Autonomy Limits

- Run read-only and test commands without asking.
- Never modify another repository without asking. Reading it is fine. When you find a problem in
  another project, or need a change there, write a self-contained task for an agent focused on
  that repository.
- Never push, force, reset, or delete branches without asking.

## Memory and TODO

- Keep the work plan and the TODO in the agent memory, never in the repository.
- The TODO holds only items that need an action. Remove items once they are done or need no
  action. Do not keep history there.
- When the user gives a new rule, record it in the memory right away.
