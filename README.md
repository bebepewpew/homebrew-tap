# homebrew-tap

Homebrew tap for [bebepewpew](https://github.com/bebepewpew)'s tools.

```sh
brew tap bebepewpew/tap
brew install quotabar
```

`brew tap bebepewpew/tap` needs no URL: Homebrew maps `user/name` to
`github.com/user/homebrew-name`, which is this repository.

## Formulae

| Formula | What it is |
| --- | --- |
| `quotabar` | Quota monitor for the Codex, Claude Code and Gemini CLIs — [bebepewpew/quotabar](https://github.com/bebepewpew/quotabar) |

### quotabar

macOS only, and it builds from source on purpose. A downloaded Mach-O that Apple
has not notarized picks up the `com.apple.quarantine` attribute, and Gatekeeper
blocks it on first run; a binary compiled on the installing machine never
carries that attribute. The trade-off is a build dependency: Xcode 16 or later,
for the Swift 6 toolchain.

On Linux, install the `.deb`, the `.rpm` or the static tarball from the
[QuotaBar releases](https://github.com/bebepewpew/quotabar/releases) instead.

## This repository is generated

Each formula's `url` and `sha256` are written by the release workflow of the
project it packages, which pushes here after installing and testing the formula
on a macOS runner — so a release cannot publish a formula that does not build.
Hand edits to those two lines are overwritten by the next release; anything else
in a formula is edited here and survives.

Every push and pull request re-runs `brew audit`, `brew install
--build-from-source` and `brew test` against the formula in that commit.

Issues and pull requests belong on the project repository, not here.
