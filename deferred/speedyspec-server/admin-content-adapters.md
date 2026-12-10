# The admin content routes' bindings and adapters

`speedyspec-php-runtime` (`content.rs`), `speedyspec-admin-php`, and the PHP adapters still to be written for the
content areas. From ss-admin-api phase 7, merged as #261.

Every content route is mounted in the worker, but most WordPress areas behind them have contracts and no binding.
An unbound area answers `501 ss_admin_unavailable` with `data.area`, after the 401, 403 and 400 checks. Reads that
can do without it answer `unavailable: [<area>]` instead. This file lists what each binding unlocks, and what its
adapter must do to answer as WordPress does.

## What waits on which binding

The worker binds `Posts`, `PostWrites` and `PostQuery` (native database), `Taxonomies`, `Users`, `Nonces`, options
and metadata. Nothing else below is bound.

| Binding (area) | Ports | Routes whose main path waits on it | Disabled scenarios |
|---|---|---|---|
| `post-editing` | `PostEditing`, `PostLocks` | `posts/{id}/inline`; `posts/bulk` trash and edit; `posts/{id}/trash`; `posts/locks` (answers no locks); `dashboard/quick-draft` | 16 |
| `list-tables` | `ListTables` | the rows of `posts/{id}/inline`, `terms`, `terms/{id}/inline`; `GET comments` (with `comments`) | 12, each also waiting on its main area |
| `media` | `AttachmentWrites` | `media/bulk` delete and attach; `media/attach` | 5, plus 1 after `screen` |
| `uploads` | `Uploads` | `media/upload` | 3 |
| `terms` | `Terms`, `TermWrites` | `terms` POST; `terms/bulk` delete; `terms/{id}` POST and DELETE; `terms/{id}/inline`; `terms/search` (answers no names); `links/categories` | 19, plus 6 with `list-tables` |
| `comments` | `Comments`, `CommentWrites`, `CommentTemplates` | `GET comments`; `comments/bulk` moderation and delete; `comments/{id}` (all methods); `comments/{id}/status`; `comments/{id}/reply` | 40, plus 5 with `list-tables` |
| `links` | `Bookmarks`, `BookmarkWrites` | `links` POST; `links/{id}` POST and DELETE; `links/bulk` delete | 5 |
| `dashboard` | `DashboardSetup` | `GET dashboard` (answers the frame with no boxes) | 12 |
| `community-events` | `CommunityEvents` | `dashboard/events` (GET answers the "enter a city" view; POST 501) | 5 |
| `feeds` | `Feeds` | `dashboard/news` (answers `{feeds: [], unavailable: ["feeds"]}`) | 5 |
| `screen` | `Screens` | a plugin's bulk action on every list; the parent check in `media/attach` inside the upload screen | 14, plus 1 then `media` |

Counted from the scenarios' `enabled: false` and the area each note names first: 291 content scenarios, 136
disabled. Working now: `posts/find`, `posts/{id}/untrash` and `posts/{id}/delete`, and every route's refusals and
no-op redirects. The last live replay passed 155, failed 0 and skipped 136.

### No lane binds `Screens`

- **Where:** `speedyspec-php-runtime`; `speedyspec_wp_screen_contracts::Screens` is resolved by `admin-php` but bound
  by no lane.
- **What happens:** without a screen, a list's classic screen cannot be entered, so a plugin's bulk action answers
  unavailable on the posts, media, terms, comments and links lists.
- **Suggested fix:** bind it, then enable the `bulk-plugin-*` scenarios (`bulk-plugin-redirect` and
  `bulk-plugin-throws` in terms among them).

## What each adapter must do

These came from the phase's reviews. Unit tests pin the Rust side against fakes; the adapters that bind the ports
must keep the same promises.

### `PostEditing`

- A `wp_die()` inside `edit_post()` answers as a die: its status and its decoded text.
- A non-JSON request selects WordPress's HTML die handler, a JSON one the JSON handler.
- A throw from `bulk_edit_posts()` is a port failure.
- A handler's `WP_Error` answers as a `Handler` error.

### `Comments` and `CommentWrites`

- `trash`, `untrash`, `spam`, `unspam` and `delete` never answer `Refused`: those functions return `bool`, and the
  routes treat `Refused` from them as a failure.
- `Comments::status` maps an unknown `comment_approved` (such as `post-trashed`) to `None`.
- `update` sets `Refused.status` only from array data's `status` (`db_update_error` carries a string). It does not
  pad the stored date (`1:1:15` stays as given).
- `Comments::ids` runs the caller's query as given. Edit passes `fields => ids` itself; the Dashboard passes number,
  offset and status.
- `set_status(.., false)` answers `Ok(false)` when `wp_set_comment_status()` is falsy.
- `insert_new` maps every `WP_Error` of `wp_new_comment( .., true )` to `Refused`, its hooks firing inside.
- **The users area's comment lookup:** `speedyspec-wp-users-php/src/adapters.rs` (the comment read behind
  `map_meta_cap`, `roles.php`) must resolve once `Comments` binds. Until then an administrator gets 403, not 501, on
  `comments/{id}` edit routes, a reply to a pending parent is 403, and bulk skips every id. Then remove the four
  `*-edit-comment-403` twins (and `delete-unknown-403` once a 404 is reachable), enable the recordings, and add a
  worker test for the DELETE and edit 501 branch.
- `reply-duplicate` can be enabled once `Comments` binds: `Refused` now carries the error's data, so the
  `additional_data: [409]` answer can be matched.

### `ListTables` (the comments list)

- `Extra` part names: `title`, `commentStatus`, `mode`, `caption`, `classes`, `bulkActions`, `filters`, `search`,
  `screenOptions`, `extra`, `author`, `bubble`, `menuCounts`, `messages`, `heading`, `replyForm`, `hotkeys`, built in
  the order requested.
- The reference's build order: the row, the parts, the bubble, the parent row, the reply row. The parent row is built
  after views, pagination, extra, author and bubble.
- `Row` is unconditional under `row`. `bubble` is absent when the post is gone.
- A `Throwable` from the build takes the port-failure path, not `Failed`.
- The build still runs when the screen can't be entered (`_wp_admin_comment_in_dashboard`).

### `Terms` and `TermWrites`

- `update` fires the core hooks and unslashes name, slug and description once each.
- `delete` fires `wp_delete_term()`'s hooks. A `WP_Error` answers 200.
- `ajax_term_search_results` keeps insertion order; a nested array answers `"Array"`.
- `HookArg::Taxonomy` loads a `WP_Taxonomy` for both filters.
- The name search fires `get_terms` hooks with `hide_empty => false` and `fields => names`.
- The order of list-table hooks, `get_edit_term_link` and `allowed_redirect_hosts` inside the adapters is to be
  checked by parity once bound.

### `Bookmarks` and `BookmarkWrites`

- `get_bookmark()` fires `wp_get_object_terms` hooks, and id 0 falls back to `$GLOBALS['link']`. Parity should
  confirm that `POST links/0` answers 404.
- Add a worker scenario that adds, saves and deletes a link.

### `Uploads`

- The upload bracket has no watch, so a prefilter die inside a guarded call is lost and answers 500.
- Releasing the upload interception ends later interceptions too.
- Once bound, add the worker scenario "`upload_post_params` field reaches a prefilter", and check the
  `X-WP-Upload-Attachment-ID` header.

### `DashboardSetup`

- Restore the globals it sets; add the worker `dashboard_globals_restored` test and the `current_screen` flags check
  (in place of today's "not 500").
- Cache `show_screen_options` per screen.
- `has_received_comments` writes its option without a write bracket, as WordPress does.
- Add the worker test `apply_filters_with_post_object` once a worker binds it.
- Re-check every disabled `GET dashboard` scenario then, including the Activity mask and the seed's freshness.

### The menu, before `DashboardSetup` binds

- **Where:** `speedyspec-admin-php/src/content.rs`, `load_classic_menu`, over phase 2's `ClassicMenu::load`.
- **What happens:** the context is not read, and only the site admin's menu is built (`admin_menu`). On the network
  and user Dashboards, `admin_menu` fires where WordPress fires `network_admin_menu` or `user_admin_menu`.
- **Suggested fix:** `ClassicMenu::load` takes the admin context, builds the network and user menus with their hooks
  and access checks, and keys "built" on user and context.

### `BulkActions` and `WriteScope` (bound today)

- **Where:** `speedyspec-admin-php/src/bulk_actions.rs`, `write_scope.rs`.
- **What happens:** not confirmed from the diff at review: that both pass a closure's `Err` through unchanged, and
  that `BulkActions` passes the URL on unchanged when an isolated handler throws.
- **Suggested fix:** add adapter tests for both.

### Existing helpers

- **Plural translations:** `speedyspec-admin-php/src/content.rs`, `translate_plural` and
  `translate_plural_with_context`, fall back to the English form when `_n()`/`_nx()` fails, and drop the failure.

Recorded 2026-12-10, against main at dbc837a7.
