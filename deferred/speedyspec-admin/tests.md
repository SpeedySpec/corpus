# Tests

Jest and Node tests in `test/` and test helpers, for the admin site.

## `static.test` uses `URL.pathname`, not `fileURLToPath`

- **Where:** the static file test.
- **What happens:** paths with spaces or on Windows are read wrongly.
- **Suggested fix:** use `fileURLToPath`.

## The negative-cache cap has no test

- **Where:** the proxy tests.
- **What happens:** the 1000-entry limit is unproved.
- **Suggested fix:** add a test.

## The proxy's no-secret guard can pass with nothing logged

- **Where:** `test/proxy.test.mjs`.
- **What happens:** it never asserts that anything was logged, so a renamed `logger` option or a missing log line
  makes it pass vacuously.
- **Suggested fix:** assert `logged.length > 0`.

## No unit test for the live manifest branch

- **Where:** `app.js` `onManifest`.
- **What happens:** the branch is unproved (see shell-and-router.md).
- **Suggested fix:** add a test.

## Test titles and shared lists

- **Where:** `tiers.test.mjs`, `kit.test.mjs`.
- **What happens:** the new case in `tiers.test.mjs` adds to `SHARED` redundantly, and `kit.test.mjs` still names
  version 1.1 in its title.
- **Suggested fix:** remove the case; fix the title.

## Posts, taxonomy and media tests

- **Where:** Posts tests.
- **What happens:** `hidden.slice( 0, 4 )` against a three-item array in a unit test; `MEDIA_TRASH` on is untested.
- **Suggested fix:** match the array; add the cases.

## Users Jest tests

- **Where:** Users and Add User tests.
- **What happens:** `password-strength.test.mjs` leaks module state; `save.test.mjs` deletes the `scrollIntoView`
  stub in the test body not `afterEach`; `COPIED_MS` is not tested.
- **Suggested fix:** isolate modules, restore in `afterEach`, use fake timers.

## `dialog.test.mjs` branches on the outcome

- **Where:** `plugin-information/dialog.test.mjs`.
- **What happens:** the `test.each` body branches `if ( disabled ) … else …`, so one test asserts either outcome.
- **Suggested fix:** split into acting and non-acting tables.

## `bulk.test.mjs` has two outcomes in one test; `refreshed`

- **Where:** `bulk.test.mjs`.
- **What happens:** the first new `refreshed` test checks the cells and the posted `disable` request.
- **Suggested fix:** split it, or fold both into one `expect`.

## Help tests for Plugins and Users exercise no page code

- **Where:** the `help.test.mjs` files.
- **What happens:** they mount the shared panel with fixtures.
- **Suggested fix:** drop them or copy strings from the PHP.
