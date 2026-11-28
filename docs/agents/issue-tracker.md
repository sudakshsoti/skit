# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues in `sudakshsoti/skit`. Use the `gh` CLI for all operations.

GitHub Issues came back on 2026-11-28, replacing Plane (project `SKIT`), whose API was too slow. Each moved item ends `Moved from Plane SKIT-<n>`; find one with `gh issue list --state all --search "SKIT-<n>"`. Done and cancelled Plane items were not moved and stay in Plane as history.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..." --project Backlog`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --comments`, filtering comments by `jq` and also fetching labels.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: `gh issue close <number> --comment "..."`

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

## Backlog board (GitHub Project)

Every open issue also sits on the cross-repo **Backlog** project: <https://github.com/users/sudakshsoti/projects/3>. Priority, size, status and session live there as project fields, not labels. A new issue must be added to the board when it is filed (on GitHub Free only homelab adds itself).

- **File and add**: `gh issue create … --project Backlog` (needs the `project` scope on the `gh` login: `gh auth refresh -s project`). For an existing issue, or when anything after the create failed: `gh project item-add 3 --owner sudakshsoti --url <issue url>` (safe to repeat), then set the fields. Never file a second copy.
- **Set a field**: get the item id with `gh project item-add 3 --owner sudakshsoti --url <issue url> --format json --jq .id`, then `gh project item-edit --project-id PVT_kwHOALeJyM4Bs8P2 --id <item id> --field-id <field> --single-select-option-id <option>`.

| Field | Field id | Options (id) |
| --- | --- | --- |
| Status | `PVTSSF_lAHOALeJyM4Bs8P2zhrH_9A` | Backlog `f75ad846` · Ready `61e4505c` · In progress `47fc9ee4` · Done `98236657` |
| Priority | `PVTSSF_lAHOALeJyM4Bs8P2zhrIAhw` | P1 urgent `d823b13c` · P2 high `98ae0a0a` · P3 medium `f1912b16` · P4 low `cf3a2c91` |
| Size | `PVTSSF_lAHOALeJyM4Bs8P2zhrIAh0` | XS ~15 min `6c6483d2` · S ~1 hr `f784b110` · M ~half day `7515a9f1` · L ~weekend `817d0097` (bigger: split it) |
| Session | `PVTSSF_lAHOALeJyM4Bs8P2zhrrV5g` | Session 1 `32d33c77` · Session 2 `d7ab1a8f` · Session 3 `e92c60ad` |

- **Status follows the triage label**: `needs-triage`, `needs-info` or none → Backlog; `ready-for-agent` / `ready-for-human` → Ready; being worked → In progress (at most 2 across the whole board); closed → Done (automatic). Closed beats everything, then In progress, then the label: never move an In progress item back just because its label says ready.
- **Order** is the manual row order in the board's **Plan** view; drag to reorder. There is no separate plan page.
- **Read the board**: `gh project item-list 3 --owner sudakshsoti --limit 500 --format json`.
- Parent/child = native sub-issues; blocked = native issue dependencies.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh pr list --state open --json number,title,body,labels,author,authorAssociation,comments` then keep only `authorAssociation` of `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, or `NONE` (drop `OWNER`/`MEMBER`/`COLLABORATOR`).
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Run `gh issue view <number> --comments`.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (`gh api` on the sub-issues endpoint). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). GitHub reports `issue_dependencies_summary.blocked_by` (open blockers only, the live gate). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Frontier query**: list the map's open children (`gh issue list --state open`, scoped to the map's sub-issues / task list), drop any with an open blocker (`issue_dependencies_summary.blocked_by > 0`, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then append a context pointer (gist + link) to the map's Decisions-so-far.
