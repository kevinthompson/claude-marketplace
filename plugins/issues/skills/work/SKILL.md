---
name: work
description: Work an issue from start to finish, whether it lives in Linear, in GitHub Issues or in a local Beads database. Use when asked to work on, pick up, continue or finish an issue, ticket or task, or given an issue ID or Linear URL to work, for example "work on <issue ID>", "work on <issue URL>", "pick up <issue ID>" or "continue <issue ID>".
argument-hint: <issue ID or Linear URL>
---

Work the issue named in `$ARGUMENTS` or the conversation until it is done, or until it needs a decision only the person can make. Work it in this session; never open a worktree for it, except to replace a removed one in step 11.

If `command -v issues` fails, tell the person to enable the `issues@kevinthompson` plugin, which bundles the CLI, or run `npm install -g github:kevinthompson/issues-cli#v1.7.0`, and stop.

Read a file in this skill's base directory only when its case comes up:

- `beads.md` when the tracker is `beads` (IDs like `notes-a1b`); it replaces the Beads parts of every step;
- `branch.md` in step 3 when the session didn't start in a linked worktree;
- `approval.md` in step 9 when `issues setting approval` prints `ask`;
- `merge-pull-request.md` in step 9 when `issues setting onApproval` prints `pull-request`, and in step 4 when the branch's pull request has review or failing checks.

**First response.** In a linked worktree (its folder isn't the first path `git worktree list` prints), make every read steps 1 to 4 need as parallel tool calls:

- `issues show <id> --json` (holds the comments, the first 100 oldest first, for Linear and GitHub; for GitHub also `pullRequests`);
- one shell command: `git worktree list | head -1; git log --oneline origin/main..HEAD; git diff --stat origin/main...HEAD`, plus `git status --porcelain` unless the folder is under five minutes old (`[ -n "$(find . -maxdepth 0 -mmin -5)" ]`);
- for Linear, `gh pr view --json number,state,url,isDraft,reviewDecision,headRefName` and `gh pr checks || true`, which print `no pull requests found` without a pull request.

Read the full diff, review comments or code only once the work needs them.

1. **Find the issue** in the tracker `issues tracker --json` prints; if that fails, show its output and stop. If `issues show` prints `<issue ID>: not found`, say so and stop. A GitHub issue's ID is `#<number>`.
2. **Check it can start.** If `blockedBy` lists an issue, or it waits on content or a decision only the person can provide, stop and ask.
3. **Get on the issue's branch.** In a linked worktree that is the current branch: use paths relative to it and never `cd` to its absolute path (only a command that must run in the main checkout, such as `bd -C <main checkout>`, names it). Otherwise follow `branch.md`. If the repository's guide (`AGENTS.md` or `CLAUDE.md`) says how to prepare a new worktree, do that before tests or the app, skipping what `worktreeSetup` in `issues.json` already did.
4. **Catch up.** With no commits ahead of `origin/main`, no uncommitted changes, no pull request and no issue comments, go straight to step 5. Otherwise summarize in a few sentences where the issue stands, including the pull request, and name the next action, then take it in the same turn, from whichever step below it belongs to, whether or not the person said to continue. Don't redo work or start a second branch. Stop only when the next action needs a decision or content from the person, or when nothing is left for this session to do, such as an open pull request that waits on review; say which it is and what it waits on.
5. **Mark it in progress** with `issues start <issue ID>` unless its `status` already is.
6. **Do the work.** Read the code named in Context and meet each acceptance criterion, following the repository's guide and the person's instructions for code and commits. With a test suite, test the critical paths: behavior whose failure would break the main workflow, lose or corrupt data, spend money or leak secrets; not copy, styling, configuration, or moves and renames. Work through to step 9 without stopping to approve commits or a pull request description. Stay in scope; record anything out of scope in an issue comment.
7. **Keep the issue current.** Record findings and decisions a later reader needs with `issues comment <issue ID> --body-file - <<'EOF'` (a quoted heredoc, not a scratchpad file).
8. **Verify.** Run every step in **Verification**, or without one, the tests covering the changed code and the linters on changed files. Report any failure with its output.
9. **Finish.** The issue is done exactly when its branch is merged into main. Commit remaining work, then check off criteria with one `issues check <issue ID>`, adding `--except <n>` for each left unchecked (`<n>` counts the body's unchecked items from 1); never edit the body by hand. Don't run checks under **Checks for the person**; when an older issue lists one as a criterion, leave it unchecked and say in an issue comment it wasn't run. Read `issues setting approval` (`ask`/`auto`) and `issues setting onApproval` (`merge`/`pull-request`), then:
   - **Review.** With `pull-request`, run step 1 of `merge-pull-request.md`.
   - **Approval.** With `ask`, follow `approval.md`; with `auto`, go on.
   - **Merge.** With `pull-request`, follow `merge-pull-request.md` from step 2. With `merge`, run `issues merge <issue ID>` from the session's checkout (in the main checkout it switches to main); if it refuses, say why and resolve it. It marks the issue done and pushes main per `pushAfterMerge`, so don't also run `issues status … done`. When it prints that main needs verifying, run **Verification** on main in the main checkout, then `issues merge --verified <issue ID>`; if verification fails, leave the issue open and report it.
   - Run `issues status <issue ID> done` only when the branch was merged some other way, such as on GitHub.
   - If the work proves wrong or unnecessary, run `issues status <issue ID> canceled` and say why in an issue comment.
   - **A decision, not code.** When the outcome is a recorded decision or finding (such as an unmerged prototype), write the issue comment recording it, then always ask for approval, even with `auto`, with the AskUserQuestion call from `approval.md` step 3: approving option `description` "Marks the issue done without merging the branch.", `preview` a few-line decision summary, details in your text before the call; "Not yet" as `approval.md` step 7. Once approved, run `issues status <issue ID> done` and go to step 10 with `--discarded`.
10. **Hand off.** Write an issue comment only for what the commits don't show (unchecked criteria, a resolved conflict, a deviation). Run `issues finish <issue ID>`, adding `--canceled` when the person canceled the work, `--discarded` for an unmerged decision issue, and `--checks-recorded` once a comment records that failing checks weren't the branch's fault. If it exits 1, resolve what it lists and rerun, or tell the person what's outstanding. If it succeeds:
    - **Clean up** before the final message, only when all of these hold: this is a background session (`[ -n "$CLAUDE_JOB_DIR" ]`), it is in a linked worktree, `issues finish` printed "Merged into", and the work wasn't canceled or `--discarded`. Run `issues cleanup <issue ID>` once: it exits right away and removes the worktree, its branch and this session once the session is done. If it refuses, don't rerun it; say in the final message what is left and why. When any of them does not hold, leave the worktree in place. Never remove a worktree any other way, and never force it.
    - **Final message.** Follow the output of `issues finish` exactly: a summary, with any cleanup refusal, may precede its block, nothing follows it, and ask no follow-up questions.
11. **More changes after finishing.** When the person asks for changes after approval was requested or `issues finish` ran, first run `issues status <issue ID> in-progress` unless `issues show` already says so; it also stops a cleanup that hasn't happened yet. If the worktree is gone, run both from the main checkout, then `issues worktree <issue ID>` there, which makes a new one on the issue's branch, and continue in the path it prints (EnterWorktree with `path`, or `cd`). If the branch is behind main, merge main into it. Make the change, and repeat steps 9 and 10. A question or thanks reopens nothing.
