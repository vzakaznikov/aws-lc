# ssl/test Layout and Running Tests for Your Binary (e.g. ClickHouse)

## What the shim is

The **shim** is the interface between the test runner and the TLS stack under test.

- The **test runner** is the Go harness in `runner/`. It uses a patched Go `crypto/tls` implementation (the “handshaker”) as the **other side** of the TLS connection.
- The **shim** is a **separate executable** that the runner spawns. It wraps **your** TLS implementation (e.g. AWS-LC used by ClickHouse). All communication with the shim is via:
  - **Command-line flags** (see below),
  - **TCP**: the runner listens on a port and passes `-port <port>` to the shim; the shim **connects** to that port as a TCP client (even when the shim is acting as a TLS server),
  - **Exit code**: 0 = success, non-zero = failure (and the runner often expects a specific error string on stderr),
  - **Special exit code 89**: “unimplemented” (runner can skip with `-allow-unimplemented`).

So the runner and the shim talk **TLS (or DTLS/QUIC)** over that TCP connection; the runner drives the test and checks outcomes.

You do **not** run the tests “against the ClickHouse binary” in the sense of pointing the runner at `clickhouse` and sending it HTTP. You run the tests with a shim that uses the **same TLS library** (AWS-LC) that ClickHouse links. That shim is typically **bssl_shim** built from this repo.

---

## Directory layout (relevant parts)

| Path | Role |
|------|------|
| `runner/` | Go test harness: test cases, runner process, patched Go TLS (handshaker side). |
| `runner/runner.go` | Main runner; defines `-shim-path`, `-shim-config`, test cases, and how the shim is started. |
| `bssl_shim.cc` | **Default shim**: small C++ program that uses AWS-LC (this repo) to do TLS client or server as directed by flags. |
| `handshaker.cc` | Optional handoff/handback helper (BoringSSL-specific); not required for basic shim behavior. |
| `test_config.h` / `test_config.cc` | **Shim interface**: `TestConfig` and all command-line flags the runner can pass to the shim. |
| `test_config.cc` → `SortedFlags()` | The full list of flags the runner may pass; your shim must accept (or exit 89 for unimplemented). |

The runner starts the shim like this (conceptually):

```text
shim -port <runner_listen_port> [-server] [-dtls] [-resume-count N] -cert-file ... -key-file ... <many more flags>
```

Then the runner accepts the shim’s TCP connection and performs the TLS handshake and application data exchange with the shim.

---

## What you need to run these tests for “ClickHouse’s TLS”

ClickHouse statically links AWS-LC. The tests need a **shim binary** that uses that same TLS stack.

### Recommended: use `bssl_shim` built with your AWS-LC

1. Build AWS-LC the same way you do for ClickHouse (or use the same install/prefix).
2. Build the ssl tests (which build `bssl_shim`) against that same AWS-LC:
   - From the aws-lc repo build dir: build the target that produces `bssl_shim` (see `ssl/test/CMakeLists.txt`).
3. Run the Go tests from `ssl/test/runner/` and point at your shim:

```bash
cd ssl/test/runner
go test -shim-path /path/to/your/bssl_shim -shim-config /path/to/optional_config.json
```

If your shim is built with the same AWS-LC as ClickHouse, the test results apply to the library code ClickHouse uses. You are **not** running the ClickHouse binary; you are running the same TLS code path via `bssl_shim`.

### Optional: shim config file (`-shim-config`)

A JSON config can relax requirements for a given shim:

- **`DisabledTests`**: glob pattern → reason string. Tests whose name matches are skipped (unless you pass `-include-disabled`).
- **`ErrorMap`**: map from the error string the runner expects (e.g. BoringSSL-style) to the error string your implementation prints. Use this if your stack uses different error messages.
- **`HalfRTTTickets`**, **`AllCurves`**: optional tuning (see `runner/runner.go` → `ShimConfiguration`).

Example (from PORTING.md) for another implementation:

```bash
go test -shim-path /path/to/nss_bogo_shim -loose-errors -allow-unimplemented -shim-config /path/to/config.json
```

- **`-loose-errors`**: un-mapped errors are treated as matching any expected error (useful when you don’t want to map every string).
- **`-allow-unimplemented`**: tests that cause the shim to exit 89 are skipped instead of failing the run.

---

## If you really want a “ClickHouse shim”

Only needed if you have custom TLS behavior or wrappers around AWS-LC inside ClickHouse and want to test that exact path. Then you would:

1. Implement a small executable that:
   - Connects to `localhost:<port>` (from `-port`).
   - Parses the same flags as in `test_config.cc` (or exits 89 for unknown flags).
   - Acts as TLS client or server using ClickHouse’s TLS/SSL API (which may wrap AWS-LC).
   - Exits 0 on success, non-zero and error string on stderr on failure, 89 for unimplemented.
2. Use the same runner flags: `-shim-path /path/to/your_clickhouse_shim` and optionally `-shim-config`, `-loose-errors`, `-allow-unimplemented`.

That is a non-trivial amount of work; for “does the AWS-LC that we link in ClickHouse behave correctly?” the standard approach is to use **bssl_shim** built against that same AWS-LC.

---

## Summary

- **Shim** = executable that wraps the TLS stack under test; the runner spawns it and talks TLS over a TCP connection.
- **Interface** = command-line flags (see `test_config.cc` / `test_config.h`) + TCP + exit code (+ optional stderr error strings).
- **To test the library used by ClickHouse**: build `bssl_shim` against the same AWS-LC you link into ClickHouse, then run the Go tests with `-shim-path <path_to_bssl_shim>`. You do not need to run the ClickHouse binary for these tests.

For more on porting and config, see [PORTING.md](./PORTING.md).
