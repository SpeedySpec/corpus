# Proxy

The Node proxy in `server/`: forwarding to WordPress, the sign-in and site map, static files and the scrape loopback.

## `X-Forwarded-Proto` is read from the socket only

- **Where:** the proxy's request handling.
- **What happens:** behind a TLS terminator the proxy does not see that the browser used https, so links and cookies
  can be built for http.
- **Suggested fix:** add a trust-proxy option that reads the header from a trusted hop.

## The network admin of a secondary network has no address on the admin site

- **Where:** the proxy's address map for multisite.
- **What happens:** a secondary network's admin cannot be reached from the admin site. A header sent straight to
  WordPress also bypasses the cut-over redirect (harmless).
- **Suggested fix:** give each network an address.

## `start.mjs` swallows every uncaught error after it starts listening

- **Where:** `server/start.mjs`.
- **What happens:** a corrupted process keeps running, so a process manager never restarts it.
- **Suggested fix:** log and exit on an uncaught error.

## An upstream that stops reading mid-upload reports 408, not 504

- **Where:** the upload forwarding.
- **What happens:** the browser is told the request timed out when WordPress is the one that stalled.
- **Suggested fix:** report 504 when the upstream stalls.

## A client hangs on an unsolicited upstream 101

- **Where:** the upstream response handling. It was there before this work.
- **What happens:** if WordPress sends a 101 nobody asked for, the browser's request never finishes.
- **Suggested fix:** close the connection on an unsolicited upgrade.

## A bad `home` in one user's sites answer poisons the global map

- **Where:** the sites map cache.
- **What happens:** a wrong `home` value from one user's answer stays in the shared map until it expires, for every
  user.
- **Suggested fix:** keep the map per user, or validate before sharing.

## The negative cache cap is untested

- **Where:** the 1000-entry cap on cached refusals.
- **What happens:** no test shows the cap works.
- **Suggested fix:** add a test (see tests.md).

## The shell is not sent with `frame-ancestors 'none'`

- **Where:** the proxy's shell response headers.
- **What happens:** another site could frame the admin shell.
- **Suggested fix:** send `Content-Security-Policy: frame-ancestors 'none'`.

## The scrape rule is broader than the loopback it serves

- **Where:** `upstream.mjs`, `isScrapeLoopback`.
- **What happens:** any `/wp-admin/*.php` screen with two dummy parameters is proxied as a top-level browser
  document, which bypasses the native shell for any screen. It gives nothing beyond what classic `wp-admin` allows.
  The only real loopback targets are the theme and plugin editors.
- **Suggested fix:** match `(network/)?(theme|plugin)-editor\.php` only, and require an absent `Sec-Fetch-Dest`
  (WordPress's `wp_remote_get()` sends none; browsers always do).

