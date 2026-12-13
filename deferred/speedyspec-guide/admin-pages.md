# The admin API's pages

`content/install/connected-installations.mdx` and the admin pages under `content/speedyspec/admin/`.

## "Who may connect" still offers the web server's user

- **Where:** the connected-installations operator page, section "Who may connect".
- **What happens:** the page's new trust model (SpeedySpec/speedyspec-guide#68) says to run the front under a
  dedicated OS user, but "Who may connect" still lets the front run as the web server's user. A note on the page
  points out the conflict.
- **Suggested fix:** recommend loopback TCP or a dedicated user there, and drop the shared-user option.

## Two admin function pages promise parameters they do not list

- **Where:** `content/speedyspec/admin/_ss_admin_guard_after_switch_theme.mdx` and
  `_ss_admin_end_after_switch_theme_guard.mdx`, the first paragraph.
- **What happens:** each page says the PHPStorm stub "has the parameters below", but neither function takes a
  parameter and neither page has a parameters section. A reader looks for a list that is not there.
- **Suggested fix:** say the stub declares no parameters, and
  re-run `validate`.
