<h1 align="center">Guita</h1>

<p align="center">
  <a href="https://github.com/madialeva/guita/actions/workflows/ci.yml"><img src="https://github.com/madialeva/guita/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" /></a>
  <a href="#"><img src="https://img.shields.io/badge/c%2B%2B-26-00599C?logo=cplusplus&logoColor=white" alt="C++26" /></a>
  <a href="#"><img src="https://img.shields.io/badge/Qt-6.12_LTS-41CD52?logo=qt&logoColor=white" alt="Qt 6.12 LTS" /></a>
  <a href="#"><img src="https://img.shields.io/badge/WebAssembly-654FF0?logo=webassembly&logoColor=white" alt="WebAssembly" /></a>
  <a href="#"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" /></a>
  <a href="#"><img src="https://img.shields.io/badge/CMake-3.25-064F8C?logo=cmake&logoColor=white" alt="CMake 3.25" /></a>
  <a href="#"><img src="https://img.shields.io/badge/backend-cpp--httplib_%7C_libpqxx_%7C_Protobuf-555555" alt="cpp-httplib, libpqxx, Protobuf" /></a>
</p>

<p align="left">
  Guita explores a C++-only way of building applications: a single code base
  whose <strong>Qt Quick (QML)</strong> client runs in the browser compiled to
  <strong>WebAssembly</strong> and, unchanged, as a native desktop application,
  backed by a lean C++ server over <strong>PostgreSQL</strong> built from small
  libraries instead of a framework (<strong>cpp-httplib</strong>,
  <strong>libpqxx</strong>, <strong>Protobuf</strong>). On the desktop the backend can also be embedded in
  the client process, so the same program runs fully standalone — the kind of
  experience Electron gives JavaScript applications, without shipping a browser.
</p>

<p align="left">
  The code base has moved to <strong>C++26</strong>, whose reflection makes it
  possible to apply inversion of control through <strong>dependency
  injection</strong>: a container that builds the services, wires them
  together and manages their lifetime, either a single instance for the whole
  application or one per request. It is the way of programming Java and C#
  developers are used to, where the container rather than hand-written
  singletons owns the objects. That container is the next step; for now the
  project builds as C++26, with GCC 16 for the native side and Emscripten's
  Clang for the web client.
</p>

---

## Status

Proof of concept (v0.1.0). See [CHANGELOG.md](CHANGELOG.md) for what each version adds.

| Status | Feature |
|:---:|---|
| ✅ | Sample invoicing domain: create and list invoices, with exact money handling |
| ✅ | Typed client–backend contract with Protobuf, served as RPC (Connect protocol) |
| ✅ | Persistent WebSocket channel with server events and automatic reconnection |
| ✅ | Backend without framework or ORM (cpp-httplib, libpqxx) |
| ✅ | Automatic schema migrations on PostgreSQL |
| ✅ | Web client (Qt Quick compiled to WebAssembly) served by the backend |
| ✅ | Native desktop client connected to a remote backend |
| ✅ | Standalone desktop mode with the backend embedded in the client |
| ✅ | Self-contained desktop executable, with Qt linked in (built on demand) |
| ✅ | Self-contained Windows executable, cross-built on Linux (built on demand) |
| ✅ | English and Spanish user interface |
| ⬜ | Embedded PostgreSQL for standalone mode |
| ⬜ | User authentication |
| ⬜ | Desktop packages |
| ⬜ | Dependency injection container (C++26 reflection), with application and per-request lifetimes |
| ✅ | Automated tests with an ephemeral PostgreSQL |
| ✅ | Continuous integration (GitHub Actions) |

## Branching and versioning

The default branch is `develop/vX.Y.Z` (currently `develop/v0.1.0`), the
version under development; there is no `main`/`master`. Releasing cuts
`release/vX.Y.Z` and tags `vX.Y.Z`, and hotfixes bump the patch digit. The
program version is declared once in `CMakeLists.txt` and matches the branch
name (`scripts/check-version.sh`, run by the CI). Feature work happens on short-lived `change/is<n>-<slug>` branches that
PR into `develop/vX.Y.Z`, each tracked by an issue and an OpenSpec change.

## How it works

| Mode | Client | Backend |
|---|---|---|
| Web | Qt/QML in the browser (WASM) | server, over a persistent channel; it also serves the web client |
| Desktop connected | native Qt/QML | remote server, over a persistent channel |
| Desktop standalone | native Qt/QML | backend embedded in the client process, called in process (no network) |

The client always talks to the backend through a typed Protobuf contract and
never knows which transport carries the calls and the server's events: a
persistent WebSocket channel in the web and connected modes, which reconnects
on its own, and a direct in-process call in standalone mode, which therefore
opens no network port. When a client creates an invoice, the others refresh
their list. The server also serves the contract over HTTP (RPC compatible
with the Connect protocol) for tools. All business logic lives in the
backend. See
[docs/architecture.md](docs/architecture.md) for the technical details.

## Requirements

### To build

guita takes its toolchain from [toolchain-cpp](https://github.com/madialeva/toolchain-cpp)
**v0.3.0**, cloned next to it, which builds it without root privileges:

| toolchain-cpp components | What they are | Needed for |
|---|---|---|
| `gcc` | GCC 16.2.1, built from the sources of the system's `gcc-toolset-16` (C++26 with reflection) | server, desktop client, tests |
| `qt` | Qt 6.12 desktop kit, with Qt WebSockets, `qttasktree` and Qt Shader Tools | native client; host tools of the WASM build |
| `libpqxx`, `cpp-httplib`, `protobuf`, `buf` | libpqxx 8.0, cpp-httplib 0.61, protobuf 36.2 (with `protoc`), buf 1.74 | backend, the contract, its checks |
| `qt-wasm`, `protobuf-wasm` | Qt 6.12 WebAssembly kit, emsdk 5.0.5, protobuf for WebAssembly | web client |
| `qt-static`, `libpq-static` | static Qt 6.12 and libpq 18.6 | self-contained desktop client |
| `qt-mingw`, `libpq-mingw`, `libpqxx-mingw`, `cpp-httplib-mingw`, `protobuf-mingw` | the GCC 16.2 cross compiler, Qt 6.12 and the libraries for 64-bit Windows | Windows client |

Besides them: Enterprise Linux 9, such as Oracle Linux 9, whose
`gcc-toolset-16` builds toolchain-cpp's compilers; CMake 3.25+ and Ninja; and
the development files of libpq and zlib.

### To run

- **Server**: the libpq and zlib libraries, and a reachable PostgreSQL server
  (tested with PostgreSQL 17).
- **Desktop client**: the Qt 6.12 libraries; in standalone mode, libpq, zlib
  and a reachable PostgreSQL server as well. The self-contained client (see
  [Building](#building)) carries Qt, libpq and the C++ runtime inside and needs
  only the system's libraries: glibc 2.34 or later, an X11 desktop (also under
  XWayland), OpenGL, fontconfig and OpenSSL 3, on an x86-64-v2 CPU (with SSE4.2
  and POPCNT).
- **Web client**: any current browser with WebAssembly and WebGL support.

### To test

- **Docker**, so that the database tests can start an ephemeral PostgreSQL
  container, or a PostgreSQL server of your own given in `GUITA_TEST_DB`
  (see [Testing](#testing)).

## Installing the dependencies

If something above is missing, install it before building.

**System packages** — the system's GCC 16 and the tools that build
toolchain-cpp's GCC from its sources, the build tools and the libraries the
backend depends on (Ninja is in the CodeReady Builder repository):

```sh
sudo dnf install gcc-toolset-16-gcc-c++ make m4 bzip2 xz curl gnupg2 cpio patch \
    cmake ninja-build git zlib-devel libpq-devel postgresql-server
```

**The toolchain** — clone toolchain-cpp next to guita, at the version guita
pins, and install its components:

```sh
git clone --branch v0.3.0 https://github.com/madialeva/toolchain-cpp.git ../toolchain-cpp
../toolchain-cpp/install.sh gcc qt libpqxx cpp-httplib protobuf buf   # server, desktop client, tests
../toolchain-cpp/install.sh qt-wasm protobuf-wasm                    # and the web client
```

GCC takes about a quarter of an hour; the rest, a few minutes. The web
client's kit needs [uv](https://docs.astral.sh/uv/) for the Python that
Emscripten requires. The CMake presets look for everything in
`../toolchain-cpp/software`; with toolchain-cpp somewhere else, set its paths
in a `CMakeUserPresets.json` and `SOFTWARE_DIR` for the scripts. See
toolchain-cpp's README for its system requirements.

## Database

Create the user and the database once:

```sh
sudo -u postgres psql -f scripts/create-db.sql
```

The tables are created and kept up to date automatically by the backend
migrations on every start. The default connection string is
`host=127.0.0.1 dbname=guita user=guita password=guita`; override it with
`DB_CONN` (server and standalone client) or `--db` (standalone client).

## Building

```sh
# Native: server and desktop client (build/native/bin)
cmake --preset native
cmake --build --preset native

# Web client (build/web)
scripts/build-wasm.sh
```

A self-contained desktop client, a single executable that can be copied to
another Linux machine and run without installing Qt, is built on demand, as
the web client carries Qt inside `client.wasm`. It needs toolchain-cpp's static
Qt and libpq, built once from source in about half an hour (the X11 development
packages they need are in toolchain-cpp's documentation):

```sh
../toolchain-cpp/install.sh qt-static libpq-static # static Qt 6.12 and libpq 18.6, once
scripts/build-static.sh                            # build/dist/client, checked to need only system libraries
```

Its Windows version, a single `client.exe` for 64-bit Windows 10 or later, is
cross-built on Linux, also on demand, with toolchain-cpp's GCC 16.2 cross
compiler and its components for Windows (about half an hour once, mostly Qt):

```sh
../toolchain-cpp/install.sh qt-mingw libpq-mingw libpqxx-mingw cpp-httplib-mingw protobuf-mingw
scripts/build-windows.sh                           # build/dist/client.exe, checked to import only Windows DLLs
```

Copy `client.exe` to a Windows machine and run it: it needs nothing else.

## Running

```sh
# Server: API and web client → http://localhost:8090/
scripts/run-server.sh

# Desktop client connected to the server (API_URL, default http://127.0.0.1:8090/api/)
build/native/bin/client

# Desktop client in standalone mode: no server needed
build/native/bin/client --standalone

# The self-contained client takes the same options and variables, from any directory
build/dist/client --standalone
```

The API speaks binary Protobuf. To call it by hand, `buf curl --schema
src/proto --data '{}' http://127.0.0.1:8090/api/guita.v1.InvoiceService/ListInvoices`
takes the request in JSON and prints the response in JSON, and `protoc
--encode`/`--decode` convert between Protobuf's text format and binary (see
[docs/architecture.md](docs/architecture.md), §4.3).

The server reads `DB_CONN`, `HTTP_ADDRESS`, `HTTP_PORT`, `DOCROOT`,
`WS_MAX_CHANNELS` and `API_TOKEN` from the environment. Until user authentication exists, `API_TOKEN`
is an optional shared Bearer token for development (leave it empty for the web
client); the standalone client needs none, since it opens no network port.

## Testing

The automated tests (Qt Test and Qt Quick Test, run by CTest) cover the
backend, the RPC API and the client. They build with the native preset and
run headless:

```sh
ctest --preset native              # every suite
ctest --preset native -L unit      # only the suites that need no database
ctest --preset native -j8          # in parallel
```

Every suite is labeled by what it needs: `unit`, `db`, `api`, `client` or
`qml`. The database suites never touch your development database: CTest starts
an ephemeral `postgres:18.6` container on a random port before them and removes
it afterwards, and every suite works in a database of its own. To use an
existing server instead (as the CI does), give it a key=value libpq connection
string with permission to create databases:

```sh
GUITA_TEST_DB="host=127.0.0.1 port=5432 user=postgres password=secret dbname=postgres" ctest --preset native
```

The CI runs the same suites on GitHub Actions for every push to a development
or release branch and every pull request toward one, and also checks the
contract's compatibility (`scripts/check-contract.sh`) and that the version
matches the branch (`scripts/check-version.sh`); see
[docs/architecture.md](docs/architecture.md), §10.4.

## Internationalization

English is the source language and the interface follows the system language
(the browser language on the web), with a Spanish translation. After changing
interface texts, refresh the catalogs in `src/client/translations/`:

```sh
cmake --build --preset native --target update_translations
```

## Project layout

```text
src/proto/     client-backend contract (Protobuf)
src/backend/   backend: core (domain, persistence), api (RPC router, HTTP), server
src/client/    Qt/QML client, native and WebAssembly
tests/         automated tests (Qt Test, CTest)
scripts/       web and static builds, server launcher, checks, database SQL
docs/          technical documentation
openspec/      specs and change proposals: how the project is developed with OpenSpec
```

## License

Released under the **MIT License**. You are free to use, modify, and distribute
this software, including in proprietary projects, provided you retain the
original copyright notice. See [LICENSE.md](LICENSE.md) for details.

Third-party components keep their own licenses: the backend libraries are
permissive (cpp-httplib MIT, libpqxx and protobuf BSD, abseil Apache 2.0, libpq
PostgreSQL License),
and the Qt modules the client uses are available under the LGPLv3 (or GPL, or
a commercial license). Distributing builds of the client therefore carries the
LGPL obligations for Qt.
