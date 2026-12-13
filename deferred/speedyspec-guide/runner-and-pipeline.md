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

## `repoint.ts` also moves citations that have no hash yet

- **Where:** the citation re-point script, used when the server pin moves.
- **What happens:** it moves every citation that has no hash, not only the ones in the validate output it is given.
  Run after new citations are written, it shifts them onto the wrong lines. It did so to seven new citations while the
  guide was pinned to the admin API's phase 6E (SpeedySpec/speedyspec-guide#67); they were restored by hand.
- **Suggested fix:** limit it to the citations named in the validate output.

## The runner's `database.rs` copy is behind the pinned server

- **Where:** `runner/src/database.rs`, `runner/src/sides.rs` and `runner/Cargo.toml`, at the phase 6 trust-model pin
  (server 01dd1b06, SpeedySpec/speedyspec-guide#68).
- **What happens:** that pin includes the server's native plugin headers and paths (#267), whose `PluginsArea` the
  runner's copy lacks. The runner test `the_runtime_side_boots_every_worker_area` fails, so guide main CI is red.
  SpeedySpec/speedyspec-guide#65 carries the runner change.
- **Suggested fix:** merge #65, or copy `database.rs` again and add the `speedyspec-wp-plugins-php` dependency.

## The rest-api seam misses two runtime methods

- **Where:** `seams/rest-api/seam.yaml`, since the content-routes pin (server dbc837a7, SpeedySpec/speedyspec-guide#64).
- **What happens:** the runtime adds `SpeedySpec\Rest\Internal\Adapter::empty_object` and `::empty_objects`, and the
  seam does not list them, so the online `validate` in CI fails (`MembersListed`). The offline validate does not catch
  it. SpeedySpec/speedyspec-guide#65 lists them.
- **Suggested fix:** merge #65, or list both methods in the seam.
