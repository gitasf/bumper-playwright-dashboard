# Issue tracker: Jira

Issues and specs for this repo live in the Jira project `PE`. Use the Atlassian MCP connector for all operations. GitHub Issues is disabled here; pull requests stay on GitHub.

`PE` is shared with other codebases. **Every issue for this repo carries the `playwright-dashboard` label**, and every search filters on it. Older issues may lack it, so fetch by key when you have one.

Get the `cloudId` once per session from `getAccessibleAtlassianResources`. This repo is public: keep the Jira site URL and ticket contents out of committed files.

If the connector is unavailable, stop and say so. Don't file the issue elsewhere.

## Conventions

Operations marked † run through `executeRead` / `executeWrite`; the others are direct tools.

- **Create**: `createJiraIssue` with `projectKey: "PE"`, an `issueType`, and `labels` including `playwright-dashboard`.
- **Issue types**: `Bug` for something broken, `Task` for other work, `Epic` for a spec that will be split into tickets.
- **Read**: `getJiraIssue` with `view: "evidence"` (includes links), plus `listJiraIssueComments`†.
- **List**: `searchJiraIssuesUsingJql` with `project = PE AND labels = playwright-dashboard AND statusCategory != Done ORDER BY created ASC`.
- **Children**: set `parent` on create. An Epic's children are `Task`, `Story` or `Bug`; a Task, Story or Bug can only have `Sub-task` children.
- **Blocking**: `createJiraIssueLink`† with `linkType: "Blocks"`, `inwardIssue` = the blocker, `outwardIssue` = the blocked issue. An issue is unblocked when every "is blocked by" issue is Done.
- **Comment**: `addOrEditJiraIssueComment`.
- **Labels**: `editJiraIssue` **replaces** the whole list. Read the current labels, then send the full new set.
- **Status**: `transitionJiraIssue` with `targetStatus`. Statuses: Backlog, To Do, In Progress, In Review, Sign Off, Done. Sub-tasks have only To Do, In Progress and Done.
- **Close**: comment with the explanation, then move to Done. There is no "won't do" status, so a rejected issue is Done plus the `wontfix` label.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(`/triage` reads this flag.)_

A `PE-123` reference is a Jira issue; a bare `#42` is a GitHub PR.

## When a skill says "publish to the issue tracker"

Create a Jira issue in `PE` with the `playwright-dashboard` label.

## When a skill says "fetch the relevant ticket"

Read it as in **Read** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is one Epic with **child** issues as tickets.

- **Map**: an `Epic` labelled `playwright-dashboard` and `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: a `Task` with `parent` set to the map, labelled `playwright-dashboard` and `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`).
- **Frontier**: `parent = <map> AND statusCategory != Done AND assignee is EMPTY ORDER BY created ASC`, then drop any issue with an open blocker. The first left wins.
- **Claim**: assign the issue to the driving dev (`atlassianUserInfo` gives the account id), the session's first write.
- **Resolve**: comment with the answer, move to Done, then add a pointer (gist + issue key) under the map's `## Decisions so far`.
