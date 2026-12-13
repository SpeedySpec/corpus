# speedyspec-platform: deferred findings

Repository: [SpeedySpec/speedyspec-platform](https://github.com/SpeedySpec/speedyspec-platform).

## Where these came from

### The admin API's shell

The admin API's shell (phase 2) added the screen, scripts and sites contracts and widened the admin and users
contracts (SpeedySpec/speedyspec-platform#64). One question about the admin contracts was left for the owner. Recorded
2026-12-07.

### The admin API's content routes

The content routes (phase 7) added the comments, links, dashboard and list-tables contracts and widened the admin,
posts, media and taxonomy contracts (SpeedySpec/speedyspec-platform#86). Their open findings are in
[content-contracts.md](content-contracts.md), and one about the screen entry's query is in
[admin-contracts.md](admin-contracts.md). Left out, because it was fixed before the merge: `CommentWriteError::Refused`
could not carry the error's data (it now has `data`). Recorded 2026-12-10.

### First releases of new contracts crates

The admin API's phases 5 to 7 gave each new contracts crate a one-off `release-as` for its first release. The
leftover settings are in [release-config.md](release-config.md). Recorded 2026-12-12.

## Index

| File | Area | Findings |
|---|---|---|
| [admin-contracts.md](admin-contracts.md) | `speedyspec-admin-contracts` | 1 open question, 1 finding |
| [content-contracts.md](content-contracts.md) | `speedyspec-wp-dashboard-contracts`, `-wp-users-contracts`, `-wp-media-contracts`, `-wp-taxonomy-contracts` | 3 |
| [release-config.md](release-config.md) | `release-please-config.json` | 1 |
