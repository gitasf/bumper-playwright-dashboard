# ADR 0005 — Writes to team-owned rows lock the team, then the project

- **Status:** Accepted, not yet implemented
- **Date:** 2026-12-24

Deleting a team or project cascades from parent to child, so a transaction that locks a child row first can deadlock with it. Transactions that write memberships, invites, member groups, projects, monitors or artifacts therefore go through one module that opens the transaction, locks the team, locks the project when the write is project-scoped, and reports a missing parent as a single "gone" result. The team lock alone is not enough: deleting one project takes the same shared team lock as other writers, so the two do not block each other.

## Considered options

- **Keep the written rule and call the lock helper by hand.** This is what we had. Several transactions missed it, and a lost lock was reported differently by each caller.
- **Lock everywhere, including ingest.** Rejected, see below.

## Consequences

- **Ingest does not take these locks.** It is the busiest write path, and the extra lock on every batch of results is not worth it for a rare collision with a deletion.
- **Retention does not take them either.** If a sweep loses to a deletion, the next sweep picks up whatever is left.
- A test scans the source for transactions that write these tables outside the module. Exceptions are listed there, each with a reason.
- Work that spans several teams, such as cleaning up a deleted user, locks all of those teams before writing. Background work that covers many monitors uses one transaction per monitor.
