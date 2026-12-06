# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

First version: a proof of concept of the architecture, to be released as 0.1.0.

### Added

- Qt Quick (QML) client that runs in the browser compiled to WebAssembly and
  as a native desktop application from the same code.
- Three run modes: web, desktop connected to a remote server, and desktop
  standalone with the backend embedded in the client process and called in
  process, so that it opens no network port and needs no token.
- C++ backend without framework or ORM: embedded HTTP server (cpp-httplib),
  PostgreSQL access through prepared statements (libpqxx) and the contract's
  binary encoding (protobuf).
- Sample invoicing domain: create and list invoices (customer, optional tax ID
  and total).
- Typed client-backend contract in Protobuf (`src/proto`, package `guita.v1`),
  the single source of the code of both sides, with style and compatibility
  checks (buf).
- RPC API compatible with the Connect protocol: `POST
  /api/guita.v1.InvoiceService/<Method>` in binary Protobuf, with Connect
  errors and gzip-compressed responses; `buf curl` and `protoc
  --encode`/`--decode` write and read its messages by hand.
- Exact money handling: integer cents in C++ and in the API, `numeric(12,2)` in
  PostgreSQL.
- Persistent channel over WebSocket at `/api/channel`: calls to the
  procedures of the contract and server events over one long-lived
  connection, authenticated in its first message, with several calls in
  flight at once. `WS_MAX_CHANNELS` limits the channels open at once (64 by
  default).
- Server events: `InvoiceService.WatchInvoices` announces every invoice
  created, whoever creates it, over the channel and in process; the invoice
  list of every client refreshes when another one creates an invoice.
- The web and desktop connected clients talk to the server over the
  persistent channel: they reconnect on their own, waiting longer each time,
  send again only the calls that are safe to repeat, and show when the
  backend is unreachable.
- Idempotent invoice creation: `CreateInvoice` takes an optional `request_id`
  (a UUID), and a request repeated with the same key returns the invoice
  created the first time instead of creating another.
- Automatic PostgreSQL schema migrations on every start.
- The server also serves the web client.
- Optional shared Bearer token (`API_TOKEN`) for development.
- English and Spanish user interface, following the system or browser language.
- The toolchain comes from [toolchain-cpp](https://github.com/madialeva/toolchain-cpp)
  0.3.0, cloned next to the project, which builds GCC 16.2.1, the Qt 6.12 kits
  and the libraries without root privileges on Enterprise Linux 9; the CMake
  presets, the scripts and the CI find it there with no environment variables.
- Scripts to build the web client, run the server and create the database.
- C++26 code base: the server, the desktop client and the tests are built with
  GCC 16.2.1, built by toolchain-cpp from the sources of the system's
  `gcc-toolset-16`, and the web client with Emscripten's Clang.
- README and architecture documentation.
- Automated test suite run with `ctest --preset native`: backend, RPC API,
  client and QML amount logic, with an ephemeral PostgreSQL container started
  and removed by the test run (or an existing server in `GUITA_TEST_DB`), and
  labels to run subsets such as the suites that need no database.
- Measurement programs for message encodings and transport latency, native
  and WebAssembly (`bench` and `wasm-bench` presets), with their results in
  the architecture document.
- Continuous integration on GitHub Actions: every push to a development or
  release branch and every pull request toward one builds the project on
  Oracle Linux 9, with the release of `gcc-toolset-16` the local GCC is built
  from, runs the whole test suite against PostgreSQL 18.6, checks that the
  contract stays compatible with the development branch and that the version
  in `CMakeLists.txt` matches the branch name. A status badge in the README shows
  the result.
- Self-contained desktop client, built on demand with `scripts/build-static.sh`
  (`static` preset): a single executable with Qt, libpq and the C++ runtime
  linked in, which runs on other Linux machines with glibc 2.34 or later, an
  x86-64-v2 CPU and an X11 desktop without installing Qt. Its static
  dependencies, Qt 6.12 and libpq, come from toolchain-cpp.
- Self-contained client for 64-bit Windows 10 or later, cross-built on Linux on
  demand with `scripts/build-windows.sh` (`windows` preset): a single
  `client.exe` with Qt, the embedded backend, libpq with TLS and the C++ runtime
  linked in, which needs only DLLs of Windows and runs without installing
  anything, in both modes, also through `wss://`. The script checks every DLL it
  imports against a list of Windows DLLs. The cross compiler, Qt and the
  libraries for Windows come from toolchain-cpp.
- `scripts/check-version.sh <branch>` checks the project version against a
  `develop/vX.Y.Z` or `release/vX.Y.Z` branch.
