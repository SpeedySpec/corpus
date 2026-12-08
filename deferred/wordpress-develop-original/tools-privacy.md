# Tools and privacy

The native Tools, Import, Export and Privacy pages. Step 3, ninth batch.

## `wp_admin_importer_row()` is public but needs the caller's admin includes

- **Where:** `wp_admin_importer_row()`.
- **What happens:** it works only when the caller has already loaded the admin include files, so another caller can
  hit an undefined function.
- **Suggested fix:** load what it needs, or make it private.

## Deleting a plugin from the Import screen answers an activate action for a gone plugin

- **Where:** `plugins/delete` with screen `import`.
- **What happens:** the answer offers an activate action for a plugin that no longer exists.
- **Suggested fix:** answer no action after a delete.

## The session-controller skip depends on registration order

- **Where:** `core-pages.php` (the guide registered before the tab).
- **What happens:** the skip works only because the guide is registered before the tab; reordering the two breaks
  it.
- **Suggested fix:** decide it from the page, not from order.

## A plugin filter can fail the page capability but not the tab callback

- **Where:** the Privacy options-privacy save and other `_wp_admin_page_capability()` callers.
- **What happens:** a user with `manage_privacy_options` whom a plugin filter makes fail every plain page's
  capability would still run the tab callback on an options-privacy save. The other callers of
  `_wp_admin_page_capability()` were not checked.
- **Suggested fix:** check the page capability first in every caller.

## The Privacy guide writes on a read

- **Where:** the unlocked guide page.
- **What happens:** a read of the policy page writes `_wp_suggested_privacy_policy_content` (classic does too).
- **Suggested fix:** none needed for users; lock tests that read it.

## The remembered language resets a deliberate Arabic site

- **Where:** `rememberLanguage()` in the fixtures.
- **What happens:** the heuristic resets a site that is deliberately `ar`; the docblock should mention the language
  pack case.
- **Suggested fix:** compare against what the test installed.

## The five-key redirect array is written twice

- **Where:** the Tools redirect handling.
- **What happens:** the same array literal appears twice.
- **Suggested fix:** share one constant.

## `WP_LOAD_IMPORTERS` is defined for any method

- **Where:** the importer test harness.
- **What happens:** the constant is defined whichever method runs, so another test method can see it.
- **Suggested fix:** define it only in the methods that need it; restore `$wp_importers` with `unset`, not `null`.

## Compound relay hook names in `lib.php`

- **Where:** `lib.php`, relay hooks.
- **What happens:** the names are compound and hard to tell apart.
- **Suggested fix:** use shorter, separate names.
