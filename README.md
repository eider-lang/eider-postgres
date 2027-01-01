# eider-postgres

**A PostgreSQL client for [Eider](https://github.com/eider-lang/eider-lang) programs, with a connection pool and queries that return your own types.**

[Guide](docs/postgres.md) · [TLS modes](docs/postgres.md#tls-modes) · [eider-sql](https://github.com/eider-lang/eider-sql) (queries checked against your schema)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. **The default TLS mode, `prefer`, does not check the server's certificate and
> falls back to clear text.** Across a network, use `sslmode=verify-full`. The TLS library, eider-tls, has had no outside audit.

- **No C library.** It speaks PostgreSQL's protocol (version 3) itself, so there is no `libpq` to install.
- **Rows as records.** Derive `Deserialize` on a type and get a list of it. A column that doesn't fit is an error, not a wrong value.
- **Nothing waits for ever.** Every call takes a deadline. When it passes, the client cancels the query on the server, and the
  connection stays usable if the server answers the cancel in time.
- **Transactions that clean up.** `client.transaction` commits when your function returns `Ok`, and rolls back on an error or a trap.
- **A fair pool.** It is bounded, serves waiting tasks in order, checks connections and replaces dead ones.
- **Errors you can act on.** They carry the server's fields, such as the SQLSTATE and the constraint's name.

## Get started

```sh
eider add postgres --git https://github.com/eider-lang/eider-postgres.git --version 0.14.0
```

This grants the package `clock`, `fs`, `io` and `net`: the network, deadlines, and files for certificates. Then `import postgres` and
the modules you use.

## Examples

The examples need a PostgreSQL server with the user, password and database they name.

### A query

```rust
import postgres
import postgres.client
import postgres.codec
import std.time

fn main() uses net, io, clock, fs {
    let mut cfg = postgres.config("127.0.0.1", "eider", "eiderdb")
    cfg.password = Some(String.from("secret"))
    let dl = time.after_ms(5000)
    let mut c = client.connect(cfg, dl).unwrap()
    let rs = c.query("SELECT $1::int8 + 1 AS n", List[postgres.Int(41)], dl).unwrap()
    print(codec.value(rs, 0, 0).unwrap())
    c.close()
}
```

For a server on another machine, start from a URL instead:
`postgres.parse_url("postgres://eider:secret@db.example.com:5432/eiderdb?sslmode=verify-full")`.

### Rows as records, in a transaction

```rust
import postgres
import postgres.client
import postgres.typed
import std.serialization
import std.time

@[derive(Serialize, Deserialize)]
type User = { id: i64, email: String, name: Option[String] }

fn add_and_list(inout c: client.Conn, dl: time.Deadline) -> Result[List[User], postgres.Error] uses net, io, clock {
    client.transaction(inout c, dl, |inout t| -> Result[List[User], postgres.Error] {
        let ada = User(1, String.from("ada@example.org"), None)
        let added = typed.exec_with(inout t, "INSERT INTO users (id, email, name) VALUES ($1, $2, $3)", ada, dl)?
        typed.query[User](inout t, "SELECT id, email, name FROM users ORDER BY id", List.new(), dl)
    })
}

fn main() uses net, io, clock, fs {
    let dl = time.after_ms(5000)
    let cfg = postgres.parse_url("postgres://eider:secret@127.0.0.1/eiderdb").unwrap()
    let mut c = client.connect(cfg, dl).unwrap()
    match add_and_list(inout c, dl) {
        Ok(users) => { for u in users { print("{u.id} {u.email}") } }
        Err(e) => print(postgres.error_text(e))
    }
    c.close()
}
```

It needs `CREATE TABLE users (id bigint PRIMARY KEY, email text NOT NULL, name text)`.

## Modules

| Module | For |
|---|---|
| `postgres` | Configuration, URLs, values and errors |
| `postgres.client` | Connections: `query`, `exec`, transactions, savepoints, COPY, LISTEN/NOTIFY, cancel |
| `postgres.typed` | Rows into records, and records as parameters |
| `postgres.pool` | The connection pool |
| `postgres.codec` | A single cell as a value |
| `postgres.secure` | TLS, through eider-tls |

The [guide](docs/postgres.md) describes them, with measured speeds.

## Limits

- Passwords go as cleartext, MD5 or SCRAM-SHA-256, as the server asks. There is no Kerberos, GSS or SSPI, and passwords are not SASLprep'd.
- Results are read whole, up to `max_result_bytes` (1 GiB unless you change it).
- Arrays decode from their text form only. `interval`, `time`, `inet` and similar types come back as `Raw`.

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # the tests; those with a server need podman and a postgres image
```

[docs/development.md](docs/development.md) has the other scripts.

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
