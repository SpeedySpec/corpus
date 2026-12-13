# Release configuration

`release-please-config.json` at the repository root.

## Twelve contracts crates keep a one-off `release-as`

- **Where:** the entries for `speedyspec-admin-journal-contracts`, `-live-contracts`, `-wp-dashboard-contracts`,
  `-wp-list-tables-contracts`, `-wp-comments-contracts`, `-wp-links-contracts`, `-admin-members-contracts`,
  `-wp-tokens-contracts`, `-wp-privacy-contracts`, `-wp-filesystem-contracts`, `-wp-themes-contracts` and
  `-wp-upgrader-contracts`. Each has `"release-as": "0.1.0"`, added so its first release would be 0.1.0.
- **What happens:** all twelve are already released at 0.1.0 or later. `release-as` still pins them, so the next
  change to one of them asks release-please for 0.1.0 again instead of the next version, and that crate's release is
  wrong or skipped.
- **Suggested fix:** delete the twelve `release-as` lines, keeping `initial-version`, before the next change to any
  of these crates.
