# Step 5: removing the classic admin

The detached admin's last step. Not started; deferred on 2026-12-08 after the cut-over (step 4) merged. It waits on
the open question in [decisions.md](../speedyspec-admin/decisions.md) about deleting WordPress PHP.

## What goes

- **Where:** `src/wp-admin/` screen files, then the compatibility shims.
- **What happens:** after the cut-over every screen file only redirects to the admin, so the files are dead
  weight that still load `admin.php`. The shims kept for code that includes them go last.
- **Suggested fix:** delete them along with what only existed to compare classic with native:
  - the classic-screens test plugin;
  - the parity oracle: the must-use plugin and the `X-WP-E2E-Classic` header the detached specs use to load
    the classic screen beside the native one;
  - the parity comparison checks in the detached e2e specs.

## What stays

- **Where:** the files the hosted screens and the installer need.
- **What happens:** these screens are still WordPress's own pages inside the admin's frame, or answer directly,
  so deleting their files breaks them.
- **Suggested fix:** keep:
  - `update-core.php`;
  - `edit.php` for Patterns, `upload.php` for the Media Library grid, `media-upload.php` for the legacy media
    popup, and `async-upload.php`, which the popup and the media modal post to;
  - the block editors, the Customizer, the site editor, Connectors and the Font Library;
  - the files that answer directly: `install.php`, `setup-config.php`, `upgrade.php`, `maint/repair.php`,
    `admin-ajax.php`, `admin-post.php`, `load-scripts.php`, `load-styles.php`.

## The file editors' save check needs a target

- **Where:** `wp_edit_theme_plugin_file()` and `POST wp-admin/v1/file-editor/save`.
- **What happens:** after a save to an active theme's or plugin's PHP file, WordPress checks that the site
  still runs with a GET to `theme-editor.php` or `plugin-editor.php` (then the home page). If those files are
  deleted, the check fails and every edit to an active PHP file is reverted.
- **Suggested fix:** before the files go, either keep `theme-editor.php` and `plugin-editor.php` answering the
  check (the proxy already forwards the check's GET to WordPress), or point the check at another target.
