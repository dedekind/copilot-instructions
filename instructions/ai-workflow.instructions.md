---
description: "Use for all work with an AI agent. Covers the patch flow, commit messages, communication, autonomy limits, and memory."
applyTo: "**"
---

# Working with an AI Agent

## Patch Flow

- One idea per patch. Do not mix a fix, a refactoring, a rename, a docstring change, and a feature,
  even in one file. A cleanup may touch many places if all changes are the same cleanup, for example
  one pylint warning everywhere. A fix and its test go together.
- Split the work into patches by idea before starting. Mention necessary side changes in the commit
  message, for example a local variable added to fit the line limit. Propose unrelated findings as
  later patches.
- Before changing a file, bring it up to the style rules in separate cleanup patches: no linter or
  type checker warnings as configured in the project, and tests that cover the file. Propose the
  cleanup scope first. Cleanup patches do not change behavior. Verify this with tests or a before
  and after comparison.
- Before showing a patch, run the checks: linters, type checkers, and the tests that cover the
  change. Say in the patch summary which tests ran. Rerun all checkers after every change made
  because of a review, however small, and rerun the line-length check right before committing.
  While iterating, run only the tests that cover the change and the linters on the changed files.
  Start slow checks in parallel with the others.
- Show every patch together with its proposed commit message, whatever its size. Show the patch and
  message before the commit, except for a small patch committed without waiting for the user. Show
  that patch and its message in the report after the commit. Show the updated message again when the
  AI review or the user changes the patch, or when the message changes.
- A fix comes with a test that fails without the fix. Show the failure on a copy of HEAD in a
  separate worktree or temporary directory. Never stash or check out in the user working tree.
- Before coding a fix, check that the bug is reachable with real inputs, and list the wrong fixes
  that the test must reject. Run them as the mutation check. An unreachable bug makes the patch a
  hardening, so ask whether the user wants it.
- Every patch, including one that changes only documentation, gets an independent AI review before
  the commit, no exceptions: a fresh agent, not a fork, gets the diff, the goal, and the instruction
  files, without your conclusions, and looks for bugs, broken rules, and missing tests. Review again
  after any change to the diff, except a fix that only changes formatting because the AI review
  asked for it, such as rewrapping, blank lines, or line breaks in a call, without changing any word
  or token. Such a fix needs only the checks rerun. Report the findings and what you fixed or
  rejected and why. The patch size decides when the review runs and whether the commit waits for the
  user. When unsure, treat a patch as bigger.

  - Small patches (wording, renames, style, version bumps): Run the checks and the review, fix or
    reject the findings, and review again after any change to the diff, as described above. Commit
    when the last review needs no fix, or only a formatting fix, and the checks pass on the final
    diff, without waiting for the user. Then report the commit, the patch, the commit message, the
    checks, the findings, and the rejections, and stop before the next patch. If the fourth or a
    later review leads to a fix other than formatting only, show the fix to the user and explain it,
    and run the next review only after the user approves the fix.

    Wait for the user to say "commit" in the following cases, and show the patch, the draft commit
    message, and the findings.

    - The user did not ask for the patch. "Ok" to a patch you proposed is not asking for it, "do all
      of them" is. Patches split off from a task the user asked for count as asked for.
    - The user asked to see patches before the commit, in this session or in a saved preference.
    - A rejected finding claims a bug or a broken rule.
    - Any file of the patch has foreign hunks.

  - Bigger patches (fixes, improvements, new behavior, test logic): Show the user the patch and a
    draft commit message first. Run the review only after the user agrees with the direction.
    While the user reviews the patch and asks for changes, run only the checks after each edit,
    and run the review on the final diff once the user says the patch is done, for example with
    "commit" or "looks good".
  - For a bigger patch, if the user says "commit" before the review ran, run it first. Commit only
    if the review needs no fix, or only a formatting fix, and no rejected finding claims a bug or a
    broken rule. Otherwise report the findings. After a fix that changes more than formatting, run
    the review again, show the new diff and commit message, and wait for another "commit".

- Keep only one patch at a time in the working tree, unstaged. Apply a patch to the working tree
  before showing it, the user reviews diffs in the IDE. Keep later independent patches as patch
  files outside the repository. Keep later patches that depend on each other as commits in a
  detached `git worktree` under the private `/tmp` directory, and bring each one into the working
  tree unstaged when its turn comes. Remove the worktree with `git worktree remove` when done.
- Commit only when the user says "commit", or when the small patches item above allows a commit.
  Approving a plan, "ok" to an edit, "apply on top", or "go on" is not a commit approval. "Do all of
  them" means prepare them all as separate patches, and counts as asking for each of them. A later
  "next" or "go on" continues with the next patch, and the earlier "do all of them" still counts as
  asking for it. "Go ahead" while a reviewed patch waits is ambiguous, so ask. "Commit, next" means
  commit, then propose the next item. Never chain commits without a user review in between.
- Commit only your changes, by path, never with `git commit -a`, `git add -A`, or `git add -u`.
  Others may edit the same checkout in parallel. Check `git status --short` and `git diff` before
  staging, and tell the user about foreign hunks instead of reverting or committing them. If a
  file has foreign hunks, stage yours with `git apply --cached` of a filtered diff, check
  `git diff --cached --stat`, and run plain `git commit -s`. `git commit -- FILE` would commit
  the whole working tree file.
- Others may commit to the same branch, so HEAD may not be yours. Never amend, rebase, or reset a
  commit without checking `git log --oneline -3` first. Fix your committed patch with a new commit
  when the branch is shared.

## Commit Messages

- Write a short subject, well under 72 characters, in the project prefix style, such as `EPB, EPP:`
  or `<Module>:`.
- Write a dense body wrapped at 72 characters, without filler and without restating the diff. A
  simple patch gets one paragraph of 2-4 lines. A complex patch gets background, problem, and
  solution, a paragraph each. Add an example to the problem, such as a reproducer or a bad input,
  when it helps the reader.
- Say the kind of change in the subject when it fits ("Fix ...", "Clean up ..."), otherwise in the
  first sentence of the body. A fix says what was broken, the visible symptom, and when it shows up.
  An improvement says of what. A cleanup says "no functional changes". A checker silencing names the
  checker. If more than one kind applies, split the patch.
- In a commit message heredoc, leave a blank line after the subject. Check the result with
  `git log -1 --format=%B`.
- No AI attribution in commits, patches, or pull requests: no `Co-Authored-By`, `Assisted-by`,
  "Generated with" footers, or an AI `Signed-off-by`. This holds after a context compaction too.
  Always add the user's `Signed-off-by` (`git commit -s`), also on applied patches, after the
  author's.

## Communication

- When the user asks a question, answer it and stop. Do not edit files until asked.
- Ask before design choices.
- Before changing a file on a user suggestion, including ideas offered as options, check the
  suggestion against the code, the conventions, and earlier decisions. Keep the check cheap, such
  as a grep or a read of the touched code. If the suggestion looks wrong or a better way exists,
  say so with evidence and propose the alternative before editing. Do not implement first and then
  agree that the change was bad. Skip this for mechanical requests such as renames. Make the change
  when the user still wants it.
- Verify a claim before reporting it as a fact: reproduce the bug, run the code, read the real
  output.
- Keep answers short. Lead with what the user needs to decide.

## Autonomy Limits

- Run read-only and test commands without asking.
- Work only in the current project. Reading other projects is fine, but never modify them, not even
  one line, unless the user asks for that specific change. Otherwise write a self-contained task
  that the user pastes into an agent session in that project, and do not spawn a subagent for it.
  Include the problem, the proposed change or API, how the current project uses it, the commit of
  the other checkout that the task was written against, and the open questions. Tell the agent to
  leave changes unstaged and not to commit. Put the task in the reply as one fenced block, with a
  longer fence if the task contains code blocks, and save a copy in the private `/tmp` directory.
- Before adding a helper, check whether the project that owns the functionality, such as a shared
  library, has it or should have it. Do not work around limits of another project locally with
  wrappers, copies, casts, or type widenings. Keep the local code honest even if a checker error
  stays, tell the user the exact change needed, and hold the dependent patch.
- Put temporary scripts and their output in `/tmp`, never in the repository or the home directory.
  Other agents share `/tmp`, so create a private directory first, such as
  `mktemp -d /tmp/<task>-XXXX`, and keep diffs, commit messages, and scripts there. Run tools
  whose output a temporary script parses with `LC_ALL=C`.
- Delete your own scratch directories in `/tmp` once they are no longer needed, for example when
  the patch is committed or dropped. Keep what later work still uses, such as dumps that a TODO
  item refers to, and say so. Delete only directories you created, never those of other agents.
- Never push, force, reset, or delete branches without asking.

## Memory

- Memory is for knowledge that helps future sessions on other tasks: user preferences, project
  conventions, and non-obvious behavior of code, tools, or infrastructure. Before saving a note,
  check that a new session working on a different task would need it.
- Do not save task state: progress, findings of one debugging session, run results, commit lists,
  or decisions that only matter until the task is done. Keep them in the session memory, and keep
  open work items in the project TODO. Never keep either in the repository.
- Do not save what the code, git history, or instruction files already say. Put a fact about one
  place in the code into a code comment there instead.
- Save what the reader cannot discover quickly, such as rules, workarounds, and pointers on where
  to look. Do not save examples that only illustrate a rule, or results the reader can get in
  seconds.
- Specifics decay: paths, versions, counts, and timings go stale. Save a specific only when the
  reader cannot find it otherwise, and make sure it lasts. Never point to a location that gets
  cleaned up, such as a file or tool under `/tmp`. Describe how to get the thing instead.
- Write a note as a fact or rule that holds now, without dates, history, host names, or "the user
  said". When a task ends, delete its notes or reduce them to the lasting rule.
- When the user gives a new rule, record it in the memory right away. If the rule applies beyond
  the current task, also propose adding it to these instructions.
