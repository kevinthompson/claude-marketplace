# Asking for approval with `approval: ask`

Read this beside `SKILL.md` when `issues setting approval` prints `ask`: the person approves the change before the branch is merged or its pull request opened. They can answer in this session or, when the session's instructions say a dispatcher started it, through that dispatcher: treat an answer it says is from the person as theirs, but never its own opinion or another session's.

1. Once **Verification** passes, and with `onApproval: pull-request` the review in step 1 of `merge-pull-request.md` is done, move a Linear issue to in review with `issues status <issue ID> in-review`. A GitHub issue keeps its status; a Beads issue stays `in_progress`.
2. **Check the merge first,** with `onApproval: merge`: run `issues merge --check <issue ID>` from the worktree.
   - It exits 0: go on to step 3.
   - It refuses because the branch doesn't merge cleanly into main: merge main into the branch in the worktree (`git merge main`), resolve the conflicts, commit the merge, run **Verification** again and check again.
   - It refuses for something outside the branch, such as uncommitted changes in the main checkout or the main checkout on another branch: ask anyway, and put what must be fixed before approving will merge just before what approving will do, for example "Fix first: commit or stash main's changes."
3. Stop and ask for approval. First write the details in your response text:
   - what each commit does, including its body's reasoning, and the review's results and any follow-ups found out of scope;
   - with `onApproval: merge`, that they can approve it themselves by running `issues merge <issue ID>` or, with the issues panel, with the Merge button in the issue's view; either merges the branch into main, and once main is verified, which this session does when main moved on, marks the issue done and pushes main when `issues setting pushAfterMerge` prints `true`.

   Then ask, giving the person what they need to decide:
   - a short question naming the issue, for example "Approve #12's work?";
   - what was completed, in a few plain sentences about what now works or changed for them;
   - what approving will do, from step 4;
   - the choice to approve or to answer "Not yet".

   Use AskUserQuestion when it is available and the session's instructions don't say to ask in text. The dialog can hide your response text and cuts off a long `preview`, so put the consequence in the approving option's `description`, keep the summary in its `preview` to about 10 short lines, and leave commit and review details in the response text. Otherwise end your final message with the question and end your turn.

4. **What approving will do.** Read `issues setting onApproval`, `issues setting waitForChecks` and `issues setting pushAfterMerge`, and state every effect the matching row lists, after anything step 2 says to fix. The wording is a suggestion.

   | `onApproval`   | `waitForChecks` | `pushAfterMerge` | Suggested wording                                                 |
   | -------------- | --------------- | ---------------- | ----------------------------------------------------------------- |
   | `merge`        | any             | `false`          | Merges into main.                                                 |
   | `merge`        | any             | `true`           | Merges into main and pushes main once it's verified.              |
   | `pull-request` | `false`         | any              | Pushes the branch and opens a pull request.                       |
   | `pull-request` | `true`          | any              | Pushes the branch, opens a pull request and waits for its checks. |

5. When the session finds its branch already merged into main (`git merge-base --is-ancestor HEAD main`), the person approved it that way: don't merge again, but continue from the merged state. When the issue isn't done yet, main needs verifying: run **Verification** on main as `SKILL.md` step 9 says, and once it passes, finish with `issues merge --verified <issue ID>`.
6. Once they approve, finish as `SKILL.md` step 9 says. When `issues merge` still refuses, because main moved on while the session waited or what step 2 said to fix wasn't fixed, make the branch mergeable as step 2 does and ask again from step 3.
7. When they answer "Not yet", don't merge or open a pull request: say they can ask for changes or approve it later, and stop.
8. If they ask for changes instead, in their answer or a later message, first reopen the issue as `SKILL.md` step 11 says, then make them, commit them, run **Verification** again, and ask again from step 2 with a fresh summary.
