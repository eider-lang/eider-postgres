# Developing eider-postgres

The dependencies are eider-tls, which is fetched from its repository, and crypto, which comes with the toolchain (Eider 0.7.6 and
later). An installed toolchain is enough to build and test it; `ASAN=1 sh scripts/test.sh` needs an eider-lang
checkout (it builds the crypto backend sanitized).

Scripts: `scripts/test.sh` (codec and hostile-server tests always; server tests when podman and a postgres
image are present; `PG_VERSIONS="16 17 18"`), `scripts/bench.sh`, `scripts/pg-up.sh`, `scripts/pg-down.sh`.
