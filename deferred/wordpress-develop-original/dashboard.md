# Dashboard

The native Dashboard, its widgets and screen assets. Step 3, second batch.

## `_wp_admin_screen_globals` reads wp-admin files on disk

- **Where:** `_wp_admin_screen_globals`.
- **What happens:** it depends on files in `wp-admin` being present, so a layout without them gives no globals.
- **Suggested fix:** use a static map, or let a site override it.

## Identical HTML from two plugins collapses into one

- **Where:** the Dashboard's plugin HTML collection.
- **What happens:** two pieces of identical HTML are treated as one and shown once.
- **Suggested fix:** key on the source, not the text.

## One-shot notices are lost if the notices request fails

- **Where:** the notices answer for the Dashboard.
- **What happens:** a notice that is shown only once is lost if the request for notices fails or is dropped. Classic
  is close to this.
- **Suggested fix:** keep unshown notices until the answer is received.

## The core update nag on a native page is covered by PHP only

- **Where:** update notices on native pages.
- **What happens:** the nag comes from PHP alone; there is no check on the site side.

## A failed screen-assets request leaves plugin widgets without their scripts' dependencies

- **Where:** the screen-assets request, and the late handlers.
- **What happens:** if it fails, plugin widget scripts load without the classic dependencies, silently. Globals are
  withdrawn while late handlers still run.
- **Suggested fix:** keep globals until the handlers finish, and show an error.

## A failing `current_screen` callback stays listed

- **Where:** scripts and styles queued by a `current_screen` callback that then fails.
- **What happens:** assets queued before the failure remain on the list.
- **Suggested fix:** drop the assets of a failed callback.

## A reading trick for `rawValues` is obscure

- **Where:** the `rawValues` dependency in the Dashboard component.
- **What happens:** nothing breaks; the dependency trick is hard to follow.
- **Suggested fix:** comment it, or write it plainly.
