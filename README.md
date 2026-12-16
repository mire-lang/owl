# Owl v1.6.15

Package and project manager for the [Mire](https://github.com/mire-lang) (Avenys) language.
Written in Mire, compiled by Avenys.

Owl provides project scaffolding, compilation orchestration, static analysis,
test execution, package management, and build profiling.

**Always use `owl` CLI. Never use `mire` CLI directly except for compiler development.**

## Quick Start

```bash
owl new myproject
cd myproject
owl run
```

## Installation and CI

The reproducible source installer builds Avenys first and then compiles Owl
with that exact compiler. At runtime Owl invokes the compiler with argv-safe
process execution; it does not use a shell to build projects.

```bash
./scripts/install.sh --check
./scripts/install.sh --yes --prefix "$HOME/.local"
```

The installer supports apt, dnf, pacman, apk and zypper. It provisions Rust /
Cargo, Clang, LLVM 22/LLD, pkg-config, libarchive, OpenSSL, libsodium, zlib and zstd. On an
older distribution whose glibc cannot run a prebuilt binary, use this source
installer rather than replacing system libraries.

Owl packages are created and extracted through `libarchive` linked with zstd;
the runtime does not require the `tar` or `zstd` executables. The corresponding
development package (`libarchive-dev`, `libarchive-devel`, or the distribution
equivalent) is checked by the installer.

Avenys 4.0.0 currently requires LLVM 22. The installer rejects older
`llvm-config` versions so a CI image fails with an actionable toolchain error
instead of a later `llvm-sys` linker failure.

## Uninstallation

To completely remove Owl, the Mire compiler, libraries, and configuration:

Interactive uninstall (prompts for confirmation):

```bash
curl -fsSL https://raw.githubusercontent.com/mire-lang/Avenys-rust/main/install/uninstall.sh | sh
```

Force uninstall everything without prompts:

```bash
curl -fsSL https://raw.githubusercontent.com/mire-lang/Avenys-rust/main/install/uninstall.sh | sh -s -- --force
```

Dry run to see what would be removed:

```bash
curl -fsSL https://raw.githubusercontent.com/mire-lang/Avenys-rust/main/install/uninstall.sh | sh -s -- --dry-run
```

## Commands

### Build

| Short | Command | Description |
|-------|---------|-------------|
| `-B` | `build [file] [-d|--debug|-r|--release] [-O <n>]` | Compile project to binary |
| `-R` | `run [file] [-d|--debug|-r|--release] [-O <n>] [-- <args>]` | Compile and execute |
| `-T` | `test [file] [--release|-r] [--debug|-d] [--opt-level|-O <n>] [--jobs|-j <n>] [--no-run] [--verbose|-v] [--log] [--no-warn] [--no-categorize] [--cache|--cache-dir|--lib-dir|-L <path>] [--config <file>] [--target <triple>] [--runtime <tier>]` | Run test suite |
| `-K` | `check` | Validate dependencies (path, version, integrity) |
| `-D` | `debug [file] [--tokens|-t] [--ast|-p] [--ir] [--run|-r]` | Compiler introspection |
| `-Q` | `info [--json]` | Project and environment information |

### Project

| Short | Command | Description |
|-------|---------|-------------|
| `-N` | `new <Name>` | Scaffold a new project |
| | `clean [--bin] [--cache] [--all\|-A] [--global] [--dry-run] [--yes\|-y]` | Remove build artifacts and cache (dry-run by default) |
| | `checkup [--fix <field>...]` | Project diagnostics and repair |
| | `profile [--json]` | Build metrics |

### Packages

| Short | Command | Description |
|-------|---------|-------------|
| `-L` | `load <name> [ver]` | Add dependency to owl.toml |
| `-L` | `reg add <url>` | Add a package registry |
| `-G` | `reg list` | List registries |
| `-G` | `reg sync` | Sync registries |
| `-G` | `reg remove <name>` | Remove registry |
| `-S` | `install <name> [ver]` | Download and install package |
| `-S` | `install --lock` | Install all packages from owl.lock |
| `-S` | `install -l` | List packages from all registries |
| | `install --prune` | Install and prune unused dependencies |
| | `deps --prune` | Remove unused dependencies from owl.toml |
| `-e` | `export [--check\|--dry-run]` | Package and sign |
| | `gc [--dry-run] [--yes\|-y] [--stale]` | Audit the package store for broken and orphaned packages |
| | `upgrade [--yes]` | Self-update owl from source |

### `owl clean`

Removes build artifacts and caches. **Every run is a dry-run**: the command
reports what it would remove and changes nothing. Pass `--yes` (or `-y`) to
actually delete.

| Flag | Removes |
|------|---------|
| `--bin` | `bin/` — the build output directory |
| `--cache` | `bin/.cache/` and `bin/.owl/` — the project caches |
| `--all`, `-A` | both `--bin` and `--cache` (the default when no flag is given) |
| `--global` | `~/.owl/cache` and `~/.owl/tmp` — the global store caches. It never touches `~/.owl/libs` |
| `--dry-run` | forces the dry-run (already the default) |
| `--yes`, `-y` | actually removes what is reported |

```bash
owl clean                 # report what would go
owl clean --cache         # report the caches only
owl clean --cache --yes   # delete the caches
owl clean --global        # report the global store caches
```

### `owl gc`

Audits the package store (`~/.owl/libs`) and reports broken packages and
orphaned dependencies. Like `owl clean`, it is a dry-run unless `--yes` is
given.

| Category | Meaning |
|----------|---------|
| `[broken]` | The install has no `owl.toml`, no `[project] entry`, or its entry file is missing. Unusable. |
| `[dangling]` | The active `<pkg>` symlink points at something that no longer exists. |
| `[orphan]` | A valid `<pkg>@<ver>` install that no active symlink points at. |
| `[stale]` | A valid install superseded by a newer active version. Kept by default; add `--stale` to remove it too. |
| `[dep-orphan]` | An install declares a dependency path that is no longer in the store. |

```bash
owl gc                # report
owl gc --yes          # remove what was reported
owl gc --stale --yes  # also remove superseded versions
```

### Global

| Flag | Description |
|------|-------------|
| `-V`, `-v`, `--version` | Show version |
| `-h`, `--help` | Show help |

## Testing

```bash
owl test              # the whole suite
owl test -j 8         # parallel
owl test --release    # opt-level 3, binaries land in <output>/release/
owl test --no-run     # compile only
```

Flags are forwarded to `mire test`; see `--help` for the full list.

**Testing ignores the artifact.** `owl test` always builds an executable, whatever
`[build] artifact` says, because a test needs an entry point to run from and a
package's published form is no business of its test suite. This is enforced on
both sides: owl does not forward a library artifact, and the compiler normalizes
one away if it is configured that way anyway. A manifest declaring
`runtime = "none"` is likewise lifted to `minimal` for the test build, since a
test needs the runtime to run on. An explicit `--runtime` is left alone.

Before this, every library package in the tree — `kioto`, `mire`, `sdl`, `sqlite`
and `blu` — got a shared object instead of a test executable, and each test file
was reported `ok` having run no assertion. See
[docs/changelog.md](docs/changelog.md) under 1.2.4.

> One caveat that is *not* fixed: a file with several `@[test]` functions reports
> all of them as failed when any one fails. The count is deliberately
> conservative, so a red suite is never understated — but `Failed: 11` does not
> mean eleven broken tests.

## Build Profiles and Optimization

`owl build`, `owl run` and `owl test` all accept `--release`/`-r`, `--debug`/`-d`,
and `-O <n>`/`--opt-level <n>`. `--release` implies `opt-level = 3`, `--debug`
implies `opt-level = 0`. The values default to those in `[build]` of `owl.toml`.

```bash
owl build --release    # profile=release, opt-level=3
owl run -d             # profile=debug, opt-level=0
owl test -r -O2        # release profile, opt-level 2
owl build -O s         # optimize for size
```

## `owl load` — Add a dependency

`owl load <name> [version]` adds a package to `[dependencies]` in `owl.toml`.
Without a version it uses `~/.owl/libs/<name>`; use `--path` for a local path.
With a version it declares a versioned registry dependency. Run `owl install`
afterward to resolve and install.

```bash
owl load kioto           # path dep: ~/.owl/libs/kioto
owl load blu --path ../blu  # local sibling library, from token/
owl load json 1.2.0      # versioned dep
owl install              # resolve and install
```

`owl build`, `owl run`, and `owl test` can omit the source path. Owl uses the
manifest's `[project].input` (legacy alias) or `[project].entry` when set;
otherwise it searches `src/main.mire`, `src/main.mr`, `main.mire`, then
`main.mr`. The generated manifest leaves the entry unset so this default works
out of the box. `owl test` still discovers test files under `[paths].tests`.

## Version History

### v1.6.15 - 2026-12-07
**`owl clean` and `owl gc` are two different commands now**
- **`owl clean` removes build artifacts and caches.** `--bin` removes `bin/`, `--cache` removes `bin/.cache/` and `bin/.owl/`, `--all`/`-A` covers both, and `--global` removes `~/.owl/cache` and `~/.owl/tmp`. The store itself (`~/.owl/libs`) is never touched by `--global`.
- **Every `owl clean` run is a dry-run.** It reports what it would remove and changes nothing. `--yes`/`-y` performs the deletion, and `--dry-run` forces the report.
- **`owl clean --cache` no longer fails with a CLI error.** The flag allowlist and the implementation disagreed: `clean` accepted `--bin`/`--cache`/`--all`/`--global` while the command it dispatched ignored them and rejected `--yes` with `E0012`. The command now implements the flags it accepts.
- **`owl gc` audits the package store.** It reports broken installs (no manifest, no entry, or a missing entry file), dangling symlinks, orphaned installs, superseded versions and dependency references that no longer resolve. `--yes`/`-y` deletes, and `--stale` also removes superseded versions.
- **`owl gc` reads the real store layout.** It previously assumed a nested `<pkg>/<ver>/meta.toml` tree that the store never uses, so it classified every versioned install as a working copy and never found a single orphan.
- **`owl clean-cache` is kept as an alias** for the old `--keep` behaviour (`clean --cache --dry-run`).
- **The help text no longer lies.** It advertised a `-C` alias that the parser never implemented and flags that the command ignored.
- **The built-in registry names the migrated releases.** Every entry names the branch and the commit that carries it: `mire@2.1.5-beta`, `kioto@3.1.1`, `sdl@1.3.2`, `sqlite@0.1.1`, `wasm@0.3.2` and `ilogical@0.1.1`. The branches named before the migration carry the code from before it, and that code does not build against the migrated compiler.
- **The pins follow the commits that carry the fix.** The packages that reach the runtime bindings by their short name were pinned to the commit before the fix, so an install got the tree that failed when a program loaded the umbrella of the platform layer. The pins name the commits that carry the fix now.
- **The manifest names the versions it builds against.** The dependencies carry `kioto@3.1.1` and `mire@2.1.5-beta`, so the lockfile says which version of the ecosystem the package was resolved against.

### v1.6.14 - 2026-12-04
**Local dependencies, command help and the migrated registry**
- **`owl load <name> --path <path>`** writes a local dependency into the manifest. A path and a version are refused together, and a name already in the manifest is refused.
- **Entry point discovery.** `build`, `run`, and `test` use an explicit `[project].input`/`entry` when configured, otherwise discover a conventional `main.mire` or `main.mr`.
- **Command help is actionable.** `owl <command> --help` shows that command's usage, including entry discovery and local dependency paths.
- **Protocol encoders avoid repeated payload copies.** Repeated protobuf fields are joined from encoded chunks; wire bytes and the protocol schema remain unchanged.
- **The allowlist names the symbols this package reaches**, including its own `util` module and the libsodium calls behind the key categories.
- **The built-in registry names the branches that carry the migrated code**, and the SQLite pin names the commit whose native settings link.
- **A new project can take a dependency.** The manifest `owl new` writes carries an empty `[dependencies]` section, so `owl load` has somewhere to write the dependency it adds.
- **A comment inside a TOML array no longer swallows the names that follow it.**

### v1.6.13 - 2026-11-25
**Layout, compiler flags and dependency checks**
- **The source tree is `src/`.** `owl.toml` declares `sources = "src"`, `entry = "src/main.mire"`, and internal `load!` paths use `/src/...`.
- **New compiler flags pass through.** `--link`, `-H/--hash`, `--link-dir`, `--bundle`, `--error-format`, `--message-format` and `--color` are accepted by `build`, `run` and `check`.
- **Symlinked library stores work.** Dependency validation uses `fs::unrestricted`, so packages under `~/.owl/libs` resolve when that path is a symlink.
- **Multi-dependency validation is stable.** Nested protocol fields are read through raw helpers instead of corrupt struct strings, and validators run sequentially.

### v1.6.12 - 2026-11-12
**Changed**
- **The source tree is `src/`.** Owl now uses the same layout it scaffolds and documents: `owl.toml [paths].sources = "src"`, `entry = "src/main.mire"`, and every internal `load!` path is `/src/...`. Builds that pinned the old `code/` path must update their generated config.
- **Kioto 3.1.0 or newer is required.** Owl authorises `~/.owl` through `fs::unrestricted`, which the 2.5.0 `core/` tree does not provide.

**Fixed**
- Release validation uses immutable Kioto and Mire revisions compatible with Owl's suite.
- Manual workflow runs validate the manifest version without publishing a GitHub release.

### v1.6.2 - 2026-11-10
**Added**
- **`--lib-dir <path>`** on `owl build`, `owl run` and `owl test`, repeatable, for extra package directories.
- **`owl test`** builds and runs the project's test sources and reports failures with file and line.
- **Lockfile V3** records each dependency as `name@version:src|binary|auto`.
- **`sandbox`, `os`, `deps_db` and `pkgbuild` modules**, and temporary directories moved from `/tmp` to `~/.owl/tmp/`.

**Project Template & Config Changes**
- **Project directory renamed**: `code/` → `src/` (matches standard conventions)
- **Output directory hardcoded**: Binary output always goes to `bin/` (removed `[paths].output` from `owl.toml`)
- **New entry point config**: Added support for `[project].input` as alternative to `[project].entry` (input takes precedence)
- **CLI file override preserved**: `owl run src/main.mire` still works and overrides config

**Fixed**
- **Version reporting** — `owl -v` now reports the build version (`1.6.12`); another project's `owl.toml` is trusted only when `[project] name == "owl"`.
- **Fallback constant** — the hardcoded fallback was still `1.2.4`; it now matches the release.

### v1.3.0 - 2026-10-21
**Added**
- **`owl load <name> [version]`** — adds a dependency to `[dependencies]` in `owl.toml`. Without a version it uses a local path `~/.owl/libs/<name>`; with a version it declares a versioned registry dependency. Follow with `owl install` to resolve.

**Fixed**
- **CLI flag validation rejected valid flags** — `args::allowed::flags()` for `build`, `run`, and `test` did not declare flags that `build::compile()` and `build::test::config()` already handle. Every flag the compiler understands is now declared.
- **Version inconsistency** — README said `v1.3.0`, `owl.toml` said `1.4.0`, and the fallback constant said `1.2.4`. All now report `v1.3.0`, read from `[project] version` in `owl.toml`.
- **`owl info` hardcoded `mire`** — `info::run()` invoked `mire --version` directly instead of `util::compiler::cmd()`, ignoring `[build] compiler` and `MIRE_COMPILER`. Now resolves through `compiler::cmd()`.
- **`owl new` template mismatch** — scaffolded `src/main.mr` with `pub fn main: () :i64`, but the codebase uses `code/main.mire` with `pub fn main: ()`. Template now matches codebase conventions.

**Documentation**
- `docs/Cli/overview.md` rewritten for v1.3.0 with complete flag listings.
- `README.md` command table updated: `build`, `run`, `test` now list all flags the compiler accepts; added `owl load` and Build Profiles sections.

## `owl new` template

`owl new <name>` scaffolds:

```
<name>/
  owl.toml
  bin/
  src/
    main.mire
```

The manifest uses `sources = "src"`; `entry` is optional and defaults to
`src/main.mire`, `src/main.mr`, `main.mire`, then `main.mr`. The entry function
is `pub fn main: ()` (no return type). Build with `owl build`, run with `owl run`.

The entry point can be configured via `[project].entry` or `[project].input` in `owl.toml`:
```toml
[project]
entry = "src/main.mire"
input = "src/alt.mire"  # takes precedence over entry when set
```


```bash
# Full diagnostic (all checks)
owl checkup

# Specific checks
owl checkup --cache       # validate build cache integrity
owl checkup --deps        # validate dependencies can be loaded
owl checkup --loads       # validate load statements resolve

# Repair (skips diagnostics when --fix with fields specified)
owl checkup --fix loads        # scan sources, inject missing deps from load statements
owl checkup --fix deps         # resolve dep paths from ~/.owl/libs
owl checkup --fix cache        # clean build cache
owl checkup --fix name entry   # regenerate owl.toml fields

# Example: fix missing dependencies from load statements
owl checkup --fix loads
```

### checkup Behavior

- **Without `--fix`**: runs all selected diagnostics, reports all issues
- **With `--fix <fields>`**: **skips diagnostics**, runs only the requested fix
  - `--fix loads` → scans source files for `load` statements, injects missing deps
  - `--fix deps` → resolves dep paths from `~/.owl/libs/`
  - `--fix cache` → clears `bin/.cache`
  - `--fix <field>` → regenerates `owl.toml` fields

---

## Module Loading — Important Rules

### External packages (from `[dependencies]`)

```mire
# In src/main.mire
load kioto              # makes kioto namespace available
load blu::parse         # specific submodule from blu
load sdl::sdl3          # submodule from sdl

# External package calls are direct; local module calls use `use!`.
pub fn main: () {
    set text = kioto::strings::concat("a" "b")
    set style = blu::parse::load_file("style.css")
    set window = sdl::sdl3::create_window("title" 800 600)
}
```

### Redundant Load Anti-pattern

```mire
# WRONG — redundant
load blu
load blu::parse
load blu::widget

# CORRECT — load blu once, it exposes everything
load blu

pub fn main: () {
    use! blu::parse::load_file("style.css")
    use! blu::widget::arena::create()
}
```

**Why:** `load blu` imports the entire `blu` package namespace. Submodules like `blu::parse`, `blu::widget` are accessible as `blu::parse::...` and `blu::widget::...`. Loading them again is redundant.

### Local modules (within project)

```mire
# In src/main.mire
load! /src/lib/utils   # local module from src/lib/utils/mod.mire

# Usage requires use!
pub fn main: () {
    use! utils::helper()
}
```

### Key Loading Rules

| Rule | Description |
|------|-------------|
| `load X` | External package from `[dependencies]`. **Must be in owl.toml**. |
| `load! X` | Local module (`src/...`). Path relative to `sources` dir. |
| `use! mod::fn()` | **Mandatory** for ALL cross-module calls. |
| `load X::Y` | Submodule of external package. |
| `load! X::Y` | NOT valid — local modules loaded as single unit. |

---

## Build profiles

```bash
owl build --release -O3   # Release mode, max optimization
owl run -r -Os            # Release, size optimization
owl check                 # Validate dependencies
```

## Project structure

```
myproject/
  owl.toml          # Project manifest
  src/main.mire     # Entry point
  tests/            # Test files
  bin/
    debug/          # Debug binaries
    release/        # Release binaries
    .cache/         # Build cache
```

## owl.toml

```toml
[project]
name = "myproject"
version = "0.1.0"
description = ""
entry = "src/main.mire"

[build]
compiler = "mire"
profile = "debug"
opt-level = 0
artifact = "bin"
runtime = "minimal"
target = "x86_64-unknown-linux-gnu"
panic = "abort"
incremental = true
debug-info = true

[paths]
source = "code"
test = "tests"
bin = "bin/debug"
cache = "bin/.cache"
generated = "bin/generated"

[dependencies]
kioto = { path = "~/.owl/libs/kioto", version = "2.4.9" }

[cfg]
publisher = "publish.toml"
registry = "mor"
libs = "~/.owl/libs"
cache = "~/.owl/cache"
```

**Critical:** All external packages MUST be in `[dependencies]` for `load` to work.

## Lockfile

Owl generates `owl.lock` automatically when you build or install. The lockfile
pins exact versions and paths for reproducible installs.

```bash
owl install           # Resolve owl.toml and update/install owl.lock
owl install --lock   # Install all packages from owl.lock
```

Every dependency declared in `[dependencies]` gets a `[[package]]` entry,
**including local `path` dependencies** (they are recorded with
`registry = "local"` and their declared path). A dependency that is missing
from the lockfile makes it out of sync with `owl.toml`, which re-triggers
resolution — so if a project re-resolves on every command, a dep is most
likely not being written to the lock.

```toml
[[package]]
name     = "kioto"
version  = "2.4.9"
path     = "~/.owl/libs/kioto"
registry = "local"
```

Entries are written column-aligned to width 8 (`name␣␣␣␣␣=`, `version␣␣=`,
`path␣␣␣␣␣=`, `registry␣=`); the lockfile reader matches on that exact
alignment, so hand-edited entries must keep it.

Only `[c] sources` may list C files (`.c`). A `.mire` module listed there is
passed to the C compiler and fails the build.

## Documentation

- [Changelog](docs/changelog.md) — release history
- [Technical notes](docs/technical.md) — architecture overview

## License

GNU General Public License v3.0
