# Content contracts

`speedyspec-wp-dashboard-contracts`, `speedyspec-wp-users-contracts`, `speedyspec-wp-media-contracts`,
`speedyspec-wp-taxonomy-contracts`. From the admin API's content routes (phase 7, #86), recorded 2026-12-10 against
main at 82b730f6.

## A screen box's title loses its truthiness

- **Where:** `speedyspec-wp-dashboard-contracts`, `setup.rs`: `ScreenBoxOption.title`.
- **What happens:** the field holds the widget's basename or its title, as a `String`. WordPress decides whether to
  list the box from the raw title's truthiness, not the basename's, so a falsy title (`""`, `"0"`) cannot be told
  apart once it is a string.
- **Suggested fix:** carry the raw title's truthiness, and document which boxes are skipped for a false or falsy
  title.

## `Avatars` takes only an email

- **Where:** `speedyspec-wp-users-contracts`, `avatars.rs`: `Avatars::avatar_url` and `avatar_html`.
- **What happens:** WordPress passes a comment (or a user id) to `get_avatar()`, and `get_avatar_data()` resolves the
  email from it. Here the caller resolves the email first, so plugin filters see an email where WordPress gives them
  the id or comment, and the resolution order differs from `get_avatar_data()`.
- **Suggested fix:** take an id, a comment or an email, and resolve it in the adapter as `get_avatar_data()` does.

## Two write errors are not `std::error::Error`

- **Where:** `speedyspec-wp-media-contracts` `AttachmentError`, and `speedyspec-wp-taxonomy-contracts`
  `TermWriteError`.
- **What happens:** neither implements `Display` or `std::error::Error`, so neither works with `?` into a boxed error
  or with error-reporting crates. `CommentWriteError` does both.
- **Suggested fix:** add both impls. Adding them is not a breaking change.
