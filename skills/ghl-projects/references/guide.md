# Projects, tasks and Help desk

Status: operations from the pinned official specs; a live read on 29 Dec 2026 returned
422 "Tasks Kanban is not supported when Tasks Kanban is disabled for this location" on a
new trial sub-account, so enablement is per location. Sources: official specs
`apps/v3/projects-v3.json`, `apps/v3/ticketing-v3.json`, `apps/notes.json`;
[Help desk in Labs](https://ideas.gohighlevel.com/announcements/help-desk-now-in-labs).

## Structure

- Projects: spaces > folders > lists > tasks (with subtasks, comments, statuses per
  space/list, a task can sit in extra lists, recurring tasks). Operations:
  `ghl hub operations --domain v3/projects` (also `projects`, `v4/projects`).
- CRM tasks and notes on a contact: `ghl hub operations "contact task"` and
  `--domain notes` / `v3/notes`.
- Help desk: ticket statuses, categories, priorities, tickets, customer replies,
  internal notes, activity and SLA under `v3/ticketing`. Labs feature on the $497 agency
  plan; agencies choose which sub-accounts see it.
- Scopes on a Private Integration: projects/workspace.*, projects/tasks.* (and the
  recurring and comment scopes), recurring-tasks.*, plus ticketing scopes for Help desk.

## Procedure

1. Read before writing: list spaces, then folders/lists, then tasks. Search tasks with
   `v3/projects:search-tasks` instead of walking every list.
2. A 422 about Tasks Kanban means the feature is off for the location: report it and
   point to the sub-account settings / Labs; do not retry blindly.
3. Create in the intended list, set status from that list's statuses, assign users that
   exist in the location (`users`), and add a comment with the source of the work.
4. Mirroring an outside tracker: keep a stable external id in the task description or a
   custom field so reruns update instead of duplicating.
5. Deleting spaces, lists, tasks or tickets and replying to customers on tickets need the
   user's yes.
