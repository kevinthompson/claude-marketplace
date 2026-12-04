# Triaging Beads issues

Read this beside `SKILL.md` when the tracker is `beads`; it replaces the Beads parts of every step there.

- **Where it lives**: use the `bd` CLI in the main checkout, the first path `git worktree list` prints, with `bd -C <main checkout>`, since the database lives in its `.beads/` folder and a worktree has none. Beads keeps its database out of git, so triage makes no commit.
- **Before anything else**: run `issues auth beads`; if it fails, relay the problem and fix it prints, tell the person to run `/issues:config`, and stop.
- **Comments**: `issues show` doesn't hold a Beads issue's comments, so read them with `bd -C <main checkout> comments <id> --json`. Post them with `issues comment`, as on every tracker.
- **Blockers** are `blocks` dependencies, which `issues show` and `issues blockers` read and change as `SKILL.md` says, as on every tracker.
- **Priority and status**: Beads has priorities and a backlog, so step 7 asks both questions, and step 8 saves them with `issues priority` and `issues status`, which map Urgent, High, Medium, Low and None onto P0 to P4, and Todo and Backlog onto the statuses `open` and `deferred`. Leave an issue that is `in_progress` or `blocked` in its status unless the person asks to move it.
- **Canceling**: Beads has no canceled status; close the issue with a reason, `bd -C <main checkout> close <id> --reason "<why>"`, and record why in a comment.
