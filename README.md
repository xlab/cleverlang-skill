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

Written for **CleverLang 0.4.2** and later. The skill always points agents at the [latest release](https://github.com/cleverlang/cleverlang/releases/latest).

- [`skills/cleverlang/SKILL.md`](skills/cleverlang/SKILL.md):
  1. **Start Here** — from a clean machine to a running binary: installing the latest release and `clever-pkg`, a first verified program, pinning with `clever-toolchain`, updating safely, the optional Lean 4 source build, and a map of the docs.
  2. **Backends** — cleverlibc (the default: direct LLVM, no C, no libc) vs the C route, what each can reach, how to tell which one you got, and cross builds.
  3. **Building, Packages, Laws & Sandboxing** — the core CLI workflow, finding and pinning packages from `pkg.cleverlang.org` with `clever-pkg`, isolating verified pure subpackages with `caps = []` + `clever lock`, and kernel-enforced `--sandbox` policies (Landlock + seccomp / Seatbelt).
  4. **Field-Tested Patterns & Avoiding C Shims** — syntax, borrowing and `Fs` rules, packing data-heavy assets, and a zero-C decision ladder ending in direct POSIX/libc `cap class` bindings (`--caps=host`, `@variadic`).
  5. **Distribution Playbook** — `clever.toml` + `clever.lock` + `clever-toolchain`, `Makefile`, a multi-stage `Dockerfile` on the pinned prebuilt toolchain, E2E parity and sandbox checks, and `README.md`.

## Updating the Skill

```sh
npx skills update
```

## License

[BSD Zero Clause License (0BSD)](LICENSE)
