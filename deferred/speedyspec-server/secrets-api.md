# Secrets API

`speedyspec-secrets`, `speedyspec-secrets-sodium`, `speedyspec-secrets-options`, `speedyspec-secrets-php`,
`speedyspec-secrets-vault`, `speedyspec-php-runtime` (`secrets.rs`), with the contracts in speedyspec-platform's
`speedyspec-secrets-contracts`.

The Secrets API stores secrets (API keys, tokens, passwords for other services) encrypted, following the
[Secrets API proposal for WordPress 7.2](https://make.wordpress.org/core/2026/08/25/proposal-a-secrets-api-for-wordpress-7-2/)
([Trac #66187](https://core.trac.wordpress.org/ticket/66187)). It was built in three phases:
- the contracts: speedyspec-platform #45, #46 and #48;
- the Rust core, the libsodium keyring, storage in the options tables, and the PHP functions: #177 and #178;
- HashiCorp Vault and OpenBao, as KV v2 storage and a Transit keyring: #180.

#181 then fixed the `test` CI job, which #178 had broken by leaving the crates that link libsodium in it.

A fresh reviewer read each phase's whole branch. Findings graded Critical or Important were fixed before merge. These
are the Minor ones and the smaller follow-ups, deferred. Recorded 2026-12-01, against main at ed32157.

## Vault and OpenBao

### The Transit keyring id leaves out the namespace and address

- **Where:** `speedyspec-secrets-vault`'s `TransitKeyring::new`; the id is `vault-transit:{mount}/{key}`.
- **What happens:** a key with the same mount and name in another Vault namespace or cluster gets the same id. A
  record wrapped by one is sent to the other, which can't decrypt it, so it reads as `Tampered` instead of
  `KeyMismatch`.
- **Suggested fix:** put the namespace, and something stable for the cluster, in the id. The id is only compared, so
  existing records need a one-time rewrap or an alias.

### Secret names `.` and `..` reach the KV path

- **Where:** `VaultKvStorage`, building the KV path from the secret's name.
- **What happens:** Vault resolves the dot segments, so the call fails with a misleading storage error instead of a
  clear "invalid name".
- **Suggested fix:** refuse those names before any call, in the adapter or in the core's name check.

### Mounts, prefix and key aren't checked at boot

- **Where:** `VaultConfig::from_env`.
- **What happens:** the KV mount and prefix, the Transit mount and key, and the AppRole or Kubernetes auth mount are
  used as given. A value with `?`, `#`, spaces or `..` produces odd URLs and fails late, on the first secrets call.
- **Suggested fix:** validate them next to `check_addr`, and refuse the boot with a clear message.

### Some refusals land in the wrong category

- **Where:** `VaultClient::call`, `VaultKvStorage`, `TransitKeyring::post`.
- **What happens:** `429` (rate limited) and `412` become `Storage`, not `Unavailable`, so a caller doesn't know a
  retry may work. A Transit `404` is `Unavailable` while a KV `404` on write is `Storage`.
- **Suggested fix:** one status table for the crate, with a test per status.

### The timeout is per request

- **Where:** `SPEEDYSPEC_SECRETS_VAULT_TIMEOUT`, applied by `UreqTransport` to each HTTP request.
- **What happens:** one `set_secret` makes about six Vault requests, so a slow Vault can hold a PHP request for about
  30 seconds with the default timeout. The guide documents this.
- **Suggested fix:** carry one deadline through each Secrets API call.

### A policy `403` logs in again on every call

- **Where:** `VaultClient::call`'s retry rule for AppRole and Kubernetes logins.
- **What happens:** a `403` is taken to mean an expired token, so the client logs in again and retries once. When
  the policy itself refuses, every call logs in again, which can use up an AppRole secret ID's `secret_id_num_uses`.
- **Suggested fix:** when the fresh token is refused too, keep it and stop logging in until its TTL runs out.

### A Transit key without `derived=true` isn't detected

- **Where:** `TransitKeyring`.
- **What happens:** the first wrap fails with Vault's own error about the context, not a clear message. The guide
  says the key must be derived.
- **Suggested fix:** read the key's settings once on first use and refuse with "the Transit key must be derived".
  The policy would then need `read` on `transit/keys/{key}`.

### A decrypt answer with no plaintext is `Tampered`

- **Where:** `TransitKeyring::unwrap`.
- **What happens:** a proxy or Vault fault that drops `plaintext` reads as tampering. The encrypt path already maps
  a missing ciphertext to `Unavailable`.
- **Suggested fix:** map it to `Unavailable` too.

### `VaultConfig`'s `Debug` prints the address

- **Where:** `VaultConfig`'s derived `Debug` (the auth secrets are already redacted).
- **What happens:** `addr` is printed whole, including any user and password written into the URL.
- **Suggested fix:** print only the scheme, host and port.

## The core, options storage and PHP

### Network secrets have no conditional write

- **Where:** `speedyspec-secrets-options`, network scope.
- **What happens:** the options contracts have no conditional write for network options. Creating uses
  `add_network_option`, but changing a network secret reads, compares and then updates, so two replicas changing the
  same network secret at once can lose one write. Site secrets use the conditional write and don't have this window.
- **Suggested fix:** add a conditional network-option write to `speedyspec-wp-options-contracts` in a minor release,
  and use it.

### No "duplicate key" database error kind

- **Where:** the data contracts' `DbError`, as used by the options storage's create.
- **What happens:** a create has to tell "the row already exists" (a `Conflict`) from any other database error, but
  `DbError` has no kind for it.
- **Suggested fix:** add a duplicate-key kind to the platform's data contracts, mapped from each engine's
  unique-constraint error.

### The `secrets/` folder checks

- **Where:** `speedyspec-secrets`'s `key_source.rs`, which checks `{site_dir}/secrets/` and then opens
  `master.key`.
- **What happens:** the folder is checked by path (not a symlink, no group or other write), then the file is opened
  by path with `O_NOFOLLOW`. The file's owner and mode are checked; the folder's owner isn't. Between the two steps,
  someone who can write to `site_dir` could swap the folder for a symlink, because `O_NOFOLLOW` only covers the last
  path segment.
- **Suggested fix:** open the folder with `O_NOFOLLOW | O_DIRECTORY`, check its owner and mode on that handle, and
  open the file with `openat` relative to it.

### No PostgreSQL CI job

- **Where:** `.github/workflows/ci.yml`.
- **What happens:** the options storage ran on PostgreSQL locally once. CI runs MySQL only.
- **Suggested fix:** a PostgreSQL service job that runs the storage conformance suite.

### Retiring previous values also drops records that failed rotation

- **Where:** `retire_previous_secrets()` and `SecretsApi::retire_previous`.
- **What happens:** a record that failed `rotate_master_key()` has its current value under a key the keyring no longer
  holds. Retire never opens records, so it drops that record's previous value while the current one stays
  unreadable.
- **Suggested fix:** skip records not under the keyring's current key, or at least have the guide say to retire only
  after rotation reports `failed: 0`.

### A `switch_blog` hook that throws during the rotation walk

- **Where:** the network-wide rotation walk in `speedyspec-secrets-php`.
- **What happens:** WordPress switches the blog before it fires `switch_blog`. If a callback throws, the walk returns
  early without restoring, so a caller that catches the exception goes on running on the wrong blog.
- **Suggested fix:** call `restore_current_blog()` when the switch fails too, but only if the blog actually changed.

### `handoff()` uses a raw global-table slot

- **Where:** `speedyspec-secrets-php`'s `natives.rs`.
- **What happens:** objects pass between Rust and PHP through a NUL-named slot in PHP's global symbol table, using
  raw FFI. No PHP runs between the insert and the delete, so nothing leaks or races; it is just an unusual unsafe
  pattern.
- **Suggested fix:** move it into a `speedyspec-php` helper that other bindings can share.
