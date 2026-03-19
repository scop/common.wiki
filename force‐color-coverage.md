Checking which env var affects a tool can be a bit of a chore.
One can always run some GitHub actions with various environment variables
set or not to see their effect, and better to eventually do that to make sure.
But at least on Linux, locally using `nohup env FOO=BAR tool ...`
followed by `cat nohup.out` seems to work reasonably well.

See also the libraries/software supporting lists at <https://force-color.org>

| Tool | Environment variable | Notes
|:-----|:---------------------|:-----
| [apt](https://salsa.debian.org/apt-team/apt) | - | No environment variable available
| [aqua](https://aquaproj.github.io) | - (,`AQUA_LOG_COLOR`) | <https://aquaproj.github.io/docs/reference/config/log-color/>, but not necessary, enabled by default through <https://github.com/lmittmann/tint#automatically-enable-colors>
| [black](https://black.readthedocs.io) | - | No environment variable available
| [cargo](https://doc.rust-lang.org/cargo/) | `CARGO_TERM_COLOR` | <https://doc.rust-lang.org/cargo/reference/config.html#termcolor>
| [committed](https://github.com/crate-ci/committed) | `CLICOLOR_FORCE` | Through some dependency
| [composer](https://getcomposer.org) | - | No environment variable available
| [dprint](https://dprint.dev) | - | Colorizes based on something internally, or maybe there is no scenario where color would be _off_ (as of 0.51.1)?
| [docker build](https://docs.docker.com/build/) | - | `BUILDKIT_PROGRESS=tty` would make colors possible, but modifies the output to non-CI friendly (if it works in the first place) <https://docs.docker.com/build/building/variables/#buildkit_progress>
| [gh](https://cli.github.com) | `CLICOLOR_FORCE` | <https://cli.github.com/manual/gh_help_environment>
| [git](https://git-scm.com) | - | `GIT_CONFIG_PARAMETERS='color.ui=always'` could conceivably work, but for some reason does not
| [glab](https://docs.gitlab.com/cli/) | `CLICOLOR_FORCE` | Through <https://github.com/charmbracelet/lipgloss> -> <https://github.com/charmbracelet/colorprofile>
| [gotestsum](https://github.com/gotestyourself/gotestsum) | (many) | Automatically [detects from various CI variables](https://github.com/gotestyourself/gotestsum/blob/06f60b3249917ddd1a04c8e2586116d1a87bc67c/cmd/main.go#L238-L270), does not need help
| [grep](https://www.gnu.org/software/grep/) | - | No environment variable available (`GREP_COLORS` sets _which_ colors, but that's not enough)
| [lefthook](https://lefthook.dev)| `CLICOLOR_FORCE` | <https://lefthook.dev/usage/envs/CLICOLOR_FORCE.html>
| [mago](https://mago.carthage.software) | `FORCE_COLOR` | To appear in > 1.3.0, <https://github.com/carthage-software/mago/commit/c66a9ec520a26bf1f3e02de087ee0c8ee6d9b3bf>
| [mise](https://mise.jdx.dev) | `CLICOLOR_FORCE` | <https://mise.jdx.dev/faq.html#how-do-i-disable-force-cli-color-output>
| [mypy](https://mypy-lang.org) | `FORCE_COLOR` (,`MYPY_FORCE_COLOR`)
| [nox](https://nox.thea.codes) | `FORCE_COLOR` | <https://nox.thea.codes/en/stable/CHANGELOG.html#id12>
| [npm](https://docs.npmjs.com/cli/) | `npm_config_color` (,`NPM_CONFIG_COLOR`) | <https://docs.npmjs.com/cli/v11/using-npm/config#environment-variables>
| [phpcbf](https://github.com/PHPCSStandards/PHP_CodeSniffer/) | - | No environment variable available
| [phpcs](https://github.com/PHPCSStandards/PHP_CodeSniffer/) | - | No environment variable available
| [pip](https://github.com/pypa/pip) | `FORCE_COLOR` | Through <https://github.com/Textualize/rich>
| [pnpm](https://pnpm.io) | `FORCE_COLOR` | Through <https://github.com/chalk/chalk>
| [pre-commit](https://pre-commit.com) | `PRE_COMMIT_COLOR` | <https://pre-commit.com/#command-line-interface>
| [prek](https://github.com/j178/prek) | `CLICOLOR_FORCE` | Through <https://github.com/owo-colors/owo-colors> -> <https://github.com/zkat/supports-color>; seems as if `FORCE_COLOR` would work too based on reading sources, but as of prek 0.2.27, it does not
| [pytest](https://pytest.org) | `FORCE_COLOR` (,`PY_COLORS`) | <https://docs.pytest.org/en/stable/reference/reference.html#envvar-FORCE_COLOR>
| [python](https://python.org) | `FORCE_COLOR` | <https://docs.python.org/3/using/cmdline.html#controlling-color>, various stdlib modules
| [ripgrep](https://github.com/BurntSushi/ripgrep) | - | No specific environment variable available (`RIPGREP_CONFIG_PATH` could be used, but it's too BFG), uses <https://github.com/BurntSushi/termcolor>, related issue <https://github.com/BurntSushi/termcolor/issues/41>
| [rumdl](https://github.com/rvben/rumdl) | `CLICOLOR_FORCE` | Through <https://crates.io/crates/colored>
| [rustfmt](https://github.com/rust-lang/rustfmt) | - | No environment variable available
| [rustup](https://rustup.rs) | `RUSTUP_TERM_COLOR` | <https://rust-lang.github.io/rustup/environment-variables.html#environment-variables>
| [shellcheck](https://github.com/koalaman/shellcheck) | - | No environment variable available, related issue/PR <https://github.com/koalaman/shellcheck/pull/2352>
| [shfmt](https://github.com/mvdan/sh#shfmt) | `FORCE_COLOR`
| [uv](https://docs.astral.sh/uv/) | `CLICOLOR_FORCE` | Seems as if `FORCE_COLOR` would work too based on reading sources, but as of uv 0.9.24, it does not