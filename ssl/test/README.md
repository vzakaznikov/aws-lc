# BoringSSL SSL Tests

This directory contains BoringSSL's protocol-level test suite.

Testing a TLS implementation can be difficult. We need to produce invalid but
sufficiently correct handshakes to get our implementation close to its edge
cases. TLS's cryptographic steps mean we cannot use a transcript and effectively
need a TLS implementation on the other end. But we do not wish to litter
BoringSSL with options for bugs to test against.

Instead, we use a fork of the Go `crypto/tls` package, heavily patched with
configurable bugs. This code, along with a test suite and harness written in Go,
lives in the `runner` directory. The harness runs BoringSSL via a C/C++ shim
binary which lives in this directory. All communication with the shim binary
occurs with command-line flags, sockets, and standard I/O.

This strategy also ensures we always test against a second implementation. All
features should be implemented twice, once in C for BoringSSL and once in Go for
testing. If possible, the Go code should be suitable for potentially
upstreaming. However, sometimes test code has different needs. For example, our
test DTLS code enforces strict ordering on sequence numbers and has controlled
packet drop simulation.

## Building the tests

**Prerequisites:** CMake, Go, and a C/C++ toolchain (see [BUILDING.md](../../BUILDING.md)).

1. **Build the shim (and handshaker on Linux)** from the AWS-LC repo root:
   ```bash
   mkdir build && cd build
   cmake -GNinja ..
   ninja bssl_shim
   ```
   On Linux, the handshaker is a separate target; run `ninja handshaker` to build it (needed for handoff and handshake-hints tests). The shim binary is `build/ssl/test/bssl_shim` (or `bssl_shim.exe` on Windows).

2. **Runner (Go):** The test runner is not built separately. It is compiled and run by `go test` when you run the tests. Ensure Go is installed and the `runner` package can be built from `ssl/test/runner`.

3. **Certificates:** The runner loads certificates from a resource directory (default: current directory when running tests). The repo supplies PEMs in `ssl/test/runner/` (e.g. `cert.pem`, `key.pem`). Run the Go tests from `ssl/test/runner` so the default `-resource-dir .` finds them, or pass `-resource-dir /path/to/ssl/test/runner`.

**Using the top-level test target:** From a configured build directory, `ninja run_tests` (or `ninja run_ssl_runner_tests`) builds the shim and runs the SSL runner tests. It uses the default shim path and working directory so certs are found automatically.

**Using your own shim (e.g. clickhouse-ssl-shim) without building bssl_shim:** Configure with `-DBUILD_SSL_TEST_SHIM=OFF`. The default shim is not built. When you run the SSL runner tests, pass the path to your shim at **run time** via the `SSL_RUNNER_SHIM_PATH` environment variable:

```bash
cmake -GNinja -DBUILD_SSL_TEST_SHIM=OFF ..
ninja run_ssl_runner_tests   # will fail unless SSL_RUNNER_SHIM_PATH is set

SSL_RUNNER_SHIM_PATH=/path/to/clickhouse-ssl-shim ninja run_ssl_runner_tests
```

## Running the tests manually

Run `go test` from the `runner` directory. It takes command-line flags found at the top of `runner/runner.go`. The `-help` option also works after using `go test -c` to make a `runner.test` binary first.

Example (after building `bssl_shim` in `build/` from repo root):
```bash
cd ssl/test/runner
go test -shim-path ../../../build/ssl/test/bssl_shim
```

To use a custom shim (e.g. ClickHouse’s `clickhouse-ssl-shim`):
```bash
go test -shim-path /path/to/clickhouse-ssl-shim -resource-dir .
```

## How to run it (decoupled shim + runner)

This workflow uses two build directories: one that does **not** build the shim (runner/tests only), and one that builds **only** the shim and handshaker. You then run the Go runner with paths to the shim and handshaker. This is the same flow used to run the suite with a custom shim (e.g. ClickHouse) or to keep shim and runner builds separate.

**1. Build the runner side (no shim):**

```bash
cd /path/to/aws-lc
mkdir build-no-shim && cd build-no-shim
cmake -GNinja -DBUILD_SSL_TEST_SHIM=OFF ..
ninja
```

This does not build `bssl_shim` or `handshaker`. Use this tree for other tests or when you will point the runner at an external shim.

**2. Build the shim (and handshaker on Linux):**

```bash
cd /path/to/aws-lc
mkdir build-shim-only && cd build-shim-only
cmake -GNinja -DBUILD_SSL_TEST_SHIM=ON ..
ninja bssl_shim
ninja handshaker   # Linux only; needed for *Split* and *Hints* tests
```

You get `build-shim-only/ssl/test/bssl_shim` and (on Linux) `build-shim-only/ssl/test/handshaker`.

**3. Run the SSL runner tests:**

From the **runner** directory so certs are found (`-resource-dir .`):

```bash
cd /path/to/aws-lc/ssl/test/runner
go test -timeout 10m \
  -shim-path /path/to/aws-lc/build-shim-only/ssl/test/bssl_shim \
  -handshaker-path /path/to/aws-lc/build-shim-only/ssl/test/handshaker \
  -resource-dir .
```

Replace `/path/to/aws-lc` with your repo path. On non-Linux you do not have the handshaker; skip it and exclude tests that need it:

```bash
go test -timeout 10m \
  -shim-path /path/to/aws-lc/build-shim-only/ssl/test/bssl_shim \
  -resource-dir . \
  -skip '*Split*;*Hints*'
```

**4. Optional: single runner binary**

Build the runner once and run it without `go test`:

```bash
cd /path/to/aws-lc/ssl/test/runner
go test -c -o runner_binary
./runner_binary -test.timeout 10m \
  -shim-path /path/to/aws-lc/build-shim-only/ssl/test/bssl_shim \
  -handshaker-path /path/to/aws-lc/build-shim-only/ssl/test/handshaker \
  -resource-dir .
```

If adding a new test, these files may be a good starting point:

 * `runner/runner.go`: the test harness and all the individual tests.
 * `runner/common.go`: contains the `Config` and `ProtocolBugs` struct which
   control the Go TLS implementation's behavior.
 * `test_config.h`, `test_config.cc`: the command-line flags which control the
   shim's behavior.
 * `bssl_shim.cc`: the shim binary itself.

For porting the test suite to a different implementation see
[PORTING.md](./PORTING.md).
