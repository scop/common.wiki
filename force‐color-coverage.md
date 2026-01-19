Checking which env var affects a tool can be a bit of a chore.
One can always run some GitHub actions with various environment variables
set or not to see their effect, and better to eventually do that to make sure.
But at least on Linux, locally using `nohup env FOO=BAR tool ...`
followed by `cat nohup.nout` seems to work reasonably well.

| Tool | Environment variable | Notes
|:-----|:---------------------|:-----
| cargo | `CARGO_TERM_COLOR` | <https://doc.rust-lang.org/cargo/reference/config.html#termcolor>
| dprint | - | Colorizes based on something internally, or maybe there is no scenario where color would be _off_ (as of 0.51.1)?
| grep | - | No environment variable available (`GREP_COLORS` sets _which_ colors, but that's not enough)
| mise | `CLICOLOR_FORCE` | <https://mise.jdx.dev/faq.html#how-do-i-disable-force-cli-color-output>
| pre-commit | `PRE_COMMIT_COLOR` | <https://pre-commit.com/#command-line-interface>
| prek | `CLICOLOR_FORCE` | Through <https://github.com/owo-colors/owo-colors> -> <https://github.com/zkat/supports-color>; seems as if `FORCE_COLOR` would work too based on reading sources, but as of prek 0.2.27, it does not
| ripgrep | - | No specific environment variable available (`RIPGREP_CONFIG_PATH` could be used, but it's too BFG), uses <https://github.com/BurntSushi/termcolor>, related issue <https://github.com/BurntSushi/termcolor/issues/41>
| rumdl | `CLICOLOR_FORCE` | Through <https://crates.io/crates/colored>
| rustfmt | - | No environment variable available
| rustup | `RUSTUP_TERM_COLOR` | <https://rust-lang.github.io/rustup/environment-variables.html#environment-variables>
| shellcheck | - | No environment variable available, related issue/PR <https://github.com/koalaman/shellcheck/pull/2352>
| shfmt | `FORCE_COLOR`
| [uv](https://docs.astral.sh/uv/) | `CLICOLOR_FORCE` | Seems as if `FORCE_COLOR` would work too based on reading sources, but as of uv 0.9.24, it does not