---
name: cleverlang
description: Install or update the CleverLang toolchain (or build from source with Lean 4), discover and pin packages from pkg.cleverlang.org (`clever-pkg`), write and formally verify CleverLang programs (`clever check`, `clever prove`, `clever lock`), avoid C shims via pure subpackages and zero-C direct POSIX/libc host bindings (`--caps=host`), run under kernel sandboxes (`--sandbox`, `--print-sandbox`), and package standalone CLI tools with Makefile, multi-stage Dockerfile, and README. Use when building, porting, proving, benchmarking, or distributing CleverLang apps or libraries.
license: 0BSD
---

# CleverLang Development & Distribution Playbook

Equip yourself to install or update CleverLang on a host machine, one-shot verified native CLI apps, run them inside Clever's kernel sandbox, and package them as clean, reproducible repositories.

---

## 1. Install CleverLang & Read the Book

### Quick Install & Update (Recommended)

Most users do **not** need to build the compiler from scratch. Install the prebuilt toolchain and CLI tools with:

```sh
curl -fsSL https://pkg.cleverlang.org/install.sh | sh
```

Already have the `clever` binary installed? Update to the latest version:

```sh
clever toolchain update
```

### Build from Source (Optional)

CleverLang's compiler is written in core Lean 4 (no Mathlib). Only build from source if you need an unreleased commit, want to hack on the compiler, or are on a platform without prebuilt binaries:

```sh
# 1. Clone CleverLang
git clone https://github.com/cleverlang/cleverlang
cd cleverlang

# 2. Install elan if missing (auto-installs the exact Lean version in `lean-toolchain`, e.g. v4.34.0)
if ! command -v elan >/dev/null 2>&1 && [ ! -x "$HOME/.elan/bin/elan" ]; then
  curl -sSf https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh \
    | sh -s -- -y --default-toolchain none
fi
export PATH="$HOME/.elan/bin:$PATH"

# 3. Build the compiler (~2–3 min on multi-core CPU; requires clang or gcc)
lake build

# Binary is now at:
./.lake/build/bin/clever
```

### The Book & Reference Map (Read Only What You Need)

Even when using the quick installer, cloning the `cleverlang` repository (`git clone https://github.com/cleverlang/cleverlang`) is still beneficial — all official documentation, specs, prelude definitions, and standard library sources live inside it:

| Path | What to read it for |
|---|---|
| `docs/book/01-quickstart.md` | Core CLI workflow (`check`, `run`, `prove`, `trust`, `c --exe`, `wasm`, `js`, `lean`) |
| `docs/book/02-language-tour.md` | Syntax, checked vs wrapping math (`+` vs `+%`), `data`/`enum`/`when`, `Option`/`Result`, generics, traits, `Buf`/`Bytes`/`String`/`Map` |
| `docs/book/03-second-class-borrows.md` | Ownership, `&T`/`&mut T` borrows, `.share()` copy-on-write semantics |
| `docs/book/04-proving-and-trust.md` | `law`, `requires`/`ensures`, `invariant`, `proof by bv`, `proof by lean:`, `@noabort`, `clever laws --cex`, `clever trust`, `clever lock` |
| `docs/book/05-capabilities-concurrency-gpu.md` | `main(io: Io)`, capabilities (`Out`, `In`, `Fs`, `Clock`, `Rng`, `Net`, `Args`), deterministic replay flags, `par for`, `suspend`/`scope`/`spawn`, GPU |
| `docs/book/06-constant-time-crypto.md` | `Secret<T>`, `declassify`, `select`, parametric modules |
| `docs/book/08-v01-reference.md` | Single-page cheatsheet for all types, operators, attributes, tactics, and CLI commands |
| `docs/spec/SPEC-v3.md` | Deep spec: §4.5 kernel `--sandbox` & `@sandbox(connect/listen)`, §4.6 `--caps=host`, §8 `clever.toml` & `clever.lock` |
| `Clever/Prelude/io.clvr` | Exact signatures of `Io`, `Out`, `In`, `Fs`, `Clock`, `Rng`, `Net`, `Args` |
| `lib/std/*.clvr` | Standard library (`strings.clvr`, `io.clvr`, `time.clvr`, `json.clvr`, `collections.clvr`, `hashmap.clvr`, `math.clvr`) |

---

## 2. Building Programs, Proving Laws & Sandboxing

### Core Commands

```sh
# Uses `clever` on PATH (from install.sh), or `../cleverlang/.lake/build/bin/clever` if built from source
clever check app.clvr                                    # Type, borrow, effect & secrecy check
clever prove mod.clvr -o mod.proofs.json                 # Prove laws (`proof by bv` uses Clever's SAT/LRAT kernel)
clever laws mod.clvr --cex                               # Find concrete counterexamples for broken laws
clever trust mod.clvr --use-proofs mod.proofs.json       # Inspect proven vs checked vs assumed vs trusted
clever c app.clvr --exe -o app                           # Compile standalone native binary (model mode)
clever c app.clvr --exe --caps=host -o app               # Compile with zero-C direct libc/POSIX host bindings
clever c app.clvr --exe --caps=host --link host.c -o app # Only if a minimal C shim is truly unavoidable
clever c app.clvr --exe --print-sandbox                  # Inspect statically derived kernel sandbox policy
clever c app.clvr --exe --sandbox -o app-sandbox         # Embed Landlock+seccomp (Linux) / Seatbelt (macOS)
clever lock . --accept                                   # Write cryptographic dependency trust-surface lockfile
clever lock .                                            # Verify clever.lock is up to date (CI check)
```

### Discovering & Pinning Packages (`std` + `https://pkg.cleverlang.org/`)

**Before reimplementing standard formats/protocols or reaching for a C library (`-lz`, `-lssl`, `-lcurl`, etc.), check what already exists natively in CleverLang:**

1. **Bundled `std` library:** CleverLang ≥ 0.2.x ships `std` inside the toolchain (`~/.clever/toolchains/<ver>/lib/std/src/`: `algebra`, `async`, `base64`, `collections`, `hash`, `io`, `json`, `log`, `math`, `mem`, `path`, `strings`, `time`). You can `import std.*` directly without cloning the `cleverlang` repo.
2. **Official package registry (`https://pkg.cleverlang.org/`):** Use `clever-pkg` (installed alongside `clever`, or via `curl -fsSL https://pkg.cleverlang.org/install-pkg.sh | sh`) to discover verified, capability-audited packages:

```sh
clever-pkg search ""                 # List all published packages with caps & unsafe counts
clever-pkg search json --pure --safe # Filter to pure (`caps = []`) and `0 unsafe` packages
clever-pkg info gzip                 # Inspect versions, caps, unsafe/extern counts, laws, sha256
clever-pkg add gzip@0.2.0            # Pin url, sha256 hash & verified caps in clever.toml + fetch
clever-pkg fetch                     # Fetch all registry deps from clever.toml into ~/.clever/store
```

Notable pure & sandboxed packages already on `pkg.cleverlang.org` (check `clever-pkg search ""` for the latest catalog):
- **Pure (`caps = []`, `0 unsafe`, `0 extern`):** `gzip` (RFC 1951 inflate, RFC 1952 gzip, CRC-32, Adler-32 — eliminates `libz`!), `crypto` (constant-time hashes, AEADs, curves, signatures), `tar` (PAX/USTAR/GNU/V7 reader/writer), `json` (SIMD JSON parser/serializer/JSON Pointer), `tui` (immediate-mode terminal UI), `tls13` (TLS 1.3 + hybrid post-quantum key exchange), `pq` (ML-KEM / ML-DSA).
- **Capability-scoped (`0 unsafe`):** `https` (`[Net, Rng]`), `web` (`[Clock, Net, Rng]` HTTP/HTTPS client with keep-alive, redirects, gzip, chunked bodies).

**Important workflow tips:**
- Registry dependencies use `url`, `hash`, and `caps` in `clever.toml` and are fetched by **`clever-pkg fetch`** (not `clever fetch`) into `~/.clever/store`. Add a `fetch` target to your `Makefile` and run it in `Dockerfile` before `clever check` / `clever c`.
- **Extend rather than replace with C:** If a registry package covers half of what you need (for example, `gzip` provides fast RFC 1951 inflate + CRC-32 + Adler-32, and you also need DEFLATE compression and RFC 1950 zlib framing), create a local `caps = []` wrapper subpackage that imports `gzip` and implements the remaining pure algorithm in CleverLang — keeping the entire dependency tree zero-C and provable.

### Isolate Verified Pure Logic in a Zero-Capability Subpackage

When an app imports `std.*`, `clever prove app.clvr` pulls in ~90+ `std` laws. Instead, place your app's pure arithmetic, layout, bounds, or state-machine functions and their `law ... proof by bv` claims into a sibling subpackage (e.g. `layoutmath/layoutmath.clvr`):

- `layoutmath/clever.toml`:
  ```toml
  [package]
  name = "layoutmath"
  ```
- Root `clever.toml`:
  ```toml
  [package]
  name = "myapp"

  [deps]
  std = { path = "../cleverlang/lib/std" }
  layoutmath = { path = "./layoutmath", caps = [] }
  ```
- `caps = []` enforces at compile time that `layoutmath` uses **zero capabilities, zero `extern`, and zero `unsafe`**.
- `clever prove layoutmath/layoutmath.clvr -o layoutmath/layoutmath.proofs.json` proves only your laws in seconds, and `clever lock . --accept` records every proven law and its code/spec hash inside `clever.lock`.
- Tip: `proof by bv` is fast even for 64-bit clamping, saturating arithmetic, monotonicity, and bounded `(p * w) / 100u64` when inputs are bounded (e.g. `w <= 64u64`).

### Kernel Sandboxing (`--sandbox` & `--print-sandbox`)

See `docs/spec/SPEC-v3.md` (§4.5) and `Clever/Backend/Sandbox.lean`.

- Clever computes reachable capabilities statically from the `clever_fs_*`, `clever_net_*`, `clever_io_*` symbols reachable from `main` after dead-code elimination.
- `--sandbox` prepends `clv_install_sandbox()` before `main` (fail-closed: exits `70` if the kernel lacks Landlock/Seatbelt).
  - **Linux:** Landlock (all ABI file rights handled; if `Fs` is reachable, allowed minus `EXECUTE` beneath `$CLEVER_ROOT`, default `.`; if `Net` is absent, TCP bind/connect denied on ABI ≥ 4) + `PR_SET_NO_NEW_PRIVS` + seccomp-bpf (`execve`, `execveat`, `fork`, `vfork`, non-thread `clone` → `EPERM`; `clone3` → `ENOSYS`; without `Net`, `socket(non-AF_UNIX)` → `EPERM`).
  - **macOS:** Seatbelt `(deny default)` + `Fs` subpath `$CLEVER_ROOT` + optional `Net` / `@sandbox(connect = [...], listen = [...])`.
- **Important for custom host C (`--caps=host --link`):** Custom `cap class` host code gets **no extra kernel permission** — it runs inside the sandbox derived from the standard `Io` capabilities reachable from `main`!
  - If your CLI needs to read system files (`/etc`, `/proc`, `/sys`, `/usr`, `/var`), read them through Clever's `Fs` capability so `Fs` is reachable (`--print-sandbox` shows `Fs, Clock, Out`), and document running with `CLEVER_ROOT=/`.
  - If `/proc` reads return empty (e.g. user forgot `CLEVER_ROOT=/` and Landlock confined the run to `.`), print a clear hint on `io.err` rather than silently showing empty metrics.

---

## 3. Field-Tested Patterns & Gotchas

These concrete patterns and compiler rules eliminate trial-and-error when one-shotting real CleverLang CLI apps:

### Syntax, Borrowing & Type Rules to Get Right on Try 1

1. **`return ""` is a parse error:** Clever parses `return` followed directly by a string literal as unit `return` + next statement. Use `return String(Bytes())` or bind `val empty = ""; return empty`.
2. **No aliasing borrow + field read in the same call:** `line.slice(12u64, line.utf8.len)` fails borrow checking because `line` is borrowed twice in one call. Bind length first:
   ```clever
   val n = line.utf8.len
   val v = line.slice(12u64, n) ?: ""
   ```
3. **No `.utf8` on a temporary `String`:** `out.println(renderJson(info).utf8)` fails. Bind first:
   ```clever
   val js = renderJson(info)
   out.println(js.utf8)
   ```
4. **No heap values in fixed `Array<T, N>` yet:** `val a = ["30", "31"]` fails (`not implemented yet: heap values in arrays (String)`). Use `StringList` (`lib/std/strings.clvr`) or compute strings from `U64` arrays/loops.
5. **Do not move heap fields out of borrowed records:** `val a = theme.logo1` fails if `theme: &Theme`. Either pass `theme.logo1` directly to `&String` parameters, or clone cheaply (CoW refcount bump) with `val a = theme.logo1.share()`.
6. **Least authority on `Io`:** Only `main(io: Io)` may accept `Io` — passing `io: &mut Io` to a helper is a compile error. Immediately destructure in `main`:
   ```clever
   val (out, err, _, fs, clock, _, _, args) = io
   ```
   and pass only the exact capabilities each helper needs (`fs: &mut Fs`, `args: &Args`, `clock: &mut Clock`).
7. **Borrow custom capabilities in `--caps=host` mode:** Passing or returning a non-`@world` `cap class` by value is disallowed under `--caps=host`. Always pass `&MyCap` or `&mut MyCap` (including in `partial fun main(io: Io, sys: &mut SysProbe): U8`).
8. **Project manifest (`clever.toml`):** Bundled `std.*` works out of the box on CleverLang ≥ 0.2.x; add a `clever.toml` whenever you split code into local subpackages (`caps = []`), depend on `pkg.cleverlang.org` packages, or want a pinned `clever.lock`.

### Packing Data-Heavy Assets in Pure CleverLang (Zero C)

Do **not** drop down to C files just to embed large static datasets (templates, logos, presets, lookup tables, dictionaries). Although CleverLang does not yet support top-level heap constants (`const X: Bytes = b"..."`) or string arrays (`Array<String, N>`), both `const Array<U32, N>` and `b"..."` inside a function lower directly to **`static const uint8_t[]` segments in `.rodata`** — with **zero heap allocation and zero copy** when accessed (`return (uint8_t *)clv_d1_clv_bytes0;`).

Use a **Packed `.rodata` Byte Blob + Fixed Primitive Index Table** in a `caps = []` subpackage:

```clever
// Flat primitive offset/metadata tables lower to `static const uint8_t[]` in `.rodata`
const ITEM_NAME_OFF: Array<U32, 38> = [0u32, 9u32, 22u32 /* ... */]
const ITEM_BODY_OFF: Array<U32, 38> = [0u32, 512u32, 1840u32 /* ... */]

// Returning a `b"..."` literal lowers to a direct `.rodata` pointer (zero malloc, zero memcpy)
fun itemNamesBlob(): Bytes { b"all.jsoncarchey.jsonc..." }
fun itemBodiesBlob(): Bytes { b"{...}{...}..." }

// O(1) slice access directly out of `.rodata`
fun itemBody(idx: U64): String {
  val off = ITEM_BODY_OFF[idx].toU64()
  val len = ITEM_BODY_OFF[idx + 1u64].toU64() - off
  val blob = itemBodiesBlob()
  fromUtf8Lossy(blob.sub(off, len).toBuf())
}
```

**Practical rules of thumb for data-heavy `.clvr` files:**
1. **Pack strings contiguously into 1–2 `fun ...Blob(): Bytes { b"..." }` functions** rather than hundreds of separate functions — keeps compile times fast (<1 s for ~550 KB) and keeps `clever.lock` compact (~6–10 `def` entries instead of 500+).
2. **Use flat `const Array<U32, N>` / `Array<U16, N>` offset & metadata tables** instead of `Array<String, N>` (unsupported) or runtime `StringList` construction (allocates every startup).
3. **Prefer `b"..."` string literals over byte-by-byte `const Array<U8, 500000> = [65u8, ...]`** — `b"..."` parses ~4× faster in the compiler and produces the exact same `.rodata` segment.
4. **For fast key/alias lookups**, emit sorted keys into the blob + a flat `const Array<U32, N>` of `(key_off, key_len, target_idx)` triples so lookups run in O(log N) over `.rodata` with zero heap allocations.
5. **Isolate asset tables in a `caps = []` subpackage** — statically guarantees zero `extern`/zero `unsafe`, works on WASM/JS/model backends without `--link`, and pins the data hashes inside `clever.lock`.

### Avoiding C Shims Completely (Zero-C Host Interop)

**Default to 0 lines of C.** Every line of hand-written C weakens memory safety, complicates cross-platform builds (macOS vs Linux `stat`/headers/SDKs), drags in external `-dev` libraries, and sits outside Clever's borrow checker. Before creating a `.c` file or passing `--link`, walk this decision ladder in order:

1. **Standard `Io` capabilities + bundled `std.*`** (`Out`, `In`, `Fs`, `Clock`, `Rng`, `Net`, `Args`).
2. **Registry packages on `pkg.cleverlang.org`** (`clever-pkg search ""` — e.g. `gzip`, `crypto`, `tar`, `json`, `tls13`, `https`, `web`, `tui`).
3. **Pure CleverLang (`caps = []`) subpackages** for algorithms, protocols, formats, and static data (DEFLATE encoder + zlib framing over `gzip`, POSIX BRE/ERE regex VM, `strftime` formatter, binary index readers, `.rodata` tables).
4. **Zero-C direct POSIX/libc `cap class` bindings (`--caps=host`, NO `--link`)** when you genuinely need OS syscalls beyond `Io` (`stat`/`lstat`/`fstat`, `opendir`/`readdir`, `fork`/`execvp`/`waitpid`, `pipe`/`dup2`, `socket`/`bind`/`connect`/`listen`/`accept`/`poll`/`getaddrinfo`, `chmod`/`symlink`/`readlink`/`utimensat`, `isatty`, `getenv`/`setenv`, `getpwuid`, `localtime_r`, `uname`, `dlsym`/`dladdr`).
5. **Thin `.c` shim (`--caps=host --link host.c`) ONLY as a last resort** for APIs libc cannot expose through non-variadic symbols (e.g. variadic `ioctl` macros, Objective-C/CoreFoundation/IOKit/Metal frameworks, or third-party C SDKs).

#### How Zero-C Direct POSIX/libc Bindings Work (`--caps=host`, No `--link`)

CleverLang's C backend prelude only `#include`s `<stdint.h>`, `<stdbool.h>`, and `<stddef.h>`. Any `extern fun` inside a `cap class` annotated with `@symbol("...")` emits a clean `extern` prototype and links automatically against the platform C library (`libSystem.B.dylib` on macOS, `libc.so.6` on Linux) with **zero `.c` files and zero `--link` flags**.

- **Exact C ABI for non-`@world` `cap class` under `--caps=host`:**
  - The `&this`/`&mut this` receiver is erased.
  - Default C symbol name is `<CapName>_<methodName>`; use `@symbol("posix_name")` to bind directly to libc.
  - `&Bytes` and `&mut Bytes` expand to two C arguments: `(uint8_t *ptr, uint64_t len)`.
  - Example:
    ```clever
    cap class OsHost models OsModel {
      @symbol("strndup")
      extern fun cStrndup(&mut this, src: &Bytes): U64
      @symbol("bcopy")
      extern fun cBcopy(&mut this, src: U64, dst: &mut Bytes)
      @symbol("free")
      extern fun cFree(&mut this, ptr: U64)
      @symbol("read")
      extern fun cRead(&mut this, fd: I32, buf: &mut Bytes): I64
    }
    ```
    Notice how `strndup(const char *s, size_t n)` matches `(src: &Bytes): U64` (producing a NUL-terminated C string from a CleverLang `Bytes` slice!), and `bcopy(const void *src, void *dst, size_t n)` matches `(src: U64, dst: &mut Bytes)` (copying bytes out of raw libc pointers like `getenv`, `getpwuid`, or `readdir` into safe CleverLang buffers).

#### Critical Rules & Gotchas for Zero-C Libc Bindings

1. **NEVER bind variadic C functions directly!** On Apple Silicon (`arm64` macOS), variadic arguments are passed on the stack while fixed arguments are passed in registers — calling `open(path, flags, mode)`, `fcntl`, `ioctl`, or `syscall` through a non-variadic `extern fun` prototype causes silent corruption or crashes.
   - Replace 3-arg `open(path, O_CREAT, mode)` with **2-arg `open(path, flags)`** (never passing `O_CREAT`), **`creat(path, mode)`**, or **`fopen(path, "wbx" / "ab")` + `fileno`**.
   - Replace `fcntl(fd, F_SETFL, O_NONBLOCK)` for bidirectional child pipes with a forked writer child or `poll` + `read`/`write`.
2. **Avoid reserved C symbol names:** CleverLang's C backend rejects `@symbol(...)` names `memcpy`, `memmove`, `memset`, `memcmp`, `abort`, `main`, and symbols starting with `__` or `_X`. Use `strndup` + `bcopy` + `strlen` + `free` instead.
3. **Handle macOS vs Linux ABI differences at runtime in CleverLang (no `#ifdef` C shim):**
   - Call `uname(&mut buf)` once (`sysname` at offset 0, `machine` at `256 * 4` on Darwin vs `65 * 4` on Linux — check `"Darwin"` first!) to branch between Darwin (`arm64`/`x86_64`), Linux `x86_64`, and Linux `aarch64`.
   - Read exact verified byte offsets from raw `Bytes` buffers (`stat`, `dirent`, `tm`, `passwd`, `sockaddr_un`, `addrinfo`) and select platform constants (`O_CLOEXEC`, `O_DIRECTORY`, `AT_FDCWD`, `SOL_SOCKET`, `SO_REUSEADDR`, `SIGCHLD`, `_SC_NPROCESSORS_ONLN`). Always verify struct offsets against the target OS/arch (e.g. via a quick Docker container for Linux `x86_64` and `aarch64`).
   - Never hard-link Darwin-only or Linux-only symbols: resolve OS-specific symbols like `NXArgv` or `main` (for `dladdr` self-exe lookup on macOS) via `dlsym(RTLD_DEFAULT, ...)` at runtime so the exact same `.clvr` code compiles and links cleanly on both macOS and Linux.
4. **Eliminate C global state:** Pack small OS handles into CleverLang values (e.g., `(pid << 32) | (out_fd << 16) | in_fd` in a `U64`), return saved FDs from redirection helpers, and store compiled state/buffers in CleverLang `data` records.
5. **Always define a pure model (`cap class OsHost models OsModel`)** with matching method signatures so `clever check`, `clever prove`, and deterministic model-mode builds (`clever c app.clvr --exe`) keep working with zero host side effects.
6. **If a thin `.c` shim (`--link host.c`) is genuinely required** (e.g. Objective-C/CoreFoundation/IOKit or variadic `ioctl`): keep all parsing, formatting, sorting, and logic in CleverLang `caps = []` subpackages; return only tiny raw scalars or flat buffers from C.

---

## 4. Packaging & Distribution Playbook

When turning a CleverLang app into a clean, distributable git repository:

### Repository Layout

```text
<app>/
├── clever.toml                 # Named `[package]`, `[deps]` with `caps = []` on pure subpackages
├── clever.lock                 # Generated via `clever lock . --accept` (commit this!)
├── <app>.clvr                  # `package <app>` entry point & pure CleverLang logic
├── <corepkg>/
│   ├── clever.toml             # `[package] name = "<corepkg>"`
│   ├── <corepkg>.clvr          # Pure functions + `law ... proof by bv`
│   └── <corepkg>.proofs.json   # Proof manifest from `clever prove` (commit this!)
├── bench_and_e2e.py            # E2E raw-vs-sandbox parity, confinement enforcement & latency bench
├── Makefile                    # Standard fetch/build/verify/prove/test/install/docker-build targets
├── Dockerfile                  # Multi-stage zero-host-deps build + `export` stage + runtime image
├── .dockerignore               # Ignore `.git`, `dist/`, local host binaries so Docker context stays small
├── README.md                   # Usage, source build, Docker build, sandbox explanation, benchmarks
└── .gitignore                  # Ignore compiled binaries, generated `*.c`, `out/`, `dist/`
```

### Checklist

1. **Package naming & lockfile:**
   - Give the root `clever.toml` `[package]\nname = "<app>"` and match `package <app>` at the top of `<app>.clvr`.
   - Pin zero-capability subpackages with `caps = []`.
   - Run `clever prove <corepkg>/<corepkg>.clvr -o <corepkg>/<corepkg>.proofs.json` and `clever lock . --accept`, then verify `clever lock .` reports `up to date`. Commit both `*.proofs.json` and `clever.lock`.
2. **`.gitignore`:**
   - Ignore compiled binaries (`/<app>`, `/<app>-sandbox`), intermediate generated C (`/<app>.c`, `/<app>-sandbox.c`), `*.o`, `*.wasm`, `*.mjs`, `*.trust.json`, `/out/`, `/dist/`, `__pycache__/`. Never ignore hand-written C host shims (e.g. `sys_host.c`).
3. **`Makefile`:**
   - Auto-discover `CLEVER ?= $(shell command -v clever 2>/dev/null || echo ../cleverlang/.lake/build/bin/clever)` and `CLEVER_PKG ?= $(shell command -v clever-pkg 2>/dev/null || echo $$HOME/.clever/bin/clever-pkg)`.
   - Provide `fetch` (running `$(CLEVER_PKG) fetch` for any package with registry deps), `all` (`build` + `sandbox`), `check` (`clever check` + `clever lock .`), `prove`, `lock`, `print-sandbox`, `test`, `bench`, `install` (`PREFIX`/`DESTDIR`), `uninstall`, `docker-build`, and `clean`.
   - Clean up the intermediate `$(BIN).c` right after `clever c --exe` so the working tree stays spotless.
4. **Multi-stage `Dockerfile` (zero host toolchain required):**
   - **`builder` stage (`ubuntu:24.04`):** Install `ca-certificates clang curl git make python3 zstd` (no `zlib1g-dev` or extra C `-dev` libs when using pure packages and zero-C bindings!); install CleverLang via `curl -fsSL https://pkg.cleverlang.org/install.sh | sh` (plus `install-pkg.sh` if using registry deps); run `make fetch`, `clever check`, `clever prove`, and `make all`.
   - **`export` stage (`FROM scratch AS export`):** `COPY --from=builder` the built Linux binaries (`DOCKER_BUILDKIT=1 docker build --target export --output ./dist .`).
   - **`export-c` stage for macOS / older-glibc hosts:** Container binaries are Linux ELF (`exec format error` on macOS). Retain Clever's self-contained portable `*.c` in `builder` (e.g. `KEEP_C=1`), export them via `FROM scratch AS export-c`, and have `make docker-build` link them natively on non-Linux hosts with `$(CC) -O2 ./dist/<app>.c -lpthread -o ./dist/<app>`. Add a `.dockerignore` (`.git`, `bin/`, `dist/`) so host binaries and exports don't bloat or bust Docker's build cache.
   - **`runtime` stage (`ubuntu:24.04`):** Copy binaries into `/usr/local/bin/`, install any tiny runtime data (like `pci.ids`), set `ENV CLEVER_ROOT=/`, and configure `ENTRYPOINT`.
5. **E2E Verification before shipping:**
   - Assert static JSON & rendered table parity between raw and `CLEVER_ROOT=/ ./<app>-sandbox`.
   - Assert sandbox enforcement: run `<app>-sandbox` with `CLEVER_ROOT` pointing to an empty directory and confirm Landlock actually blocks restricted paths and emits the `stderr` hint.
   - Run `make clean && make check && make test && git status` to ensure zero untracked artifacts remain.
6. **`README.md`:**
   - Include sample output, CLI flags table, from-source `make` instructions, Docker `export` + container run instructions, a dedicated **Sandboxed Mode** section showing `make print-sandbox` output and explaining `CLEVER_ROOT=/`, and benchmark results.
