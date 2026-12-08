# Comments and lists

The native Comments page and the shared list-table support. Step 3, third batch (with a few list findings found in
the Posts batch).

## Users list cells can be empty with no error

- **Where:** the Users list-table cells.
- **What happens:** a cell can come back empty while the answer says there was no error.
- **Suggested fix:** report an error when a cell cannot be built.

## Redirect guard edge cases

- **Where:** the redirect guard around list actions.
- **What happens:** a redirect that a plugin makes to a `paged`-named address is retried; a pluggable `wp_redirect`
  and nested guards are not handled; the `WP_DEBUG` log is missing. The request URI also keeps an out-of-range
  `paged`.
- **Suggested fix:** list these as covered-differs and handle nested guards.

## The guard spans the whole bulk loop

- **Where:** the redirect guard in bulk actions.
- **What happens:** a redirect from a core hook ends in a 500; the deferred counting stays on; callbacks after a
  captured redirect still run; a falsy redirect location (a cancelled redirect) lands on the Dashboard; a guard added
  after `set_current_screen` turns a `current_screen` redirect with exit into a bare 302; a `wp_die()` in a plugin
  callback silently gives the list; a raw external `wp_redirect` falls back to the list.
- **Suggested fix:** scope the guard to each item and record the rest as gap rows.

## Globals are not fully restored after a Posts list

- **Where:** the list setup for Posts (`wp()`, `per_page`).
- **What happens:** some globals are not put back, so later code in the same request sees the Posts values.
- **Suggested fix:** save and restore every global the setup changes.

## An array `orderby` is kept with a warning

- **Where:** the list query keep rules.
- **What happens:** a PHP warning when `orderby` is an array.
- **Suggested fix:** skip non-string values.

## Hook HTML details

- **Where:** `hook_html`.
- **What happens:** it takes no `$core`, the `_title` legend is missing, and the Posts comments icon is not carried.
  Nothing calls it with `$core` yet.
- **Suggested fix:** finish it when the first caller needs it.

## Wrong docblock reason in `wp_admin_set_list_mode`

- **Where:** `wp_admin_set_list_mode()`.
- **What happens:** the docblock gives the wrong reason for the function's behaviour.
- **Suggested fix:** correct the text. The same function lets a GET store the mode, as classic does.

## The comment editor settings lack `media_buttons => false`

- **Where:** `wp_editor_settings` for the Comments quick edit.
- **What happens:** media buttons can show where classic hides them.
- **Suggested fix:** set `media_buttons` to false. Quicktags are also queued on the network and user Dashboards
  before `admin_enqueue_scripts`, and no test checks that the core Dashboard registration carries the hooks.

## The list's page size uses a custom option name

- **Where:** the per-page option for the native list.
- **What happens:** the option name differs from classic, so a plugin reading the classic one does not see the
  user's setting.
- **Suggested fix:** use the classic option name.

## Percent-encoded dot segments pass the dot-segment remover

- **Where:** `_wp_admin_remove_dot_segments()`.
- **What happens:** `%2e%2e` and `.%2e` are not removed. The effect stays on the same host.
- **Suggested fix:** decode before removing, or reject encoded dots.

## The HTML clean-up cost bound is described wrongly

- **Where:** the comment HTML filter.
- **What happens:** the code comment says depth bounds the cost, but `MAX_TAGS` does. A legitimate comment with more
  than 100 unclosed `p` or `li`, or more than 2000 tags, shows as raw text.
- **Suggested fix:** fix the comment, and record the limit as a gap.

## Comment actions: empty content, redirect and filter details

- **Where:** the comment save and moderation routes.
- **What happens:** empty content is refused (classic refuses it too); the plugin filter gets a normalised
  `redirect_to` and integer ids; the plugin filter gets `array()` not `null`, and the classic call site is untested;
  post ID 0 keeps the outer `$post`; odd and even classes are wrong on extra rows.
- **Suggested fix:** record the redirect and id differences as gap rows.

## `referredby` is passed as the referer, and `comment.php`'s referer is dropped

- **Where:** the comment trash and delete routes.
- **What happens:** a trash or delete that classic sends back to the edit page does not return there.
- **Suggested fix:** pass the referer through.

## A plugin's comment redirect falls back to the list

- **Where:** `comment_edit_redirect`.
- **What happens:** an external URL falls back to `edit-comments.php`, not to the comment itself.
- **Suggested fix:** record as a gap row.

## Subscriber sees a page-level denial, not the footer message

- **Where:** the Comments capability check.
- **What happens:** a Subscriber is refused at page level where classic shows its footer message. Also, a trashed
  post gives a 403 before the Trash message, and the reason text in `lib.php` is stale.
- **Suggested fix:** match classic's message and update the text.

## Quicktags PHPDoc shows `[]`

- **Where:** the quicktags PHPDoc.
- **What happens:** the documented default is wrong.
- **Suggested fix:** correct it.

## URL and email rows are hidden where classic shows them empty

- **Where:** the comment form.
- **What happens:** the rows disappear when empty.
- **Suggested fix:** show them as classic does.

## The confirm redirect skips the `wp_redirect` filters

- **Where:** the confirmation redirect.
- **What happens:** plugins that filter `wp_redirect` do not see it. Also, the site's fallback strings copy the PHP
  action-to-text switch, and `response.viewUrl` is unused.
- **Suggested fix:** add a hook parity row; return the text from the server.

## Subdomain network redirect defaults fall back to the admin

- **Where:** the default redirect targets.
- **What happens:** on a subdomain network, `user_admin_url()` or `get_dashboard_url()` can name a host that
  `wp_validate_redirect()` does not allow. Classic sends the unvalidated URL; native sends the user to its own
  Dashboard.
- **Suggested fix:** record as covered-differs.

## Query vars are captured on the global `$wp`

- **Where:** `_wp_admin_unfiltered_query_vars()`.
- **What happens:** the capture is keyed to the global `$wp`. A manual `apply_filters( 'query_vars' )` or a
  parse on another object overwrites it; `remove_all_filters` drops it, so the old behaviour returns. The docblock
  wraps badly.
- **Suggested fix:** key the capture to the query it belongs to.

## `$restore = false` is unused and unsafe

- **Where:** the list setup that takes `$restore`.
- **What happens:** the flag is never used and would leave globals changed under a batch or `rest_do_request`.
- **Suggested fix:** remove the flag.

## `handle_404` leaves `status_header( 200 )` set

- **Where:** internal `rest_do_request` calls.
- **What happens:** the status is not restored for an internal request.
- **Suggested fix:** restore it.

## `PHP_SELF` is built from `admin_url()` and can be defeated by path filters

- **Where:** the list setup.
- **What happens:** a plugin that filters the admin path changes what the page sees as `PHP_SELF`.
- **Suggested fix:** build it from the registered page path.

## Some tasks pass only `get_query_params()`

- **Where:** the list setup callers for taxonomies and media.
- **What happens:** the request body is not seen by the setup, so a POST-only query var is missed.
- **Suggested fix:** pass the merged request.

## `rowHeaderLabel` has no server source yet

- **Where:** the list-table contract.
- **What happens:** the label has no server field; `labelHtml` is tested on a custom post type but not on Posts or
  Media.
- **Suggested fix:** add a server source and tests on core types.

## The list-table contract writes a type as the string `'Function|Boolean'`

- **Where:** the `core/list-table` contract.
- **What happens:** other types use arrays; this one is a string, so a tool that reads the contract cannot parse it.
- **Suggested fix:** write it as an array.

## Hierarchical rows: `attached = 0` on a DB failure, public typed method

- **Where:** `get_hierarchical_rows()`.
- **What happens:** `attached` becomes 0 when the database fails, hiding the error. The method is public and typed,
  so a subclass method of the same name can clash, and it reads `$_REQUEST['s']`.
- **Suggested fix:** return the error; make the method private; take the search term as an argument.

## `_wp_admin_die_as_error()` overreaches

- **Where:** `_wp_admin_die_as_error()`.
- **What happens:** it also catches a `save_post` `wp_die()` after the write and answers a misleading 400. It ignores
  an integer status argument and overlaps `_wp_admin_throw_on_die()`.
- **Suggested fix:** use one handler, and keep the status.

## Search with `minChars` 1 and search off

- **Where:** the Find Posts search.
- **What happens:** the search starts at one character where classic waits for two; with search off, no request is
  sent where classic asks and says "No results found".
- **Suggested fix:** match classic.

## Media screen setup builds the table even when the grid redirects

- **Where:** the upload screen setup.
- **What happens:** the list table is built even when the grid decision then redirects; the mode is stored before the
  notices and screen-assets capability is checked.
- **Suggested fix:** decide the grid first.

## Media thumbnails: lazy default, missing icon and comma URLs

- **Where:** the media row answer.
- **What happens:** `loading` defaults to `lazy` when the server sends null; an unusable thumb object shows no icon;
  a srcset URL containing a comma drops the whole srcset.
- **Suggested fix:** send an explicit loading value, an icon fallback, and encode commas.

## Media downloads open in a new tab

- **Where:** the Download and plugin-filtered View and Download actions.
- **What happens:** classic downloads on the same origin; native opens a new tab.
- **Suggested fix:** record as a gap row.
