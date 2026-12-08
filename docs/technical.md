# Owl Technical Notes

## Architecture (v1.6.14)

### CLI core
- Entrypoint: `src/main.mire` (slim dispatcher)
- Codebase modularized into 18 sub-packages under `src/`:
  `util`, `crypto`, `trust`, `registry`, `build`, `check`, `info`, `ui`,
  `args`, `deps`, `export`, `gc`, `install`, `lockfile`, `profile`, `semver`, `upgrade`
- All internal modules imported via `load!` (local) with `use!` calls
- `load!` modules use path prefixes (`/src/util`, `/src/crypto`, etc.)
- Supports both long commands and pacman-style short flags (`-B`, `-T`, `-S`, etc.)

### Command dispatch
- `main()` reads `env_args()[1]` as the command
- `-V`, `-h`, `-N`/`new` handled first (no args copy needed)
- Remaining commands use `a1..a15` args copy chain for ownership
- Pacman subflags (`-Ss`, `-Qi`, etc.) handled in fallback block
  after all named commands

### Build/Run pipeline
- `compile_pipeline()` resolves file, profile, and optimization flags
- Builds command string: `mire <build|run> <file> --debug|--release -O <n>`
- Delegates to `proc::run()` which maps to `pal_proc_run` C function
- Returns compiler stdout to user

### Test runner
- `find_mire_files("tests")` -- recursive `.mire` discovery, skips `lib/`
- Each file compiled with `mire build <file> --debug -O0`
- Binary extracted from `bin/debug/<stem>` where stem = last path component
- Executed via `proc::run("./" + bin_path)`
- Pass/fail counted; `lib/` directories excluded from discovery

### TOML parser
- `toml::get(file, section, key)` -- reads a single key from a TOML section
- `toml_keys(file, section)` -- lists all keys in a TOML section
- Handles `[section]` headers, `key = "value"` pairs, `# comments`
- Strips quotes from values automatically

### Package management
- `~/.owl/` directory structure:
  - `libs/<name>/` -- installed packages (tarballs extracted here)
  - `reg/<name>/` -- synced registry data (index.toml, index.toml.sig)
  - `cache/tarballs/` -- downloaded tarballs (cleaned by `owl gc`)
- `owl load <name>` -- adds dependency to owl.toml [dependencies]
- `owl reg add <url>` -- adds a package registry
- `owl reg sync` -- syncs configured registries
- `owl reg list` / `owl reg remove <name>` -- manages configured registries
- `owl install <name>` -- downloads and installs from registries
- `owl install --lock` -- installs all packages from owl.lock
- `owl export` -- packages and signs for registry publication

### Lockfile
- `owl.lock` auto-generated on build/install
- Contains `[[package]]` entries with: name, version, path, registry, abi, compiler, language
- `owl install --lock` reads lockfile and installs missing packages
- Registry resolution: scans configured registries when no explicit registry field
- **Path dependencies are locked too.** `dep_resolver::resolve()` used to `continue`
  past any dep absent from the registry index, writing a lock with zero
  `[[package]]` entries. `lockfile::in::sync()` then compared 0 locked packages
  against N declared deps and re-resolved on every single command. Local/path
  deps are now recorded with `registry = "local"` plus their declared path
  (and version, when `owl.toml` pins one), read back via
  `dep_resolver::declared::dep::field()`.
- **Entry format is column-aligned to width 8** and the reader depends on it:
  `lockfile::packages()` searches for `\nname     = "` and `get::field()` for
  `\npath     = "`, `\nversion  = "`, `\nregistry = "`. Writers in
  `dep_resolver` (both the entry writer and the "is it already locked?" search
  key) must emit that alignment or the lookup silently finds nothing.

### `[c] sources`
- Only C translation units belong in `[c] sources`. A `.mire` module listed
  there is handed to the C compiler and fails with
  `Could not publish C object ... No such file or directory`.

### Local dependency records

Owl creates `~/.owl/cfg/` when package installation begins. Each successfully
installed package may have a plain-text record named after the package, with
its exact version, resolved path, registry, SHA-256 and a `verified` flag.
These records are fallback metadata only: a dependency declared in
`owl.toml` always takes precedence. A missing or stale record is never treated
as proof of integrity, and package installation still requires the registry
checksum and Ed25519 verification unless `--no-verify` is explicitly chosen.

### Module resolution
- Internal modules: `load!` with path prefixes (`/src/util`, `/src/crypto`)
- External packages: `load kioto` (from `owl.toml [dependencies]`)
- `use!` mandatory for all calls into `load!`-imported modules
- `--lib-dir` flag enables custom library search path

### Built-in functions used
Owl relies on compiler built-ins (not kioto imports):
- `proc::run` -- execute command, capture stdout
- `dasu` -- print to stdout
- `fs_exists`, `fs_is_dir`, `fs_read`, `fs_write`, `fs_drop`, `fs_list`,
  `fs_mkdir`, `fs_rmdir`, `fs_copy`, `fs_move`
- `strings::split`, `strings::trim`, `strings::startswith`, `strings::endswith`,
  `strings::substr`, `strings::replace`, `strings::index`, `strings::join`
- `lists::get`, `lists::push`, `len`
- `env_args`, `env_get`
- `rt_vec_get_str`, `rt_vec_len`, `rt_i64_to_string`, `rt_string_to_i64`

### Cache management
- `owl clean --cache` clears `.cache/`
- `owl clean --bin` removes `bin/`
- `owl clean --all` removes both plus `deps/` and `_test_harness.mire`

### Current scope (v1.1.1)
- Project management: `new`, `run`, `build`, `test`, `clean`, `info`, `check`, `checkup`, `profile`
- `checkup` validates all owl.toml fields, dependency count, and lockfile integrity
- Package management: `load`, `install`, `install --lock`, `export`, `gc`, `upgrade`
- Registry management: `reg add`, `reg sync`, `reg list`, `reg remove`
- Dependency pruning: `deps --prune`, `install --prune`
- Pacman-style short flags for all primary commands
- Registry sync via HTTP; package installation verifies the registry hash
  before accepting an archive.

## Audit hardening (0.31.0)

- **`util::expand::home(path)`** — expands a leading `~` to `$HOME`. Wired into
  `cmd_check`, `cmd_checkup` deps check, `checkup --fix deps`, and
  `lockfile_validate`; TOML `~/.owl/...` paths are otherwise unresolvable.
- **`util::record::build()`** — appends to `~/.owl/cache/build_status.toml`
  after a successful compile (gated on `proc::run::last::exit() == 0`), feeding
  `owl profile`'s build count. Subprocess success is judged ONLY by
  `last::exit()`, never by string-matching tool output (that was the
  `owl export` "tar + zstd required" bug).
- **`gc` is safe by construction:** dry-run default (`--yes` to delete), skips
  flat working copies (`libs/<pkg>/` with a top-level `meta.toml`/`owl.toml`,
  e.g. kioto), prunes only versioned `libs/<pkg>/<ver>/`. `rm -rf` does not
  follow symlinks, but the old layout assumption made it delete flat libs and
  the `mire` symlink target anyway — hence the hard versioned-layout check.
- **`deps --prune` never removes `mire`** (the compiler stdlib has no
  ``load ` `` reference by construction); other deps are pruned only when no
  source contains ``load <dep> ``.
- **`run -- args...`** — `compile_pipeline` parses the `--` separator and
  forwards trailing args to `proc::run::spawn(bin run_args)`.
- **PAL channel contract honored:** `pal_proc_create` with `{0,0}` channel args
  means "no pipes, inherit parent fd"; child stdout is no longer swallowed
  (this was a PAL implementation bug, not a cache issue).
