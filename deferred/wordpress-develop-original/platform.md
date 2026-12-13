# Platform

The detached admin's own plumbing: router version, bridge code, translations, sign-in, language files, and the
`wp-admin/includes` move. Steps 1 and 2.

## `wp_admin_router_version()` writes an option on first read

- **Where:** `wp_admin_router_version()`.
- **What happens:** the first read writes an option, even on a front-end request of a classic (not detached) site.
- **Suggested fix:** compute without writing; write on first change.

## Bump hooks are registered and write options when not detached

- **Where:** the router-version bump hooks.
- **What happens:** they are added when the admin is not detached, so `set_user_role` (fired on user creation) writes
  options for sites that never use the detached admin.
- **Suggested fix:** register the hooks only when detached.

## A plugin-set `rest_url_prefix` is not detected

- **Where:** the REST address detection.
- **What happens:** a plugin that changes `rest_url_prefix` is not seen.
- **Suggested fix:** document it, or read the filtered prefix.

## `admin_init` outside the admin raises a privacy-policy notice

- **Where:** the code that fires `admin_init`.
- **What happens:** `wp_add_privacy_policy_content` is called outside the admin and raises a notice.
- **Suggested fix:** call it where the admin is loaded.

## `legacy-bridge.php` is about 815 lines

- **Where:** `legacy-bridge.php`.
- **What happens:** nothing breaks; it is large for one file.
- **Suggested fix:** split by responsibility.

## Sign-in answers username enumeration the way `wp-login.php` does

- **Where:** the sign-in route.
- **What happens:** it tells unknown usernames from wrong passwords as `wp-login.php` does. Kept on purpose, for
  parity.
- **Open question:** whether to tighten both.

## Translations are parsed before the ETag is checked

- **Where:** the translations route.
- **What happens:** the cost of parsing the translation files is paid on every request, even when the ETag would
  answer 304.
- **Suggested fix:** compute the ETag from the file stamps first.

## Parser and note: `admin_action_{$action}` and nested arrays

- **Where:** the screen-file parser for `admin.php`.
- **What happens:** the parser stops at the first closing bracket, so a nested array would be cut short. None exists
  today. The multisite regeneration check was not re-run after the second review.
- **Suggested fix:** parse nested arrays or fail loudly; re-run the check.

## Constant docblocks say "relative" for absolute values

- **Where:** the constants moved to `wp-includes` in step 2.
- **What happens:** the docblocks say the values are relative; they are absolute.
- **Suggested fix:** correct the wording.

## `fileowner( __FILE__ )` now samples a `wp-includes` file

- **Where:** `file.php`.
- **What happens:** it reads the owner of a `wp-includes` file, where it used to read `wp-admin`'s. They differ only
  if the two directories have different owners. Accepted.
- **Suggested fix:** note it where the move is described.

## `$skip_names` is not aligned and drop-ins are still scanned

- **Where:** the `$skip_names` assignment and the scan of local `wp-content` drop-ins (`db.php` and others).
- **What happens:** PHPCS may warn about alignment; drop-ins are scanned although they are not code the admin
  needs.
- **Suggested fix:** align, and skip drop-ins.

