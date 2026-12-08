# Tests

PHPUnit and end-to-end tests for the WordPress side, from every batch of step 3 and the earlier steps.

## Empty-string and non-callable rejections are untested

- **Where:** `register_admin_component_replacement()` tests.
- **What happens:** the branches that reject an empty string and a non-callable are never run.
- **Suggested fix:** add a case for each.

## A test name claims `untrailingslash` but does not prove it

- **Where:** `wpAdminDetached.php` (line 352), and a trivial filter test at line 366.
- **What happens:** the name promises more than the test checks; the other test only checks that a filter returns
  what it was given.
- **Suggested fix:** rename or strengthen.

## Several branches have no test

- **Where:** `get_parent_label` (own-label branch), `context=user` single-site fallback, top-level `position`
  against classic items, and the empty `text_domains` rejection.
- **What happens:** each branch is unproved.
- **Suggested fix:** add a case for each.

## Test globals are reset in the body, not `tear_down`

- **Where:** several tests that set globals (for example `$GLOBALS['pagenow']`, `scrollIntoView`-style stubs on the
  PHP side).
- **What happens:** a failing assertion leaves the global changed for later tests.
- **Suggested fix:** reset in `tear_down` or use `try/finally`.

## Test methods lack summaries; the test group is shared

- **Where:** the step-2 admin-includes tests; test property declared mid-class.
- **What happens:** the group `admin-includes` is also used by two older files, so seven extra tests run in the
  group.
- **Suggested fix:** add docblocks, move the property, and use a distinct group.

## A tautology-style assertion in a Jest case on the settings tiers

- **Where:** `tiers.test.mjs`.
- **What happens:** the new case duplicates `SHARED`; the on-value comparison `String(value) === String(on)` skips
  booleans.
- **Suggested fix:** drop the case; compare booleans.

## The Dashboard registration hooks are not tested; notices before assets

- **Where:** the Dashboard tests.
- **What happens:** no test shows that the core Dashboard registration carries its hooks.
- **Suggested fix:** add it.

## Tests hard-code values instead of the printed output

- **Where:** Comments tests (M5), and `hidden.slice( 0, 4 )` against a three-item array in a unit test.
- **What happens:** a change to the real output may not break these tests.
- **Suggested fix:** assert the printed output; match the array size.

## Docblock mistakes in new tests

- **Where:** Comments tests (unwrapped docblocks, an odd `@ticket`).
- **What happens:** nothing breaks.
- **Suggested fix:** clean them up.

## Weak or vacuous assertions

- **Where:** Comments (the Author Empty assertion), the editors (`expect( ADMIN ).toContain( 'localhost' )`, the
  tautological `answers[6]`), the 3t constants specs (page assertions never shown failing), the admin proxy guard.
- **What happens:** the tests pass whatever the code does.
- **Suggested fix:** make each fail when the behaviour breaks.

## The e2e test flips the shared site's permalink structure

- **Where:** the Posts e2e spec.
- **What happens:** other tests that run at the same time see the changed structure if the restore fails.
- **Suggested fix:** restore in `finally`. The same spec has gaps: roles on Pages, a Subscriber test title, and
  review-focus checks for the parent title and `actionsHtml`.

## Fixture helpers: many separate CLI calls and swallowed failures

- **Where:** `removeFixturePlugin`, `removeNetworkUser`, `jest-setup`, `runner.test.mjs`, `expectStored(...,null)`.
- **What happens:** `removeFixturePlugin` runs about 22 separate `wp option delete` calls and fails on a network;
  `removeNetworkUser` duplicates `quietCli` and swallows failures; `jest-setup` catches only rejections within two
  macrotasks and its `afterAll` runs before the file's; `runner.test.mjs` nests Jest under 60 seconds (a flake
  risk); `expectStored( ..., null )` passes when WP-CLI fails.
- **Suggested fix:** batch the deletes, share the CLI helper and fail on a CLI error.

## Kill probes and timeouts

- **Where:** the 3t kill tests.
- **What happens:** SIGKILL ends the docker exec client, not necessarily an in-flight PHP write; a detached child
  survives a worker teardown; an early-dying kill probe waits the full 90 seconds.
- **Suggested fix:** wait on the child's exit.

## The fixture guard is thin

- **Where:** the 3t guard and fixtures.
- **What happens:** checksums cover only options, posts and users, and plugins by name; the admin image name is
  hard-coded; the third test in `delete-permanently.test.mjs` echoes its fixture; the context-order helper has no
  single-site test; network #1 compares only the normal and side columns; moderation focus is not asserted; one case
  hard-codes the edit URL (#14); `boxIds` is not polled; the `uniq`, `stored` and notices stub is duplicated; parity
  rows do not name cases.
- **Suggested fix:** widen the checks and share the helpers.

## Users tests do not prove the page's own request lacked the added id

- **Where:** multisite `users.test.js` M2 and M3.
- **What happens:** `addIds()` prepends the extra id without checking the original body, so the cases pass even if
  the page started posting oneself.
- **Suggested fix:** assert in the handler that the original `body.ids` lacks the injected id.

## The multisite users file builds its own name scheme

- **Where:** multisite `users.test.js`.
- **What happens:** `'detachedu' + hex` where `networkName()` already exists.
- **Suggested fix:** reuse `networkName()`.

## The Users help Jest test exercises no Users code

- **Where:** `test/components/users/help.test.mjs`.
- **What happens:** it mounts the shared help panel with fixtures and passed before any code was written.
- **Suggested fix:** drop it and rely on the e2e help cases.

## A Jest comment is wrong about the notice's place

- **Where:** `form.test.mjs` (line 110).
- **What happens:** the comment says the notice comes before the form; classic prints it inside the form, after the
  h1.
- **Suggested fix:** fix the comment.

## Test scaffolding: scroll stub, timers, password strength

- **Where:** `save.test.mjs` (`scrollIntoView` stub deleted in the body, not `afterEach`), `application-passwords.js`
  (`COPIED_MS` never tested), `password-strength.test.mjs` (module state leaks between cases), N3 (re-implements part
  of `rememberLanguage()`), the HTTPS "not supported" branch and the environment help (Jest only), and the multisite
  "Add Existing User" heading (no case drives it).
- **What happens:** a failing test leaks state, or a branch is unproved.
- **Suggested fix:** restore in `afterEach`, use fake timers, export a reset, add a helper, name the Jest-only
  reasons, drive the heading in a throwaway run.

## No e2e for `vbscript:` redirect refusal

- **Where:** the application authorisation page.
- **What happens:** the refusal is covered in Jest only.
- **Suggested fix:** add an e2e case showing nothing is created.

## Test docblock names the wrong cause of isolated-test data loss

- **Where:** the separate-process test docblock for guarded activation.
- **What happens:** it says the child process reinstalls the database; in fact PHPUnit runs
  `setUpBeforeClass` and `tearDownAfterClass` in the child, and WordPress's `set_up_before_class()` calls
  `_delete_all_data()`. The rule "no class fixtures in a class with an isolated test" still holds.
- **Suggested fix:** correct the comment. The guarded-resume test also does not prove the route includes the plugin
  (the classic loop runs first and includes it), and the resume fatal test runs in-process instead of in a separate
  process.

## Plugins tests: gaps and ordering

- **Where:** plugin e2e and PHPUnit tests.
- **What happens:** the auto-update row depends on prior column state; two `plugin_activation_fatal` message formats;
  the echo filter is never removed; the install tests never assert no attachment was left after a blocked overwrite
  or a refusal; the screen-assets setup test lacks a `pre_http_request` refusal; card activation with a fatal plugin
  on `plugin-install` is untested; `install_plugins_pre_{$default}` firing is not asserted; the `downgrade-plugin`
  texts have no assertion; refusal texts of crafted routes are not asserted (status only); the Plugins e2e does not
  remove its plugin in `beforeEach` in two describes; no assertion that the page has no `update.php` link; L7 does
  not check the views after a delete; L14 will reach api.wordpress.org once the dialog loads information; the `help`
  Jest test uses hand-written tabs that drift from the PHP text; the screen-assets refusal has no HTTP case; the
  auto-updates answer is compared with itself; C3 "no locked field sent" is unasserted; M5 relies on menu items left
  by earlier cases; `captureBodies` swallows `response.text()` failures so an unread body escapes the password scan.
- **Suggested fix:** assert each, restore state in `beforeEach`, and make `captureBodies` fail.

## Theme and editor tests: gaps

- **Where:** theme and editor PHPUnit and e2e tests.
- **What happens:** missing helper cases for `theme_updates`, `theme_auto_updates` and `theme_hooks` and the fatal
  and unreachable loopback modes; the `fileDigest` describe is unlocked; `restoreThemeState` covers mods only for the
  snapshot theme; a nested describe title; no ms-required router test for editors; `session_cookie()` other-user
  branch untested; `--group file` was not run; `test_registrations_and_help` lacks `try/finally`; a duplicate
  `<script` assertion in `test_theme_headers_inert`; the T20 title names Resume; the T10 fixture mode is not reset
  in `finally`; "Theme details" speak has no debounce; Jest tests pack several outcomes into one `toEqual`; E15
  proves the capability changed but not that the proxy forgot its cache; the not-writable and non-UTF-8 states are
  Jest only (drivable through `wp eval`); `helpers.test.js:665` indentation; the multisite site-admin editor refusal
  is annotated, not asserted; h1 and h2 are annotated for Delete only; `ftp_credentials` is deleted rather than
  restored; D2's name overclaims scrolling; there is no `failRoute` e2e for Activate's error; no test that
  credentials are absent from the themes and install answers; the upload `.zip` test does not assert that no
  attachment is left.
- **Suggested fix:** add the cases, lock the describes, restore the state.

## Tools and Privacy tests: shared database and lock hygiene

- **Where:** the 3i helper and PHPUnit tests.
- **What happens:** the child test leaves `wp_admin_router_version` and fingerprint options in the shared test
  database; the harness fails only on Fatal, not warnings or notices; the fixture-modes describe holds no `PLUGINS`
  lock; the canned test asserts the popular-importers count is unchanged, not zero; `do_action( 'admin_init' )` runs
  inside `wp eval`; `createMarkedRequest` writes no confirmed or completed timestamp meta; `export_args`,
  `tool_box`, `import_filters`, `export_filters` and `tools.js` events have no helper case; no child-process REST
  case for the import answer builder; the importer dedupe path is untested; `test_refused_reads` is misnamed; the
  guide describe writes on read without a lock; G6 and `test_removed_and_updated_badges` race at midnight; `C:293`
  `page.content()` secret check is near-vacuous; `noticeOf` has a one-second timeout that treats a late notice as
  none; M2 is a single trivial row; M4 has no item count; the SITE and ADMIN origins are hard-coded;
  `captureBodies`, `expectNoSecrets` and `onClassic` are a third verbatim copy.
- **Suggested fix:** clean up options, fail on warnings, hoist the shared helpers into `utils/detached-admin`, and
  poll with a longer timeout.
