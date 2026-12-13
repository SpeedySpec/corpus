# speedyspec-guide: deferred findings

Repository: [SpeedySpec/speedyspec-guide](https://github.com/SpeedySpec/speedyspec-guide).

## Where these came from

The guide site's move to Astro 7 and a Starlight docs theme (SpeedySpec/speedyspec-guide#4) was read as a whole branch
by a fresh reviewer. It found no Critical findings, one Important finding and seven Minor ones. The Important one and
five of the Minor ones were fixed in the same pull request:

- `mount()` and `browserStore()` in the read-progress script had no tests.
- A short guide was ticked as read as soon as it opened.
- On phones, the home page had no theme selector, and its header title was cut short.
- The read key came from the browser's address, so a host that dropped the trailing slash never ticked a guide.
- The track ids and labels were written in two places.
- The test helper ran Pagefind itself, which hid a broken search index.
- `headingsIn` read `data-id` as an id.

What follows is what is still open: the reviewer's remaining notes, and trade-offs the implementer chose and recorded.

Recorded 2026-11-22.

Bringing the guide up to the admin API's phase 3 (SpeedySpec/speedyspec-guide#51, #53, #54, #55 and #57) found two
problems in the examples runner and the pipeline, in [runner-and-pipeline.md](runner-and-pipeline.md). Recorded
2026-12-09.

Pinning the guide to the admin API's content routes (SpeedySpec/speedyspec-guide#64) left the runner on an older users
contracts release, added to [runner-and-pipeline.md](runner-and-pipeline.md). The local `bun test` failures seen then
were checked against main: only the PHP extractor's are left, and they are added to the existing macOS finding.
Recorded 2026-12-10.

Pinning the guide to the admin API's phase 6E and its trust model (SpeedySpec/speedyspec-guide#67 and #68) found a bug
in the re-point script and left guide main CI red on two runner and seam gaps, added to
[runner-and-pipeline.md](runner-and-pipeline.md). One operator-page conflict is in [admin-pages.md](admin-pages.md).
Recorded 2026-12-12.

The admin API's phase 9 pages for the `after_switch_theme` guard pair say they list parameters that do not exist,
added to [admin-pages.md](admin-pages.md). Recorded 2026-12-12.

## Index

| File | Area | Findings |
|---|---|---|
| [site-theme.md](site-theme.md) | `site/src` layouts, Starlight overrides, read-progress script | 6 |
| [runner-and-pipeline.md](runner-and-pipeline.md) | `runner/`, the `guide` pipeline | 6 |
| [admin-pages.md](admin-pages.md) | `content/install/connected-installations.mdx`, `content/speedyspec/admin/` | 2 |
