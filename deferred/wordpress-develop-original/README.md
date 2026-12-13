# wordpress-develop-original: deferred findings

Repository: a local clone of WordPress core (`wordpress-develop-original`) that holds the detached admin's PHP. It is
not pushed anywhere. The detached admin's PHP code is in `src/wp-includes/admin/`, its REST controllers are in
`src/wp-includes/rest-api/endpoints/class-wp-rest-admin-*`, and its tests are in `tests/phpunit` and `tests/e2e`.

## Where these came from

The detached admin was built in three steps from 17 to 24 November 2026: the platform (step 1), moving the admin's
includes into `wp-includes` (step 2), and the native pages in nine batches (step 3: settings, dashboard, comments,
posts, taxonomies, users, plugins and themes, themes and editors, tools and privacy, plus a test-infrastructure
batch). A fresh reviewer read each plan's whole branch. Findings graded Critical or Important were fixed before
merge. These are the Minor ones, deferred. The admin site's findings from the same reviews are in
[../speedyspec-admin/](../speedyspec-admin/README.md).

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
| [router-and-pages.md](router-and-pages.md) | page registry, menu, capabilities, redirect guard | 17 |
| [settings.md](settings.md) | native Settings pages | 7 |
| [dashboard.md](dashboard.md) | native Dashboard and screen assets | 7 |
| [comments-and-lists.md](comments-and-lists.md) | Comments page and list-table support | 32 |
| [posts.md](posts.md) | Posts, Pages, Media, Quick Edit | 13 |
| [users.md](users.md) | Users, Profile, Application Passwords, sign-in | 16 |
| [plugins-themes.md](plugins-themes.md) | Plugins, Themes, installs, editors, package code | 22 |
| [tools-privacy.md](tools-privacy.md) | Tools, Import, Export, Privacy | 9 |
| [platform.md](platform.md) | router version, bridge, translations, `wp-admin/includes` move | 11 |
| [tests.md](tests.md) | PHPUnit and end-to-end tests | 24 |
| [cleanup.md](cleanup.md) | the cleanup batch: work set aside by step 3 and the cut-over | 16 |
| [removal.md](removal.md) | step 5: what the removal deletes and keeps | 3 |
