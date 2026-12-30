# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.17.17] - 2026-12-30

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.16] - 2026-12-17

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.15] - 2026-12-11

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.14] - 2026-12-10

### Fixed

- Cycle-detector in toposort now ignores leftover nodes with `0`-degree rank (i.e., fully unreachable nodes).

## [0.17.13] - 2026-12-08

### Changed

- Dependencies: upgrade to `charm.land/{fang,log}/v2`.

## [0.17.12] - 2026-12-08

### Changed

- Bump Go version to `1.26.12` and update module dependencies.
- Update `exhaustive` linter option `map` -> `mapliteral`.

## [0.17.11] - 2026-11-18

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.10] - 2026-11-16

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.9] - 2026-11-11

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.8] - 2026-11-10

### Fixed

- Correct target binary for Homebrew post-install hook.

## [0.17.7] - 2026-11-10

### Changed

- Bump Go version to `1.26.11` and update module dependencies.

## [0.17.6] - 2026-10-20

### Changed

- Bump Go version to `1.26.10` and update module dependencies.

## [0.17.5] - 2026-10-09

### Changed

- Bump Go version to `1.26.9` and update module dependencies.

## [0.17.4] - 2026-10-06

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.3] - 2026-09-17

### Fixed

- Handling of single-commit condition in `commitlint` functionality (in `stavefile.go`).

## [0.17.2] - 2026-09-16

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.1] - 2026-09-16

### Added

- Added `force_token: github` to `.goreleaser.yaml`, so that it works even when multiple git hosts' tokens are set in the environment.

## [0.17.0] - 2026-09-15

### Added

- Added `changelog.SetRepoURLPattern` function, to set a custom regexp for CHANGELOG linkifcation.

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.16.20] - 2026-09-01

### Changed

- Bump `yaklabco/direnv` to `v2.37.1.22`.

## [0.16.19] - 2026-09-01

### Changed

- Bump Go version to `1.26.8`.

## [0.16.18] - 2026-09-01

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.
- Run `golangci-lint` as an executable (installed via the `Brewfile`) instead of a `go tool`, and adjust `go.mod`/`go.sum` accordingly.

## [0.16.17] - 2026-09-01

### Fixed

- `stave --clean` and direct target runs now resolve the cache directory through configuration, matching what `--config show` reports (`cache_dir` setting, `STAVEFILE_CACHE`, or the XDG cache directory). Previously they always used the legacy `~/.stavefile` location, so `--clean` wiped `~/.stavefile` while hook-invoked runs compiled into the configured directory, leaving stale binaries behind.
- `stave --clean` also sweeps Stave-generated binaries from the legacy `~/.stavefile` directory when it still exists, so binaries compiled by older versions do not linger after cleaning. Unrelated files in cache directories are preserved, and unsafe cache paths are rejected.
- `stave --config show` and `--config path` now resolve project configuration relative to `--dir`, matching cleaning and target runs.

## [0.16.16] - 2026-08-29

### Removed

- Remove `gomoddirectives` exclusion in `.golangci.yml`.

## [0.16.15] - 2026-08-29

### Removed

- Remove `replace` directive in `go.mod`.

## [0.16.14] - 2026-08-29

### Changed

- Bump Go version to `1.26.7` (and update dependencies).
- Update syntax to Go 1.26 idiom where applicable.
- Pinned `github.com/gobwas/glob` to `v0.2.3` until further notice, to avoid transitive-dependency compilation failures.

## [0.16.13] - 2026-08-19

### Changed

- Bump Go version to `1.25.13` (and update dependencies).

## [0.16.12] - 2026-08-13

### Changed

- Bump `yaklabco/direnv` to `v2.37.1.20`.

## [0.16.11] - 2026-08-13

### Changed

- Bump Go version to `1.25.13` (and update dependencies).

## [0.16.10] - 2026-08-08

### Fixed

- Handle single-commit condition in commitlint.yml workflow.

## [0.16.9] - 2026-08-08

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.16.8] - 2026-08-08

### Fixed

- commitlint GitHub workflow adjusted to work on both PRs and pushes.

## [0.16.7] - 2026-08-08

### Added

- Added commitlint to pre-push checks.
- Added commitlint CI check.

### Changed

- Parallelized pre-push checks.

## [0.16.6] - 2026-08-05

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.16.5] - 2026-07-21

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.16.4] - 2026-07-21

### Fixed

- Improve warning when `Aliases` is not a map-literal; update `golangci-lint` configuration to exclude empty-map declaration style enforcement for stavefiles.

## [0.16.3] - 2026-07-16

### Changed

- Transitioned `golangci-lint` configuration from whitelist-based to blacklist-based, and fixed newly-surfaced linting issues.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.16.2] - 2026-07-13

### Fixed

- Moved `goreleaser` back from a Go `tool` directive to a `Brewfile` dependency, to avoid bumping Go version to most recent major version. Downgraded back to Go `1.25.12`.

## [0.16.1] - 2026-07-11

### Changed

- Test suite now produces better-styled HTML coverage output using `gocov-html`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.16.0] - 2026-07-11

### Added

- Added `sh.PrepCmd(With)(V)` family of functions for preparing `exec.Cmd` instances with full stave bells & whistles, but without actually running them. Useful for spawning background tasks without waiting for their completion.

## [0.15.3] - 2026-07-01

### Fixed

- Underlying `exec.Cmd` creation now resolves `cmd` string against passed-in environment, if environment is non-empty, environment contains `PATH` variable, and `cmd` is contains no path-separators.

## [0.15.2] - 2026-06-30

### Fixed

- Handling of keys in env in `sh.*With*` functions (e.g. `sh.RunWith`, `sh.RunWithV`, `sh.OutputWith`, `sh.PiperWith`, etc.) that are already present, with a value intended to be overriden, in the ambient environment.
- Suppress RGB-detection crud output in setting up pretty-logger.

## [0.15.1] - 2026-06-26

### Fixed

- Improve new tests for working-directory functionality added in version [0.15.0](#0150---2026-06-26).
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.15.0] - 2026-06-26

### Breaking changes

- All `sh.*With*` functions (e.g. `sh.RunWith`, `sh.RunWithV`, `sh.OutputWith`, `sh.PiperWith`, etc.) now require a `wd` (working directory) argument of type `string`, right after the `env` argument of type `map[string]string`. If `wd` is the empty string, it will be ignored; otherwise, it will be set as the `.Dir` field of the `exec.Cmd` used underlyingly to launch the command.

## [0.14.16] - 2026-06-08

### Fixed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.14.15] - 2026-06-08

### Fixed

- Goreleaser config for generation of completions in Homebrew release pipeline. (Broke as part of the transition in [0.14.9](#0149---2026-05-24).)

## [0.14.14] - 2026-06-08

(Superseded by [0.14.15](#01415---2026-06-08).)

## [0.14.13] - 2026-06-04

### Changed

- Bump Go version to `1.25.11` (and update dependencies).

## [0.14.12] - 2026-05-26

### Changed

- Maintenance release to circumvent corrupted Go proxy entries.

## [0.14.11] - 2026-05-25

### Changed

- Bump `yaklabco/direnv` to `v2.37.1.17`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.14.10] - 2026-05-24

### Added

- Automatically "bless" `stave` (using `xattr`) on macOS to avoid quarantine shenanigans.

## [0.14.9] - 2026-05-24

### Changed

- Transition to new Goreleaser `homebrew_casks:` apparatus (after deprecation of `brews:`). This means that `stave` will now be released to Homebrew as a cask rather than a formula, and the new cask is intentionally configured to _conflict_ with the old formula.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.14.8] - 2026-05-19

### Changed

- Bump Go version to `1.25.10` (and update dependencies).

## [0.14.7] - 2026-04-23

### Changed

- Port in PRs from the <https://github.com/magefile/mage> project:
  - <https://github.com/magefile/mage/pull/544>: fix bug 537 - backticks in comments break output
  - <https://github.com/magefile/mage/pull/552>: make `-i/--info` no long require compiling

## [0.14.6] - 2026-04-08

### Changed

- Bump Go version to `1.25.9` (and update dependencies).

## [0.14.5] - 2026-03-31

### Fixed

- Use of [trufflehog](https://github.com/trufflesecurity/trufflehog)-related functionality when in a git worktree rather than a regular repo clone.

## [0.14.4] - 2026-03-31

### Added

- `pkg/gitutils`, containing `GetRepoRoot()` and `GetRepoRootContext()` commands to identify the root of the working copy in a way that works both in regular repo clones _and_ in git worktrees.

### Fixed

- Improved reliability of hooks mechanism when working in a git worktree.
- Fixed some intermittent failures in `TestMultiline` and `TestMultilineTag` tests.

## [0.14.3] - 2026-03-28

### Changed

- Port in PRs from the <https://github.com/magefile/mage> project:
  - <https://github.com/magefile/mage/pull/546>: Add support for retaining multiline comments.
  - <https://github.com/magefile/mage/pull/543>: Add tests & cleanup typos.

## [0.14.2] - 2026-03-27

### Changed

- `target.Dir()` will now ignore the timestamp _on the directory itself_, and only pay attention to the timestamps on its contents (files and subdirs, recursively).

## [0.14.1] - 2026-03-27

### Added

- `target.LoadGitIgnore()` and `target.IgnoreList()` functions. See [documentation](./docs/user-guide/file-targets.md) for details.
- Debug-logging to elucidate decision-making inside `pkg/target` package.

## [0.14.0] - 2026-03-27

### Added

- Ignore-list capabilities to utilities in the `pkg/target` package. See [documentation](./docs/user-guide/file-targets.md) for details.

## [0.13.5] - 2026-03-24

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.13.4] - 2026-03-24

### Changed

- Bump `charm.land` dependencies.

## [0.13.3] - 2026-03-24

### Fixed

- Align USAGE and SYNOPSIS columns across all groups in `stave -l/--list` output.
- Isolate git hook tests from user global config (`core.hooksPath`). Closes <https://github.com/yaklabco/stave/issues/90>.

## [0.13.2] - 2026-03-07

### Changed

- Address `gosec` lint in `pkg/watch/watch.go`.

## [0.13.1] - 2026-03-06

### Changed

- Bump Go version to `1.25.8` (and update dependencies).

## [0.13.0] - 2026-03-04

### Changed

- Simplify `--list` output by merging NAME and USAGE columns into a single USAGE column (while still preserving original color-coding & annotations that NAME column previously had).

## [0.12.0] - 2026-02-26

### Changed

- Bump Go version to `1.25.7` (and update dependencies).

## [0.11.1] - 2026-02-21

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.11.0] - 2026-02-21

### Changed

- Instead of the main Go file template being used to always generate a file called `stave_output_file.go`, switch to deduped filenames (based on a content hash and the current PID).

## [0.10.10] - 2026-02-19

### Changed

- Change pre-push [trufflehog](https://github.com/trufflesecurity/trufflehog) hook to only scan _changes_, rather than entire repo.

## [0.10.9] - 2026-02-19

### Fixed

- Downgrade dependencies to preserve compatibility with Go `1.24`.

## [0.10.8] - 2026-02-19

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.10.7] - 2026-02-19

### Fixed

- Maintenance release to fix homebrew tap issue.

## [0.10.6] - 2026-02-19

### Added

- Secrets scanning (based on [trufflehog](https://github.com/trufflesecurity/trufflehog) GitHub action) in CI.
- Wire in [trufflehog](https://github.com/trufflesecurity/trufflehog) to project's stavefile.gp

## [0.10.5] - 2026-01-31

### Changed

- CHANGELOG.md correction.

## [0.10.4] - 2026-01-31

### Changed

- Bump `yaklabco/direnv` to `v2.37.1.14`.

## [0.10.3] - 2026-01-28

### Fixed

- Removed remove `replace` directive in `go.mod`.

## [0.10.2] - 2026-01-28

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.10.1] - 2026-01-28

### Changed

- CHANGELOG.md correction.

## [0.10.0] - 2026-01-28

### Fixed

- Reference to root-command flags in `spf13/cobra` usage.

### Added

- Design document for Stave Spells - a scaffolding and code generation system.

## [0.9.10] - 2026-01-16

### Changed

- Made `changelog.FindDefaultBase(...)` function public.

## [0.9.9] - 2026-01-16

### Changed

- Bump Go version to `1.24.12`, updated 3rd-party Go dependencies.

## [0.9.8] - 2026-01-15

### Fixed

- Respect `-f`/`--force` flag in `stave --hooks` subcommands.

## [0.9.7] - 2026-01-14

### Fixed

- Attend to `log.directory` config value in `svu` config reading.

## [0.9.6] - 2026-01-08

### Changed

- `ContainsFile` function, used in changelog validation, now uses `strings.Contains` for file matching. This means that as long as there is a file named `CHANGELOG.md` in the list, it will be considered a match, regardless of whether that files sits in the repo root or not.

## [0.9.5] - 2026-01-08

### Changed

- "Double-dip" running of `golangci-lint` in stavefile.go: run once with `--fix` & without reporting exit code, then run a second time without `--fix` & report exit code as well as any output.
- Change test `TestTransitiveHashFast` to not be parallelized.

## [0.9.4] - 2026-01-07

### Fixed

- More handling of complex tags in changelog validation functions.

## [0.9.3] - 2026-01-07

### Fixed

- Handling of complex tags in changelog validation functions.

## [0.9.2] - 2026-01-07

### Fixed

- Handling of complex URLs in `changelog.Linkify*` functions.

## [0.9.1] - 2026-01-07

### Fixed

- Handling of svu config file in `pkg/changelog` code.
- Propagation of working dir in hooks processing.

## [0.9.0] - 2026-01-07

### Added

- Ability to set `workdir` field for hooks. See [documentation](docs/user-guide/hooks.md) for details.

## [0.8.3] - 2026-01-03

### Changed

- Improvements to display of default targets in `-l`/`--list` functionality.

## [0.8.2] - 2026-01-03

### Changed

- Bump `yaklabco/direnv` to `v2.37.1.12`.

## [0.8.1] - 2026-01-02

### Added

- More unit tests.

## [0.8.0] - 2026-01-02

### Added

- Direnv support for environment management, via `stave --direnv [direnv-subcommand] [args...]`. See [documentation](docs/user-guide/advanced.md#direnv-integration) for details.

## [0.7.0] - 2025-12-31

### Added

- Support for running a `Default` target in a namespace when only the namespace name is provided as an argument.

## [0.6.6] - 2025-12-25

### Fixed

- Type-validation on `st.F`-wrapped arguments passed to `watch.Deps`.

## [0.6.5] - 2025-12-25

### Added

- `st.ActiveContext()` function to retrieve the context of the nearest active target from the call stack.

### Changed

- Shell commands in `pkg/sh` (e.g., `sh.Run`, `sh.Output`) now automatically derive from Stave's active context, allowing them to be cancelled by timeouts or file changes in watch mode. The watch-specific shell helpers in `pkg/watch` have now been removed.

### Fixed

- Panic propagation in `st.Deps`: if a dependency panics, subsequent calls now correctly re-propagate the panic instead of silently returning a `nil` error.
- Watch mode improvements:
  - Support for multiple targets: all specified targets are now re-run upon file changes.
  - Non-blocking re-runs: re-running one target no longer blocks others.
  - Activation logic: fixed issues where watch mode wouldn't activate correctly depending on target order.
  - Safety: restricted watch mode activation to explicitly requested targets to prevent infinite loops from transitive dependencies.
- Fixed potential out-of-bounds panic when multiple variables are declared on a single line in a stavefile (e.g., `var A, Default = 1, Target`).

### Removed

- Redundant shell-helper functions from `pkg/watch` (`watch.Run`, `watch.Output`, etc.), as the standard helpers in `pkg/sh` are now automatically context-aware.

## [0.6.4] - 2025-12-24

### Removed

- Any wiring-up of [Release Please](https://github.com/googleapis/release-please) in this project.

## [0.6.3] - 2025-12-23

### Changed

- Improvements to doc strings and `Clean` target in `--init` stavefile template.

## [0.6.2] - 2025-12-23

### Changed

- Use `stave check:gitStateClean` in checks.yml workflow instead of cumbersome bash code.

## [0.6.1] - 2025-12-23

### Fixed

- Removed erroneous disabling of changelog functionality in .goreleaser.yaml, so that `--release-notes=...` command-line argument is respected.

## [0.6.0] - 2025-12-23

### Added

- `ExtractSection(...)` function to extract a section from a changelog file, with ability to extract latest (numbered) section if no explicit section specified. Useful in generating release notes from manually-curated, _Keep a Changelog_-style changelog.
- `Snapshot` target in `stave`'s own stavefile.go
- `Prep.GitStateClean` target in `stave`'s own stavefile.go

### Changed

- Generate `stave`'s own release notes from changelog using `ExtractSection(...)` function.
- Some refactoring of `stave`'s own stavefile.go
- `stave`'s own `Check.PrePush` now calls `Prep.LinkifyChangelog` (which is idempotent, so will no-op if changelog is already linkified), followed by `Check.GitStateClean`, as dependencies. This means that if changelog has not been linkified beforehand, attempting to push the branch will fail the `Check.PrePush` check on uncommitted changes.

## [0.5.4] - 2025-12-22

### Changed

- Yet more minor improvements to goreleaser config for Homebrew handling of completion files.

## [0.5.3] - 2025-12-22

### Changed

- More minor improvements to goreleaser config for Homebrew handling of completion files.

## [0.5.2] - 2025-12-22

### Added

- Post-install Homebrew message (a.k.a. "caveats") about how to enable completions.

### Fixed

- More fixes to Homebrew release pipeline, to ensure completion files are properly included in formula.

## [0.5.1] - 2025-12-22

### Fixed

- Homebrew release pipeline, including automated generation of completions.

## [0.5.0] - 2025-12-22

### Added

- Command-line completion of targets (via `stave completion <shell_name>`, or by simply installing `stave` via Homebrew).

## [0.4.1] - 2025-12-22

### Fixed

- Incorporated `watch.Deps(...)`, as well as mixed `st.Deps`/`watch.Deps` dependency chains, into circular dependency detection logic.

## [0.4.0] - 2025-12-21

### Added

- Watch-mode; see [documentation of this feature](./docs/user-guide/watch.md) for details.
- Changelog "linkify" functionality (function `Linkify(...)` in `pkg/changelog).

## [0.3.4] - 2025-12-16

### Changed

- Outdated `outputln` string in main app stavefile.go file.

## [0.3.3] - 2025-12-16

### Removed

- Extra printing of errors in main.go (`ExecuteWithFang(...)` already pretty-prints error; eliminates duplicate error printing).

## [0.3.2] - 2025-12-16

### Changed

- Organized targets in project's own stavefile.go using namespaces.

### Fixed

- Remove extra padding added to SYNOPSIS header (added in word-wrapping feature) to prevent line overflow.

## [0.3.1] - 2025-12-15

### Added

- Word-wrapping in stave `-l`/`--list` output.

## [0.3.0] - 2025-12-15

### Added

- Enhanced `stave -l` output with Lipgloss styling and table formatting.
- Color auto-detection via `st.ColorEnabled()` respecting `NO_COLOR` standard.

### Changed

- List output (`-l`) now handled by stave binary, not compiled output.

### Removed

- Unused `st.EnableColor()` function (use `st.ColorEnabled()` instead).
- Dead list code from compiled mainfile template.

## [0.2.8] - 2025-12-12

### Changed

- Fix some inaccuracies in CLI usage strings.

## [0.2.7] - 2025-12-12

### Changed

- Docs: more updates & improvements to documentation.

## [0.2.6] - 2025-12-11

### Changed

- Lots of updates to documentation. See [docs/index.md](./docs/index.md) and links therein.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.2.5] - 2025-12-10

### Added

- Section on using `stave` in CI has been added to [the README](./README.md#using-stave-in-your-ci).

## [0.2.4] - 2025-12-10

### Added

- Installation instructions for installing via Homebrew.

### Changed

- Simplified how env vars are nullified in `TestGo` build target.

## [0.2.3] - 2025-12-10

### Changed

- Replace dependency on `goctx`'s `fsutils` with an "in-house" `fsutils`.

## [0.2.2] - 2025-12-10

### Added

- Added `changelog.NextTag()`, which returns the next version prefixed with "v" (in contrast to `changelog.NextVersion()`, which strips the `v`).

## [0.2.1] - 2025-12-09

### Fixed

- Maintenance release to ensure proper propagation to `sum.golang.org`.

## [0.2.0] - 2025-12-09

### Added

- New `sh.Piper(...)` and `sh.PiperWith(...)` functions.

### Changed

- Refactored `internal/env` -> `pkg/env` to expose `env` functions publicly.

## [0.1.3] - 2025-12-09

### Changed

- When calculating the next version to-be-released, call `svu` code programmatically instead of running the executable.

## [0.1.2] - 2025-12-08

### Changed

- Upgraded `caarlos0/svu` to `v3`, and removed deprecated `--force-patch-increment` flag from all its invocations.

## [0.1.1] - 2025-12-08

### Changed

- Drop minimum Go version to `1.24.11` (was: `1.25.4`) (by consuming `v0.14.3` of `goctx` instead of the older `v0.14.2`, which, despite being older, had a _higher_ minimum Go version requirement).

## [0.1.0] - 2025-12-08

### Added

- Git hooks management. Stave can manage your git hooks, implementing both native hooks management, and `husky`-based hooks management for support of legacy projects. See [docs/user-guide/hooks.md](./docs/user-guide/hooks.md) for details.
- Public Go functions, exported as `pkg/changelog`, for automatically enforcing [_keep-a-changelog_](https://keepachangelog.com/en/1.1.0/)-compliant CHANGELOG formatting; and, separately, for enforcing that every push includes an update to the CHANGELOG (each can be used / not used separately from one another). Also, `changelog.NextVersion()`, which automatically calculates next release version based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary).
- `--dryrun` mode.
- Automated detection of circular dependencies among stavefile targets.
- Detailed API reference documentation as well as an architecture overview for contributors.
- Pretty-printed debug logs, both in "outer" Stave execution _and_ in execution of compiled stavefile.
- `--exec` flag to execute arbitrary command-lines under Stave.
- `CHANGELOG.md`! (And first formally-versioned release of Stave.)

### Changed

- Added parallelism-by-default to use of Go tools from inside Stave.
- Parallelized tests where possible, including locking mechanism to prevent parallel tests in same `testdata/(xyz/)` subdir.

[unreleased]: https://github.com/yaklabco/stave/compare/v0.17.17...HEAD
[0.17.17]: https://github.com/yaklabco/stave/compare/v0.17.16...v0.17.17
[0.17.16]: https://github.com/yaklabco/stave/compare/v0.17.15...v0.17.16
[0.17.15]: https://github.com/yaklabco/stave/compare/v0.17.14...v0.17.15
[0.17.14]: https://github.com/yaklabco/stave/compare/v0.17.13...v0.17.14
[0.17.13]: https://github.com/yaklabco/stave/compare/v0.17.12...v0.17.13
[0.17.12]: https://github.com/yaklabco/stave/compare/v0.17.11...v0.17.12
[0.17.11]: https://github.com/yaklabco/stave/compare/v0.17.10...v0.17.11
[0.17.10]: https://github.com/yaklabco/stave/compare/v0.17.9...v0.17.10
[0.17.9]: https://github.com/yaklabco/stave/compare/v0.17.8...v0.17.9
[0.17.8]: https://github.com/yaklabco/stave/compare/v0.17.7...v0.17.8
[0.17.7]: https://github.com/yaklabco/stave/compare/v0.17.6...v0.17.7
[0.17.6]: https://github.com/yaklabco/stave/compare/v0.17.5...v0.17.6
[0.17.5]: https://github.com/yaklabco/stave/compare/v0.17.4...v0.17.5
[0.17.4]: https://github.com/yaklabco/stave/compare/v0.17.3...v0.17.4
[0.17.3]: https://github.com/yaklabco/stave/compare/v0.17.2...v0.17.3
[0.17.2]: https://github.com/yaklabco/stave/compare/v0.17.1...v0.17.2
[0.17.1]: https://github.com/yaklabco/stave/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/yaklabco/stave/compare/v0.16.20...v0.17.0
[0.16.20]: https://github.com/yaklabco/stave/compare/v0.16.19...v0.16.20
[0.16.19]: https://github.com/yaklabco/stave/compare/v0.16.18...v0.16.19
[0.16.18]: https://github.com/yaklabco/stave/compare/v0.16.17...v0.16.18
[0.16.17]: https://github.com/yaklabco/stave/compare/v0.16.16...v0.16.17
[0.16.16]: https://github.com/yaklabco/stave/compare/v0.16.15...v0.16.16
[0.16.15]: https://github.com/yaklabco/stave/compare/v0.16.14...v0.16.15
[0.16.14]: https://github.com/yaklabco/stave/compare/v0.16.13...v0.16.14
[0.16.13]: https://github.com/yaklabco/stave/compare/v0.16.12...v0.16.13
[0.16.12]: https://github.com/yaklabco/stave/compare/v0.16.11...v0.16.12
[0.16.11]: https://github.com/yaklabco/stave/compare/v0.16.10...v0.16.11
[0.16.10]: https://github.com/yaklabco/stave/compare/v0.16.9...v0.16.10
[0.16.9]: https://github.com/yaklabco/stave/compare/v0.16.8...v0.16.9
[0.16.8]: https://github.com/yaklabco/stave/compare/v0.16.7...v0.16.8
[0.16.7]: https://github.com/yaklabco/stave/compare/v0.16.6...v0.16.7
[0.16.6]: https://github.com/yaklabco/stave/compare/v0.16.5...v0.16.6
[0.16.5]: https://github.com/yaklabco/stave/compare/v0.16.4...v0.16.5
[0.16.4]: https://github.com/yaklabco/stave/compare/v0.16.3...v0.16.4
[0.16.3]: https://github.com/yaklabco/stave/compare/v0.16.2...v0.16.3
[0.16.2]: https://github.com/yaklabco/stave/compare/v0.16.1...v0.16.2
[0.16.1]: https://github.com/yaklabco/stave/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/yaklabco/stave/compare/v0.15.3...v0.16.0
[0.15.3]: https://github.com/yaklabco/stave/compare/v0.15.2...v0.15.3
[0.15.2]: https://github.com/yaklabco/stave/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/yaklabco/stave/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/yaklabco/stave/compare/v0.14.16...v0.15.0
[0.14.16]: https://github.com/yaklabco/stave/compare/v0.14.15...v0.14.16
[0.14.15]: https://github.com/yaklabco/stave/compare/v0.14.14...v0.14.15
[0.14.14]: https://github.com/yaklabco/stave/compare/v0.14.13...v0.14.14
[0.14.13]: https://github.com/yaklabco/stave/compare/v0.14.12...v0.14.13
[0.14.12]: https://github.com/yaklabco/stave/compare/v0.14.11...v0.14.12
[0.14.11]: https://github.com/yaklabco/stave/compare/v0.14.10...v0.14.11
[0.14.10]: https://github.com/yaklabco/stave/compare/v0.14.9...v0.14.10
[0.14.9]: https://github.com/yaklabco/stave/compare/v0.14.8...v0.14.9
[0.14.8]: https://github.com/yaklabco/stave/compare/v0.14.7...v0.14.8
[0.14.7]: https://github.com/yaklabco/stave/compare/v0.14.6...v0.14.7
[0.14.6]: https://github.com/yaklabco/stave/compare/v0.14.5...v0.14.6
[0.14.5]: https://github.com/yaklabco/stave/compare/v0.14.4...v0.14.5
[0.14.4]: https://github.com/yaklabco/stave/compare/v0.14.3...v0.14.4
[0.14.3]: https://github.com/yaklabco/stave/compare/v0.14.2...v0.14.3
[0.14.2]: https://github.com/yaklabco/stave/compare/v0.14.1...v0.14.2
[0.14.1]: https://github.com/yaklabco/stave/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/yaklabco/stave/compare/v0.13.5...v0.14.0
[0.13.5]: https://github.com/yaklabco/stave/compare/v0.13.4...v0.13.5
[0.13.4]: https://github.com/yaklabco/stave/compare/v0.13.3...v0.13.4
[0.13.3]: https://github.com/yaklabco/stave/compare/v0.13.2...v0.13.3
[0.13.2]: https://github.com/yaklabco/stave/compare/v0.13.1...v0.13.2
[0.13.1]: https://github.com/yaklabco/stave/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/yaklabco/stave/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/yaklabco/stave/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/yaklabco/stave/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/yaklabco/stave/compare/v0.10.10...v0.11.0
[0.10.10]: https://github.com/yaklabco/stave/compare/v0.10.9...v0.10.10
[0.10.9]: https://github.com/yaklabco/stave/compare/v0.10.8...v0.10.9
[0.10.8]: https://github.com/yaklabco/stave/compare/v0.10.7...v0.10.8
[0.10.7]: https://github.com/yaklabco/stave/compare/v0.10.6...v0.10.7
[0.10.6]: https://github.com/yaklabco/stave/compare/v0.10.5...v0.10.6
[0.10.5]: https://github.com/yaklabco/stave/compare/v0.10.4...v0.10.5
[0.10.4]: https://github.com/yaklabco/stave/compare/v0.10.3...v0.10.4
[0.10.3]: https://github.com/yaklabco/stave/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/yaklabco/stave/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/yaklabco/stave/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/yaklabco/stave/compare/v0.9.10...v0.10.0
[0.9.10]: https://github.com/yaklabco/stave/compare/v0.9.9...v0.9.10
[0.9.9]: https://github.com/yaklabco/stave/compare/v0.9.8...v0.9.9
[0.9.8]: https://github.com/yaklabco/stave/compare/v0.9.7...v0.9.8
[0.9.7]: https://github.com/yaklabco/stave/compare/v0.9.6...v0.9.7
[0.9.6]: https://github.com/yaklabco/stave/compare/v0.9.5...v0.9.6
[0.9.5]: https://github.com/yaklabco/stave/compare/v0.9.4...v0.9.5
[0.9.4]: https://github.com/yaklabco/stave/compare/v0.9.3...v0.9.4
[0.9.3]: https://github.com/yaklabco/stave/compare/v0.9.2...v0.9.3
[0.9.2]: https://github.com/yaklabco/stave/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/yaklabco/stave/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/yaklabco/stave/compare/v0.8.3...v0.9.0
[0.8.3]: https://github.com/yaklabco/stave/compare/v0.8.2...v0.8.3
[0.8.2]: https://github.com/yaklabco/stave/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/yaklabco/stave/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/yaklabco/stave/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/yaklabco/stave/compare/v0.6.6...v0.7.0
[0.6.6]: https://github.com/yaklabco/stave/compare/v0.6.5...v0.6.6
[0.6.5]: https://github.com/yaklabco/stave/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/yaklabco/stave/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/yaklabco/stave/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/yaklabco/stave/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/yaklabco/stave/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/yaklabco/stave/compare/v0.5.4...v0.6.0
[0.5.4]: https://github.com/yaklabco/stave/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/yaklabco/stave/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/yaklabco/stave/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/yaklabco/stave/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/yaklabco/stave/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/yaklabco/stave/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/yaklabco/stave/compare/v0.3.4...v0.4.0
[0.3.4]: https://github.com/yaklabco/stave/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/yaklabco/stave/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/yaklabco/stave/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/yaklabco/stave/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/yaklabco/stave/compare/v0.2.8...v0.3.0
[0.2.8]: https://github.com/yaklabco/stave/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/yaklabco/stave/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/yaklabco/stave/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/yaklabco/stave/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/yaklabco/stave/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/yaklabco/stave/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/yaklabco/stave/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/yaklabco/stave/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/yaklabco/stave/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/yaklabco/stave/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/yaklabco/stave/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/yaklabco/stave/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/yaklabco/stave/releases/tag/v0.1.0
