# Plugins, themes and editors

The native Plugins, Plugin install, Themes, Theme install and editor pages, and the shared package code. Step 3,
seventh and eighth batches.

## Activation answer says "installed" when the post-install hook returns an error

- **Where:** the install route (`$result ? 'installed' : 'failed'`).
- **What happens:** when `upgrader_post_install` returns a `WP_Error`, the page reports success.
- **Suggested fix:** test for `is_wp_error()`.

## `request_filesystem_credentials()` can throw on a non-array `$extra_fields`

- **Where:** the classic function, as changed for the native route.
- **What happens:** a plugin that passes something other than an array can get a `TypeError`, which classic did not
  raise. The filter also runs twice on the REST path.
- **Suggested fix:** accept the old types, and run the filter once.

## The redirect recorder steps aside when a second filter exists

- **Where:** the guarded activation's redirect capture.
- **What happens:** with another `wp_redirect` filter at `PHP_INT_MAX`, the recorder can step aside and a redirect
  escapes. The answer guard is armed after the guarded call, so a gap remains, and `plugin_activation_fatal` is
  unguarded. `display_errors` is not turned off after the answer is echoed. Docblocks name the bulk capture wrongly.
- **Suggested fix:** compare registration order, arm the guard right after the call, turn `display_errors` off, fix
  the docblocks.

## A thrown `Exception` in a guarded activation is reported as a write failure

- **Where:** the guarded plugin activation.
- **What happens:** classic shows an `Exception` as a fatal error; native answers `*_write_failed`, without the
  classic message or the scrape link.
- **Suggested fix:** throw a dedicated exception class from `_wp_admin_die_as_error()`'s handler and catch
  `Throwable` except that class.

## A plugin stays loaded after a guarded activation

- **Where:** `plugin_sandbox_scrape()` and `WP_SANDBOX_SCRAPING`.
- **What happens:** the constant stays defined for the rest of the request, which turns the WordPress fatal handler
  into a no-op. A fatal error later in the same request, from the plugin's hooks (for example while the answer
  builder renders a row), escapes both the guard and the handler.
- **Suggested fix:** build the answer before disarming, or record a gap.

## The classic Ajax toggle computes the auto-update message and discards it

- **Where:** `wp_ajax_toggle_auto_updates()`.
- **What happens:** extra work on every enable, including the file-system probe.
- **Suggested fix:** compute the next-update text only when it is used.

## The Ajax card comparison misses invalid paths

- **Where:** tests for `wp_ajax_activate_plugin()`.
- **What happens:** invalid paths and network-only plugins are not compared, where the check order changed.
- **Suggested fix:** add the cases.

## The redirect intercept at `PHP_INT_MAX` can be overtaken

- **Where:** the `wp_redirect` intercept.
- **What happens:** a plugin filter at the same priority, added while the plugin loads, runs after it and can return
  a location again.
- **Suggested fix:** record with `wp_redirect_status`, or re-add the intercept after the call.

## `admin/update.php` is loaded on every request

- **Where:** `core-pages.php`, the update setup.
- **What happens:** the `require_once` runs before the `update_plugins` check, so every request, signed out included,
  loads it, and a user with `update_plugins` builds a `WP_Automatic_Updater` on the front end.
- **Suggested fix:** require inside the capability branch.

## `plugin_updates`, `upgrader_pre_download` and `plugin_hooks` were untested for a while

- **Where:** the plugin page hooks.
- **What happens:** they had no test until later batches. Every row also carries an extra column and a hard-coded
  colspan, and the network screen ids wait for the network batch.
- **Suggested fix:** confirm later batches cover them.

## Plugin information is missing parts that classic prints

- **Where:** the plugin information answer.
- **What happens:** the WordPress.org page, homepage and donate links, the reviews breakdown and the contributors
  list are not carried; `facts.donate` is not placed where classic puts it, and the author loses
  `links_add_target`. A plugin that prints its own filesystem form through the `request_filesystem_credentials`
  filter has no field either.
- **Suggested fix:** add the fields, or record gap rows.

## Jobs queued after `resume()` carry no credentials, and `resume()` merges stale ones

- **Where:** the plugin job queue (site code in the contracts).
- **What happens:** a page that does not merge the current credentials asks again on the next job; a narrower second
  submission keeps a stale field such as `public_key`.
- **Suggested fix:** note it in the queue header, and strip the credential fields before merging.

## The route classes lean on inheritance

- **Where:** `WP_REST_Admin_Plugin_Install_Controller extends WP_REST_Admin_Plugins_Controller`.
- **What happens:** it inherits every public Plugins callback and permission check, and the parent's
  `get_item_schema()` is shadowed.
- **Suggested fix:** a small shared base class or trait holding `check_capability`, `write` and `error`.

## Install-screen details

- **Where:** the plugin install answer.
- **What happens:** `information.section` is the raw string, not `sanitize_key()`'d; `upload.hooksHtml` exists only
  with `upload_plugins`, where classic prints the `install_plugins_upload` hook on every non-upload tab; a blocked
  overwrite for a plugin that is not installed answers 400 where the same package without `overwrite` answers 200
  `failed`; `rating.breakdown[].url` builds a URL from the slug without `esc_url_raw()`.
- **Suggested fix:** sanitise, capture the hook regardless, record the edge, escape the URL.

## The package upgrader reads `skin->api`

- **Where:** `Theme_Upgrader` and the REST skin.
- **What happens:** `Theme_Upgrader` reads `$this->skin->overwrite` and reads and writes `$this->skin->api`; the REST
  skin must have `api`, or PHP raises an undefined-property warning.
- **Suggested fix:** add `api` to the skin.

## Theme errors and credentials heading

- **Where:** `class-wp-rest-admin-package-controller.php` `error()`.
- **What happens:** it forces heading level 1, but classic's Themes modal uses an h2 and the page's own GET answers
  2, so the same page shows two levels. The Delete form heading is also h1 against classic's h2.
- **Suggested fix:** make the level a controller property (Themes: 2).

## The theme card checks are not tested against the markup

- **Where:** theme cards.
- **What happens:** no markup parse; incompatible WordPress or PHP, each `update_core`/`update_php` combination,
  a block theme previewed without `customize`, and a rewritten `delete` or `customize` action are untested.
- **Suggested fix:** render the classic section and compare, or add the cases.

## The screen entry and sidebar read are copied

- **Where:** `theme-actions.php` and `wp_admin_switch_theme()`.
- **What happens:** `activate_item` repeats the enter-screen and sidebar-read block because `is_admin()` is already
  true in a real request.
- **Suggested fix:** do it once in the shared function.

## Theme card slug from WordPress.org is not sanitised

- **Where:** the theme install answer.
- **What happens:** the slug goes into the card, request and customize path unsanitised.
- **Suggested fix:** `sanitize_key()` it.

## `theme-install-page.php` is about 1000 lines

- **Where:** `theme-install-page.php`.
- **What happens:** five responsibilities in one file.
- **Suggested fix:** split it. The two "resolve" functions also belong in `file-editor-rules.php`.

## The editor loopback cookie can be sent in clear text

- **Where:** the editor scrape request, `Requests`.
- **What happens:** an https to http redirect on the same host would send the cookie unencrypted. Classic sends the
  real secure cookie the same way. The docblock also says the cookie is bound to its port, which `Requests` never
  receives.
- **Suggested fix:** add the cookie only to https URLs and drop it on a downgrade through
  `requests-requests.before_redirect`; fix the docblock.

## The editors' warning, not-writable and non-UTF-8 states

- **Where:** the file editors.
- **What happens:** the warning does not set `#wpwrap` `aria-hidden` (it relies on `aria-modal`); the "Selected file
  content:" label shows with no textarea on a non-UTF-8 file.
- **Suggested fix:** set the attribute; hide the label.
