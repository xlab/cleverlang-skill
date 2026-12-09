# cleverlang-skill

An Agent Skill for developing, formally verifying, sandboxing, benchmarking, and distributing native CLI applications and libraries in [CleverLang](https://github.com/cleverlang/cleverlang).

## Install

Install with the [`skills`](https://skills.sh) CLI:

```sh
npx skills add xlab/cleverlang-skill
```

Or target a specific agent directly:

```sh
npx skills add xlab/cleverlang-skill -a claude-code
npx skills add xlab/cleverlang-skill -a cursor
npx skills add xlab/cleverlang-skill -a codex
```

## What's Inside

- [`skills/cleverlang/SKILL.md`](skills/cleverlang/SKILL.md):
  1. **Install, Update & Book Map** — quick toolchain install via `pkg.cleverlang.org/install.sh`, updating with `clever toolchain update`, optional Lean 4 source build, and cloning `cleverlang` for `docs/book/` and `lib/std/` references.
  2. **Building, Package Discovery, Laws & Sandboxing** — core CLI workflow, discovering and pinning verified packages from `pkg.cleverlang.org` via `clever-pkg`, isolating verified pure subpackages with `caps = []` + `clever lock`, and kernel-enforced `--sandbox` / `--print-sandbox` policies (Landlock + seccomp / Seatbelt + `CLEVER_ROOT`).
  3. **Field-Tested Patterns & Avoiding C Shims** — borrow-checker and syntax rules, packing data-heavy assets in pure `.rodata`, and a zero-C decision ladder covering pure subpackages and direct non-variadic POSIX/libc `cap class` bindings (`--caps=host`, zero `--link`, runtime `uname()` ABI dispatch).
  4. **Distribution Playbook** — named `clever.toml` + `clever.lock`, `.gitignore`, `Makefile`, multi-stage `Dockerfile` (with `FROM scratch AS export` for zero-host-toolchain binary builds), E2E parity/sandbox verification, and `README.md`.

## License

[BSD Zero Clause License (0BSD)](LICENSE)
