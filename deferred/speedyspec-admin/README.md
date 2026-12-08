# speedyspec-admin: deferred findings

Repository: [RespiteStudio/speedyspec-admin](https://github.com/RespiteStudio/speedyspec-admin). The admin site: a
Node proxy (`server/`), the page modules and components (`site/`), tests (`test/`) and scripts (`scripts/`).

## Where these came from

The detached admin was built in three steps from 17 to 24 November 2026: the platform (step 1), moving the admin's
includes (step 2), and the native pages in nine batches (step 3). A fresh reviewer read each plan's whole branch.
Findings graded Critical or Important were fixed before merge. These are the Minor ones, deferred. The WordPress
side's findings from the same reviews are in [../wordpress-develop-original/](../wordpress-develop-original/README.md).

Recorded 2026-12-08. Each finding was written at review time; later batches may have changed some.

Left out, because they are about documents, plans and process, not code:

- Wording and layout of a spec paragraph, a review ledger (numbering that collides, rows missing from a recon table),
  a plan's Global Constraints line, and a report whose claim a reviewer found wrong.
- Test-first order: no end-to-end case was seen failing first, and some specs were written after the code.
- A commit message that describes another commit's lock, and a commit that is not bisect-clean (a squash merge hides
  both).
- Checklist and audit text: duplicate or garbled rows, citations that point at the wrong case, test names named in a
  checklist but not checked, and a "each row appears once" claim that is not true.
- Disk use of PHPUnit group runs by other sessions' builds.
- Review items that were too short to state ("warnings", "docblock pattern names").
- Deliberate and ruled choices: the script translations list that includes the privacy tools page on purpose, and
  the heading object against the brief's string, accepted.
- Findings that named other tasks only to carry them to a later task's notes.

Nothing was dropped as already fixed: the repositories were not searched long enough to be sure of any, so when in
doubt a finding was kept.

## Index

| File | Area | Findings |
|---|---|---|
| [proxy.md](proxy.md) | `server/` | 9 |
| [shell-and-router.md](shell-and-router.md) | shell, page host, stylesheets, router | 13 |
| [components.md](components.md) | `site/` components, styles | 16 |
| [strings-and-translations.md](strings-and-translations.md) | `scripts/` string scanning, POT | 7 |
| [tests.md](tests.md) | `test/` | 10 |
| [decisions.md](decisions.md) | open decisions for the owner after the cut-over | 3 |
| [cleanup.md](cleanup.md) | the cleanup batch: work set aside by step 3 and the cut-over | 8 |
