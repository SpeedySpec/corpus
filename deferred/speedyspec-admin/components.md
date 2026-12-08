# Components

Native page components, shared parts and styles in `site/`, from step 3.

## A select-all state, table and display copies

- **Where:** the list table and comment components.
- **What happens:** the select-all checkbox state is wrong after a shift-select or an empty list; `setTitle` survives
  a same-path navigation; `withMenuCounts` adds bubbles to submenus; small display copies on the client (number of
  columns, tag strip, page classes, count fallback) duplicate server data; `pagedPath` loses the page after a second
  `?` or `#`; `selectable` defaults to true; the primary row header lacks an `aria-label`.
- **Suggested fix:** derive each from the server answer or the router.

## Following the current URL does not reload the list

- **Where:** `follow()`.
- **What happens:** following to the address already shown does not reload the list.
- **Suggested fix:** reload when the target equals the current path.

## Quicktags can initialise twice and are destroyed by id

- **Where:** the quicktags adapter.
- **What happens:** a second initialisation on one editor, and the destroy goes by id so a reused id can close the
  wrong one.
- **Suggested fix:** keep a handle per editor.

## Comment list: a hung answer, a failed toggle and stale rows

- **Where:** the Comments page moderation requests.
- **What happens:** an answer that never arrives blocks later answers (no API timeout on moderation requests);
  `drain()` has `try/finally` without `catch`; a failed dim toggles a row that was already replaced; trashing a row
  during its Quick Edit save keeps the form open; a stale answer dropped across a data change can leave a row wrong
  until reload (classic does the same).
- **Suggested fix:** add a timeout and a catch, and drop answers for replaced rows.

## Comment list: keyboard and accessibility

- **Where:** the Comments page.
- **What happens:** hotkeys skip undo rows; no `p=` heading (needs a frame heading channel); the shared views
  separator whitespace differs; `actionsHtml` has no `role=button`; `#delete_all2` is hidden.
- **Suggested fix:** fix each, matching classic.

## Comment edit form

- **Where:** the comment edit form.
- **What happens:** focus goes to the body after a failed Update; the timestamp Edit focuses `#mm` not the first
  translated field; "Submitted on" and "In reply to" are not reset on a data refresh; Update is re-enabled while the
  location loads (double submit); an unfollowable answer leaves the form silently; the 1.0.0 holder replacement
  ignores `containerIds`; a plugin's jQuery submit `preventDefault` cannot stop the Vue save; an in-flight save
  closes or errors a newly opened form; Q1's gap is silent in the UI.
- **Suggested fix:** fix each; Q1 awaits the owner.

## Posts: a few client details

- **Where:** Posts components.
- **What happens:** an identical error is not spoken again; the `Bubble` component was renamed; the plugin box
  wrapper has odd padding.
- **Suggested fix:** re-announce repeated errors; fix the wrapper.

## `edit.css` restyles the kit's `p.description`

- **Where:** `edit.css`.
- **What happens:** it gives the classic look to the kit's description paragraph, and `edit` loads before
  `admin-menu` (no conflict today).
- **Suggested fix:** scope the rule to the edit page.

## The Help button briefly disappears on navigation

- **Where:** the Help button (keyed remount).
- **What happens:** for one tick the button vanishes when the user moves between pages.
- **Suggested fix:** keep the element between pages.

## An `Interpolate` tag loses its `href` when a translation hard-codes the URL

- **Where:** the `Interpolate` function.
- **What happens:** if a translator writes the URL into the text, the link has no `href`.
- **Suggested fix:** keep the tag's own `href` when the text carries none.

## Duplicated avatar HTML and random-string bias

- **Where:** `avatarHtml` (also in `legacySections.actions`), and the random-string helper.
- **What happens:** the same HTML in two places; modulo bias in random strings (harmless).
- **Suggested fix:** share `avatarHtml`.

## Plugin-install page details

- **Where:** `plugin-install.js` and related components.
- **What happens:** `events.js` omits the `wp-plugin-activate-success` and `wp-plugin-activate-error` events classic
  triggers for card Activate; the `core/plugin-information` contract omits `facts.tested` and its `notices` type
  allows only `error|warning` where the component accepts `info|success`; cancelling the credentials prompt for an
  overwrite deletes the package but leaves the comparison panel showing, so "Replace current with uploaded" points at
  a deleted package; `UploadForm`'s `upload.hooksHtml` has no `@click` legacy-link handling although the contract
  promises it; `plugin-install.js` cancels answers two ways (the `generation` checks and `answers.ordered()`) and is
  747 lines; the overwrite block is copied from `plugin-install/upload.js` and should be in
  `package-parts/upload-result.js`.
- **Suggested fix:** emit the events, correct the contract, clear `uploadResult` after the delete, emit
  `legacy-click`, pick one cancel method, and split the file.

## `kit.css` carries `dialog#plugin-information` styles

- **Where:** `site/styles/kit.css`.
- **What happens:** the rules belong to the default plugin-information component, not to the kit, so a replacement
  inherits rules it did not ask for.
- **Suggested fix:** move them to the component's own stylesheet.

## Plugins page: job routes, size and next-update

- **Where:** `plugins.js`, `auto-updates.js`.
- **What happens:** delete and update jobs post to hard-coded `plugins/delete` and `plugins/update` with a body the
  page builds, instead of the action's `request.path` and `body`; the file is 574 lines (split the queue shell into
  `plugins/jobs.js`); `auto-updates.js` decides the next-update visibility in JavaScript.
- **Suggested fix:** take the route and body from the request; split; send `nextUpdateShown` from the server.

## Themes and theme-install page details

- **Where:** `themes.js` (625 lines), `theme-install.js` (745 lines), the preview check.
- **What happens:** the files are large (move the request builders and `mergeCard()` to
  `theme-install/directory.js`); the preview origin check compares host and port literally (`:443` against none).
- **Suggested fix:** split; compare normalised origins.

## `frame.css` reduced-motion reset animates `visibility`

- **Where:** `frame.css` lines 270 to 279.
- **What happens:** the reduced-motion reset transitions `visibility`, so focus restores lag across the site.
- **Suggested fix:** scope `transition-property`, or exempt `visibility`.

