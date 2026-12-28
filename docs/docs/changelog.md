---
id: changelog
title: Changelog
---

## [Unreleased](https://github.com/lets-cli/lets/releases/tag/v0.0.X)

* `[Fixed]` Restore `--help` and `-h` forwarding for project commands. Use `lets help <command>` to see the help text without running the command. Invalid command options now fail before the `init` and `after` scripts run.

## [0.0.64](https://github.com/lets-cli/lets/releases/tag/v0.0.64)

* `[Changed]` **Breaking.** Commands run in the directory `lets` was invoked from, whatever config was loaded and wherever that config lives. In `0.0.63` they ran in the config file's directory instead, which changed behaviour for `lets -c some/dir/lets.yaml` and for running `lets` from a subdirectory of a project. See [Where commands run](/docs/where_commands_run).
* `[Changed]` **Breaking.** Everything a command reads or runs now resolves against a single directory — the command's working dir, which is the root dir unless the command sets `work_dir`. This covers `cmd`, `checksum` file paths, `env_file` paths and `env.sh` scripts. Previously these disagreed: `checksum` and `env_file` resolved against the config directory while `env.sh` ran in the invocation directory, so the same filename in one command definition could mean two different directories.
* `[Changed]` **Breaking.** `.lets/` is created in the root dir rather than next to the config file, so persisted checksums stay paired with the files they were computed from.
* `[Changed]` A remote config that declares a local `mixins` path now fails with an explicit error instead of silently resolving it against the invocation directory. Remote configs can only mix in URLs.
* `[Changed]` `LETS_CONFIG_DIR` at command runtime is the config file's real directory for remote configs too (the local cache directory); previously it reported the invocation directory. Use `$PWD` for the root dir.
* `[Fixed]` `work_dir` no longer resolves inconsistently with the rest of the command: relative paths resolve against the root dir, and `work_dir` now also moves `checksum`, `env_file` and `env.sh` resolution.
* `[Fixed]` A remote config whose `RemoteSource` was only recorded after parsing meant remote-specific mixin handling never applied during load.
* `[Changed]` Group and delay Dependabot version updates, enable updates for docs and examples, and validate those projects in pull request CI.
* `[Fixed]` Restore the documentation and Python example builds after dependency updates.

## [0.0.63](https://github.com/lets-cli/lets/releases/tag/v0.0.63)

* `[Added]` Add `update` as an alias for `lets self upgrade`.
* `[Added]` Add `checksum.files`, `checksum.sh`, and `checksum.persist` command checksum syntax while keeping the old checksum format compatible.
* `[Added]` Add `lets self upgrade --pre` to opt into upgrading to the latest prerelease.
* `[Added]` Add `lets self fix` config migration command with `--dry-run` preview output for deprecated checksum syntax.
* `[Fixed]` Keep download progress indicators from intercepting Ctrl-C during `lets self upgrade`.
* `[Fixed]` Make checksum calculation respect command-level `work_dir` overrides.
* `[Fixed]` Restore the release checkout after the GoReleaser dry run so prerelease publishing does not fail on a dirty `go.mod`.

## [0.0.62](https://github.com/lets-cli/lets/releases/tag/v0.0.62)

* `[Changed]` Prerelease tags (e.g. `v0.0.62-rc1`) are no longer published to the Homebrew tap `lets` formula or AUR; they are published to a new opt-in `lets-beta` formula instead (`brew install lets-cli/tap/lets-beta`).
* `[Fixed]` `source <(lets completion -s zsh)` no longer hangs: skip terminal background-color detection when lets runs outside the terminal's foreground process group (e.g. inside process substitution), where the query would suspend the process with SIGTTIN/SIGTTOU.
* `[Fixed]` Add spacing between the `EXAMPLES` help title and its examples.
* `[Fixed]` Align styled error output to the left while preserving the padded error badge.
* `[Docs]` Convert design specs into ADRs.
* `[Refactoring]` Rename the internal download progress package to progressbar.
* `[Added]` Show interactive download progress for `lets self upgrade`. Issue [#367](https://github.com/lets-cli/lets/issues/367)
* `[Changed]` Unify terminal detection across the CLI; Cygwin/MSYS terminals are no longer treated as interactive (drops the direct `mattn/go-isatty` dependency).
* `[Added]` Add `lets self config path` and `lets self config edit` for user settings. Issue [#370](https://github.com/lets-cli/lets/issues/370)
* `[Added]` Show interactive download progress for remote configs and remote mixins. Issue [#360](https://github.com/lets-cli/lets/issues/360)
* `[Fixed]` Make `--no-cache` re-download remote mixins for local and remote configs. Issue [#365](https://github.com/lets-cli/lets/issues/365)
* `[Added]` Remote config support: `lets -c https://url` downloads and caches config to `~/.config/lets/remote-configs/`. Use `--no-cache` to force re-download.
* `[Added]` Add `lets self skills` commands to show, install, and update the bundled lets agent skill.
* `[Docs]` Document the bundled lets Agent Skill and link it from the config reference.
* `[Changed]` Expand the bundled lets agent skill with config authoring guidance.
* `[Fixed]` Make root and `self` help paths delegate through Cobra help handling, and allow `--version` without requiring config.
* `[Changed]` Add breathing room between the `USAGE` heading and its usage block in help output.
* `[Refactoring]` Use Go 1.26 `errors.AsType` for type-safe error unwrapping.
* `[Testing]` Add golden-file tests for help and error rendering in `internal/cmd`, replacing bats format checks with snapshot comparisons.
* `[Added]` Add a `theme` user setting with `default`, `ansi`, and `synthwave` themes for lets help and styled error output.
* `[Fixed]` zsh completion now handles root flags before command names, including `-c/--config`, and no longer emits `command -c not declared in config` while completing commands.
* `[Fixed]` zsh completion now treats `--` as the end of root flags and ignores non-flag command tokens when probing config validity.

## [0.0.61](https://github.com/lets-cli/lets/releases/tag/v0.0.61)

* `[Changed]` Install script now installs to `$HOME/.lets/bin`, exposes `lets` through a user PATH symlink, and stops on old non-Homebrew `/usr/local/bin/lets` installs. Issue [#121](https://github.com/lets-cli/lets/issues/121)
* `[Fixed]` Prevent `lets self upgrade` from overwriting Homebrew-managed installs. Issue [#338](https://github.com/lets-cli/lets/issues/338)
* `[Fixed]` `lets self upgrade` now updates symlink targets and refuses common system-managed install paths.
* `[Fixed]` Replace the released `go.mod` docopt override with a direct fork dependency so `go install github.com/lets-cli/lets/cmd/lets@version` works again.
* `[Docs]` Add a `Build from source` section to the installation guide with `go install` examples.

## [0.0.60](https://github.com/lets-cli/lets/releases/tag/v0.0.60)

* `[Dependency]` update go to `1.26`
* `[Added]` Show similar command suggestions on typos.
* `[Changed]` Exit code 2 on unknown command.
* `[Added]` Expose `LETS_OS` and `LETS_ARCH` environment variables at command runtime.
* `[Removed]` Drop deprecated `eval_env` directive. Use `env` with `sh` execution mode instead.
* `[Added]` When a command or its `depends` chain fails, print an indented tree to stderr showing the full chain with the failing command highlighted
* `[Changed]` Format command failure output as a logger-prefixed `command failed:` block followed by the dependency tree, while preserving the final status line such as `lets: exit status 1`.
* `[Added]` Support `env_file` in global config and commands. File names are expanded after `env` is resolved, and values loaded from env files override values from `env`.
* `[Changed]` Migrate the LSP YAML parser from the CGO-based tree-sitter bindings to pure-Go [`gotreesitter`](https://github.com/odvcencio/gotreesitter), removing the C toolchain requirement from normal builds and release packaging.
* `[Refactoring]` Move CLI startup flow from `cmd/lets/main.go` into `internal/cli/cli.go`, keeping `main.go` as a thin launcher.
* `[Added]` Add `lets self doc` command to open the online documentation in a browser.
* `[Added]` Show background update notifications for interactive sessions, with Homebrew-aware guidance and `LETS_CHECK_UPDATE` opt-out.
* `[Changed]` Centralize the `lets:` log prefix in the formatter and render debug messages in blue.
* `[Added]` Add user settings in `~/.config/lets/config.yaml` for lets behavior such as `no_color` and `upgrade_notify`, with env variables still taking precedence.
* `[Fixed]` Resolve `go to definition` from YAML merge aliases such as `<<: *test` to the referenced command in `lets self lsp`.
* `[Fixed]` Resolve `go to definition` from command references such as `ref: build` to the referenced command in `lets self lsp`.
* `[Added]` Load local mixin files into LSP storage and command index so mixin commands are available for navigation.
* `[Changed]` Replace the top-level `--upgrade` flag with the `lets self upgrade` command.
* `[Fixed]` Return a normal parse error when a local mixin contains malformed YAML instead of crashing.

## [0.0.59](https://github.com/lets-cli/lets/releases/tag/v0.0.59)

* `[Fixed]` Fixed indentation issues for long commands in help output. Command names are now properly padded for consistent alignment.
* `[Refactoring]` Refactored `maxCommandNameLen` to use `slices.MaxFunc` with proper handling for empty command lists.

## [0.0.58](https://github.com/lets-cli/lets/releases/tag/v0.0.58)

* `[0Added]` `group` directive for commands. Organize commands into groups for better readability in help output. See [config reference for group](/docs/config#group).

  ```yaml
  commands:
    build:
      group: Development
      cmd: npm run build

    test:
      group: Development
      cmd: npm test

    deploy:
      group: Operations
      cmd: ./deploy.sh
  ```

## [0.0.57](https://github.com/lets-cli/lets/releases/tag/v0.0.57)

* `[Dependency]` update go to `1.24`
* `[Added]` support custom top-level keywords that start with `x-`
* `[Added]` check for invalid top-level keywords during config parsing
* `[Added]` support YAML aliases in `env` - env will be merged aliases mapping

## [0.0.56](https://github.com/lets-cli/lets/releases/tag/v0.0.56)

This tag is not released due to build issues

## [0.0.55](https://github.com/lets-cli/lets/releases/tag/v0.0.55)

* `[Added]` `lets self` command that is ment to be a new home for all lets own commands such as `completions` (soon) or `lsp`
* `[Added]` `lets self lsp` command that starts built-in `lsp` server with go to definition support and completions
* [`Development`] Since `lsp` implementation uses  `https://tree-sitter.github.io` (C library with go bindings) as a internal parser `lets` now build with `CGO_ENABLED=1`. If you are building on local machine, you do not have to specify `CGO_ENABLED` env variable. But you may have to install some build system dependencies in case compilatino fails.
* `[CI]` reworked release pipeline now supports go cross compilation
* `[Improvment]` split commands in help message into `Commands` and `Internal commands`
* `[Dependency]` update go to `1.23`
* `[Dependency]` update goreleaser to `1.63.x`
* `[Dependency]` update golangci-lint to `2.x` (also applied some lint fixes across codebase)

## [0.0.54](https://github.com/lets-cli/lets/releases/tag/v0.0.54)

* `[Fixed]` `lets --init` now properly creates `lets.yaml`. Issue [#263](https://github.com/lets-cli/lets/issues/263)
* `[Dependency]` update go to `1.22`
* `[Fixed]` ensure `init` script does not get called twice. Issue [#256](https://github.com/lets-cli/lets/issues/256)
* `[Fixed]` do not fail if `sh` in env is empty. Issue [#235](https://github.com/lets-cli/lets/issues/235)
* `[Fixed]` support `arm64` in `lets --upgrade`. Issue [#254](https://github.com/lets-cli/lets/issues/254)

## [0.0.53](https://github.com/lets-cli/lets/releases/tag/v0.0.53)

* `[Fixed]` change `SHELL` env to `LETS_SHELL` because setting system variable `SHELL` to just `bash` without full path to binary cases and error in some cases.

## [0.0.52](https://github.com/lets-cli/lets/releases/tag/v0.0.52)

* `[Dependency]` update and pin goreleaser

## [0.0.51](https://github.com/lets-cli/lets/releases/tag/v0.0.51)

* `[Fixed]` `-E` flag now overrides env not only when env variable already declared in command's `env`, but also it overrides env variables that declared in global `env`. Also it sets env variable even if no env variable was declared either in global or command's `env`.

## [0.0.50](https://github.com/lets-cli/lets/releases/tag/v0.0.50)

* `[Dependency]` upgrade cobra to 1.6.0
* `[Dependency]` upgrade logrus to 1.9.0
* `[Fixed]` Removed builtin `--help` flag for subcommands. Now using `--help` will pass this flag to underlying `cmd` script.
* `[Added]` Add `--debug` (`-d`) debug flag. It works same as `LETS_DEBUG=1` env variable. It can be specified as `-dd` (or `LETS_DEBUG=2`). Lets then prints more verbose logs. Also debug logs are nicer now.
* `[Added]` Add `--config` `-c` flag. It works same as `LETS_CONFIG=<path to lets file>` env variable.
* `[Added]` `LETS_CONFIG` env variable now present at command runtime, and contains lets config filename. Default is `lets.yaml`.
* `[Added]` `LETS_CONFIG_DIR` env variable now present at command runtime, and contains absolute path to dir where lets config found.
* `[Added]` `LETS_COMMAND_WORKDIR` env variable now present at command runtime, and contains absolute path to dir where `command.work_dir` points.
* `[Added]` Add `init` directive to config. It is a script that will be executed only once before any other commands. It differs from `before` in a way that `before` is a script that is prepended to each command's script and thus will be execured every time a command executes. See [config reference for init](/docs/config#init)
* `[Refactoring]` Config parsing is reimplemented using `UnmarhallYAML`. This ends up in reduced size and complexity of parsing code.
* `[Refactoring]` `Command` now is clonable and this opened a possibility to reimplement `ref`, `depends` as map and `--no-depends` - now we clone a command and modify a brand new struct instead of mutating the same command (which was not safe).
* `[Refactoring]` `Command.Cmd` script was replaced with `Cmds` struct which represents a list of `Cmd`. This allowed generalizing so-called cmd-as-map into a list of commands that will be executed in parallel (see `Executor.executeParallel`).
* `[Refactoring]` Error reporting has changed in some places and if one is depending on particular error messages it will probably reak.
* `[Refactoring]` Simplified `Executor` by extracting commands filtering by `--only` and `--exclude` flags into `subcommand.go`.
* `[Added]` Command short syntax. See [config reference for short syntax](/docs/config#short-syntax). Example:

  Before:

  ```yaml
  commands:
    hello:
      cmd: echo Hello
  ```

  After:

  ```yaml
  commands:
    hello: echo Hello
  ```

* `[Added]` If command starts with `_` it is considered *hidden* and will not be printed in help message unless `--all` root flag is provided.
* `[Changed]` Improved rendering of `description` directive. When used in `lets help` usage message the text will be stripped to 120 chars and only text up to first `\n` will be taken. Thus help message will be rendered cosnsistently in width. It is still possible to have a lot of text in `description` and all this text will be used in `lets help [command]` help message. See [config reference for how help messages works](/docs/config#description)

## [0.0.49](https://github.com/lets-cli/lets/releases/tag/v0.0.49)

* `[Added]` remote mixins `experimental` support. See [config](/docs/config#remote-mixins-experimental) for more details.

## [0.0.48](https://github.com/lets-cli/lets/releases/tag/v0.0.48)

* `[Added]` `--no-depends` global option. Lets will skip `depends` for running command

  ```shell
  lets --no-depends run
  ```

## [0.0.47](https://github.com/lets-cli/lets/releases/tag/v0.0.47)

* `[Added]` completion for command options
* `[Dependency]` use fork of docopt.go with extended options parser

## [0.0.45](https://github.com/lets-cli/lets/releases/tag/v0.0.45)

* `[Fixed]` **`Breaking change`** Fix duplicate files for checksum.
  This will change checksum output if the same file has been read multiple times.
* `[Fixed]` Fix parsing for ref args when declared as string.
* `[Added]` ref `args` can be a list of string

## [0.0.44](https://github.com/lets-cli/lets/releases/tag/v0.0.44)

* `[Fixed]` Run ref declared in `depends` directive.

## [0.0.43](https://github.com/lets-cli/lets/releases/tag/v0.0.43)

* `[Noop]` Same as 0.0.42, deployed by accident.

## [0.0.42](https://github.com/lets-cli/lets/releases/tag/v0.0.42)

* `[Fixed]` Fixed publish to `aur` repository.

## [0.0.41](https://github.com/lets-cli/lets/releases/tag/v0.0.41)

* `[Fixed]` Tried to fixe publish to `aur` repository.

## [0.0.40](https://github.com/lets-cli/lets/releases/tag/v0.0.40)

* `[Added]` Allow override command arguments and env when using command in `depends`

   See example [in config docs](/docs/config#override-arguments-in-depends-command)

* `[Added]` Validate if commands declared in `depends` actually exist.
* `[Refactoring]` Refactored `executor` package, implemented `Executor` struct.
* `[Added]` Support `NO_COLOR` env variable to disable colored output. See [no-color.org](https://no-color.org/)
* `[Added]` `LETS_COMMAND_ARGS` - will contain command's positional args. [See config](/docs/env#default-environment-variables).

  Also, special bash env variables such as `"$@"` and `"$1"` etc. now available inside `cmd` script and work as expected.
* `[Added]` `work_dir` directive for command. See [config](/docs/config#work_dir)
* `[Added]` `shell` directive for command. See [config](/docs/config#shell-1)
* `[Added]` `--init` flag. Run `lets --init` to create new `lets.yaml` with example command
* `[Refactoring]` updated `bats` test framework and adjusted all bats tests
* `[Added]` `ref` directive to `command`. Allows to declare existing command with predefined args [See config](/docs/config#ref).
* `[Added]` `sh` and `checksum` execution modes for global level `env` and command level `env` [See config](/docs/config#env).
  `eval_env` is deprecated now, since `env` with `sh` execution mode does exactly the same

## [0.0.33](https://github.com/lets-cli/lets/releases/tag/v0.0.33)

* `[Added]` Allow templating in command `options` directive [docs](/docs/advanced_usage#command-templates)

## [0.0.32](https://github.com/lets-cli/lets/releases/tag/v0.0.32)

* `[Fixed]` Publish lets to homebrew

## [0.0.30](https://github.com/lets-cli/lets/releases/tag/v0.0.30)

* `[Added]` Build `lets` for `arm64 (M1)` arch
* `[Deleted]` Drop `386` arch builds
* `[Added]` Publish `lets` to homebrew
* `[Added]` `--upgrade` flag to make self-upgrades

## 0.0.29

* `[Added]` `after` directive to command.
  It allows to run some script after main `cmd`

  ```yaml
  commands:
    run:
      cmd: docker-compose up redis
      after: docker-compose stop redis
  ```

* `[Added]` `before` global directive to config.
  It allows to run some script before each main `cmd`

  ```yaml
  before: |
    function @docker-compose() {
      docker-compose --log-level ERROR $@
    }

  commands:
    run:
      cmd: @docker-compose up redis
  ```

* `[Added]` ignored minixs
  It allows to include mixin only if it exists - otherwise lets will ignore it.
  Useful for git-ignored files.

  Just add `-` prefix to mixin filename

  ```yaml
  mixins:
    - -my.yaml

  commands:
    run:
      cmd: docker-compose up redis
  ```

## 0.0.28

* `[Fixed]` Added environment variable value coercion.

  ```yaml
  commands:
    run:
      env:
        VERBOSE: 1
      cmd: docker-compose up
  ```

  Before 0.0.28 release this config vas invalid because `1` was not coerced to string `"1"`. Now it works as expected.

## 0.0.27

* `[Added]` `-E` (`--env`) command-line flag. It allows to set(override) environment variables for a running command.
  Example:

  ```bash
  # lets.yaml
  ...
  commands:
    greet:
      env:
        NAME: Morty
      cmd: echo "Hello ${NAME}"
  ...

  lets -E NAME=Rick greet
  ```

* Changed behavior of `persist_checksum` at first run. Now, if there was no checksum and we just calculated a new checksum, that means checksum has changed, hence `LETS_CHECKSUM_CHANGED` will be `true`.
