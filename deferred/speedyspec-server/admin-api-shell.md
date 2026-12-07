# Admin API shell

`speedyspec-admin`, `speedyspec-admin-php`, `speedyspec-php-runtime`. From the admin API's shell (phase 2:
SpeedySpec/speedyspec-server#205, #208, #210), recorded 2026-12-07. These are questions for the owner rather than
review findings: each needs a decision on who does the work, and when.

## Nothing prepares a release

- **Where:** `prepare_release` in `speedyspec-admin` (phase 1) and in `speedyspec-admin-php`.
- **What happens:** no production code path calls either one. A prepared WordPress release still carries the
  functions the admin API ports, and `WP_Admin_Page_Redirect`, so they are not stripped as the design intends.
- **Open question:** which lane wires release preparation into the release or install path, and when.

## The prepared WordPress fork cannot boot in the runtime

- **Where:** the prepared WordPress fork's `wp-settings.php`; `speedyspec-php-runtime`.
- **What happens:** `wp-settings.php` still requires `wp-includes/plugin.php`, which the fork removes because the Rust
  Hook API replaces it. The fork cannot boot in the runtime, so parity replay and the benches use a stand-in front
  controller instead.
- **Open question:** when the fork should boot in the runtime, and whether that belongs to the same lane as release
  preparation.
