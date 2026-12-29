# Writing and filing issues

`/issues:create`, `/issues:plan` and `/issues:triage` follow this once the person has settled what the work is. It needs the main checkout (the first path `git worktree list` prints) and what `issues context <words>` printed: the tracker, its labels and unfinished issues mentioning the work's words. Write one issue per distinct piece of work. Each issue is a **hand-off**: an agent holding only it and the repository must be able to finish the work and know it is finished.

The person settles what the work is and why; you supply everything findable. Don't re-ask what the conversation settled. When an unsettled choice would change an issue, pick the likelier option, say so in the issue, and list it as an assumption in the report.

1. **Use the tracker** only through the `issues` CLI: `issues create` (step 4), `issues show <id> --json` and `issues search <words>`. By the tracker's `kind`:
   - **`linear`**: file in the tracker's `team`; a project or milestone is a scope from `issues scopes`.
   - **`github`**: the labels `issues context` printed are the repository's.
   - **`beads`**: `issues create` writes to the main checkout's `.beads/` database from any worktree; it is outside git, so nothing is committed.
2. **Do the legwork** in as few turns as you can, as parallel tool calls, skipping what the session already read:
   - the repository's guide (`AGENTS.md` or `CLAUDE.md`), for what it lets an agent check;
   - the code the work touches, so Context names real files, functions and earlier decisions;
   - similar issues: link related ones by ID, and handle one that covers the same work as **Work that already has an issue** says. Search other words for the work with `issues search <words>`, which covers triage and backlog too;
   - Verification commands from the repository's Makefile, scripts or README, checking each exists;
   - which issues must finish first, including ones you are creating now.

   **Work that already has an issue.** Read a likely match in full with `issues show <id> --json`, comments included (for Beads, `bd -C <main checkout> comments <id> --json` prints them), then:
   - **An unfinished issue clearly covers the same work**: file nothing for it and don't ask. Post whatever the person said that its body and comments don't as one comment, with `issues comment <id> --body-file - <<'EOF'`; when there is nothing new, post no comment. Leave its body and status alone.
   - **It covers only part of the work**: do the same for that part, then file the rest as its own issue that refers to the existing one by ID, blocked by it only when the rest can't start until it finishes.
   - **You can't tell whether it is the same work** after reading it: ask the person, naming the issue's ID and title and what makes it unclear. This is the only case to ask about.
   - **The matching issue is finished** (done or canceled): never reopen it or comment on it. File the new work as its own issue that refers to it by ID.
   - When splitting an issue, the issue being split is not a match for its own slices.

3. **Write each issue.** It is finished when:
   - every acceptance criterion and Verification step is something an agent may run or observe under the guide: a test, a command's output, or named behavior in the running program when the guide allows trying it;
   - checks only the person can make go in a **Checks for the person** section as a plain list without checkboxes, never among criteria or Verification; omit the section when there are none;
   - criteria state only what this work must achieve. They don't restate the guide's standing rules (tests passing, linting, comments, version bumps) or Verification's commands, unless the issue needs something the guide leaves to judgment, such as a specific version bump;
   - for a bug, the first criterion reproduces it: a test or command that fails before the fix and passes after;
   - Out of scope names nearby work a reader might wander into;
   - Context points at the files, functions and helpers involved and gives what the code doesn't say: why, and any constraint behind it. Describe current behavior only where the reason or a constraint depends on it, since descriptions go stale;
   - when issues filed together touch the same code, Context names the sibling and which merges first, instead of describing code the sibling will change;
   - each paragraph and list item is one line, never hard-wrapped, since GitHub keeps line breaks.

   Creative and product content (story, dialog, art, names, copy) comes from the person: record what they gave, and where content is missing, say the person provides it.

   Scope each issue to exactly one branch and one pull request: it is finished when that branch merges into main, with nothing left over. Split work needing more branches, or with separable outcomes, into issues joined by blockers; never write criteria that wait on a later pull request.

4. **File each issue**, blockers first so later ones can name them, with one call each:

   ```
   issues create --json --title <title> --body-file - [--label <name>]... [--assign-me] [--blocked-by <id>]... [--scope <scope>] <<'EOF'
   <body>
   EOF
   ```

   It prints `{ id, url }` (`url` is null in Beads) and uses the tracker's default status.
   - **Title and body**: a short imperative title; a Markdown body in the quoted heredoc with **Context**, **Goal**, **Acceptance criteria** (a checklist), **Out of scope**, **Verification** and, when there are any, **Checks for the person**.
   - **Blockers**: `--blocked-by <id>` for each issue that must finish first, recorded as the tracker's own relation so `issues show` lists it; no "Blocked by" lines in the body.
   - **Labels**: `--label <name>` only from the labels `issues context` printed (a grouped Linear label is `group > name`); in Beads, only labels the person names. An unknown label or blocker makes `issues create` refuse and create nothing: fix it and rerun.
   - **Assignee**: `--assign-me` only when the person or destination says the issue is theirs. Beads has no assignees.
   - **Project and milestone** (Linear only): `--scope project:<project ID>` or `project:<project ID>:<milestone ID>`, from `issues scopes`, when the person or destination names one; any other scope is refused. Don't invent a branch name: Linear's `gitBranchName` is used when work starts.
   - **Priority**: only when the person or destination names one, set it afterwards with `issues priority <id> <urgent|high|medium|low|none>`. GitHub has no priority.
5. **Report** each issue's ID, title and URL (Beads has none), and every assumption the person should confirm. For each existing issue that covers some or all of the work, report its ID, title, URL and status, and what the comment added or that nothing was new, so the person can ask for a separate issue instead.
