# Changelog

eider-postgres's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.14.0

For Eider 0.14: the version and the `eider` series move to 0.14 with the toolchain, and the sources use `private` and `internal` in place of `pub`.
What you can use is the same as in 0.13.

## 0.13.0

For Eider 0.13: the version and the `eider` series move to 0.13 with the toolchain; no source changes.

## 0.12.0

- **Breaking, for Eider 0.12**: goes with the typed errors of its standard library and of eider-tls 0.12. A deadline during the TLS
  handshake is found by its kind, no longer by its text. Nothing changes in what this package offers.

## 0.11.1

- **New address: `https://github.com/eider-lang/eider-postgres.git`** (it was under `klxdev`; eider-lang#314). A package is known by its address, so change
  every Eider library in your `eider.toml` together, each with `version = "0.11.1"` or later. A project that keeps the old addresses
  stays on 0.11.0, which still works. Nothing else changes.

## 0.11.0

For Eider 0.11: the version and the `eider` series move to 0.11 with the toolchain; no source changes.

## 0.10.0

For Eider 0.10: the version and the `eider` series move to 0.10 with the toolchain; no source changes.

## 0.9.0

For Eider 0.9: the version and the `eider` series move to 0.9 with the toolchain; no source changes.

## 0.8.1

For Eider 0.8.1: `std/serial` is now `std/serialization` and the attribute `@[serial(...)]` is `@[serialization(...)]` (#207; the old names are removed, no alias). Sources that name the module or the attribute are migrated; nothing else changes.

## 0.8.0

For Eider 0.8: the version and the `eider` series move to 0.8 with the toolchain; no source changes.

## 0.7.3

For Eider 0.7.10. No library change. The tests skip their ThreadSanitizer runs when TSan cannot follow `longjmp` (glibc 2.4x), as they do for a missing runtime.

## 0.7.2

- Consumable through git (eider-lang#222): crypto is the toolchain's own package (`[deps.crypto] toolchain = true`,
  Eider 0.7.6 and later) and eider-tls a git dependency, instead of path dependencies on links into `target/deps`.
  `scripts/env.sh` no longer makes those links (it takes eider-tls from `../eider-tls` or `$EIDER_TLS` through
  `EIDER_PKG_OVERRIDE`, like the other git dependencies). With an installed toolchain alone, `scripts/build.sh` and
  `scripts/test.sh` work. The `[deps.tls]` minimum must be raised to the eider-tls release that has the toolchain
  dependency (its 0.7.1 does not), and this release requires Eider 0.7.6.

## 0.7.1

- Use `let mut` instead of the removed `var` (eider-lang#2).

## 0.7.0

First version, for Eider 0.7: a PostgreSQL client in Eider. Protocol v3 with cleartext, MD5 and
SCRAM-SHA-256 authentication; simple and extended queries with a prepared-statement cache; text and binary
result formats for the common types; typed errors carrying every ErrorResponse field; transactions,
savepoints and `transaction(|tx| ...)`, which rolls back on Err or trap; COPY in and out; cancellation and
deadlines (a timeout sends a CancelRequest and drains the connection); LISTEN/NOTIFY; a bounded connection
pool; typed queries from records through std/serial; TLS through eider-tls (sslmode require and verify-full)
in the separate `postgres.secure` module. Every server message is parsed strictly and never traps.
Tested against PostgreSQL 16, 17 and 18 in a podman container. Not done: Kerberos/GSS/SSPI, SASLprep of
non-ASCII passwords, streaming rows (results are held in memory, bounded by `max_result_bytes`), binary
arrays, interval/inet and other rarer types (returned as `Raw`); see the README.
