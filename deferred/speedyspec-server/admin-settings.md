# Admin settings screens and the Settings API

`speedyspec-admin-settings`, `speedyspec-admin-privacy`, `speedyspec-wp-settings`, `speedyspec-wp-settings-php`,
`speedyspec-wp-settings-contracts`. From ss-admin-api phase 3, merged as #227.

## Behaviour that differs from WordPress

### On the classic save path, the capability filter runs before `admin_init`

- **Where:** the classic `options.php` save path.
- **What happens:** `option_page_capability_{$option_page}` runs before `admin_init`. WordPress runs `admin_init`
  first, so a plugin that adds that filter inside `admin_init` is not heard on this path.
- **Suggested fix:** fire `admin_init` before the capability check, as `wp-admin/options.php` does.

### The fast-path watch list misses option hooks fired inside `update_option()`

- **Where:** the settings save fast path's watch list.
- **What happens:** it watches for plugin hooks that force the slow path, but not `pre_option_*` and `option_*`. A
  plugin hooked only there is not noticed, and its hook does not run on the fast path.
- **Suggested fix:** add both prefixes to the watch list.

### Plugin code keeps running after a die on the read routes

- **Where:** the read routes' helper calls, checked as one batch by `helpers_ok`.
- **What happens:** if a plugin callback dies, later callbacks in the same batch still run before the die is noticed.
  No write follows, so no data changes. It still breaks the rule that nothing runs after a die.
- **Suggested fix:** check for exit after each helper call.

### Saving the Writing screen fails when the stored post format is off the list

- **Where:** the Writing page, `pages/writing.rs`, while the posts area has no `PostFormats` adapter.
- **What happens:** if `default_post_format` holds a value that is not on the list, the whole save answers 400. It
  blocks the save; nothing is lost.
- **Suggested fix:** accept the stored value as WordPress does, or bind a `PostFormats` adapter.

### Some filters run a different number of times

- **Where:** the Writing and Media pages.
- **What happens:** `get_post_format_strings` is called once where WordPress calls it twice, and the upload-path
  filters run fewer times. A plugin that counts calls sees different counts. Nothing else changes.
- **Suggested fix:** record each as an accepted difference, or call them as often as WordPress does.

### `add_allowed_options` returns `[]` for a null or false list

- **Where:** `speedyspec-wp-settings/src/allowed.rs`.
- **What happens:** with no new options and a null `$options`, the result is `[]` where WordPress keeps the input.
  Only that edge case is affected.

### A capability that is not a string becomes `""`

- **Where:** `speedyspec-admin-settings`, the capability filter result.
- **What happens:** the request is denied. That is the safe outcome, but it is not what WordPress does.

### `update_all` drops the skipped options

- **Where:** `speedyspec-admin-settings/src/pages/all.rs`, `update_all`.
- **What happens:** options it skips are not reported back. This can't happen yet, because the `options` page never
  enters the `general` branch.

### A non-list `unavailable` drops the skipped entries

- **Where:** `speedyspec-admin-settings`, the page answer.
- **What happens:** if a page reported `unavailable` as anything other than a list, the skipped entries would be lost.
  No page does that today.

## Silent failures

- **Restore writes:** `let _ =` discards restore-write errors.
- **`do_settings_fields`:** it swallows a failed `key_of(section)`. No data path depends on it, but both should log.
- **Settings hook failure:** `speedyspec-wp-settings-php/src/lib.rs:163` reports a failure to hook the settings API
  with `eprintln!`. It should go to the worker log.

## Contracts (0.x, so changes are cheap)

- **`OptionRow.value`:** it stays a `String` in `speedyspec-wp-settings-contracts` 0.1.0, so rows that are not
  UTF-8 are reported as not editable. Raw bytes would need a minor bump.
- **`PageChoices::dropdown`:** it has no selected value and no name. No adapter exists yet.
- **Media keys:** they are a flat re-export.
- **`PostFormats`:** it is a tuple pair.

## Code to tidy

- **`indexmap`:** `speedyspec-admin-settings/Cargo.toml` pins `indexmap = "2"` rather than using `workspace = true`.
- **`write_steps`:** `controller.rs`'s public `write_steps` is used only by tests.
- **`AREAS`:** the `AREAS` constant in `capture.rs` repeats the area names.
- **`"i18n"`:** the area name is hard-coded.
- **`settings_ports`:** it rebuilds the helpers on every call. This is correct today, because `settings_allowed` is
  rebuilt over the new ones.
- **Closures:** `closure()` is compiled again on every call.
- **`settings.rs`:** the file is large.
- **Writing page:** its per-save state depends on call order.
- **Unreachable code:**
  - `save` and `field_for_error` behind the All page's override.
  - An unreachable check.
  - An empty `fields()`.
- **Duplicates:**
  - Two numeric parsers.
  - Duplicated closures in Privacy.
  - `with_unavailable` adds entries without removing duplicates.
  - `authorize` is called twice.
- **Misplaced code:** `general_preview` sits in an odd place, and its module imports go both ways.
- **Hand lexer:** it reads only `kses` output.
- **Edge-case values:** a negative `site_icon` id, and roles read as `Bytes`.
- **The `ENT_QUOTES` doc:** the code uses `ENT_HTML5`, and the doc says `ENT_QUOTES`.
- **Other small items:**
  - The `RefCell` refusal and the `Handler` placeholder in `SettingsStage`.
  - The UTC replacement doesn't run in one pass, so only pathological input differs.
  - Wording in the TypeError text, float formatting and the `strip_settings` brace.
  - Dead `reads`.
  - Small comment and doc nits.

## Tests

- **Privacy notice id:** `print_on_action` ids could collide if two guards lived in one request. Only one does today.
- **Worker e2e:** it should assert `data.unavailable`.
- **The 501 for an unbound area:** only `speedyspec-admin-php` covers it.
- **Hook order:** it is not asserted as a sequence.
- **MySQL ordering:** the test proves nothing, and should be `#[ignore]` until it does.
- **Untested:**
  - The `esc_url` wipe.
  - Discussion's branches.
  - The field-read count with several notices.
  - Several cases against the reference providers.
  - A closure round trip.
  - Privacy, beyond the cases it has.
- **Recorded comparisons:** the `#:##` time mask treats 12-hour and 24-hour times as equal.

## Parity and bench

- **Signed-in parity:** 76 signed-in scenarios stay disabled until replay can sign in. Until then, replay proves only
  the REST argument schema and the 401s.
- **Settings bench:**
  - It copies about 300 lines, and some stubs, from the extensions bench.
  - Its first launch takes about 114 s against a 60 s limit; document the limit in the bench header.
  - Its floor of about 13 ms has no known cause.

## Not checked at review

- **Live-session frames:** the bridge uses `set_global` with a Memento, and skips the restore on `exit`. Whether a
  live-session frame survives an `exit` needs a live-session run to confirm.
- **Multisite:** under `switch_to_blog`, `NativeWpdb::table_name` was not traced for `SqlOptionRows`. No multisite
  scenario is recorded.
