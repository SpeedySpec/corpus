# speedyspec-server: deferred findings

Repository: [SpeedySpec/speedyspec-server](https://github.com/SpeedySpec/speedyspec-server).

## Where these came from

### The data-and-options port

The data-and-options port to Rust ran as eight plans, merged as #12 to #19 in November 2026. A fresh reviewer read
each plan's whole branch. Findings graded Critical or Important were fixed before merge. These are the Minor ones,
deferred.

Seven of the original 72 were fixed afterwards in #25 (SpeedySpec/speedyspec-server#25), so they are not listed
here:
- `SqlCache`'s duplicate `add` inside a PostgreSQL transaction (not a bug: the store already uses savepoints).
- SQLite writing to the file on every open.
- SQLite refusing MySQL's `LIMIT o, 18446744073709551615`.
- `FileCache` locks inside the group directory, and reads that removed expired files without the lock.
- `KvCache` increment and decrement races.
- A failed `settings_put` being lost silently.
- No cross-process test of transients on the persistent object cache.

One more is left out: it concerned the wording of a review ledger that has since been deleted, not the code.

Recorded 2026-11-21. Each finding was written at review time; where later code changed part of one, the text says
what is still true.

### The kses port

The kses port (#50, #52, #53, #58) had its own final review. Its six Minor findings, and the speed goals it has
not yet met, are in [kses.md](kses.md).

### The text formatting port

The port of `formatting.php` (#33, #38, #48, #54, #59, #68, #79) ran as six plans, each with its own final review. Its
Minor findings, the functions left to port later, `the_content` still fired from PHP, and the speed goals not yet
met are in [text-formatting.md](text-formatting.md). Recorded 2026-11-22.

### The WP-Cron port

The port of `cron.php` and `wp-cron.php` (#78, #80, #86, #88) ran as four plans: options in the runtime worker, the
scheduling API, the runner, and the server's scheduler. A fresh reviewer read each plan's whole branch; Critical and
Important findings were fixed before merge. Its 32 open Minor findings, 27 from the port and 5 from multisite cron
(#110), are in [wp-cron.md](wp-cron.md). Recorded 2026-11-23, checked against main after #110.

### The Secrets API

The Secrets API (#177, #178, #180, with the CI fix in #181) ran as three phases, each with its own final review. Its
Minor findings and smaller follow-ups are in [secrets-api.md](secrets-api.md). Recorded 2026-12-01.

### The server's own plans

The server itself was built from seven plans in November 2026: the server foundation (merged before #1), managed
releases (#1), the keeper and socket handoff (#2), the cluster (#3), the PHP foundation (#4), the PHP runtime and admin
gate (#6), and the release pipeline (#11). A fresh reviewer read each plan's whole branch. Findings graded Critical or
Important were fixed before merge; the Minor ones were deferred, and are listed in the files below. A few more were
found on 2026-11-21 while releasing server 0.1.1, and are recorded with them.

Recorded 2026-11-21. Each finding was checked against main at 0d398a3. Where later code changed part of one, the text
says what is still true. Findings fixed or ruled on since are left out and listed below.

Left out, because they were fixed or ruled on:

**Fixed:**

- A session check in flight across a sign-out or changes poll could re-insert a stale answer: fixed with the forget
  counter in #10 (SpeedySpec/speedyspec-server#10).
- `acquire_internal` could respawn a worker in a tight loop when spawning failed fast: start backoff added in #10.
- The default `maintenance_apps` included the gate app, so site maintenance could not be ended from the admin: since
  #10 the gate app and every app behind the gate are never put in site maintenance (signed-in admins are exempt).
- Workers inherited the server's whole environment: since #6 a worker gets only an allowlist of the server's
  environment plus its app's own (`WORKER_ENV_ALLOWLIST`). The quotes part of that finding is still listed.
- A request routed to the old handler just before a retire got 503: since #6 a draining pool keeps lending idle
  workers for a grace period (`DRAIN_GRACE`, 1 s).
- PHP callback values converted PHP to Rust to PHP: #5 passes zvals through. The eval part of that finding is still
  listed.
- Connect and params write were not under the request deadline, and a leftover `ended` variable: both fixed in passing
  by the PHP foundation's I4 restructure, before #4 merged.
- `docs/cluster.md` read as absolute fencing: it now says "The fencing is not absolute" and explains the late-write
  window (#3).
- Release pull requests opened with `GITHUB_TOKEN` did not run CI before merge (release pipeline M9): since #27
  release-please uses `RELEASE_TOKEN`, and CI ran on release pull request #31. The README still describes the old
  token; that is listed in release-pipeline.md.
- Part of the control socket finding (managed releases M6): the socket is now bound under a staging name and made
  owner-only before it appears at its real path. What remains is listed in keeper-and-handoff.md.
- Part of release pipeline M5: the release build now runs `check-no-php-in-server.sh`. What remains is listed.

**Ruled by the owner:**

- Runtime trials need `keep >= 2` for the runtime app: the config must not check it; prune now keeps a trial's
  fallback instead (#10).
- Runtime trials use wall-clock time, so a clock step can shorten or lengthen a trial: accepted, as long as workers
  are recreated and no zombies are left.

**Not carried:**

- "Missing tests noted by the reviewer beyond those added in the fix pass" (cluster plan): the review did not name the
  tests, so there is nothing specific to record.

### The admin API's shell

The admin API's shell (phase 2: #205, #208, #210) left two questions for the owner, about release preparation and
booting the prepared WordPress fork. They are in [admin-api-shell.md](admin-api-shell.md). A release pull request
merged from a stale snapshot during that phase is recorded in [release-pipeline.md](release-pipeline.md). Recorded
2026-12-07.

### The admin settings screens

The admin settings screens and the Settings API (ss-admin-api phase 3) merged as #227 in December 2026. The final
review's Important findings and eight Minor ones were fixed before merge. [admin-settings.md](admin-settings.md) has
the rest: the Minor findings judged able to wait, the gaps against WordPress found while building, and what the final
review could not check. Recorded 2026-12-09, against main at 5031f96b.

### The offline journal

The admin API's offline journal (ss-admin-api phase 5) merged as #219 in December 2026. Five decisions were parked
during the phase, to be taken before the journal carries the routes they affect: secrets in stored bodies, savepoints
in the Unit of Work, a cap on held entries, an ambiguous COMMIT, and matching a replayed route by path. They are in
[admin-journal.md](admin-journal.md), with the two checks that could not be run. Keeping ureq below 3.6, decided while
fixing main for the same merge, is in [release-pipeline.md](release-pipeline.md). Recorded 2026-12-10.

### The admin API's content routes (phase 7)

The content routes for posts, media, terms, comments, links and the Dashboard (ss-admin-api phase 7) merged as #261
in December 2026, with their contracts in SpeedySpec/speedyspec-platform#86. Each task had its own review, and the
whole branch had three reviews, one fix wave and scoped re-reviews. [admin-content.md](admin-content.md) has the
follow-ups outside the phase, the parked differences from WordPress, the root-relative URL change's loose ends, and
the review findings still open. [admin-content-adapters.md](admin-content-adapters.md) has what each route waits on
and what the PHP adapters that bind those areas must do. The contract findings are in speedyspec-platform's
deferred findings. Recorded 2026-12-10, against main at dbc837a7.

Left out, because they were fixed before the merge: `CommentWriteError::Refused` now carries the error's data; a
thrown bulk failure now wins over a captured redirect; translated formats in posts and media go through PHP's
`sprintf`; the empty tag delimiter in the terms search; the `id == 0` short-circuit in the term update; and 32
smaller review findings (fakes, docs, test gaps and unreachable arms) that later tasks or the fix wave closed.
Process notes (tests not run red first, report counts) are not carried. Seven minor notes could not be matched to code
at main (a moved line, an order already changed, two bench docs since rewritten, and three judged negligible at
review), so they are not carried either.

### The admin API's connected installations

The admin API's phase 6 (connected installations) merged as #214, #235, #258, #265 and #271. Its final whole-branch
review's Critical and Important findings were fixed in #271. What was left for later on purpose, and the clippy
failures on main seen during the phase, are in [admin-connected-installations.md](admin-connected-installations.md).
Recorded 2026-12-12.

## Index

| File | Area | Findings |
|---|---|---|
| [data-layer.md](data-layer.md) | `speedyspec-data`, `-data-query`, `-data-uow`, `-data-mysql` | 9 |
| [wpdb.md](wpdb.md) | `speedyspec-wp-db`, `-wp-db-php` | 11 |
| [cache-and-object-cache.md](cache-and-object-cache.md) | `speedyspec-cache-*`, `-php-serialize`, `-wp-object-cache*` | 11 |
| [options-api.md](options-api.md) | `speedyspec-wp-options*` | 10 |
| [sqlite-engine.md](sqlite-engine.md) | `speedyspec-data-sqlite`, `-data-translate` | 6 |
| [postgres-engine.md](postgres-engine.md) | `speedyspec-data-postgres` | 6 |
| [nosql-and-direct-stores.md](nosql-and-direct-stores.md) | `speedyspec-data-valkey`, `-data-redb`, `-data-file`, `-cache-file` | 5 |
| [persistent-cache-transients-network-options.md](persistent-cache-transients-network-options.md) | `speedyspec-wp-options*`, `-wp-object-cache` | 7 |
| [http-and-static.md](http-and-static.md) | `speedyspec-server-presentation`, `-server-static`, `-server-domain`, `-server-app` | 7 |
| [releases.md](releases.md) | `speedyspec-server-app`, `-server-infra-fs`, `-server-infra-http`, `-server-infra-minisign` | 7 |
| [keeper-and-handoff.md](keeper-and-handoff.md) | `speedyspec-server`, `-server-handoff` | 15 |
| [cluster.md](cluster.md) | `speedyspec-server-app`, `-server-infra-fs`, `-server-infra-kubernetes`, `deploy/kubernetes` | 10 |
| [php-runtime-and-pool.md](php-runtime-and-pool.md) | `speedyspec-php`, `-php-runtime`, `-server` (`php/`) | 14 |
| [admin-gate-and-maintenance.md](admin-gate-and-maintenance.md) | `speedyspec-server-gate`, `-server-presentation` | 3 |
| [release-pipeline.md](release-pipeline.md) | `.github/workflows`, `scripts/release-*`, `README.md` | 11 |
| [tests-and-deploy.md](tests-and-deploy.md) | `speedyspec-server` and `-server-infra-fs` tests, `deploy/kubernetes` | 4 |
| [kses.md](kses.md) | `speedyspec-wp-kses*`, `-wp-html-syntax` | 6, plus 2 speed goals |
| [text-formatting.md](text-formatting.md) | `speedyspec-wp-text*`, `-wp-html-split`, `compat/formatting` | 42, plus 3 follow-ups and 3 speed goals |
| [unified-operation-api.md](unified-operation-api.md) | `speedyspec-operation*`, `-transport*`, `-rest*`, `-xmlrpc*`, `-abilities*` | 68 |
| [secrets-api.md](secrets-api.md) | `speedyspec-secrets*`, `-php-runtime` (`secrets.rs`) | 16 |
| [wp-cron.md](wp-cron.md) | `speedyspec-wp-cron*`, `-php-runtime`, `-runtime-contract`, `-server` (`php/cron.rs`) | 32 |
| [admin-api-shell.md](admin-api-shell.md) | `speedyspec-admin`, `-admin-php`, `-php-runtime` | 2 open questions |
| [admin-settings.md](admin-settings.md) | `speedyspec-admin-settings`, `-admin-privacy`, `-wp-settings*` | 9 behaviour, plus tidy-ups, tests and checks |
| [admin-journal.md](admin-journal.md) | `speedyspec-admin-journal*`, `-php-runtime` (`journal.rs`) | 5 decisions, plus 2 checks |
| [admin-content.md](admin-content.md) | `speedyspec-admin-posts`, `-media`, `-terms`, `-comments`, `-links`, `-dashboard`, `-admin-content*`, `-admin-parity` | 5 follow-ups, 4 behaviour, 3 URL, 2 tooling, 4 bench, 62 review |
| [admin-content-adapters.md](admin-content-adapters.md) | `speedyspec-php-runtime`, `-admin-php`, the content areas' adapters | 1 binding, 11 adapter lanes |
| [admin-connected-installations.md](admin-connected-installations.md) | `speedyspec-admin-members*`, `-admin-php`, `-admin-rest`, `-front-wire`, `-php-front`, `-php-runtime` | 3 security, 2 gaps, 2 contracts, 1 check |
