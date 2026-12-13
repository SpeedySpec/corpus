# The admin API's pages

`content/install/connected-installations.mdx` and the admin pages under `content/speedyspec/admin/`.

## "Who may connect" still offers the web server's user

- **Where:** the connected-installations operator page, section "Who may connect".
- **What happens:** the page's new trust model (SpeedySpec/speedyspec-guide#68) says to run the front under a
  dedicated OS user, but "Who may connect" still lets the front run as the web server's user. A note on the page
  points out the conflict.
- **Suggested fix:** recommend loopback TCP or a dedicated user there, and drop the shared-user option.
