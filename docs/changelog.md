## [1.6.15] - 2026-12-07

### Added
- **`owl clean` is a command of its own.** It removes the build output
  (`--bin`), the project caches (`--cache`) or both (`--all`), and reports
  what it would remove unless `--yes` is given. `owl clean --cache` no longer
  fails with `E0012`, and the flags it accepts are the ones it honours.
- **`owl gc` audits the store the way it is laid out.** A versioned install
  is `<pkg>@<ver>/` and the active version is the `<pkg>` symlink pointing at
  it, so every install used to look like a working copy and was skipped. The
  command now reports the broken, dangling, orphaned and stale entries, and
  `--yes` removes what was reported.

### Changed
- **The public names are hierarchical.** Every public function and struct of
  the package is now spelled with `::` between the parts of its name, and no
  public name carries an underscore: `deps::used::names` was
  `used_dep_names`, `lockfile::file::size` was `file_size`, and the command
  entry points say which command they belong to. The rule is mechanical — each
  `_` of a name became `::` — so a name says which namespace it belongs to and
  a reader can find the rest of the family by the prefix. The declarations
  keep the `::`; the compiler normalizes a call to the dotted form it emits.
  The private module that carries the C ABI keeps its own spelling, because
  those names are the ones the linker knows.
- **The platform calls come from `mire::pal`.** The package declared the
  symbols of the C platform layer, which the compiler no longer carries, so
  it did not link. The calls reach the categories of the standard library by
  their canonical path, the spelling that always names the category it means.
- **The registry points at GitHub.** The local MOR follows the index of
  `mire-lang/libs`, and the built-in registry names the branches that carry
  the migration together with the commit each branch holds, so an install
  gets the tree the entry describes.
- **The manifest names the versions it builds against.** The dependencies
  carry `kioto@3.1.1` and `mire@2.1.5-beta`, so the lockfile says which
  version of the ecosystem the package was resolved against.
- **A new project can take a dependency.** The manifest `owl new` writes
  carries an empty `[dependencies]` section, and `owl load <name> --path
  <path>` writes a local dependency into it.

### Fixed
- **Owl's own files are written by path.** The platform layer refuses an
  absolute child path, because the path would tell the kernel to ignore the
  root and turn the capability into a filesystem-wide handle. Every write
  into the store was refused, and `owl reg sync` stored nothing without
  saying so.
- **The version of the compiler is trimmed before it is written.** The line
  break of the report ended up inside a quoted TOML value in `meta.toml`,
  which stopped the file from being TOML.
- **The crypto module of Owl keeps the short name.** It asked for the same
  short name as Kioto's crypto module, and the first module loaded keeps it,
  so the calls reached Kioto's module instead of Owl's.
- **The lookup of a package in the registry reads the content it fetched.**

## [1.6.14] - 2026-12-04

### Added
- **`owl load <name> --path <path>`** writes a local dependency into the
  manifest. A path and a version are two answers to one question, so asking
  for both is refused; a dependency already in the manifest is refused too.
  A path with a newline or a quote is rejected because it cannot be written
  as one manifest line.

### Changed
- `owl build`, `owl run`, and `owl test` discover a conventional entry point
  when `[project].input` and `[project].entry` are absent. Existing explicit
  entries and the legacy `input` alias retain their precedence.
- `owl <command> --help` displays command-specific usage; `owl test --runtime`
  is accepted and applied through the normalized Mire test configuration.
- Protocol encoders join encoded field chunks once to reduce copying for
  messages with repeated fields. Wire format remains unchanged.

### Fixed
- Pathless project builds and runs now reach the compiler after resolving the
  default entry point.
- **A new project can take a dependency.** The manifest `owl new` writes
  carries an empty `[dependencies]` section, so `owl load` has somewhere to
  write the dependency it adds.
- **The allowlist names the symbols this package reaches.** It now covers the
  package's own `util` module and the libsodium calls behind the key
  categories.
- **The built-in registry names the branches that carry the migrated code**,
  and the SQLite entry pins the commit whose native settings link.
- **A comment inside a TOML array no longer swallows the names that follow
  it**, so an allowlist written with comments keeps every name.

## [1.6.13] - 2026-11-25

### Changed
- **Source tree moved from `code/` to `src/`.** `owl.toml` declares
  `sources = "src"` and `entry = "src/main.mire"`, and every internal `load!`
  path uses `/src/...`. A build that pinned the old `code/` path must update
  its generated config.
- **New compiler flags are forwarded.** `owl build/run/check` accept `--link`,
  `-H/--hash`, `--link-dir`, `--bundle`, `--error-format`, `--message-format`
  and `--color`.
- **Dependency paths resolve through symlinks.** Package validation uses
  `fs::unrestricted`, so libraries installed under `~/.owl/libs` are found even
  when that directory is a symlink.

### Fixed
- **Multi-dependency validation no longer crashes.** Nested protocol fields are
  checked through raw field reads and sequential validator calls, avoiding the
  struct-string codegen bug and duplicate temporary cleanup.
- **Protocol CI is reproducible.** The job installs `tcc`/`libtcc-dev`, builds
  Avenys from the checked-out `avenys-src`, and no longer copies a nonexistent
  `testlib` directory.

## [1.6.12] - 2026-11-12

### Fixed
- Release validation now uses immutable Kioto and Mire stdlib revisions compatible with Owl's test suite.
- Manual workflow runs validate the manifest version without trying to publish a GitHub release.

## [1.6.11] - 2026-11-12

### Fixed
- Release builds use the Kioto and Mire stdlib tags declared by Owl instead of incompatible rolling branches.

## [1.6.10] - 2026-11-12

### Fixed
- Dependency validation now makes independent owned copies of each path value before cleanup, avoiding double frees in optimized ARM builds.

## [1.6.9] - 2026-11-12

### Fixed
- Dependency diagnostics now validate each package in a separate call frame. This avoids duplicate temporary-string cleanup when checking projects with several dependencies, including optimized ARM builds.
- The Owl release workflow runs the complete Owl suite on each release target before packaging its binary.

### Changed
- Release validation resolves dependencies in a separate command, checks them, and runs the suite for the target architecture. This keeps clean-checkout failures attributable to the relevant stage.
- `owl test` takes its target from `OWL_TEST_TARGET` or its CLI option, writes it into the Mire test configuration, and does not forward the Owl-only flag to Mire.

## [1.6.2] - 2026-11-10

### Added
- **`--lib-dir <path>`** on `owl build`, `owl run` and `owl test`, repeatable, for extra package directories.
- **`owl test`** builds and runs the project's test sources and reports failures with file and line.
- **Lockfile V3** uses `name@version:src|binary|auto` to record how each dependency is supplied.

### Changed
- **Project directory renamed**: `code/` → `src/` (matches standard conventions)
- **Output directory hardcoded**: Binary output always goes to `bin/` (removed `[paths].output` from `owl.toml`)
- **New entry point config**: Added support for `[project].input` as alternative to `[project].entry` (input takes precedence)
- **CLI file override preserved**: `owl run src/main.mire` still works and overrides config

### Fixed
- **Version reporting**: `owl --version` / `owl -v` reports the build version (`1.6.2`); another project's `owl.toml` is only trusted when `[project] name == "owl"`.
- **Install script libsodium fix**: Properly handles bundled `libsodium.so.23` via RPATH or wrapper script
- **tcc auto-installation**: Install script now attempts to install tcc via package manager
- **Complete uninstaller**: Created `install/uninstall.sh` with `--force`, `--dry-run`, `--keep-libs`, `--keep-config`, `--keep-path` options

## [1.3.0] - 2026-10-21

### Added
- **`owl load <name> [version]`** — adds a dependency to `[dependencies]` in `owl.toml`.
  Without a version it uses a local path `~/.owl/libs/<name>`; with a version it
  declares a versioned registry dependency. Follow with `owl install` to resolve.

### Fixed
- **CLI flag validation rejected valid flags** — `args::allowed_flags()` for `build`,
  `run`, and `test` did not declare flags that `build::compile()` and
  `build::test_config()` already handle, so `owl build -d`, `owl build --debug`,
  `owl build -O <n>`, `owl build -B`, `owl run -d`, `owl run --debug`,
  `owl run -R`, `owl test --release`, `owl test -j <n>` and others were rejected
  with `E0012: Unknown flag`. Every flag the compiler understands is now declared.
- **Version inconsistency** — README said `v1.3.0`, `owl.toml` said `1.4.0`, and the
  fallback constant said `1.2.4`. All now report `v1.3.0`, read from
  `[project] version` in `owl.toml`.
- **`owl info` hardcoded `mire`** — `info::run()` invoked `mire --version`
  directly instead of `util::compiler_cmd()`, ignoring `[build] compiler` and
  `MIRE_COMPILER`. Now resolves through `compiler_cmd()`.
- **`owl new` template mismatch** — scaffolded `src/main.mr` with
  `pub fn main: () :i64`, but the codebase uses `code/main.mire` with
  `pub fn main: ()`. Template now matches codebase conventions.

### Documentation
- `docs/Cli/overview.md` rewritten for v1.3.0 with complete flag listings.
- `README.md` command table updated: `build`, `run`, `test` now list all flags
  the compiler accepts; added `owl load` and Build Profiles sections.

## [1.2.4] - 2026-09-26

### Added
- **`owl test --release`** — the `test` subcommand had no entry in the allowed-flags table at
  all, so it rejected *every* flag and printed an empty "available flags" list. It now accepts
  the flags `mire test` itself understands (`--release`/`-r`, `--debug`/`-d`, `--opt-level`/`-O`,
  `--jobs`/`-j`, `--lib-dir`/`-L`, `--config`, `--no-run`, `--no-warn`, `--no-categorize`,
  `--cache`, `--cache-dir`, `--verbose`/`-v`, `--log`, `--help`/`-h`) and forwards them to the
  compiler. `build::test_config()` already mapped `--release` to `profile = "release"` /
  `opt-level = "3"`; only the validation gate was missing. Release test binaries now land in
  `<output>/release/` instead of `<output>/debug/`.

### Fixed
- **Passthrough dropped flag values** — `check::run_tests()` forwarded only arguments starting
  with `-`, so `-j 4` reached the compiler as a bare `-j` and it aborted with
  `Missing value for --jobs`. Value-taking flags now carry their value across via the new
  `check::takes_value()` helper.
- **Broken proc API calls** — the `proc::run_output` / `run_output_cwd` / `run_last_exit` /
  `run_spawn` names were replaced by the namespaced `proc::run::output` / `::output_cwd` /
  `::last_exit` / `::spawn` form used across the rest of the library. 56 call sites in
  `code/` and `tests/` were migrated.
- **`owl test` ran nothing for any library package** — every test file was reported `ok` having
  executed no assertion. `build::test_config()` resolved the artifact from `[build] artifact`
  (defaulting to `bin`) and forwarded it, so a package declaring `artifact = "shared"` was built
  as a shared object with no test entry point. The green was a build success, not a test result,
  and it reached every library package in the tree: `kioto`, `mire`, `sdl`, `sqlite` and `blu`
  all set that artifact. `test_config()` now always builds a `bin`; owl resolves the project, it
  does not decide how a test is built. A manifest declaring `runtime = "none"` is lifted to
  `minimal` for the test build, since a test needs the runtime to run on, while an explicit
  `--runtime` is left alone.

  Found by deliberately breaking an assertion in a library package: with `bin/.cache` and
  `tests/log` cleared, `owl test` reported `Ok: 16 - Passed: 16` where `mire test` reported
  `FAILED`. After the fix the same experiment reports `Failed: 11` under both runners. The
  companion fix is in the compiler, which normalizes a library artifact away even when driven
  directly with a manifest that asks for one, so the guarantee does not depend on which tool is
  invoked.
- **`owl --version`, `-V` and `--help` were all rejected** — flag validation scanned the argument
  vector from index 0, so the subcommand token was validated as a flag of itself. `owl --version`
  therefore reported `E0012: Unknown flag --version` against a subcommand named `--version`, with
  an empty "available flags" list, even though `main` already dispatched all three to the banner
  and the help text. Only the arguments after the subcommand are its flags, so the scan starts at
  `argv[2]`. Regression test: `tests/test_owl_version.mire`, which asserts all three are answered
  and none carries `E0012`.
- **`owl --version` reported a stale version** — `util::owl_version()` returned a hardcoded
  `"1.1.2"` while the manifest said `1.2.4`, so the banner understated the release it shipped in.
  The version is now read from `[project] version` in `owl.toml`, keeping the manifest the single
  source of truth, with the constant retained only as a fallback for running outside a project.
- **`testlib::fail` printed no marker the runner could attribute** — it printed the reason and
  returned, so a failing assertion exited 0 and the failure was lost. It now emits `  [FAIL]`
  before the reason and exits non-zero. The marker attributes the failure to the file with a
  readable reason; the exit code keeps the failure from being lost if the wording drifts again.
- **`testlib::assert_eq_f64` was missing** — float comparisons had no helper, and a tolerance had
  to be spelled out at every call site. Added, comparing against `epsilon * 4` scaled by the larger
  magnitude so it is a relative tolerance that also holds near zero.
- **Debug instrumentation left in the release path** — `code/build`, `code/check` and `code/util`
  carried `[DEBUG]` tracing and unconditional writes to `/tmp/build_debug.txt`,
  `/tmp/config_default_debug.txt`, `/tmp/owl_test_debug.txt` and a relative
  `write_mire_config_debug.txt`, all of which landed in a user's working directory during a normal
  build. Removed.

### Documentation

README gains a Testing section — the command table listed every command except the one used most
— documenting the flag forwarding, the artifact independence described above, and the one runner
caveat that remains: a file with several `@[test]` functions reports all of them as failed when
any one fails, so the count overstates rather than understates.

## [1.2.3] - 2026-09-26

### Fixed
- **Path dependencies were never written to the lockfile** — `dep_resolver::resolve()` skipped
  every dep that was absent from the registry index (`version == ""` → `continue`), so a project
  whose deps are all `path = ...` got a lock with zero `[[package]]` entries. `lockfile::in_sync()`
  compares locked packages against declared deps, so the lock was permanently out of sync and
  **every** command re-resolved dependencies and exited without doing any work. Local/path deps
  are now recorded with `registry = "local"`, their declared path, and their pinned version when
  `owl.toml` declares one (new `dep_resolver::declared_dep_field()` helper, deliberately local to
  avoid a `deps` ↔ `dep_resolver` load cycle).
- **Lockfile entry alignment** — `lockfile::packages()` and `get_field()` match column-aligned
  keys (`name␣␣␣␣␣=`, `version␣␣=`, `path␣␣␣␣␣=`, `registry␣=`), but `dep_resolver` wrote
  single-space keys — so the writer produced locks its own reader could not parse, and its
  "already locked?" search key never matched. Writers and search keys now use the aligned format.
- **`[c] sources` accepted a `.mire` file** — `owl.toml` listed `code/_externs/mod.mire` as a C
  source, which the C compiler then tried to build, failing every `owl test` target with
  `Could not publish C object ... No such file or directory`. It is a Mire module and is compiled
  by the Mire compiler; removed from `[c] sources`.
- **Undefined identifier in `lockfile::generate()`** — a typo (`nl_c` for `nl3`) referenced an
  undeclared name, which reached LLVM as `@nl_c` and aborted `opt` with
  `use of undefined value '@nl_c'`.
- **Undefined identifier in `new`** — the final confirmation messages interpolated an undeclared
  `name`; now `vec::get::str(args 0)`.

### Changed
- **Ownership (MSS) fixes across 15 modules** — `dep_resolver` now copies loop-invariant
  `:str` values (`strings::copy`) before reuse, `util::mkdir_p` takes `&str`, and the vector
  externs were replaced by the public `mire::vec` API (`vec::len`, `vec::get::str`) with explicit
  `load mire::vec` per consuming module. Each module that calls `proc::` now declares
  `load kioto::proc` itself: reachable-import selection does not inherit another module's loads.

## [1.2.2] - 2026-09-26

### Changed
- **Dependency bump** — kioto updated to 2.5.2 (adds `compat-v2` and `minimal-runtime` feature flags, compatibility shim).
- **Feature flag support** — owl now forwards `[features]` from kioto when building.

## [1.2.1] - 2026-09-26

### Added
- **P0 Infrastructure: cfg/cache/libs/bin separation** — New `util` path helpers for `~/.owl/{cfg,cache,libs,keys}` layout; versioned libs with `Name@ver` directories and active symlinks (`Name -> Name@ver`); `owl.cfg` get/set/list for standard config keys; canonical lockfile copy to `cache/resolution/<sha>/lock.toml`; `checkup --fix lock` restores from cache.
- **`owl new` minimal template** — Creates only `owl.toml`, `bin/`, and `src/main.mire` with v1.2.0 format.
- **CLI flag validation** — `args::allowed_flags()` and `args::validate()` provide tree-style error messages for unknown flags per subcommand.
- **Project `[c]` forwarding** — `owl build`/`run`/`test` now forward `[c] sources`, `[c] include`, `[c] libs`, `[c] cflags` from `owl.toml` to the compiler. `[c] include` directories emitted as `-I` cflags.
- **Test runner integration** — `check::run_tests()` generates test config and invokes compiler's `test` command with proper flags and lib-dir.

### Changed
- **Dependency commands** — `deps clean` removes unused deps and regenerates lockfile; `deps load` scans sources for `load` statements and injects missing deps; `deps deps` prints dependency tree.
- **`proc::run::output` → `proc::run_output`** — Updated test suite to use new kioto API.
- **`testlib` path** — Changed from local `./testlib` to `~/.owl/libs/testlib` for consistency.
- **Lockfile generation** — Writes main `owl.lock`; cache write deferred to avoid ownership issues.

### Fixed
- **`write_mire_config` debug output** — Added debug file writes to trace config generation.
- **Archive bridge** — Only adds `native/archive.c` if not already declared in `owl.toml`; does not add `archive` to libs (source compiled directly).
- **Lockfile restore** — Reads cached lock file content before writing to avoid ownership issues.

### Known Limitations (Stubs)
- **`install package/clone`** — Minimal stubs due to compiler ownership analysis issues; full implementation pending compiler fix.
- **`checkup --fix deps` / `lockfile.ensure`** — Stubbed for same reason.
- **`clean`, `load`, `install`, `deps` commands** — Stubbed in main dispatch.

# Owl Changelog

## [1.1.2] - 2026-09-22

### Fixed
- **Main entry point restored**: `code/main.mire` now has a proper `pub fn main: ()` with full command dispatch (build, run, test, check, info, checkup, profile, new, clean, load, install, export, reg, deps, gc, upgrade, help, version)
- **proc module integration fixed**: `code/util/mod.mire` now declares PAL proc externs directly (`pal_proc_create`, `pal_proc_wait`, `pal_proc_kill`, `pal_proc_close`, `rt_build_argv`, `rt_free_argv`, `rt_vec_len`, `rt_proc_capture_argv`, `rt_proc_capture_argv2`, `rt_proc_last_exit`, `rt_read_tty`) instead of depending on `kioto::proc` which could not be loaded due to Mire's module resolution limitations
- **Build configuration updated**: Uses manual `mire-config.toml` for native archive linking (`native/archive.c`, `archive` lib)
- **Command modules updated**: All modules (build, check, crypto, export, info, install, lockfile, profile, registry, upgrade) now call PAL/rt_* functions directly instead of `proc::run_*`

### Changed
- **owl.toml version 1.1.2**: Updated dependency paths to `~/.owl/libs/mire` and `~/.owl/libs/kioto`
- **Kioto proc module flattened**: `kioto::proc` now exports all functions at top level (`run_create`, `run_spawn`, `run_output`, `run_output_cwd`, `run_last_exit`, `run_read_line`, `wait`, `kill`, `close`, `stream`) for direct loading

## [1.1.1] - 2026-09-18

### Fixed
- **Project `[c]` forwarded to the compiler**: `owl build`/`owl run`/`owl test`
  now forward a project's native C configuration (`[c] sources`, `[c] include`,
  `[c] libs`, `[c] cflags`) into the normalized Mire config. Previously the
  generated config hardcoded empty `sources`/`libs` (only the archive bridge),
  so projects that ship their own `rt_*`/PAL helpers in C (e.g. token's
  FreeType/SVG runtime) built but failed to link.
- **New `[c]` utilities**: `toml_get_array`/`toml_array_literal` read `[c]`
  arrays from `owl.toml`; `[c] include` directories are emitted as
  `-I<dir>` `cflags` (Avenys' normalized config contract has no `include` key).

## [1.1.0] - 2026-09-16

### Lockfile V3 Automatic Generation
- `owl ensure` now returns `true` immediately if no `owl.lock` exists
- Project new → lockfile V3 automatically generated on first `owl checkup`/`build`/`run`
- Lockfile format: `manifest-sha512`, `[[package]]` entries with name/version/path/registry/compiler/language
- V1 and V2 still readable and editable via `owl.toml [owl@lock] version`

### Configuration System `[cfg]`
- New `[cfg]` section in `owl.toml` with `lock` and `update@lock` fields
- `lock = 1` enables lockfile verification, `lock = 0` disables it
- `update@lock` modes: `Build` (always on build), `Changes` (only on owl.toml/load changes), `None` (never auto-update)
- Default: `lock = 1`, `update@lock = "Build"` for new projects
- `owl cfg` command family for managing configuration (planned for 1.2.0)

### Dependency Checksums V3
- `dependency_checksum(pkg_name installed_version)`: Verifies SHA-512 checksums
- Checks `~/.owl/cache/lockfile_checksums` for stored checksums
- Auto-generates and stores missing checksums
- Validates kioto@x.x.x checksums against installed version

### Exports Verification V3
- `exports_verified(pkg_name)`: Validates exported modules from lockfile
- Checks installed package's meta.toml for exports field
- Issues warnings for mismatches or missing format

### Heavy logic delegated to Kioto
- `code/crypto` is now a thin layer: SHA-256/SHA-512 and Ed25519
  verification call `kioto::crypto` directly (no `openssl`, no temp files, no
  shell). `owl::crypto::verify::ed25519` uses
  `kioto::crypto::sign::ed25519::public::verify_b64`, with new `sigfile` and
  `pemfile` variants backed by `verify_file` / `raw_b64_from_pem`.
- Lockfile checksums use `kioto::crypto::hash` and
  `kioto::crypto::encode::base64` instead of reimplementing them in Owl.
- Registry signature verification and base64 decoding are handled by Kioto's
  binary-safe file helpers, removing the last `openssl base64 -d`/`pkeyutl`
  subprocess paths from Owl.

### Documentation Reorganization
- Docs moved to `owl/docs/` following Mire Documentation Standard
- Each topic has its own subdirectory: `Cli/`, `Lockfile/`, `Reg/`, `Security/`
- `README.md` indexes all documentation for easy navigation
- All documents follow: one level-one heading, no emojis, no decorative HTML

### Breaking Changes (migrated from 1.0.x)
- `proc::run::shell()` removed (was shell violation, use `proc::run::output("cmd", args)`)
- `owl ensure` no longer a standalone command (policy now in build/run/test)
- Lockfile V3 is default; V1/V2 legacy mode only
- `[tool.owl.auto-deps]` removed from `owl new` template

### Compatible Changes
- Old lockfiles (V1, V2) automatically upgraded to V3 on first read
- All existing `owl.toml` configurations continue to work
- Backward compatible with projects created with owl < v1.1.0
- `owl --version` shows real-time: `Owl v1.1.0 / Mire / Avenys v4.0.0`

## [1.0.1] - 2026-08-24
### Transition entry (moved to historical)
- Marks transition from unstructured changelog to formal semantic versioning
- All subsequent entries follow [1.1.0] format
