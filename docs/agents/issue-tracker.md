# Issue tracker: GitHub (`pcsontos/issue-tracker`)

Issues and specs for this repo live in the private **`pcsontos/issue-tracker`** repository as GitHub issues.
Every issue belonging to this project MUST carry the **`project-scholarsome`** label.
Always pass `-R pcsontos/issue-tracker` to all `gh issue` commands.

## Conventions

- **Create an issue**: `gh issue create -R pcsontos/issue-tracker --label "project-scholarsome" --title "..." --body "..."`. Use a heredoc for multi-line bodies, and always include `--label "project-scholarsome"` alongside any triage/wayfinder labels.
- **Read an issue**: `gh issue view <number> -R pcsontos/issue-tracker --json number,title,body,labels,comments`.
- **List issues**: `gh issue list -R pcsontos/issue-tracker --state open --label "project-scholarsome" --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with additional `--label` and `--state` filters as needed.
- **Make an issue a sub-issue of a parent**: `gh issue create -R pcsontos/issue-tracker --label "project-scholarsome" --parent <parent> ...`, or `gh issue edit <parent> -R pcsontos/issue-tracker --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/pcsontos/issue-tracker/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Comment on an issue**: `gh issue comment <number> -R pcsontos/issue-tracker --body "..."`
- **Apply / remove labels**: `gh issue edit <number> -R pcsontos/issue-tracker --add-label "..."` / `--remove-label "..."` (never remove `project-scholarsome`)
- **Close**: `gh issue close <number> -R pcsontos/issue-tracker --comment "..."`

## Pull requests as a triage surface

**PRs as a request surface: no.**

## When a skill says "publish to the issue tracker"

Create a GitHub issue in `pcsontos/issue-tracker` with `--label "project-scholarsome"`.

## When a skill says "fetch the relevant ticket"

Read it from `pcsontos/issue-tracker` as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets in `pcsontos/issue-tracker`.

- **Map**: a single issue labelled `project-scholarsome` and `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create -R pcsontos/issue-tracker --label "project-scholarsome,wayfinder:map"`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `project-scholarsome` and `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh api --method POST repos/pcsontos/issue-tracker/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/pcsontos/issue-tracker/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). GitHub reports `issue_dependencies_summary.blocked_by` (open blockers only, the live gate). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Frontier query**: list the map's open children (`gh issue list -R pcsontos/issue-tracker --state open --label "project-scholarsome"`, scoped to the map's sub-issues / task list), drop any with an open blocker (`issue_dependencies_summary.blocked_by > 0`, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: `gh issue edit <n> -R pcsontos/issue-tracker --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> -R pcsontos/issue-tracker --body "<answer>"`, then `gh issue close <n> -R pcsontos/issue-tracker`, then append a context pointer (gist + link) to the map's Decisions-so-far.
