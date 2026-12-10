# The admin API's content routes

`speedyspec-admin-posts`, `-admin-media`, `-admin-terms`, `-admin-comments`, `-admin-links`, `-admin-dashboard`,
`-admin-content`, `-admin-content-testing`, `-admin-parity`. From ss-admin-api phase 7, merged as #261.

What each route waits on, and what the PHP adapters that bind those areas must do, is in
[admin-content-adapters.md](admin-content-adapters.md).

## Follow-ups outside the phase

### Admin sign-on forwards WordPress's session cookies

- **Where:** `speedyspec-admin-shell/src/sign_on.rs`, `send_cookies`.
- **What happens:** a same-site sign-on asks `Authentication::sign_on` for cookies, then sends WordPress's
  `AUTH`/`LOGGED_IN` cookie lines beside the carrier cookie. While `Authentication` is unbound nothing is sent. Once
  users phase 7 binds it, a sign-on mints WordPress session cookies. The JWT is meant to be the session, so a
  signed-in admin would also be signed in to WordPress by cookie.
- **Suggested fix:** on the admin side, stop asking for and forwarding WordPress's cookies; send only the carrier
  cookie. Do it before users phase 7 merges.

### Scenarios waiting on `Authentication`

- **Where:** `speedyspec-admin-parity/scenarios`: 113 scenarios disabled as "Authentication is not bound" (settings
  86, members 17, shell 10).
- **What happens:** they are skipped on replay, so signed-in answers in those areas are not compared with WordPress.
- **Suggested fix:** enable them once users phase 7 (server `feat/users-phase-7`) merges and binds
  `Authentication`.

### Some areas were not replayed after the empty-array change

- **Where:** `speedyspec-admin-parity/fixtures/recording/`.
- **What happens:** only `content/` has a `replay.sh`. People, privacy, extensions, settings, shell and members have
  recorded scenarios but no committed replay script, so they were not replayed live after `from_php` began turning an
  empty PHP array into `[]`. Their unit and PHP harness tests pass. People, extensions and settings were also
  recorded at an older reference pin.
- **Suggested fix:** add a replay script per area, replay them, and re-record people, extensions and settings at
  `1632e47d97`.

### Replay needs a site kept from recording

- **Where:** `fixtures/recording/content/replay.sh` and `record.sh`.
- **What happens:** replay needs a site recorded with `KEEP=1`. To replay the committed expectations you must
  re-record first, and a fresh recording drifts from them in 11 content scenarios (ids and key order).
- **Suggested fix:** a seed-only mode (`RECORD=0 KEEP=1`) that seeds the site and keeps it without recording.

### `replay.sh` totals come from a fragile `awk` match

- **Where:** `fixtures/recording/content/replay.sh`, the totals.
- **What happens:** it sums the counts by matching the test runner's summary line. A change to that line's wording
  gives wrong totals with no error.
- **Suggested fix:** count from structured output, or fail when no summary line matched.

## Behaviour that differs from WordPress

### A plugin bulk handler that returns an object

- **Where:** the posts, media, comments and links bulk routes, `php_string` of the handler's answer.
- **What happens:** an object comes back as a map and answers `"Array"`. WordPress's `(string)` cast of an object
  with no `__toString` throws, a 500.
- **Open question:** there is no die path to match. Parked for the posts and media bulk lane.

### An export page filter that returns an object

- **Where:** the privacy export step's page filter.
- **What happens:** the route answers 200. WordPress fatals (500).
- **Open question:** parked for the privacy lane, like the bulk handler above.

### Objects inside exporter and eraser answers become arrays

- **Where:** `speedyspec-admin-php`, the privacy step's `from_php` round trip.
- **What happens:** an exporter's object `messages`, or an eraser's object `data`, reaches the page filter as a PHP
  array with the same keys, not as an object. This is the limit of crossing Rust as a map.

### Time-zone names come from ICU4X

- **Where:** `speedyspec-admin-dashboard/src/event_dates.rs`.
- **What happens:** WordPress uses PHP intl. The known differences are mapped by hand (`GMT+0` becomes `GMT`;
  `CST6CDT` and its kin read as their city zones). Other zones can still differ when the ICU data differs, for
  example `America/Coyhaique`. The dashboard recordings note ICU 76.1.
- **Suggested fix:** compare all zones against PHP intl again whenever either side's ICU data changes.

## Root-relative admin URLs

Server 72a4e328 (inside #261) made admin URLs root-relative when there is no admin base. This supersedes phase 2's
ruling R5.

- **No test for an unknown site with no base:** `speedyspec-admin-shell/src/imports.rs`, `same_origin_only`, has no
  case for an empty `site_url` with `admin_origin` `None`. Add `assert_eq!(root_relative(url, "", None), url)`.
- **The `admin_origin()` doc:** `speedyspec-admin-shell/src/ports.rs` says `None` is the site's own `/wp-admin/`.
  It should also say that a refused (off the allow list) base is `None`.
- **Open question:** the ruling was read as covering R5's helpers only: captured asset URLs, `ajaxurl` and the import
  map. `admin_url()` itself still answers the site's absolute `/wp-admin/...` with no base, as stock WordPress does.
  Did the owner mean `admin_url()` too? That would be a separate change.

## Test tooling

- **Target folder name:** `speedyspec-server/tests/support/runtime.rs` and `speedyspec-admin-live-e2e`'s
  `tests/support/server.rs` panic unless the cargo target folder's name starts with `target`. Any other
  `CARGO_TARGET_DIR` fails these tests.
- **`check-seams` lock:** `scripts/tests/check-seams.sh` runs `cargo metadata` without `--locked`. Run without the
  platform patch, it rewrites the committed `scripts/tests/check-seams/Cargo.lock`.

## Benches

- **Signed-in rows wait for their bindings:** the signed-in rows join once `post-editing`, `screen`, `terms`,
  `comments`, `list-tables`, `dashboard`, `community-events`, `feeds` and `Authentication` are bound. Re-run the
  dashboard rows then, with stock's events and news in the same cache state.
- **The SpeedySpec side is not production:** it is the parity replay's stand-in front controller, which reads and
  strips files on every request. Most of the warm gap is that overhead.
- **`unavailable()` misses a two-key body:** `speedyspec-admin-parity/benches/content/mod.rs` flags a 200 only when
  `unavailable` is its sole key. The unbound `terms/search` answer has two keys, so its row was timed as normal work
  (marked PARTIAL by hand in #261). Flag any non-empty `unavailable`. `partial()` has no unit test.
- **The in-process Dashboard bench:** `get_dashboard/12-widgets` returns only the world from the timed routine, so
  the handler and request are dropped inside the timing.

## Review findings still open, by crate

### `speedyspec-admin-content`

- **Copied shell helpers:** `errors.rs` builds `rest_forbidden`, `rest_not_logged_in`, `rest_invalid_param` and
  `rest_missing_callback_param` itself, and keeps its own `run_write`. A narrow shell trait would let it reuse the
  shell's.
- **`enum` takes strings only:** `args.rs`, the `enum` check, matches only string values, so an `enum` of numbers
  refuses every value.
- **`speedyspec-rest-contracts`:** a normal dependency in `Cargo.toml`, used by no source file. It belongs in
  `dev-dependencies`.
- **A failure pending before `term_message` is lost:** `ContentHelpers` has only `take_failure`. When a helper failure
  is already pending as the terms answer captures `term_message`, the capture takes it and drops it. No answer path
  leaves one pending today. Add `restore_failure` or a nested capture scope.
- **The `text_error` doc:** it says a route applies it once to what its brackets give back. The transaction scripts
  apply it where a refusal is raised.
- **`"0"` in a comment row:** `comments.rs` tests the author URL and the avatar URL with `is_empty()`. PHP's `"0"` is
  falsy too.
- **Rust `sprintf` over translated text:** `comments.rs` (the Recent Comments views and their counts) formats
  `_n()`'s answers with the Rust `sprintf`. A gettext filter could hand it a format only PHP's `sprintf` reads the
  same way. Posts and media use `ContentHelpers::sprintf`.

### `speedyspec-admin-content-testing`

- **`esc_html` encodes entities again:** the fake turns `&hellip;` into `&amp;hellip;`. The media upload test
  expects `&hellip;` where WordPress gives `…`.
- **`run_until_prefilters` writes before it dies:** `FakeDieCapture` runs the write, then reports the prefilter's die.
  The real capture dies before the write.
- **`sanitize_title` keeps `.`:** so a help test pins `version-7.3/` where WordPress gives `version-7-3/`.
- **`FakeListTables` names `posts`:** its failure always names table `posts`, whatever list was asked.
- **Id doc:** `FakeTermWrites` says ids run "from 100"; the first insert is 101.

### `speedyspec-admin-posts`

- **Ports asked twice:** `inline.rs` and `action.rs` `require` the same ports in the route and again in
  `inline_save_data` and `run_post_handler`.
- **`post_ID` and `user_ID` as strings:** the inline save sets both as strings in the data it sends.
- **The `done` guard:** `bulk.rs`'s `let Some(done) = done else { return Err(internal(..)) }` has no comment saying
  why it cannot happen.
- **`i64::try_from(..).unwrap_or(i64::MAX)`:** in `action.rs`, `locks.rs` and `kept_fields.rs`, with no comment.
- **Bulk delete reads each post:** it reads the post, then `wp_delete_post()` reads it again.
- **Tests:** the `editable_slug` failure test asserts only the 200. A second `delete_post` refusal is untested (it
  needs a fake that refuses the Nth call). `action_signed_out_401` repeats the route boilerplate.

### `speedyspec-admin-media`

- **A negative parent:** with edit rights on it (granted by a plugin), the attach writes parent 0. WordPress writes
  the negative id.
- **`uploaded_file` read twice:** `upload.rs` reads it once to check and once to use.
- **A string `$_FILES` entry:** answers "No file was uploaded." where WordPress passes it on. Not reachable from a
  multipart request.
- **Test:** no test for empty ids with `media` unbound.

### `speedyspec-admin-terms`

- **A string status:** `errors.rs`, `refusal_error`, reads `data.status` only as an integer. PHP's `(int)` also takes
  `"409"`.
- **A missing capability:** `taxonomy.rs` falls back to the key's own name (`manage_terms`), inventing a capability.
- **`"0"` messages:** `inline.rs` tests the refusal message with `is_empty()`; in PHP `"0"` also falls back.
- **The catch-all route:** `lib.rs` sends any unknown route name to `SearchTerms`. Name `TERMS_SEARCH` explicitly.
- **`refusal_error`'s `_p`:** unused.
- **`bulk_terms`:** eight parameters behind `allow(clippy::too_many_arguments)`. An arguments struct would do.
- **The `redirect.rs` module doc:** it says redirect targets are made there; `answers.rs` and `bulk.rs` make them.
- **Scalar filter answers:** a scalar `term_updated_messages` answer, or a string offset into it, reads as no message.
  Not reachable through core.
- **Tests:**
  - The unbound tests assert that the terms fakes were not called; an unbound fake can't be, so they cannot fail.
  - `search_query_failure_500` checks only the code, not the status.
  - `delete_refused_lookup_answers_success` should also assert the 200 and the id.
  - The re-read refusal with a message (`inline.rs`) and a refused update carrying `data.status` have no tests.
  - The message-failure test plants its failure from a hook; the realistic source is `translate` inside `set()`.
  - `plugin_builder_died_maps_status` and `write_died_status_kept` check only the fakes.

### `speedyspec-admin-comments`

- **A date part like `"abc"`:** `edit.rs` calls the `TypeError` path unreachable, but `{"hh": "abc"}` reaches it. The
  answer (`internal`) is right; the comment is wrong. Add tests for `"abc"`, `"25x"` and an empty date (`{}` or
  `""`).
- **`with_parent`'s dead arms:** `reply.rs` handles `Null` and `false`, which the adapter's `(array)` cast never
  gives. Drop them or follow the cast.
- **`users` marked unavailable when not needed:** `list.rs` adds `users` to `unavailable` whenever it is unbound, also
  when the table is bound and no mode needs it.
- **Two copies of the row hooks:** `operations.rs` repeats the row's hooks in `LIST_ANSWER` and `LIST_HOOKS`. One
  shared block would keep them in step.
- **`bulk_loop`:** eight arguments, and an unreachable `_ => internal` arm. Return the URL and counts instead.
- **Tests:** none for an isolated `BulkHandler::Fails` (URL kept, counts kept), a redirect then `WP_Error` (500 wins),
  or `set_status` answering `Refused` in a reply (approval `false`).

### `speedyspec-admin-links`

- **Update or insert:** `save.rs` updates when the prepared fields have a `link_id` at all. WordPress uses
  `! empty( $fields['link_id'] )`, so a posted `"0"` or `""` inserts.
- **A second capability reader:** `categories.rs` reads `link_category`'s `manage_terms` with its own copy of the
  terms crate's taxonomy cap reader. Share one in `speedyspec-admin-content`.
- **`bulk.rs`'s side channel:** the run's answer comes back through `done: Option<..>` with an unreachable `internal`
  arm.
- **Tests:** none for `Bookmarks::get` failing on update (port failure), a registry failure in the categories write
  (`link_write_failed`), or the route-level `link_forbidden` re-check inside the write.

### `speedyspec-admin-dashboard`

- **`context` from a form body:** `args.rs`, `raw_context`, reads the form body for any method. PHP fills `$_POST`
  only on POST.
- **`page_capability` copies:** the page capability is worked out in four places (`admin-shell` `router.rs` and
  `components.rs`, `admin-php` `core_menu` and `content.rs`).
- **`md5_hex` copies:** `news.rs` has a third copy (with `admin-shell` `router_version.rs` and `admin-users`).
- **`context_arg`:** defined in `args.rs` and never called.
- **`feed_items`:** a redundant `.take(max)`. Feed helper failures are checked once per feed, not per call, so plugin
  code PHP would skip still runs; untested.
- **An object in `show_welcome_panel`:** `welcome.rs`, `meta_int`, maps an object or enum to 0. PHP's `(int)` gives 1.
- **The PHP nag's `img_src`:** `nags.rs` tests it with `is_empty()`; PHP's `! empty()` treats `"0"` as empty too.
- **Quick Draft's order:** `set_post_id_global` runs before a failed `update_user_option` is answered. No test covers
  a helper failure stopping the save before `edit_post`.
- **Tomorrow:** the Activity widget works out tomorrow from `current_time()`, not `current_datetime()`, so the time
  zone filters fire once fewer.
- **`get_events` answering a list:** answers 500 where PHP shows the "enter a city" view. The contract rules it out.
- **`show_avatars` read again:** the Recent Comments widget (and the comments crate's Dashboard builder) asks
  `row_avatars_unavailable` after the rows are built, outside the screen, so the option's filters run again.
- **Tests:** `tests/permissions.rs`'s `assert_passed` accepts a 501 `posts` for every route; scope it to Quick Draft.
  `subscriber_site_passes` checks only the first capability; pin the whole list.

### `speedyspec-admin-parity`

- **Multipart names:** `src/exchange.rs` writes field and file names into `Content-Disposition` unescaped.
- **`comment_date` masked everywhere:** every comments scenario masks it, so `edit-comment-screen.json` no longer pins
  the posted `2026-11-21 09:30:00`. Use a mask per scenario.
- **Not every route on every screen:** reply is recorded only from the Dashboard, edit from the Dashboard and the
  comment screen, and DELETE only as the trashed-post 400.

### Lines over 120 columns

`speedyspec-admin-posts/src/lib.rs` (145 columns), `action.rs`, `inline.rs`, `kept_fields.rs`, `locks.rs`;
`speedyspec-admin-comments/src/edit.rs`, `list.rs`; `speedyspec-admin-content-testing/src/lib.rs`,
`dashboard.rs`; `speedyspec-admin-dashboard/src/lib.rs`, `help.rs`, `news.rs`, `screen_options.rs`,
`widgets/activity.rs`; `speedyspec-admin-terms/src/messages.rs`.

Recorded 2026-12-10, against main at dbc837a7.
