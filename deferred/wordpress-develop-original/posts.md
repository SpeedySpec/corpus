# Posts

The native Posts, Pages, Media and Quick Edit pages. Step 3, fourth batch.

## `emptyStatus` falls back to `trash`

- **Where:** the Posts list answer.
- **What happens:** when the server sends no empty-state status, the fallback is `trash`, which can show the wrong
  empty message.
- **Suggested fix:** fall back to the current view.

## Quick Edit rows lack core's inline data fields

- **Where:** `#inline_{id}` rows.
- **What happens:** the fields from core's `get_inline_data` are missing. Bulk Edit titles use the filtered title.
- **Suggested fix:** record both as parity rows.

## An already-sticky post and hidden `post_category[]=0` have no classic comparison

- **Where:** Quick Edit and Bulk Edit saves.
- **What happens:** the behaviour is untested against classic; the pending count in answer rows is also untested.
- **Suggested fix:** add the comparisons.

## Taxonomy checklist ids and popular categories

- **Where:** the category checklist.
- **What happens:** the ids come from an older walker; a plugin checklist has no `idPrefix`; the popular-category
  list is missing; the indeterminate state is offered beyond categories.
- **Suggested fix:** list the popular-category gap and add `idPrefix`.

## The Bulk Edit wrapper has no tabindex or focus

- **Where:** the Bulk Edit panel.
- **What happens:** focus does not move into it for keyboard users.
- **Suggested fix:** set a tabindex and move focus when it opens.

## The Enter/Escape handshake is missing from the contracts

- **Where:** the contracts for Quick Edit and Bulk Edit.
- **What happens:** nothing says how a plugin's field should handle Enter and Escape.
- **Suggested fix:** document it.

## The plugin box wrapper has odd padding

- **Where:** the plugin-box wrapper style.
- **What happens:** plugin boxes get extra padding.
- **Suggested fix:** match classic.

## Opening Quick Edit again while a save is in flight closes the new form

- **Where:** Quick Edit and Bulk Edit.
- **What happens:** reopening Quick Edit on the same row mid-save, or Bulk Edit mid-bulk-save, closes the new form
  when the old answer arrives. Plugin-filtered select changes are not synced to the form state (one fill only).
- **Suggested fix:** tie each answer to its form instance.

## No focus or `aria-expanded` after Quick Edit when actions are `actionsHtml`

- **Where:** Quick Edit.
- **What happens:** the same as Comments: focus is not restored and `aria-expanded` is not updated.
- **Suggested fix:** restore focus and set the attribute.

## The `aria-current` check covers only the upload list

- **Where:** the list tests.
- **What happens:** `aria-current` is checked on the upload list alone.
- **Suggested fix:** re-home the check on other lists; add a `wp_navigation` test.

## Undo is accepted but never read

- **Where:** the Media list answer.
- **What happens:** the answer carries an `undo` field that nothing reads.
- **Suggested fix:** use it or drop it.

## Media trash on: bulk actions, Trash option and confirm are untested

- **Where:** the Media list with `MEDIA_TRASH` on.
- **What happens:** no test covers bulk actions, the Trash option or the delete confirmation. There is also no
  end-to-end project with `MEDIA_TRASH` on and no case for Back and Forward between the grid and the list.
- **Suggested fix:** add an e2e project and the cases.

## Find Posts has small improvements to record

- **Where:** the Find Posts dialog.
- **What happens:** several small differences from classic are not listed.
- **Suggested fix:** one parity row.
