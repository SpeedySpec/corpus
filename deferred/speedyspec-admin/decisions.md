# Open decisions after the cut-over

These wait on the owner. Each one decides what a later batch builds, so nothing is built for them yet. From the
detached admin's step 4, the cut-over (SpeedySpec/speedyspec-admin#12, merged 2026-12-08).

## Client-side media processing is off in the detached admin

- **Where:** the media upload screens and the media modal hosted by the admin site.
- **What happens:** WordPress can resize and convert images in the browser before upload. That needs a
  cross-origin isolated document, which lives in another agent cluster, and the admin's frame host has to read
  the frame's location. So the detached admin turns client-side processing off on every request
  (`_wp_admin_detached_disable_client_side_media_processing()`), and images are processed on the server.
  39 classic Playwright cases are marked `fixme`: 21 for the Media Library grid and the media modal (H2), and 18
  for Upload New Media (H3). The native Upload New Media page has no plupload at all.
- **Open question:** should the detached admin support client-side media processing? If yes, it is a batch of
  its own: a frame host that talks to the frame over `postMessage` instead of reading its location, and a
  native upload pipeline for Upload New Media.

## The WordPress side of the cut-over is not pushed

- **Where:** the WordPress clone's branch `detached-admin/step-4-cut-over`.
- **What happens:** the merged admin site needs that branch's PHP (the `admin_site_url` option, the redirect
  of every screen file to the admin, the router's upgrade redirect). It exists only on the owner's machine.
  Its local environment defaults to `LOCAL_ADMIN=true`, and `env:start` refuses to start without the admin
  checkout beside it, so WordPress's own GitHub workflows would stop at `env:start` if the branch were pushed.
- **Open question:** does the branch get pushed, and where? If it does, the workflows need the admin checked
  out beside WordPress, or `LOCAL_ADMIN=false`.

## Step 5 and the rule against deleting WordPress PHP

- **Where:** step 5, the removal (see [removal.md](../wordpress-develop-original/removal.md)).
- **What happens:** step 5 deletes classic screen files. SpeedySpec's rule is that no WordPress PHP is deleted
  until everything is ported to Rust.
- **Open question:** does that rule cover the detached admin's WordPress clone, or only SpeedySpec's own
  `wordpress-develop`? Step 5 waits on the answer.
