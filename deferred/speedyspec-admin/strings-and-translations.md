# Strings and translations

The scripts in `scripts/` that find translatable strings and build the POT file.

## The POT file has no `#, php-format` flags

- **Where:** the POT writer.
- **What happens:** strings with placeholders are not marked as PHP format strings, so translation tools do not check
  the placeholders.
- **Suggested fix:** emit the flag for strings with `%s` or `%1$s`.

## The README does not say where language files can go

- **Where:** `README.md`.
- **What happens:** it should mention `WP_LANG_DIR/plugins/` as the simplest install path for the admin site's
  language files, and that a skeleton file which reuses a core string must be listed in `domains.mjs`.
- **Suggested fix:** add both lines.

## `script-text.mjs` reads nested `h()` calls as text

- **Where:** `script-text.mjs`, the `h()` branch.
- **What happens:** tag names and property literals of nested `h()` calls are scanned as child text. The tree is
  clean today, so it is a false positive waiting to happen.
- **Suggested fix:** skip arguments that are not children.

## `expression-text.mjs` flags non-text literals

- **Where:** `expression-text.mjs`.
- **What happens:** locale ids (`'en-US'`) and unit suffixes (`'px'`) are flagged as translatable text; each needs
  an allow-list entry when it appears.
- **Suggested fix:** an allow-list, or skip simple tokens.

## `core-strings.mjs` drops a core call with a comment between arguments

- **Where:** `core-strings.mjs`.
- **What happens:** a core string call is missed if a comment sits between its arguments, and `template:` must start a
  line to be read by the template test.
- **Suggested fix:** skip comments when reading arguments; relax the line rule.

## The tokenizer takes `/` after `++` or `--` as a regex start

- **Where:** the script tokenizer.
- **What happens:** it silently swallows the following calls, so strings after such a `/` are missed.
- **Suggested fix:** treat `/` after a postfix operator as a division.

## The regex scan does not fail across a newline

- **Where:** the same tokenizer.
- **What happens:** a regex that runs across a line break is not reported.
- **Suggested fix:** fail loudly when a regex is not closed on its line.
