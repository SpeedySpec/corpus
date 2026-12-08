# Shell and router

The admin shell, page host, stylesheet adoption, live updates and the router in `site/`.

## `PageHost` always renders an h1

- **Where:** `PageHost`.
- **What happens:** a page module that also renders its own h1 would give two. The contract does not say so.
- **Suggested fix:** state in the contract that page modules must not render an h1.

## `Shell` reads `globalThis.location` in a computed value

- **Where:** `Shell`.
- **What happens:** the value is not reactive and is hard to test.
- **Suggested fix:** pass the location in.

## The flyout closes on a null `relatedTarget`

- **Where:** the admin menu flyout.
- **What happens:** in Safari a button does not take focus on click, so the flyout closes when a button inside is
  clicked.
- **Suggested fix:** treat a null `relatedTarget` as "still inside".

## `stylesheets.js` does not adopt core links already on the page

- **Where:** `stylesheets.js`.
- **What happens:** stylesheet links present before the shell starts are not adopted, so they may load twice or
  drop on navigation.
- **Suggested fix:** adopt existing links at start.

## `markFailed( contractId )` records the key configured at call time

- **Where:** the component replacement fallback.
- **What happens:** if the configuration changes between resolving a replacement and a render error, the error
  poisons the new replacement.
- **Suggested fix:** pass the resolved key in.

## Classic scripts can reach the shell

- **Where:** same-origin hosting of classic screens.
- **What happens:** classic-screen scripts can reach the parent DOM, `__wpAdmin`, the router through `provides`, and
  the REST client. This is inherent in same-origin hosting.
- **Suggested fix:** document it in the developer note; use a `postMessage`-based positive signal if isolated frames
  are ever needed for the long term.

## Fonts in the inline editor CSS and TinyMCE skin stay on the WordPress origin

- **Where:** the editor styles.
- **What happens:** they load from the WordPress origin because of CORS. A plugin filter at priority above 100 can
  turn isolation back on.
- **Suggested fix:** follow-up to serve them from the admin origin.

## A locale change from a live manifest does not reload the page's plugin text domains

- **Where:** `app.js` (`domains: []`), `onManifest` live branch.
- **What happens:** after the locale changes, plugin strings stay in the old language until a reload. The live
  branch has no unit test.
- **Suggested fix:** reload the domains on a locale change, and test it.

## `refresh()` and `load()` do not bump the navigation counter

- **Where:** the router.
- **What happens:** state that depends on the counter is not reset after a refresh.
- **Suggested fix:** bump it.

## `protected.js` passes an unused `api` to `startLive`

- **Where:** `protected.js`.
- **What happens:** nothing visible; the argument is dead.
- **Suggested fix:** remove it.

## A persistent stray 404 or 403 re-validates on every tick

- **Where:** the live validation loop.
- **What happens:** a page that keeps answering 404 or 403 is checked on every tick, indefinitely (a quiet, steady
  load).
- **Suggested fix:** back off after repeated refusals.

## `form.submit()`, `_parent`, `<base target>` and nested-frame `_top` are not intercepted

- **Where:** classic screen hosting.
- **What happens:** they fail closed (the navigation is blocked), so a plugin using one finds it does nothing.
- **Suggested fix:** intercept them if plugins need them.

## Any future top-window message listener must check origin and source

- **Where:** `updates.js` posts to `window.parent`.
- **What happens:** nothing yet; a listener added later without the check could trust a foreign window.
- **Suggested fix:** note the rule where messages are sent.
