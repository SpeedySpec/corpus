# Admin contracts

`speedyspec-admin-contracts`. From the admin API's shell (phase 2), recorded 2026-12-07.

## A page's current menu item can be set in two places

- **Where:** `speedyspec-admin-contracts`, `page.rs`: `MenuPlacement.current` and `AdminPage.menu_current`.
- **What happens:** both name the menu item to mark current on a page. `menu_current` was added because a page with no
  menu placement of its own (an edit screen such as `comment.php?action=editcomment`) still marks its list's item.
  It covers every case `MenuPlacement.current` does. speedyspec-server's router reads `menu_current` first and falls back
  to `menu.current`, so a registrar can set either one, and a page that sets both with different values silently
  uses `menu_current`.
- **Open question:** should `MenuPlacement.current` be dropped? Dropping a public field is a breaking change, so it
  would be a minor release of `speedyspec-admin-contracts` (0.x), with the router's fallback removed in
  speedyspec-server at the same time.

## A screen's query loses PHP's key order

- **Where:** `speedyspec-admin-contracts`, `classic.rs`: `ScreenEntry.query`, a `BTreeMap<String, String>`.
- **What happens:** the query is flat, with nested keys written as bracketed strings, and sorted. PHP keeps insertion
  order, so `n[10]` comes before `n[2]` here where PHP has them as given. Found in phase 7's Dashboard.
- **Suggested fix:** a typed, nested query that keeps insertion order. A minor release (0.x).
