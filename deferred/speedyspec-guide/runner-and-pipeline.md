# Runner and pipeline

The examples runner in `runner/`, and the `guide` pipeline steps.

## The areas check reads a shadowed variable

- **Where:** `runner/src/areas_check.rs` (tested in `runner/tests/areas.rs`), the check that the runner makes every worker wiring call.
- **What happens:** the check reads bindings by name. When the worker reuses a name, the check can pick the wrong one.
  The worker's settings code does this with `hooks`, so the check reported that `WpHooksArea.clone` was missing when
  it wasn't. A similar worker change could report a missing call that isn't, or miss one that is.
- **Suggested fix:** resolve each binding at the line where it is used, not by name alone.

## `extract` and `conversion` fail on macOS with no message

- **Where:** `packages/adapter-php-parser-source`, which runs the machine's `php` (Herd PHP 8.4 here).
- **What happens:** both steps exit 255 with an empty stderr, so `bun run guide all --offline` doesn't finish on a
  Mac. `validate` on its own still works against the committed `generated/` files. CI on Linux is not affected.
- **Suggested fix:** pass the PHP error through to stderr, then find the cause; a memory limit is the likeliest.
