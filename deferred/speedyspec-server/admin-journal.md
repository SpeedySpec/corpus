# The admin API's offline journal

`speedyspec-admin-journal`, `speedyspec-admin-journal-sql`, `speedyspec-admin-journal-contracts` (in
speedyspec-platform), `speedyspec-php-runtime` (`journal.rs`). From ss-admin-api phase 5, merged as #219.

The journal lets the detached admin queue writes while it is offline. Each queued write is replayed as of when it was
made and merged field by field with what changed in the meantime. The decisions below were parked during the phase,
to be taken before the journal carries the routes they affect.

## Decisions to take before more routes use the journal

### Stored request bodies and results are plain text

- **Where:** `speedyspec-admin-journal-sql`, the journal table's body and result columns.
- **What happens:** an entry's request body and its route's answer are stored as they arrived. A route whose body
  carries a secret, such as filesystem credentials or a password field, would leave it in the table until the entry is
  purged. No route can opt out of being journaled.
- **Suggested fix:** before any route with secret fields is made mergeable, let a route opt out of the journal, or
  redact the fields it names before the entry is stored.

### The Unit of Work should use savepoints inside an open transaction

- **Where:** the replay's Unit of Work, which opens a transaction around one entry's merge, run and record.
- **What happens:** if a transaction is already open when an entry is replayed, the Unit of Work starts another one
  instead of nesting inside it. No route that writes through the Unit of Work is journaled yet, so nothing breaks today.
- **Suggested fix:** use a savepoint when a transaction is already open. Do it before the first route that writes
  through the Unit of Work becomes mergeable.

### No per-user cap on held entries

- **Where:** `speedyspec-admin-journal`, where entries are held for review.
- **What happens:** a user can hold any number of entries in `needs-review`, and held entries are never purged. A
  client that keeps sending conflicting writes grows the table without bound.
- **Suggested fix:** cap held entries per user, and answer with a new error code once the cap is reached. The code
  belongs in `speedyspec-admin-journal-contracts`, so this needs a platform release first.

### An ambiguous COMMIT can apply one entry twice

- **Where:** the replay's record step, when the outcome of the COMMIT is unknown (for example, the connection drops
  during it).
- **What happens:** the entry is recorded `refused`, though its write may have committed. When the client resends it,
  it is applied a second time.
- **Suggested fix:** after an unknown COMMIT outcome, re-read the entry's row and its effect before recording
  `refused`.

### A replayed entry finds its route by path

- **Where:** the server's replay, which matches the stored entry's method and path against the routes registered now.
- **What happens:** if a plugin has since registered a route at the same path, the plugin's route can run instead of
  the one the entry was written for.
- **Suggested fix:** store the route's identity with the entry, and refuse the replay when the route that matches now
  is a different one.

## What could not be checked

- **`features: ["journal"]` on a worker with a database, end to end.** Unit tests cover the router listing the journal
  when its route is registered, and the runtime test covers a worker without a database omitting it. The runtime probe
  for the positive case hit a PHP function redeclaration in the test harness, so it was never run.
- **Replaying `journal-signed-out-401` against a real admin API worker.** The scenario is covered by unit and
  integration tests, but has not been replayed against a MySQL-backed worker.

Recorded 2026-12-10, against main at dbc837a7.
