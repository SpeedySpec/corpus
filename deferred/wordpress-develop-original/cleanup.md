# Cleanup batch

Work the step 3 batches and the cut-over (step 4) set aside for one cleanup batch, plus the cut-over review's
Minor findings. Recorded 2026-12-08.

## `admin_init` fires three times per native page

- **Where:** the router, notices and screen-assets routes of `wp-admin/v1`.
- **What happens:** each native page makes three requests, and each one fires `admin_init`. A plugin that
  does work on `admin_init` does it three times per page. Measured at the cut-over.
- **Suggested fix:** answer the three from one request, or fire `admin_init` on one of them only.

## No `MEDIA_TRASH` e2e project

- **Where:** `tests/e2e`.
- **What happens:** the Media Library's trash only appears when `MEDIA_TRASH` is on, and no Playwright project
  runs with it, so the native and hosted media screens' trash is untested.
- **Suggested fix:** a project whose environment defines `MEDIA_TRASH`.

## Existing sites query for `admin_site_url` on every request

- **Where:** `src/wp-includes/admin/schema.php`; no `db_version` bump or upgrade routine.
- **What happens:** only new installs get the option row, autoloaded. On a site installed before the cut-over,
  reading the option misses the autoloaded options and costs one query per request whenever an admin URL,
  REST init or a redirect reads it. The same goes for the network option.
- **Suggested fix:** an upgrade routine that adds the option, autoloaded, with a `db_version` bump; correct
  the schema comment.

## Site Health shows the admin's address in its non-private copy

- **Where:** `src/wp-includes/admin/class-wp-debug-data.php`.
- **What happens:** "Copy site info" includes the admin's address even when the user copies the non-private
  version. `wpurl` beside it is private.
- **Suggested fix:** mark it `'private' => true`.

## The removed-constants notice fires on every request

- **Where:** `_wp_admin_report_legacy_constants()` in `src/wp-includes/admin/detached.php`, hooked to `init`.
- **What happens:** a site that still defines `WP_ADMIN_DETACHED` or `WP_ADMIN_SITE_URL` gets the notice on
  the front end and in REST too. With `WP_DEBUG_DISPLAY` on, it is printed into JSON answers and before
  headers, and it reads "Function _wp_admin_report_legacy_constants was called incorrectly".
- **Suggested fix:** report on `admin_init` or in Site Health only, naming the constants, not the function.

## The Admin Address field can be edited when a filter overrides it

- **Where:** `src/wp-includes/admin/settings-general.php`.
- **What happens:** a host that sets the address with the `wp_admin_site_url` filter still shows an editable
  field. Saving it changes the stored option, which the filter ignores. `siteurl` and `home` are locked for
  their constants; this field is not.
- **Suggested fix:** lock the field when `wp_admin_site_url()` differs from the stored option.

## PHPDoc order in network-settings-actions.php

- **Where:** `src/wp-includes/admin/network-settings-actions.php`, the file's first docblock.
- **What happens:** the description paragraph sits after `@since`.
- **Suggested fix:** move it above the tags.

## The sign-in tests only prove a shared cookie domain

- **Where:** the detached sign-in e2e specs.
- **What happens:** locally WordPress and the admin both run on `localhost`, so they share cookies. With
  separate cookie domains, a sign-in on WordPress's own `wp-login.php` lands on the admin's sign-in form, a
  second sign-in. That's the designed behavior, but no test proves it.
- **Suggested fix:** record it in the parity notes, or add an environment with separate cookie domains.

## `install.js` builds WP-CLI commands as one shell string

- **Where:** `tools/local-env/scripts/install.js`.
- **What happens:** a `LOCAL_ADMIN_PROXY_SECRET` with a space or a shell metacharacter breaks the install or
  runs as a command.
- **Suggested fix:** the helper already returns argument arrays; pass them to `execFileSync`, as
  `throwaway.js` does.

## Denied pages show the wrong refusal text

- **Where:** `wp_admin_resolve_legacy_page()` and the router's `markup` for native pages.
- **What happens:** two older gaps, both on the router for every screen:
  - A hosted classic screen the menu refuses answers 404 "The admin page does not exist." instead of the
    classic refusal text.
  - The native `term.php`, `comment.php`, `edit-tags.php` (Author and Subscriber, and `link_category`) and
    `options.php` die with the screen's own classic text in classic. The admin shows its fallback, because
    the router's `markup` is null there.
- **Suggested fix:** carry the classic refusal text in the router's answer.

## Duplicated helpers in the REST controllers and data builders

- **Where:** `src/wp-includes/admin/` and the `class-wp-rest-admin-*` controllers.
- **What happens:** copies drift apart when one is fixed:
  - the inline-markup kses allowlist exists six times;
  - the Terms, Links, Posts and Media controllers each copy `text_error()`, the referer resolution and the
    isolated write;
  - the terms and links data builders duplicate their table call, die data, list path and request-query
    parsing;
  - message markup goes through two allowlists.
- **Suggested fix:** one `_wp_admin_inline_markup()` helper and one shared copy of each of the others.

## Parity inventory and page contract versions

- **Where:** `docs/superpowers/parity/inventory.json` generation and the page contract tests.
- **What happens:** the inventory reads the live `show_ui` of core's post types, so a plugin can change it.
  Four page contracts added in the Taxonomies batch have no version pin in the tests.
- **Suggested fix:** read the registered defaults, and pin the contract versions.

## `request_filesystem_credentials` short-circuit field

- **Where:** the REST path of `request_filesystem_credentials()`, behind the `core/filesystem-credentials`
  contract.
- **What happens:** the Themes batch left the filter's short-circuit field for this batch. When a plugin
  short-circuits the filter, the native Plugins and Themes screens may not get the same answer classic does.
- **Suggested fix:** check what classic does with a short-circuited answer and carry it through the contract.

## Plugins update and delete answers rebuild the whole list

- **Where:** the Plugins update and delete answers.
- **What happens:** each answer rebuilds the plugin list. It sets and restores `$_GET` and fires
  `current_screen`, the same way the posts and comments answer builders do. On a site with many plugins, each
  update or delete answers more slowly.
- **Suggested fix:** measure it first, then answer only the changed rows if it matters.

## The file editors' check keeps the cookie on an https-to-http redirect

- **Where:** the file editors' save check, `wp_edit_theme_plugin_file()`.
- **What happens:** if the check's GET is redirected from https to http on the same host, the short-lived auth
  cookie is sent over http.
- **Suggested fix:** drop the cookie when the redirect downgrades the scheme.

## `theme-install-page.php` is about 1,000 lines

- **Where:** `src/wp-includes/admin/theme-install-page.php`.
- **What happens:** one file holds several concerns, which makes it hard to change one safely.
- **Suggested fix:** split it by concern.
