---
name: cleverlang
description: Install or update the latest CleverLang toolchain (0.4.x), start a project from zero, build native executables with the default cleverlibc backend (direct LLVM, no C, no libc) or the C route, discover and pin packages from pkg.cleverlang.org (`clever-pkg`), write and formally verify CleverLang programs (`clever check`, `clever prove`, `clever lock`), bind POSIX/libc without C shims (`--caps=host`), run under kernel sandboxes (`--sandbox`, `--print-sandbox`), and package standalone CLI tools with Makefile, multi-stage Dockerfile, and README. Use when bootstrapping, building, porting, upgrading, proving, benchmarking, or distributing CleverLang apps or libraries.
license: 0BSD
---

# CleverLang Development & Distribution Playbook

Bootstrap CleverLang on a clean machine, one-shot verified native CLI apps, run them inside Clever's kernel sandbox, and package them as clean, reproducible repositories.

**Baseline: CleverLang 0.4.2** (latest release on 2026-12-23). Everything below was run against it. Check for a newer release first: <https://github.com/cleverlang/cleverlang/releases/latest>.

---

## 1. Start Here: From Zero to a Running Binary

### Step 1. Install the latest release

Prebuilt for macOS arm64, Linux x86_64 and Linux arm64 (glibc 2.31+):

```sh
# LLVM 18+ is what the default backend builds with; clang is for the C route
brew install llvm lld                                                   # macOS (plus Xcode command line tools); lld is only for cross builds to Linux
sudo apt-get install -y ca-certificates curl clang llvm lld make        # Debian / Ubuntu

# The toolchain, from the latest GitHub release
curl -fsSL https://pkg.cleverlang.org/install.sh \
  | CLEVER_RELEASE_URL=https://github.com/cleverlang/cleverlang/releases/latest/download sh
# The package manager, clever-pkg
curl -fsSL https://pkg.cleverlang.org/install-pkg.sh | sh

. "$HOME/.clever/env"      # puts ~/.clever/bin on PATH for this shell
clever --version           # expect the version shown on the releases page
```

**Why the explicit URL:** without it the installer downloads from `pkg.cleverlang.org`, a mirror that can lag behind GitHub (it still served 0.4.0 when 0.4.2 was out).

### Step 2. Write, check, prove, run, build

```clever
// hello.clvr
fun clamp(x: U64, hi: U64): U64 = if (x > hi) hi else x

law clamp_bounded(x: U64, hi: U64): clamp(x, hi) <= hi proof by bv

fun main(io: Io): U8 {
  val (out, err, inp, fs, clock, rng, net, args) = io
  if (clamp(7u64, 5u64) == 5u64) { out.println("hello from CleverLang") }
  0u8
}
```

```sh
clever check hello.clvr                          # types, borrows, effects, secrecy
clever run hello.clvr main                       # interpreter, no compiler needed
clever prove hello.clvr -o hello.proofs.json     # prove the laws
clever c hello.clvr --exe --release -o hello     # native binary: cleverlibc, no C, no libc
./hello
```

### Step 3. Pin the version in the project

```sh
echo 0.4.2 > clever-toolchain     # `clever` uses this version anywhere below this directory
clever toolchain show             # which version is used here, and why
```

Commit `clever-toolchain`. Make build outputs depend on it (see §5), or `make` keeps binaries built by the old compiler.

### Updating an existing install

```sh
CLEVER_RELEASE_URL=https://github.com/cleverlang/cleverlang/releases/latest/download clever toolchain update
clever toolchain list             # * marks the default; old versions stay installed
```

- **Always pass the URL.** The launcher remembers the last one it was given. A bare `clever toolchain update` on an install that came from the mirror can switch the default *back* to an older version.
- One specific version: `CLEVER_RELEASE_URL=https://github.com/cleverlang/cleverlang/releases/download/v0.4.2 clever toolchain install 0.4.2`, then `clever toolchain default 0.4.2`.
- One command with another version: `clever +0.4.0 check app.clvr`.
- After updating a project: bump `clever-toolchain` and any CI/Docker pins, run `clever lock . --accept`, review the `clever.lock` diff, rebuild from clean, and rerun the tests.

### Building the compiler from source (rarely needed)

Only for an unreleased commit, compiler work, or a platform with no prebuilt release. It is written in core Lean 4 (no Mathlib):

```sh
git clone --depth 1 --branch v0.4.2 https://github.com/cleverlang/cleverlang && cd cleverlang
command -v elan >/dev/null 2>&1 || curl -sSf https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh \
  | sh -s -- -y --default-toolchain none        # Lean itself comes from the repo's `lean-toolchain`
export PATH="$HOME/.elan/bin:$PATH"
lake build clever                               # about 6 minutes on 10 cores
./.lake/build/bin/clever --version
```

Tag `v0.4.0` does **not** compile from source on Linux (`runtime/driver_stdin.c`: undeclared `EINTR`). In CI and Docker, download the prebuilt archive instead of compiling (§5).

### The Book & Reference Map (Read Only What You Need)

`std` and the prelude sources ship inside the toolchain, at `lib/std/src/` and `lib/prelude/` under the path `clever toolchain show` prints. For the docs, clone the tag you run:

```sh
git clone --depth 1 --branch "v$(clever --version | awk '{print $2}')" https://github.com/cleverlang/cleverlang
```

| Path | What to read it for |
|---|---|
| `docs/LLM.md` | **Read first.** One-page 0.4 guide for agents: build commands, borrowing, streaming I/O |
| `CHANGELOG.md` | What changed between versions. Read it when upgrading |
| `docs/book/01-quickstart.md` | Install, toolchains, cross builds, core CLI workflow |
| `docs/book/02-language-tour.md` | Syntax, checked vs wrapping math (`+` vs `+%`), `data`/`enum`/`when`, `Option`/`Result`, generics, traits, `Buf`/`Bytes`/`String`/`Map` |
| `docs/book/03-second-class-borrows.md` | Ownership, `&T`/`&mut T` borrows, `.share()` copy-on-write semantics |
| `docs/book/04-proving-and-trust.md` | `law`, `requires`/`ensures`, `invariant`, `proof by bv`, `proof by lean:`, `@noabort`, `clever laws --cex`, `clever trust`, `clever lock` |
| `docs/book/05-capabilities-concurrency-gpu.md` | `main(io: Io)`, capabilities, deterministic replay, `par for`, `suspend`/`scope`/`spawn`, channels, `clever sim`, Metal, CUDA |
| `docs/book/06-constant-time-crypto.md` | `Secret<T>`, `declassify`, `select`, parametric modules |
| `docs/book/07-coming-from-rust-kotlin-lean.md` | Translation tables from other languages |
| `docs/book/08-v01-reference.md` | Single-page cheatsheet for types, operators, attributes, tactics, and CLI commands |
| `docs/guides/DEBUGGING.md` | `-g`, line locations, profiling |
| `docs/NATIR.md` | The experimental NatIR backend and ARM64 JIT |
| `docs/spec/SPEC-v3.md` | Deep spec: capabilities and `--caps=host` (§4), sandbox policies, `clever.toml` and `clever.lock` (§8) |
| `Clever/Prelude/io.clvr` | Exact signatures of `Io`, `Out`, `In`, `Fs`, `Clock`, `Rng`, `Net`, `Args`, `Jit` |
| `lib/std/src/**` | Standard library (`strings`, `io`, `time`, `json`, `collections`, `math`, `async`, ...) |

---

## 2. Backends: cleverlibc (Default) vs the C Route

Since 0.4.2, `clever c app.clvr --exe` and `clever build` compile through LLVM directly and link **cleverlibc**, Clever's own runtime written in CleverLang. No C is generated and no libc is linked. Decide early which route your program needs, because it limits what the program can touch:

| | cleverlibc (default) | C route |
|---|---|---|
| Chosen by | nothing to do | `--via-c`, or automatically by `--link`, `--caps=host`, `@sandbox(..)`, `--keep-c`, `-g`, `--asan`, `--split-units`, or when LLVM is not installed |
| Needs | LLVM 18+: `opt`, `llc`, and on Linux `ld.lld` | `clang` |
| Linux binary | static PIE, runs on any distro and in `FROM scratch` (hello world: about 5 KB) | dynamically linked to glibc |
| macOS binary | links only `libSystem` | links `libSystem` |
| Host access | the `Io` capabilities only (plus `Jit`) | `Io` plus your own `cap class` externs and `--link` objects |
| Failed run-time check | same exit status, no `trap:` line | prints a `trap:` line |

```sh
clever c app.clvr --exe --release -o app                           # cleverlibc
clever c app.clvr --exe --llvm -o app                              # same, but an error instead of a fallback to C
clever c app.clvr --exe --platform linux-x86_64 -o app-linux-x64   # cross build (also linux-arm64; darwin-arm64 from a Mac)
clever c app.clvr --exe --via-c -o app                             # C route
```

**Rules that follow:**

1. **Stay on cleverlibc when `Io` is enough**: files, directories, metadata, links, stdin/stdout, terminal size, clock, randomness, TCP, arguments, environment, CPU count.
2. **`Io` cannot** read `sysctl`, IOKit or other frameworks, or disk usage (`statfs`), and it cannot start processes. A program that needs those on macOS or Linux must take the C route (§4). On Linux, look for the data under `/proc` and `/sys` first.
3. **A fallback is easy to miss.** Without LLVM the build succeeds through C and only prints `clever: note: app.clvr is built through C: ...`. Pass `--llvm` in CI and release builds that must be libc-free, and check with `file app` (`static-pie linked` on Linux).
4. **cleverlibc rejects foreign functions**: `--llvm` with `--caps=host` or `--link` is an error, not a warning.
5. **On 0.4.0 and 0.4.1 the C route was the default.** There, cleverlibc is opt-in: `--exe --llvm --cleverlibc --platform <host platform>`.

Other targets: `clever wasm` (`--wasm-features=modern` for SIMD through C), `clever js`, `clever wgsl`, `clever spirv`, `clever metal`, `clever cuda`, `clever lean`, and `clever c --natir`. `clever run --jit` needs a compiler built with the JIT; the release binaries do not have it.

---

## 3. Building Programs, Proving Laws & Sandboxing

### Core Commands

```sh
clever check app.clvr                                    # Type, borrow, effect & secrecy check
clever test app.clvr                                     # Run laws on generated inputs (tested, not proven)
clever prove mod.clvr -o mod.proofs.json                 # Prove this package's laws (--all-deps adds std and dependencies)
clever laws mod.clvr --cex                               # Find concrete counterexamples for broken laws
clever trust mod.clvr --use-proofs mod.proofs.json       # Inspect proven vs checked vs assumed vs trusted
clever fmt app.clvr                                      # Format in place (--check for CI)
clever c app.clvr --exe --release -o app                 # Native binary on cleverlibc (§2)
clever c app.clvr --exe --release --caps=host -o app     # C route: your own libc/POSIX bindings, no .c files (§4)
clever c app.clvr --exe --caps=host --link host.c -o app # C route: only if a C shim is truly unavoidable
clever c app.clvr --exe --print-sandbox                  # Inspect the statically derived kernel sandbox policy
clever c app.clvr --exe --sandbox -o app-sandbox         # Embed Landlock+seccomp (Linux) / Seatbelt (macOS)
clever build . --release                                 # Build a package (needs clever.toml and an accepted clever.lock)
clever lock . --accept                                   # Write the dependency trust-surface lockfile
clever lock .                                            # Verify clever.lock is up to date
```

`--exe` deletes any C it generates. `--keep-c` keeps it, and selects the C route.

`clever build` writes to `build/`. It builds `main.clvr`, or the targets listed in `clever.toml`:

```toml
[[bin]]
name = "myapp"
entry = "myapp.clvr"    # a file path
sandbox = true          # optional: same as --sandbox
```

### Discovering & Pinning Packages (`std` + `https://pkg.cleverlang.org/`)

**Before reimplementing standard formats/protocols or reaching for a C library (`-lz`, `-lssl`, `-lcurl`, etc.), check what already exists natively in CleverLang:**

1. **Bundled `std` library:** the toolchain ships `std` (`~/.clever/toolchains/<ver>-<platform>/lib/std/src/`: `algebra`, `async`, `base64`, `collections`, `hash`, `io`, `json`, `log`, `math`, `mem`, `path`, `strings`, `time`). `import std.*` just works: no `[deps]` entry and no clone of the `cleverlang` repo. A leftover `std = { path = ".." }` entry is ignored in favor of the bundled copy, so delete it.
2. **Official package registry (`https://pkg.cleverlang.org/`):** Use `clever-pkg` (also `clever pkg ...`; installed in §1) to discover verified, capability-audited packages:

```sh
clever-pkg search ""                 # List all published packages with caps & unsafe counts
clever-pkg search json --pure --safe # Filter to pure (`caps = []`) and `0 unsafe` packages
clever-pkg info gzip                 # Inspect versions, caps, unsafe/extern counts, laws, sha256
clever-pkg add gzip@0.2.0            # Pin url, sha256 hash & verified caps in clever.toml + fetch
clever-pkg fetch                     # Fetch all registry deps from clever.toml into ~/.clever/store
```

Notable pure & sandboxed packages already on `pkg.cleverlang.org` (check `clever-pkg search ""` for the latest catalog):
- **Pure (`caps = []`, `0 unsafe`, `0 extern`):** `gzip` (RFC 1951 inflate, RFC 1952 gzip, CRC-32, Adler-32 — eliminates `libz`!), `crypto` (constant-time hashes, AEADs, curves, signatures), `tar` (PAX/USTAR/GNU/V7 reader/writer), `json` (SIMD JSON parser/serializer/JSON Pointer), `tui` (immediate-mode terminal UI), `tls13` (TLS 1.3 + hybrid post-quantum key exchange), `pq` (ML-KEM / ML-DSA).
- **Programs:** `clever-pkg install <name>` builds a package's executables into `~/.clever/pkgs/bin`.
- **Capability-scoped (`0 unsafe`):** `https` (`[Net, Rng]`), `web` (`[Clock, Net, Rng]` HTTP/HTTPS client with keep-alive, redirects, gzip, chunked bodies).

**Important workflow tips:**
- Registry dependencies use `url`, `hash`, and `caps` in `clever.toml` and are fetched by **`clever-pkg fetch`** (not `clever fetch`) into `~/.clever/store`. Add a `fetch` target to your `Makefile` and run it in `Dockerfile` before `clever check` / `clever c`.
- **Extend rather than replace with C:** If a registry package covers half of what you need (for example, `gzip` provides fast RFC 1951 inflate + CRC-32 + Adler-32, and you also need DEFLATE compression and RFC 1950 zlib framing), create a local `caps = []` wrapper subpackage that imports `gzip` and implements the remaining pure algorithm in CleverLang — keeping the entire dependency tree zero-C and provable.

### Isolate Verified Pure Logic in a Zero-Capability Subpackage

Place your app's pure arithmetic, layout, bounds, or state-machine functions and their `law ... proof by bv` claims into a sibling subpackage (e.g. `layoutmath/layoutmath.clvr`):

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
  layoutmath = { path = "./layoutmath", caps = [] }
  ```
- `caps = []` enforces at compile time that `layoutmath` uses **zero capabilities, zero `extern`, and zero `unsafe`**.
- `clever prove layoutmath/layoutmath.clvr -o layoutmath/layoutmath.proofs.json` proves only your laws in seconds, and `clever lock . --accept` records every proven law and its code/spec hash inside `clever.lock`.
- Tip: `proof by bv` is fast even for 64-bit clamping, saturating arithmetic, monotonicity, and bounded `(p * w) / 100u64` when inputs are bounded (e.g. `w <= 64u64`).

### Kernel Sandboxing (`--sandbox` & `--print-sandbox`)

See `docs/spec/SPEC-v3.md` (§4.5) and `Clever/Backend/Sandbox.lean`.

- Clever computes the reachable capabilities statically from the `clever_fs_*`, `clever_net_*`, `clever_io_*` symbols reachable from `main` after dead-code elimination. `--print-sandbox` prints the resulting policy.
- `--sandbox` installs it before `main` and fails closed: the program exits `70` if the kernel cannot enforce it.
  - **Linux:** Landlock (if `Fs` is reachable: everything but `EXECUTE` beneath `$CLEVER_ROOT`, default `.`; without `Net`, TCP bind/connect denied on ABI ≥ 4) + `PR_SET_NO_NEW_PRIVS` + seccomp-bpf (no `execve`, `execveat`, `fork`, `vfork`, non-thread `clone`, executable mappings or `io_uring`; without `Net`, no sockets but `AF_UNIX`).
  - **macOS:** Seatbelt `(deny default)`, no dynamic code generation, plus the `Fs` subpath `$CLEVER_ROOT` and `Net` when reachable.
- **`CLEVER_ROOT=/` with `--sandbox` on Linux needs the C route.** A cleverlibc binary refuses the filesystem root as a grant and exits `70` (`clever: --sandbox setup failed`). For a sandboxed tool that reads `/etc`, `/proc` and `/sys`, build with `--via-c --sandbox`, or run it with a narrower root such as `CLEVER_ROOT=/proc`.
- `@sandbox(connect = [..], listen = [..], read = ["/etc", "/proc"])` on `main` narrows ports and adds read-only paths. It selects the C route. The `read` paths are for your own host code: `Fs` paths stay relative to `CLEVER_ROOT`.
- **Custom host code (`--caps=host`, `--link`) gets no extra kernel permission.** It runs inside the sandbox derived from the `Io` capabilities reachable from `main`. If it reads system files, read them through `Fs` instead, so that `Fs` is reachable, and document `CLEVER_ROOT=/`.
- If `/proc` reads come back empty because the user forgot `CLEVER_ROOT`, print a clear hint on `io.err` rather than silently showing empty metrics.

---

## 4. Field-Tested Patterns & Gotchas

These concrete patterns and compiler rules eliminate trial-and-error when one-shotting real CleverLang CLI apps:

### Syntax, Borrowing & Type Rules to Get Right on Try 1

1. **Laws are one expression after a colon:** `law name(x: U32): f(x) <= 10u32 proof by bv`. There is no `{ ... }` body.
2. **A capability cannot appear twice in one call:** `out.printU64(out.term())` fails, because `out` is borrowed `&mut` and changed by the argument. Bind the argument first: `val t = out.term()`.
3. **`Fs` paths are relative to `CLEVER_ROOT`** (default: the working directory). Absolute paths and `..` are rejected; `.` only names the root itself, in `stat` and `readDir`. Strip the leading `/` and run with `CLEVER_ROOT=/` to read system files.
4. **`Fs.open` returns `0` on failure**, while `read`, `write`, `size` and the rest return `fsFail` (`2^64 - 1`). Checking `open` against `fsFail` misses every error.
5. **`Fs.open` does not follow symbolic links, in any path component.** `etc/os-release` and `proc/self/stat` fail on Linux, and so does everything under `/etc` on macOS. Open the target (`usr/lib/os-release`, `private/etc/hosts`), or resolve it with `fs.readLink`: `fs.readLink(b"proc/self")` gives the process ID.
6. **Do not move heap fields out of borrowed records:** `val a = theme.logo1` fails if `theme: &Theme`. Pass `theme.logo1` directly to a `&String` parameter, or clone cheaply (a reference count bump) with `theme.logo1.share()`.
7. **Least authority on `Io`:** only `main(io: Io)` may accept `Io`; passing `io: &mut Io` to a helper is a compile error. Destructure it at once and hand each helper only what it needs (`fs: &mut Fs`, `args: &Args`, `clock: &mut Clock`):
   ```clever
   val (out, err, inp, fs, clock, rng, net, args) = io   // use _ for the ones you do not need
   ```
8. **Borrow custom capabilities in `--caps=host` mode:** passing or returning your own `cap class` by value is an error there, and plain `clever check` does not report it. Use `&MyCap` or `&mut MyCap`, including in `partial fun main(io: Io, sys: &mut SysProbe): U8`.
9. **Sign-changing conversions are explicit:** `x.toU32()` on an `I32` is an error. Use `truncU32()` or `checkedU32()`.
10. **Unbounded loops need `partial fun`**, or a `decreases (..)` measure.

**No longer true (fixed by 0.4, so drop the workarounds):** `return ""` parses; `line.slice(1u64, line.utf8.len)` borrows fine; `.utf8` works on a temporary string; `out.println` takes a `String` directly; fixed arrays can hold strings (`["30", "31"]`).

### Packing Data-Heavy Assets in Pure CleverLang (Zero C)

Do **not** drop down to C files just to embed large static datasets (templates, logos, presets, lookup tables, dictionaries). Top-level constants can hold numbers, `Bytes`, `String`, and fixed arrays of them. They live in the binary's read-only data and are never copied to the heap at startup.

For a handful of items, a plain constant array is enough:

```clever
const NAMES: Array<String, 3> = ["arch", "debian", "fedora"]
```

For hundreds of items or hundreds of kilobytes, use a **packed byte blob + offset table** in a `caps = []` subpackage:

```clever
const ITEM_OFF: Array<U32, 4> = [0u32, 512u32, 1840u32, 2001u32]   // N + 1 offsets
const ITEMS: Bytes = b"{...}{...}{...}"

fun item(i: U64): Bytes {
  val off = ITEM_OFF[i].toU64()
  ITEMS.sub(off, ITEM_OFF[i + 1u64].toU64() - off).toBuf()
}
```

**Practical rules of thumb for data-heavy `.clvr` files:**
1. **Pack large sets into 1–2 `Bytes` constants** rather than hundreds of separate definitions: compile times stay low and `clever.lock` stays compact (~6–10 `def` entries instead of 500+).
2. **Use flat `Array<U32, N>` / `Array<U16, N>` offset & metadata tables** for large sets instead of building a `StringList` at run time, which allocates on every start.
3. **Prefer `b"..."` string literals over byte-by-byte `const Array<U8, 500000> = [65u8, ...]`** — `b"..."` parses ~4× faster in the compiler and produces the exact same `.rodata` segment.
4. **For fast key/alias lookups**, emit sorted keys into the blob + a flat `const Array<U32, N>` of `(key_off, key_len, target_idx)` triples so lookups run in O(log N) over `.rodata` with zero heap allocations.
5. **Isolate asset tables in a `caps = []` subpackage** — statically guarantees zero `extern`/zero `unsafe`, works on WASM/JS/model backends without `--link`, and pins the data hashes inside `clever.lock`.

### Avoiding C Shims Completely (Zero-C Host Interop)

**Default to 0 lines of C.** Every line of hand-written C weakens memory safety, complicates cross-platform builds (macOS vs Linux `stat`/headers/SDKs), drags in external `-dev` libraries, and sits outside Clever's borrow checker. Before creating a `.c` file or passing `--link`, walk this decision ladder in order:

1. **Standard `Io` capabilities + bundled `std.*`** (`Out`, `In`, `Fs`, `Clock`, `Rng`, `Net`, `Args`).
2. **Registry packages on `pkg.cleverlang.org`** (`clever-pkg search ""` — e.g. `gzip`, `crypto`, `tar`, `json`, `tls13`, `https`, `web`, `tui`).
3. **Pure CleverLang (`caps = []`) subpackages** for algorithms, protocols, formats, and static data (DEFLATE encoder + zlib framing over `gzip`, POSIX BRE/ERE regex VM, `strftime` formatter, binary index readers, `.rodata` tables).
4. **Zero-C direct POSIX/libc `cap class` bindings (`--caps=host`, NO `--link`)** when you genuinely need OS calls beyond `Io` (`fork`/`execvp`/`waitpid`, `pipe`/`dup2`, Unix sockets, `chmod`/`symlink`/`utimensat`, `setenv`, `getpwuid`, `localtime_r`, `dlsym`/`dladdr`). This gives up cleverlibc for the C route.
5. **Thin `.c` shim (`--caps=host --link host.c`) ONLY as a last resort** for APIs that need macros or non-C runtimes (Objective-C/CoreFoundation/IOKit/Metal frameworks, third-party C SDKs).

Check the built-ins before step 4. `Io` already covers `fs.stat`, `fs.readDir`, `fs.readLink`, `out.isTty()`, `out.term()` (`rows << 32 | columns`, `0` when not a terminal), `args.env(b"HOME")` and `args.cpus()`, and `targetOs()` / `targetArch()` are compile-time functions. Exact signatures are in `Clever/Prelude/io.clvr`.

#### How Zero-C Direct POSIX/libc Bindings Work (`--caps=host`, No `--link`)

Any `extern fun` inside a `cap class` annotated with `@symbol("...")` emits an `extern` prototype and links against the platform C library with **zero `.c` files and zero `--link` flags**.

- **Build with `--release` (or `--dev`, or `--split-units`).** A plain `--exe` build compiles your code in the same C unit as the host runtime, which includes the system headers, so a binding such as `strndup` or `read` fails with `conflicting types for ...`. These three flags compile your code as separate units, where the prototypes do not clash.
- **Exact C ABI for your own `cap class` under `--caps=host`:**
  - The `&this`/`&mut this` receiver is erased.
  - Default C symbol name is `<CapName>_<methodName>`; use `@symbol("posix_name")` to bind directly to libc.
  - `&Bytes` and `&mut Bytes` expand to two C arguments: `(uint8_t *ptr, uint64_t len)`.
  - `&Array<U8, N>` passes only the pointer, which suits a fixed NUL-terminated path.
  - Complete example (`clever c host.clvr --exe --release --caps=host -o host`):
    ```clever
    // The pure model: what the interpreter and the prover use instead of libc
    data OsModel(val x: U64)
    fun OsModel.cStrndup(&mut this, src: &Bytes): U64 = 0u64
    fun OsModel.cBcopy(&mut this, src: U64, dst: &mut Bytes) { }
    fun OsModel.cFree(&mut this, ptr: U64) { }
    fun OsModel.cRead(&mut this, fd: I32, buf: &mut Bytes): I64 = 0i64
    fun OsModel.cOpen(&mut this, path: &Array<U8, 16>, flags: I32, mode: U32): I32 = 0i32

    cap class OsHost models OsModel {
      @symbol("strndup")
      extern fun cStrndup(&mut this, src: &Bytes): U64
      @symbol("bcopy")
      extern fun cBcopy(&mut this, src: U64, dst: &mut Bytes)
      @symbol("free")
      extern fun cFree(&mut this, ptr: U64)
      @symbol("read")
      extern fun cRead(&mut this, fd: I32, buf: &mut Bytes): I64
      @symbol("open")
      @variadic(2)
      extern fun cOpen(&mut this, path: &Array<U8, 16>, flags: I32, mode: U32): I32
    }
    partial fun main(io: Io, os: &mut OsHost): U8 {
      val (out, _, _, _, _, _, _, _) = io
      val p = os.cStrndup(b"copied")
      var b = Bytes.zeros(6)
      os.cBcopy(p, b)
      os.cFree(p)
      out.println(b)
      0u8
    }
    ```
    `strndup(const char *s, size_t n)` matches `(src: &Bytes): U64`, producing a NUL-terminated C string from a `Bytes` slice. `bcopy(const void *src, void *dst, size_t n)` matches `(src: U64, dst: &mut Bytes)`, copying out of raw libc pointers (such as the strings `getpwuid` returns) into safe buffers.

#### Critical Rules & Gotchas for Zero-C Libc Bindings

1. **Mark variadic C functions with `@variadic(n)`**, where `n` is the number of fixed arguments: `@variadic(2)` for `open(path, flags, mode)` and `fcntl(fd, cmd, arg)`. Without it, Apple Silicon passes the extra arguments in the wrong place and the call silently misbehaves. Variadic arguments must be integers up to 64 bits, `Bool`, `RawPtr`, or borrowed arrays/records.
2. **Avoid reserved C symbol names:** CleverLang's C backend rejects `@symbol(...)` names `memcpy`, `memmove`, `memset`, `memcmp`, `abort`, `main`, and symbols starting with `__` or `_X`. Use `strndup` + `bcopy` + `strlen` + `free` instead.
3. **Handle macOS vs Linux ABI differences in CleverLang (no `#ifdef` C shim):**
   - Branch on `targetOs()` (`"darwin"`, `"linux"`) and `targetArch()` (`"aarch64"`, `"x86_64"`). They are resolved at compile time, so there is no need to call `uname`.
   - Read exact verified byte offsets from raw `Bytes` buffers (`stat`, `dirent`, `tm`, `passwd`, `sockaddr_un`, `addrinfo`) and select platform constants (`O_CLOEXEC`, `O_DIRECTORY`, `AT_FDCWD`, `SOL_SOCKET`, `SO_REUSEADDR`, `SIGCHLD`, `_SC_NPROCESSORS_ONLN`). Always verify struct offsets against the target OS/arch (e.g. via a quick Docker container for Linux `x86_64` and `aarch64`).
   - Never hard-link Darwin-only or Linux-only symbols: resolve OS-specific symbols like `NXArgv` or `main` (for `dladdr` self-exe lookup on macOS) via `dlsym(RTLD_DEFAULT, ...)` at runtime so the exact same `.clvr` code compiles and links cleanly on both macOS and Linux.
4. **Eliminate C global state:** Pack small OS handles into CleverLang values (e.g., `(pid << 32) | (out_fd << 16) | in_fd` in a `U64`), return saved FDs from redirection helpers, and store compiled state/buffers in CleverLang `data` records.
5. **Always define a pure model (`cap class OsHost models OsModel`)** with matching method signatures so `clever check`, `clever prove`, and deterministic runs against the model (`clever run app.clvr main`) keep working with zero host side effects.
6. **If a thin `.c` shim (`--link host.c`) is genuinely required** (e.g. Objective-C/CoreFoundation/IOKit): keep all parsing, formatting, sorting, and logic in CleverLang `caps = []` subpackages; return only tiny raw scalars or flat buffers from C.

---

## 5. Packaging & Distribution Playbook

When turning a CleverLang app into a clean, distributable git repository:

### Repository Layout

```text
<app>/
├── clever.toml                 # Named `[package]`, `[deps]` with `caps = []` on pure subpackages
├── clever.lock                 # Generated via `clever lock . --accept` (commit this!)
├── clever-toolchain            # Exact compiler version, e.g. `0.4.2` (commit this!)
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
└── .gitignore                  # Ignore compiled binaries, `build/`, `out/`, `dist/`
```

### Checklist

1. **Package naming & lockfile:**
   - Give the root `clever.toml` `[package]\nname = "<app>"` and match `package <app>` at the top of `<app>.clvr`.
   - Pin zero-capability subpackages with `caps = []`.
   - Run `clever prove <corepkg>/<corepkg>.clvr -o <corepkg>/<corepkg>.proofs.json` and `clever lock . --accept`, then verify `clever lock .` reports `up to date`. Commit both `*.proofs.json` and `clever.lock`.
   - Regenerate `clever.lock` whenever the toolchain version changes. Its `toolchain` line also names the platform, so a lock written on macOS makes `clever lock .` fail on Linux. In cross-platform CI, compare the lock without that line.
2. **`.gitignore`:**
   - Ignore compiled binaries (`/<app>`, `/<app>-sandbox`), generated C if you use `--keep-c` (`/<app>.c`, `/<app>-sandbox.c`), `*.o`, `*.wasm`, `*.mjs`, `*.trust.json`, `/build/`, `/out/`, `/dist/`, `__pycache__/`. Never ignore hand-written C host shims (e.g. `sys_host.c`).
3. **`Makefile`:**
   - Auto-discover `CLEVER ?= $(shell command -v clever 2>/dev/null || echo ../cleverlang/.lake/build/bin/clever)` and `CLEVER_PKG ?= $(shell command -v clever-pkg 2>/dev/null || echo $$HOME/.clever/bin/clever-pkg)`.
   - Provide `fetch` (running `$(CLEVER_PKG) fetch` for any package with registry deps), `all` (`build` + `sandbox`), `check` (`clever check` + `clever lock .`), `prove`, `lock`, `print-sandbox`, `test`, `bench`, `install` (`PREFIX`/`DESTDIR`), `uninstall`, `docker-build`, and `clean`.
   - Make the binaries depend on `clever-toolchain` as well as the sources. Otherwise `make` after a version bump does nothing, and you test the old compiler's output.
   - If you offer `KEEP_C=1`, pass `--keep-c` to `clever c`; otherwise the generated C is deleted.
4. **Multi-stage `Dockerfile` (zero host toolchain required):**
   - **`builder` stage (`ubuntu:24.04`):** install the pinned prebuilt toolchain. Never build the compiler from source here, and never install an unpinned "latest":
     ```dockerfile
     FROM ubuntu:24.04 AS builder
     RUN apt-get update && apt-get install -y --no-install-recommends \
           ca-certificates curl git make zstd clang lld llvm && rm -rf /var/lib/apt/lists/*
     ENV CLEVER_VERSION=0.4.2 CLEVER_MODIFY_PATH=no CLEVER_INSTALL_LEAN=no
     RUN curl -fsSL https://pkg.cleverlang.org/install.sh \
           | CLEVER_RELEASE_URL=https://github.com/cleverlang/cleverlang/releases/download/v$CLEVER_VERSION sh
     ENV PATH="/root/.clever/bin:$PATH"
     ```
     Add `install-pkg.sh` (§1) if you use registry deps, then run `make fetch`, `clever check`, `clever prove` and `make all`. `proof by bv` needs no Lean; keep Lean only for `proof by lean:`. To pin by SHA-256 as well, copy `scripts/setup-cleverlang.sh` from [cleverfetch](https://trylle.com/xlab/cleverfetch).
   - **`export` stage (`FROM scratch AS export`):** `COPY --from=builder` the built Linux binaries (`DOCKER_BUILDKIT=1 docker build --target export --output ./dist .`).
   - **cleverlibc binaries are static**, so they run on any Linux of the same architecture regardless of its glibc version.
   - **macOS binaries:** container output is Linux ELF (`exec format error` on macOS). Build natively on a Mac. For a C-route app you can instead keep the portable C (`--keep-c`), export it via `FROM scratch AS export-c`, and link it on the Mac with `$(CC) -O2 ./dist/<app>.c -lpthread -o ./dist/<app>`.
   - Add a `.dockerignore` (`.git`, `bin/`, `dist/`) so host binaries and exports don't bloat or bust Docker's build cache.
   - **`runtime` stage (`ubuntu:24.04`):** Copy binaries into `/usr/local/bin/`, install any tiny runtime data (like `pci.ids`), set `ENV CLEVER_ROOT=/` if the program reads system files (with `--sandbox` that needs a C-route build, §3), and configure `ENTRYPOINT`. A cleverlibc binary with no data files can use `FROM scratch` instead.
5. **E2E Verification before shipping:**
   - Assert static JSON & rendered table parity between the raw and sandboxed binaries, run with the same `CLEVER_ROOT`.
   - Assert sandbox enforcement: run `<app>-sandbox` with `CLEVER_ROOT` pointing to an empty directory and confirm Landlock actually blocks restricted paths and emits the `stderr` hint.
   - Run `make clean && make check && make test && git status` to ensure zero untracked artifacts remain.
6. **`README.md`:**
   - Include sample output, CLI flags table, from-source `make` instructions, Docker `export` + container run instructions, a dedicated **Sandboxed Mode** section showing `make print-sandbox` output and explaining `CLEVER_ROOT=/`, and benchmark results.
