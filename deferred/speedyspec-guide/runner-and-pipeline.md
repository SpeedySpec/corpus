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
  The same cause fails 11 of `bun test`'s tests on a Mac (checked on main at b4717ea4): the `PhpParserSource` tests,
  `computeHistory` and its progress test, the broken-tag test, and the pipeline tests that run `extract`. Each fails
  on the extractor's exit 255. The 20 failures seen while pinning the guide to phase 7 (site build and history among
  them) do not appear on main.
- **Suggested fix:** pass the PHP error through to stderr, then find the cause; a memory limit is the likeliest.

## The runner's users contracts are older than the pinned platform

- **Where:** `runner/Cargo.toml` and `sources.json`, at the phase 7 pin (server dbc837a7, platform 82b730f6).
- **What happens:** the pinned platform has `speedyspec-wp-users-contracts` 0.8.0, which adds default methods for
  users phase 7. The server and the runner still depend on 0.7.0. The users contracts' symbol pages cite only the
  methods the server's twins expose, so the guide does not yet document the 0.8.0 methods.
- **Suggested fix:** move the runner to 0.8.0 when the server does (users phase 7), and document the new methods
  then.
