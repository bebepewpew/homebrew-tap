# homebrew-tap

Homebrew tap for [bebepewpew](https://github.com/bebepewpew)'s tools.

```sh
brew tap bebepewpew/tap
brew install <formula>
```

`brew tap bebepewpew/tap` needs no URL: Homebrew maps `user/name` to
`github.com/user/homebrew-name`, which is this repository. If a formula's name
is ambiguous on your machine, name it in full: `bebepewpew/tap/<formula>`.

## Formulae

| Formula | Platforms | What it is |
| --- | --- | --- |
| `quotabar` | macOS | Quota monitor for the Codex, Claude Code and Gemini CLIs — [bebepewpew/quotabar](https://github.com/bebepewpew/quotabar) |

### quotabar

Builds from source on purpose. A downloaded Mach-O that Apple has not notarized
picks up the `com.apple.quarantine` attribute, and Gatekeeper blocks it on first
run; a binary compiled on the installing machine never carries that attribute.
The trade-off is a build dependency: Xcode 16 or later, for the Swift 6
toolchain.

macOS only. On Linux, install the `.deb`, the `.rpm` or the static tarball from
the [QuotaBar releases](https://github.com/bebepewpew/quotabar/releases) instead.

## Formulae here are generated

A formula's `url` and `sha256` — and usually the whole file — are written by the
release workflow of the project it packages. Those workflows keep the formula
under review in their own repository, where its `install` and `test` blocks sit
behind branch protection, and render it here after installing and testing it on
a macOS runner. So a release cannot publish a formula that does not build, and
**edits made directly here are overwritten by the next release of that project.**

For `quotabar` the reviewed source is
[`packaging/homebrew/quotabar.rb`](https://github.com/bebepewpew/quotabar/blob/main/packaging/homebrew/quotabar.rb).

Every push, pull request and weekly run re-verifies **every** formula in
`Formula/` with `brew audit --online`, `brew audit --strict`,
`brew install --build-from-source` and `brew test`. The list is discovered from
the directory rather than hardcoded, so a new tool is covered the day it lands.

Issues and pull requests belong on the project repository a formula packages,
not here.
