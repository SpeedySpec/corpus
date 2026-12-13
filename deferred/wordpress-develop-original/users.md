# Users

The native Users, Add User, Profile, Application Passwords and sign-in pages. Step 3, sixth batch.

## Row checkboxes are not classic's

- **Where:** the Users list rows.
- **What happens:** classic prints `id="user_{id}"`, the role keys as classes and a full-cell label; native uses a
  different id. `roleClasses` is sent by the server and never read.
- **Suggested fix:** add the id and classes to the `core/list-table` contract (a minor bump), or record a gap row.

## Bulk actions and confirmations keep the list's query

- **Where:** the Users bulk actions, role changes and confirmations.
- **What happens:** classic returns to the bare list; native returns to the list with its query, and the row password
  reset returns to the bare list, so the two are inconsistent.
- **Suggested fix:** drop `list` from these posts, or record a covered-differs row.

## The delete-and-reassign error summary is not reproduced

- **Where:** delete users with a missing content decision.
- **What happens:** classic shows a focusable error summary and sets `aria-invalid` when a decision (or the user to
  reassign to) is missing. Native shows the server's error. No data is at risk.
- **Suggested fix:** reproduce the summary, or record a gap row.

## Users and existing-user errors drop classic's heading

- **Where:** the errors on the users page and the existing-user form.
- **What happens:** the error notice lacks the classic heading. A duplicated option-mapping loop sits in the same
  code.
- **Suggested fix:** add the heading to the departures list; share the loop.

## The password is emptied after a form error

- **Where:** Add User.
- **What happens:** classic fills a new strong password after an error and keeps Add User enabled. Native empties the
  field and disables Add User until the user generates or types a password.
- **Suggested fix:** after a refused create, seed the field from the generate-password route.

## The multisite update errors use the error code as key

- **Where:** `user-new` multisite error list.
- **What happens:** two errors with the same code collide in the list.
- **Suggested fix:** key by index, as other lists do.

## Own profile save without an email is refused

- **Where:** the profile save.
- **What happens:** saving one's own profile without an email address is refused, which classic allows to differ.
- **Suggested fix:** check against classic and record the difference.

## Page data and the rows route gate `list_app_passwords` differently

- **Where:** the Application Passwords page data and its rows route.
- **What happens:** the two use different capability checks, so one can allow what the other refuses.
- **Suggested fix:** use one check for both.

## The profile form infers "own profile" from an unrelated key

- **Where:** `user-edit.js` (the `own` computed).
- **What happens:** it uses `contact.emailConfirms`, which today is set exactly for one's own profile. A change to
  that key would break the immediate colour-scheme save, and the contract does not mention the link.
- **Suggested fix:** send an explicit flag, or document the dependency.

## An `admin_email_permissions_check()` that allows any signed-in user

- **Where:** `class-wp-rest-admin-session-controller.php`.
- **What happens:** the permission callback returns true for any signed-in user and `manage_options` is enforced
  inside `wp_admin_confirm_admin_email()`. It is correct and tested, but the check is not where a reader looks.
- **Suggested fix:** move the capability into the permission callback.

## The authorize-application `redirect` key accepts any `admin_url()` address

- **Where:** the approve and reject answer.
- **What happens:** any app-supplied URL under `admin_url()`, a success URL included, becomes a router target; for an
  approval the password in the query would pass through the router. A reject with no reject URL lands on the native
  Dashboard instead of the classic admin address.
- **Suggested fix:** record it in the parity checklist; strip the password from the address.

## The approve answer carries the password and `saved` hands it to listeners

- **Where:** the approve answer and the page's `saved` event.
- **What happens:** the same secret is already in `location`, and no core listener reads `saved`, but a plugin
  wrapper could.
- **Suggested fix:** strip `password` from the emitted answer.

## `sending` stays true after a custom-scheme redirect

- **Where:** the application authorisation page.
- **What happens:** for an app's custom scheme, the page does not unload, so Approve and Reject stay dead until a
  reload.
- **Suggested fix:** reset `sending` for non-http(s) schemes.

## `class-wp-rest-admin-users-controller.php` is about 1600 lines

- **Where:** the users controller.
- **What happens:** nothing breaks; it is large for one route file.
- **Suggested fix:** split by route group.

## Site-id enumeration before sign-in; code outside a `try`

- **Where:** the multisite sign-in route.
- **What happens:** `switch_to_blog()` and `new WP_User` sit outside the `try`; a pre-authentication 400 for an
  unknown site lets someone test which site ids exist (they are generally public on multisite).
- **Suggested fix:** move the calls inside the `try`.

## Stale docstrings after the sign-in landing change

- **Where:** the `refusal()` and `signInContext()` helper docstrings.
- **What happens:** they say "on the Dashboard", but role users without `edit_posts` now land on Profile.
- **Suggested fix:** update the docstrings.
