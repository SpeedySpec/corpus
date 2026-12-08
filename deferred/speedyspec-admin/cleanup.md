# Cleanup batch

Work the step 3 batches and the cut-over (step 4) set aside for one cleanup batch, plus the cut-over review's
Minor findings for the admin site. Recorded 2026-12-08.

## The frame has no folded menu or color schemes

- **Where:** the admin frame (`site/` shell and `frame.css`).
- **What happens:** classic's "Collapse menu" and the user's admin color scheme don't apply to the detached
  admin. Every user sees the expanded menu in the default colors.
- **Suggested fix:** read the user's `admin_color` and folded-menu setting, and style the frame from them.

## A non-member can't open a subsite until a member has

- **Where:** `lookupSite()` in `server/proxy.mjs`.
- **What happens:** the proxy learns a subsite only from the caller's own sites list. Until a member of a
  subsite has opened it, a network user who isn't a member gets 404 `admin_unknown_site` for every page there.
  Classic lets them in.
- **Suggested fix:** look an unknown site up through WordPress instead of the caller's list.

## Some subsite addresses can't be opened directly

- **Where:** `server/proxy.mjs`, `site/runtime/router.js`, and the pattern `^/[^/]+/$` in WordPress's
  `class-wp-rest-admin-sites-controller.php`.
- **What happens:** a subsite whose path has more than one segment, such as a network installed in a
  subdirectory (`/wp/blog/wp-admin/`), gets the proxy's JSON 404. A subsite at `/sites/` is taken for the
  admin's `/sites/{id}/` prefix and lands on not found.
- **Suggested fix:** match any path ending in `/wp-admin/…` and ask `sites?path=` with the full path; treat
  only `/sites/{digits}/` as the prefix.

## The shell answers non-document requests under `/{x}/wp-admin/`

- **Where:** `server/proxy.mjs`, the subsite shell.
- **What happens:** a `fetch()` of `/blog/wp-admin/admin-ajax.php`, or a stylesheet at
  `/blog/wp-admin/css/x.css`, on the admin's address gets the shell's HTML with 200 instead of a 404. That
  shows up as a JSON parse or MIME error far from the cause.
- **Suggested fix:** answer with the subsite shell only when `Sec-Fetch-Dest` is `document` or absent.

## Connection Information's heading level differs from classic

- **Where:** the Connection Information dialog on the native Themes screens.
- **What happens:** its heading is `h1` natively and `h2` in classic, so screen reader users get a different
  outline.
- **Suggested fix:** use `h2`.

## The reduced-motion rule lags visibility and focus

- **Where:** `frame.css`, `* { transition-duration: 0.01ms }` under `prefers-reduced-motion`.
- **What happens:** with reduced motion on, showing or hiding an element and restoring focus lag behind
  across the whole admin. Add Themes works around it with a bounded retry.
- **Suggested fix:** use `transition: none` for reduced motion, or end transitions without waiting on
  `transitionend`.

## Large files on the Themes screens

- **Where:** `site/components/core/theme-install.js`, `themes.js`, and `test/…/themes-constants.test.js`.
- **What happens:** each file holds several concerns, which makes it hard to change one safely.
- **Suggested fix:** split each by concern.

## About screen test gaps

- **Where:** the About e2e specs.
- **What happens:** their assertions are looser than the other batches', so some regressions would pass:
  - one case's origin assertion, its `expect.poll` timeouts and its Back assertion;
  - a second spec duplicates the first's snapshot helpers and uses loose locators.
- **Suggested fix:** tighten the assertions, and share the snapshot helpers.
