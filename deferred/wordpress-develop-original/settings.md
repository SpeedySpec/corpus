# Settings

The native Settings pages. Step 3, first batch.

## `wp_admin_save_general_settings()` is kept but unused

- **Where:** `wp_admin_save_general_settings()`.
- **What happens:** the public wrapper stays on purpose, but core no longer calls it.
- **Suggested fix:** remove it once nothing outside core is expected to use it.

## An overlong PHPDoc line and a missing docblock

- **Where:** `wp_admin_save_all_settings()` and `data_padded_names()`.
- **What happens:** one PHPDoc line is too long; the data provider has no docblock. PHPCS can flag both.
- **Suggested fix:** wrap the line and add the summary.

## `has_filter()` is read before `current_screen`

- **Where:** the settings page setup.
- **What happens:** a filter added on `current_screen` is not seen when the page decides what to show. The gap is
  known, and plugins that rely on it get no sign.
- **Suggested fix:** read the filter after `current_screen`, or list it as covered-differs.

## Avatar rows hide on a checkbox, not on truthiness

- **Where:** the avatar rows in Discussion settings.
- **What happens:** the rows depend on the checkbox, where classic uses the option's truthiness, so an odd stored
  value can show the rows differently.
- **Suggested fix:** use the same truthiness test as classic.

## Plugins cannot remove module help tabs or clear the sidebar

- **Where:** the settings modules' help.
- **What happens:** classic lets a plugin call `remove_help_tab()` or clear the sidebar; native modules cannot be
  changed that way. It is a gap against classic that is not written down yet.
- **Suggested fix:** record it as a parity gap, or let plugins filter the module help.

## A radio with no match compares by value

- **Where:** the radio field's "no match" rule.
- **What happens:** it compares values, not the checked state of the plugin's own radio, so a plugin radio that is
  checked by other means may show unselected.
- **Suggested fix:** use the plugin radio's checked state.

## `dropdown_cats` hooked: no notice

- **Where:** the Writing settings default category.
- **What happens:** when a plugin hooks `wp_dropdown_cats`, the native list ignores it without telling the user.
- **Suggested fix:** show a notice when the filter is hooked.
