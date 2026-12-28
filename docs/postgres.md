# postgres

Modules: `postgres` (Config, Value, Rows, Error, `parse_url`), `postgres.client` (Conn, `connect`, `query`,
`exec`, `simple`, `transaction`, `cancel`), `postgres.codec` (`codec.value(rows, row, col)`), `postgres.pool`,
`postgres.typed`, `postgres.secure` (TLS upgrade).

Connect with `postgres.config(host, user, db)` or
`postgres.parse_url("postgres://u:p@h:5432/db?sslmode=verify-full")`. Every call takes a `time.Deadline`; when
it passes, the client sends a CancelRequest on a second socket and drains the connection, so it stays usable.

Parameters are `postgres.Value`s sent as text with type oid 0 (bytea in binary), so the server infers types.
Fixed-size results arrive in binary, the rest as text; `codec.value` decodes both to `Value`.

Transactions: `client.transaction(c, dl, |tx| ...)` commits on Ok and rolls back on Err or trap. Savepoints
are on Conn. Errors are `postgres.Error` with `kind`, `sqlstate`, `message` and the other fields.

Pool: `pool.new(cfg, pool.pool_config(), dl)`; `pool.with`, `pool.query`, `pool.exec`; min/max, idle timeout,
lifetime, health check on checkout, FIFO fairness; safe across tasks.

Typed: `@[derive(Deserialize)] type Item = {...}`, then `typed.query[Item](c, sql, params, dl)`;
`typed.query_with` takes a Serialize record as parameters. Column and field mismatches are errors.

Performance (PostgreSQL 17 in podman, loopback): about 21k simple round trips/s, 20k with a parameter,
17k autocommit INSERTs/s, 1.7M rows/s fetched, 1.0M rows/s decoded into records, 37k queries/s through a
pool of 4 from 16 tasks.

## What it does

What it does: cleartext, MD5 and SCRAM-SHA-256 authentication; simple and extended queries with a statement
cache; text and binary results; typed errors with all fields; transactions and savepoints; COPY; cancel and
deadlines; LISTEN/NOTIFY; a connection pool (`postgres.pool`); typed queries from records (`postgres.typed`);
TLS through eider-tls (`postgres.secure`, `sslmode=require` or `verify-full`).

Limits: no Kerberos/GSS/SSPI; passwords are not SASLprep'd; results are read whole (bounded by
`max_result_bytes`); arrays decode from text form only; interval, time, inet and similar come back as `Raw`.

## TLS modes

`sslmode` is a field of `postgres.Config` and a parameter of the URL.

| Mode | What it does |
|---|---|
| `Disable` (`disable`) | Never TLS. |
| `Prefer` (`prefer`), the default | Asks for TLS (no certificate verification) and goes on in clear text if the server says no. Do not use it where an attacker can sit on the network. |
| `Require` (`require`) | TLS or fail. The certificate is not verified: encryption against eavesdropping only. |
| `VerifyCa`, `VerifyFull` (`verify-ca`, `verify-full`) | TLS, and the certificate is verified against `root_cert` (or the system's store) and the host name. `VerifyCa` is as strict as `VerifyFull`. |
