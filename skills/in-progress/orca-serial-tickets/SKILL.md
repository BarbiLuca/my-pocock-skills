---
name: orca-serial-tickets
description: "Implement Linear tickets one at a time, each in its own Orca worker and worktree, merging every pull request on green CI before the next ticket starts."
disable-model-invocation: true
argument-hint: "A Linear parent issue (its ready-for-agent sub-issues) or a single issue, e.g. ASK-674 or ASK-685"
---

# Orca Serial Tickets

You are the **coordinator**. Each ticket goes to one Orca **worker**: a fresh Claude Code session in a fresh worktree, which takes the ticket from the first test to the merged pull request by following a fixed spec. Tickets run strictly one at a time, so every worker starts from a base branch that already holds the previous merge.

You own the queue, the spec of each worker, the answers to workers' questions, and the decision to stop. The worker owns the code, the pull request, and the merge. Nobody changes Linear states: merging the pull request closes the issue.

Load the Skill `orchestration` first and drive Orca with the CLI it resolves. Talk to the user in Italian.

## 1. Preflight

Each check ends the run with a message naming what failed.

1. **Spec template**: `~/.orca/templates/ticket-worker.md` exists. Note its six placeholders: `TICKET_ID`, `TICKET_TITLE`, `TICKET_FILE`, `BRANCH`, `BASE_BRANCH`, `MERGE_FLAG`.
2. **Permission rules**: no `permissions.ask` rule in `~/.claude/settings.json` or in the project's `.claude/settings*.json` matches `git push` or `gh pr merge`. An `ask` rule prompts in every permission mode, so each worker would wait on a person at push and at merge.
3. **Orca repo**: `orca repo list --json` lists the current repository. Keep its `id`, `worktreeBaseRef`, and `hookSettings`.
4. **Project check**: when the project's rules (`CLAUDE.md` and the files it points to) define a check to run before a run of tickets, run it and do what it says before building the queue.

## 2. Queue

1. Resolve the argument with `get_issue`, then name your worktree after that issue, so the run stands out in Orca's sidebar: `orca worktree set --worktree current --display-name "[Orchestrator] <ID>" --json`.
2. **Parent issue** (it has sub-issues): list them with `list_issues`, `parentId` = the parent, `fields: ["id", "title", "status", "statusType", "labels", "createdAt"]`. Keep those carrying the `ready-for-agent` label (the repo's mapping in `docs/agents/triage-labels.md`, when present) whose `statusType` is neither `completed` nor `canceled`. **Single issue**: the queue is that issue, unless it is completed or canceled.
3. Read each queued ticket's `relations`. Order the queue so every ticket follows the queued tickets that block it; break ties by creation date. A ticket blocked by an issue outside the queue that is not Done leaves the queue, named in the report.
4. Show the user the ordered queue, one line per ticket with the reason for its position, and ask one question: start, or change the order. Remind them in the same message that Orca's **New agents → Permissions** must be on **Approve for me**. This is the run's only routine question.

## 3. Project values

- **BASE_BRANCH**: the Orca repo's `worktreeBaseRef` without the `origin/` prefix; when it is empty, `gh repo view --json defaultBranchRef`.
- **MERGE_FLAG**: from `gh repo view --json mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed`. When only one method is allowed, take it. Otherwise follow the base branch's history: first-parent commits titled `Merge pull request #` mean `--merge`, else `--squash`.
- **Scratch directory**: the session scratchpad when the system prompt lists one, else `$TMPDIR`. Always an absolute path: the worker reads files from it.

## 4. One ticket

1. `git fetch origin <BASE_BRANCH>`.
2. **Ticket file**: `get_issue` with `fields: ["id", "title", "description", "gitBranchName"]`, then `list_comments`. Write `<scratch>/<ID>.md`: a `# <ID>: <title>` heading, the description, and every comment under `## Comments` with author and date. Copy the text verbatim: the file is the worker's spec and the review's spec source, so it carries Linear's words, never a summary.
3. **Worker spec**: copy the template to `<scratch>/<ID>-spec.md` and replace the six placeholders with a script (`BRANCH` is the issue's `gitBranchName`, `TICKET_FILE` the absolute path from step 2). Check that no `{{` is left.
4. **Start the worker**:

   ```text
   ORCA orchestration worker-start --spec-file <scratch>/<ID>-spec.md --task-title "<ID>" --worktree new-child --repo id:<repo-id> --name <id-lowercase> --base-branch origin/<BASE_BRANCH> --agent claude --json
   ```

   `new-child` nests the worker under your worktree in Orca's sidebar; its code still comes from `--base-branch`. Add `--model` only when the user named one. Keep the `dispatchId` and the worktree path from the receipt, then end your turn: Orca wakes you.

## 5. When Orca wakes you

- **Seam question**: the worker proposes the seams under test. Approve or amend them when the answer follows from the ticket and the project's written test rules (`CLAUDE.md`, the tests guide it points to); for a ticket that must not change behaviour, the seam is the existing tests, green before and after. Reply with `orca orchestration reply`.
- **Any other question**: same rule. When the answer does not follow from the ticket or the written rules, pass the question to the user verbatim with your recommendation, wait for their answer, and relay it.
- **Approval escalation** (a permission prompt only a person can allow): tell the user the exact command waiting, and keep waiting.
- **`worker_done` succeeded**: confirm with `gh pr view <url> --json state,mergeCommit` that the state is `MERGED`, then clean up: `orca orchestration worker-release --dispatch <id>`, then `orca worktree rm --worktree path:<worktree> --run-hooks --delete-branch` (the hooks run the repo's archive script). Start the next ticket at section 4.
- **`worker_done` failed, `stopReason`, `exited`, or `lost`**: stop the run. Keep the worktree and the branch as they are for inspection.

## Report

At the end, complete or stopped:

- per ticket: the pull request, the merge commit, and the worker's three-sentence summary;
- when stopped: the failure as the worker reported it, the worktree path, and the tickets left in the queue;
- every question passed to the user, with the answer;
- when the project's rules define something to prepare at the end of a run, prepare it and put its link first. Creating that Linear issue is allowed; ticket states still change only through the merge;
- when preflight found no `permissions.ask` rule for `git push` or `gh pr merge`, a reminder that the user may have removed them for this run and should restore them once no run needs them.
