---
name: triage
description: Triage issues in Linear, in GitHub Issues or in a local Beads database, making each one small and actionable enough to hand to an agent. Use when asked to triage, groom, refine or review issues, the backlog or Linear's triage queue, for example "triage <issue ID>", "triage the backlog" or "let's triage".
argument-hint: [issue IDs, a status, or what to triage]
---

Bring the issues named in `$ARGUMENTS`, or picked as below, up to the bar `/issues:create` sets: each one is a self-contained hand-off, scoped to one branch and one pull request, that an agent holding only the issue and the repository could finish and know it had finished. Triage never adds labels to sort issues; the bar is the same for every issue.

1. **Find the tracker** as `/issues:create` step 1 does, with `issues tracker --json`.
   - **Every tracker**: reach it only through the `issues` CLI. Read an issue with `issues show <id> --json`, which prints the same fields on every tracker, among them its body, its unfinished blockers (`blockedBy`), the unfinished issues it blocks (`blocks`) and, for Linear and GitHub, its `comments`. Search the tracker's unfinished issues with `issues search <words>`. Step 8 says which command saves each change.
   - **GitHub**: GitHub has no priority or Backlog state, so skip the priority and status in steps 7 and 8, and leave the issue open and unassigned.
   - **Beads**: read `beads.md` beside this skill, which covers every Beads command triage uses.
   - **Ask only what is the person's to decide**: the scope (step 2), a product or creative decision or unclear intent (step 5), a split (step 6), canceling (step 4), and a conflict with someone's edit (step 8). Decide everything else yourself, save it without approval, and explain it in the report (step 9).
   - Step 3 of `../create/writing.md` is what an issue must contain; this skill doesn't restate it.

2. **Pick the issues.** With issue IDs or a scope in the arguments, triage those. Otherwise confirm the scope before reading any issue. Triaging is this skill's job, not a list: never assume the person means Linear's Triage state.
   - **Read lists with the `issues` CLI.** `issues scopes` prints the issue lists the tracker offers, as `<id> <label> <group>`, and `issues list <scope id>` prints the open issues in one, as `<id> <status> <title>`, or with `--json` in the tracker's issue shape; without a scope it prints the default list. Count and read lists only this way, never by rebuilding a list's filter with the tracker's own tools.
   - **A list is in context**, such as the one the issues panel shows, which the session's context names with its `issues list` command: count that list's issues with that command. Ask "There are <n> issues in <list>. What would you like to triage?" with the options **All issues** and **A different list**, and let the person type which issues they mean in the free-text answer.
   - **No list is in context**, or the person picks **A different list**: ask "Which issues would you like to triage?" with the lists as options, each with its count from `issues list`: for Linear, My issues (`mine`), the team's Triage state (`triage`) and the team's other open issues (`team`) by status; for GitHub and Beads, the one list's issues by status.
   - Triage the chosen issues oldest first.

   Work through the issues one at a time: finish each (steps 3 to 8) before starting the next.

3. **Read it in full.** The whole issue, its comments, its blockers and the issues it blocks. Note whether anyone has worked it yet: it has been worked when its status is in progress or later, its branch exists locally or on origin, or someone other than the person has commented on it or is assigned to it.

4. **Check it against the code.** Read the code its Context names, then:
   - **Already implemented**: search the code for the behavior it asks for, by concept, not only by its wording. If it's there, recommend canceling and say where it lives.
   - **Duplicates**: search the tracker's other unfinished issues for the same work with `issues search <words>`, trying the words another issue might use for it too. If one exists, recommend which to keep and cancel the other with a link to it.
   - **Stale context**: check that every file, function, command and issue ID it names still exists, and find where moved ones went.

   Report what you found in a few sentences before going on. When you recommend canceling, ask with AskUserQuestion whether to cancel the issue or keep it, putting the evidence in the canceling option's `preview`. If they cancel it, go to **Canceling** in step 8; otherwise go on.

5. **Settle what only the person can.** When the issue waits on a decision, content, or intent the code can't answer, interview the person now with focused multiple-choice questions (AskUserQuestion), a round at a time, until the issue can be written. Never invent creative or product content; when the person wants to leave it for later, name what's missing in the issue.

6. **Size it.** When the issue needs more than one branch or pull request, or has separable outcomes, propose a split: write a numbered list of each slice's title, goal and blockers in your response text, then ask the person to approve or adjust it with AskUserQuestion before writing anything, in one line that gives only the issue and the number of slices (for example "Approve splitting <issue ID> into three issues?"), with short option labels. Don't list or summarize the slices anywhere in the dialog: not in the question, the option descriptions or a `preview`. When the person asks for adjustments, write the whole revised list in your response text, then ask again the same way. Once approved, rewrite the original as the first slice in the steps below, and file the other slices here, before or after saving the original, as `../create/writing.md` says: run `issues context <words>` in the main checkout, then write each slice from its title, goal, blockers and what this triage settled for its Context, and file it with `issues create` as `writing.md` step 4 does, on every tracker, Beads included. A slice that depends on the original takes `--blocked-by <original ID>`, and one that depends on another new slice takes that slice's ID once `issues create` has printed it. When the original depends on a new slice instead, record that blocker on the original in step 8, with `issues blockers`.

7. **Rewrite it.** Bring the issue to the bar: testable acceptance criteria, Out of scope, Verification commands that exist, Context naming real code and the reason for the work, and correct blockers: the ones to add or remove that the work reveals, recorded as the tracker's own blockers, so any "Blocked by" line in the body goes. For a bug, the first acceptance criterion reproduces it: a test or command that fails before the fix and passes after.
   - **Priority**: for Linear and Beads, choose it relative to the tracker's other open issues, which `issues list --json` prints with their priorities, and note a one-line reason for the report.
   - **Status**: for Linear and Beads, choose `todo` when the issue is ready to start, and `backlog` when it still waits on something: an unfinished blocker, or a decision or content the person left for later. An issue in Linear's Triage state always leaves Triage. Leave an issue that is in progress or later in its status.
   - **Not yet worked** (step 3): rewrite the description itself.
   - **Already worked**, or others have commented: leave the description alone, since rewriting could erase what others rely on, and write a comment with what the rewrite would have changed. Skip the comment when there is nothing to add.
   - When you show the rewritten issue itself, write it straight into your reply as Markdown so the terminal renders it, never inside a code block or an HTML tag such as `<details>`, and set it off with horizontal rules.

8. **Save.**
   - **Status**: for Linear and Beads, set the status step 7 chose with `issues status <issue ID> <todo or backlog>`, which saves it through the tracker and tells any issues panel to refresh; skip it when the status doesn't change.
   - **Body**: on every tracker, save the full rewritten body, unless step 7 wrote a comment instead, with `issues edit <issue ID> --body-hash <bodyHash> --body-file - <<'EOF'`, the body on standard input in the quoted heredoc rather than in a scratchpad file, passing the `bodyHash` printed by the `issues show <id> --json` the rewrite was based on. It refuses, changing nothing, when the body changed since that read; then read it again, carry what changed into the rewrite and save with the new `bodyHash`. Ask the person only when the change conflicts with the rewrite, showing both versions.
   - **Blockers**: on every tracker, change them with one `issues blockers <issue ID> [--add <blocker ID>]... [--remove <blocker ID>]...`, which records each as a Linear blocking relation, a GitHub issue dependency or a Beads `blocks` dependency, keeps the issue's other relations and tells any issues panel to refresh; skip it when the blockers don't change. It refuses, changing nothing, an ID the tracker can't find or one to remove that doesn't block the issue; fix the ID and run it again.
   - **Priority**: for Linear and Beads, set the priority step 7 chose with `issues priority <issue ID> <urgent, high, medium, low or none>`; skip it when the priority doesn't change.
   - **Comments**: on every tracker, post each with `issues comment <issue ID> --body-file - <<'EOF'`, the comment on standard input in the quoted heredoc.
   - **GitHub**: leave the issue open and unassigned.
   - **Canceling** (already implemented, duplicate, or the person decides against it): run `issues status <issue ID> canceled` for Linear or GitHub, which closes a GitHub issue as not planned, or close a Beads issue as `beads.md` says, and record why in a comment, with a link to where it lives or the issue it duplicates.

9. **Report** when the queue is done: each issue triaged, with its ID, what changed (in the description, the blockers or a comment), and its priority and status, each with a short reason, so the person can correct any of it; then any new issues with their links and the assumptions they rest on, any existing issue that already covered a slice, as `../create/writing.md` step 5 says, and any canceled issues.
