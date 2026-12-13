# The admin API's connected installations

`speedyspec-admin-members`, `-admin-members-http`, `-admin-php`, `-admin-rest`, `-front-wire`, `-php-front`,
`-php-runtime`, `-server` (`php/front.rs`). From ss-admin-api phase 6, merged as #214, #235, #258, #265 and #271.

Phase 6 lets one hub installation administer others (members), through the runtime's front. The final review's fix
wave (#271) treats member PHP as untrusted: the front tags every request it sends a hub or lane worker, and the
server tags every call on the internal socket. What follows was left for later on purpose.

## Security

### Every member runs as the front's OS user

- **Where:** `speedyspec-php-front` (`supervisor.rs`, member pools get `hop: None`).
- **What happens:** one member's PHP can read another member's files, `wp-content` and `secrets/master.key`, and can
  signal or ptrace the front where Yama allows. Member workers' sockets carry no tag, so member A can send member B's
  worker a request with an empty `REMOTE_ADDR` and run B's migrate or cron endpoint. The operator guide says to run
  the front under a dedicated user, which keeps other users out but not one member from another.
- **Suggested fix:** run each member's workers under its own OS user, and tag member workers' requests as hub workers'
  are tagged.

### A held connection can starve a worker

- **Where:** the hub and lane workers' sockets, and the front's internal socket `i.sock`.
- **What happens:** member code can open a worker's socket and never finish sending. The worker loop serves one
  connection at a time, so this can starve the probe lane. On `i.sock` a connection that never finishes its params
  ties up a task. The tags stop impersonation, not occupation.
- **Suggested fix:** a deadline on reading a request's params and body, on worker sockets and on `i.sock`. Per-member
  OS users (above) also close it.

### The front's raw spec from standard input is not zeroized

- **Where:** `speedyspec-php-runtime`, `main.rs` (the `String` read from stdin).
- **What happens:** the string now also holds `SPEEDYSPEC_FRONT_INTERNAL_KEY`, and it is freed without being zeroized.
  This is consistent with how app credentials are already handled, and matters only against a reader of the front's
  memory running as the same user.
- **Suggested fix:** read the spec into a zeroizing buffer.

## Gaps

### Token routes answer 501: no `ApiTokens` adapter exists

- **Where:** the `ApiTokens` port (`speedyspec-wp-tokens-contracts`), looked up by `speedyspec-admin-php`
  (`auth.rs`, `tokens.rs`) and used by `speedyspec-admin-members` (`routes/tokens.rs`).
- **What happens:** only the tests implement the port. With nothing bound, `tokens` routes answer 501
  `ss_admin_unavailable` (area `tokens`), and a bearer token cannot sign anyone in.
- **Suggested fix:** an `ApiTokens` adapter over the database, bound in `php-runtime`'s composition root.

### The parity replay cannot drive a token

- **Where:** `speedyspec-admin-parity`, `scenarios/members/token-*.json`.
- **What happens:** the token scenarios are disabled and use `user: "token"`, which is not a seeded login, so the
  replay never exercises token requests.
- **Suggested fix:** when replay can drive a token, seed a token user and a fixture token, or add a scenario field
  `bearer` that names a fixture token.

## Contracts

Both of these need a speedyspec-platform release.

### Some ports live in the domain crate, not in contracts

- **Where:** `speedyspec-admin-members`: `RemoteAdminApi`, `ForwardedCall` and `RemoteReply` (`gateway.rs`),
  `ReadOnlySession` (`session.rs`), `MemberGrantRoles` (`roles.rs`), and `is_write` and `READ_ONLY_CODE`.
- **What happens:** `speedyspec-admin-members-http` (an adapter) and `speedyspec-admin-rest` depend on the domain crate
  for them, so they cannot be replaced without it.
- **Suggested fix:** move them to the admin contracts in one release.

### The server-to-runtime process contract is in `front-wire`

- **Where:** `speedyspec-front-wire::process` (`PARENT_PID_ENV`, `expected_parent`).
- **What happens:** this is the contract between speedyspec-server and the runtime process it starts, not the
  front-to-hub wire. It is isolated in its own module, so moving it is a change of import.
- **Suggested fix:** move it to the runtime contract.

## Checks

### Workspace clippy fails on main

- **Where:** `speedyspec-server-gate` and `speedyspec-server-app`, among others; files phase 6 did not touch.
- **What happens:** `cargo clippy --workspace -- -D warnings` fails on lints already on main. CI does not run clippy,
  so nothing catches new ones.
- **Suggested fix:** clear the existing lints, then run clippy in CI.
