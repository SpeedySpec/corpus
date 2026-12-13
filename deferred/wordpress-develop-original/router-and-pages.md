# Router and pages

The registry of native pages and component replacements, the admin menu, page capabilities and the redirect guard.
`src/wp-includes/admin/` (pages, core pages, router), steps 1 to 3.

## Component replacement arguments are not guarded

- **Where:** `register_admin_component_replacement()`.
- **What happens:** a non-array `$args` is not checked, and the registered key is normalised in a way that is not
  documented. A plugin that passes the wrong shape gets a PHP error instead of a clear refusal.
- **Suggested fix:** reject a non-array `$args` and document the key normalisation.

## An empty `text_domains` array is rejected without saying so

- **Where:** the page registration (`pages.php`, the `text_domains` check).
- **What happens:** registering a page with an empty list of text domains fails, but the PHPDoc does not say that an
  empty list is not allowed.
- **Suggested fix:** state the rule in the DocBlock.

## The `$scheme` argument is ignored when the admin is detached

- **Where:** the admin URL function that takes `$scheme`.
- **What happens:** the scheme is silently dropped, so a caller that asks for `http` or `https` gets the admin
  site's own scheme.
- **Suggested fix:** note it in the DocBlock.

## The top-level `position` only orders native pages among themselves

- **Where:** the menu sort and `make_root_relative()`.
- **What happens:** a native page's `position` is not compared with classic menu items, so a plugin cannot place a
  native page before a classic one. The `make_root_relative()` PHPDoc is also misaligned.
- **Suggested fix:** document the limit, or sort native and classic items together.

## `sort_menu()` keeps a `function_exists` guard

- **Where:** `wp-admin/includes/menu.php`.
- **What happens:** nothing visible: the guard is left over and does not change behaviour.
- **Suggested fix:** remove the guard.

## An unrelated `wp_die()` in an `admin_menu` callback looks like access denied

- **Where:** the page access check that runs `admin_menu` callbacks.
- **What happens:** a `wp_die()` raised for another reason in a plugin's `admin_menu` callback is swallowed and the
  user is shown "access denied".
- **Suggested fix:** tell an access refusal apart from other `wp_die()` calls, or let the others through.

## Super-admin shortcut lists pages nobody can open

- **Where:** the super-admin short-circuit in the page capability check.
- **What happens:** it lists pages whose capability resolves to `do_not_allow` (for example when
  `DISALLOW_FILE_MODS` is set), so a super admin sees a menu entry that always refuses.
- **Suggested fix:** drop pages whose capability resolves to `do_not_allow`.

## A capability left on another site can grant this site's page file

- **Where:** the page capability check on multisite.
- **What happens:** a custom capability that an inactive plugin left on another site can grant the current site's
  page file. `switch_to_blog()` also sits just outside the `try`, so a failure there is not cleaned up.
- **Suggested fix:** move `switch_to_blog()` inside the `try`, and check the capability against the current site.

## The exact path check is not case-exact on case-insensitive disks

- **Where:** the "exact" real-path check of page files.
- **What happens:** on a case-insensitive file system, a path in different letter case passes the check.
- **Suggested fix:** compare the case-exact path.

## A forbidden URL opened directly shows a screen with no frame

- **Where:** the router's forbidden screen.
- **What happens:** opening a refused address straight from the browser shows the forbidden message without the
  admin frame (menu and header).
- **Suggested fix:** render the forbidden message inside the frame.

## The `admin_action_{$action}` note is too narrow

- **Where:** the router's DocBlock about `admin_action_{$action}`.
- **What happens:** it describes `admin.php` only, but the hook fires on every screen, `admin.php` included.
- **Suggested fix:** widen the note.

## The unregistered-path rule compares counts, not refinement

- **Where:** the rule that decides which unregistered path wins.
- **What happens:** it compares the number of query pairs, so an unrelated two-pair unregistration at the same file
  can win over the one that is meant.
- **Suggested fix:** check that one set refines the other.

## The Posts capability is read once at init

- **Where:** page registration for Posts, `init` priority 10.
- **What happens:** a plugin that changes the capability after priority 10 is not seen.
- **Suggested fix:** read the capability when the page is checked.

## A post type and a taxonomy with the same name resolve to the post type

- **Where:** screen lookup for list pages.
- **What happens:** the same as `WP_Screen::get()`, so it matches classic; recorded because the native page gives no
  sign of the clash.

## Unknown or late post types show Posts help next to the error

- **Where:** the list page's help tabs.
- **What happens:** a post type that is unknown, or registered late, shows the Posts help tabs beside the error.
- **Suggested fix:** show no help, or the generic help, for an unknown type.

## Subsite editor pages have no network redirect

- **Where:** the editors' routes on a subsite.
- **What happens:** classic first redirects a subsite's theme or plugin editor to the network address; the native
  page does not, and no test says so.
- **Suggested fix:** add a test, or list it as covered-differs.

## Resume does not also require `switch_themes`

- **Where:** the theme resume route.
- **What happens:** classic gates every action on `switch_themes` before `resume_theme`; the route checks only
  `resume_theme`. A custom role with `resume_themes` but not `switch_themes` can load a paused theme's `functions.php`
  through the route. Default roles are not affected.
- **Suggested fix:** require both, or list it as covered-differs.
