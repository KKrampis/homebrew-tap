# KKrampis Homebrew tap

Homebrew packages for my apps. Mac apps are casks and terminal tools are formulae.

```sh
brew install kkrampis/tap/mbox-tui
brew install --cask kkrampis/tap/mbox-reader
brew upgrade                   # later: picks up new versions of everything
```

Since Homebrew 6, packages from third-party taps must be trusted. Installing by the full name (as above) trusts
just that package. To use short names (`brew install mbox-tui`), trust the tap once:
`brew tap kkrampis/tap && brew trust kkrampis/tap`.

<!-- apps:start -->
| App | Type | Version | Install |
| --- | --- | --- | --- |
| [mbox-tui](https://github.com/KKrampis/mbox-reader/blob/tui/tui/README.md) | Terminal (formula) | 0.1.0 | `brew install kkrampis/tap/mbox-tui` |
| [Mbox Reader](https://github.com/KKrampis/mbox-reader) | Mac app (cask) | — (no release yet) | `brew install --cask kkrampis/tap/mbox-reader` |
| [Claude Folders](https://github.com/KKrampis/claude-folders) | Mac app (cask) | — (no release yet) | `brew install --cask kkrampis/tap/claude-folders` |
| [AI Search](https://github.com/KKrampis/AI-search) | Mac app (cask) | — (no release yet) | `brew install --cask kkrampis/tap/ai-search` |
<!-- apps:end -->

The Mac apps are not signed with an Apple Developer ID. Each cask clears the macOS quarantine flag after
installing, so the apps open normally. Everything is GPL-3.0-or-later and provided as-is for educational and
hobbyist use. See each app's repository.

## How this tap stays up to date

Nobody edits the `.rb` files by hand. [`apps.json`](apps.json) lists each app: its repository, the release tag
prefix and the name pattern of each download. Once a day, [`update.yml`](.github/workflows/update.yml) runs
[`scripts/update.py`](scripts/update.py), which:

1. reads each app's newest published GitHub release (tags `v*` for the desktop apps, `tui-v*` for mbox-tui);
2. if the version is newer than the one in `Formula/` or `Casks/`, rewrites that file with the new version, URLs
   and sha256 sums (taken from GitHub's asset digests);
3. refreshes the table above, commits, and runs [`test.yml`](.github/workflows/test.yml), which runs `brew style`,
   `brew audit` and a real install of every formula and cask on macOS (and of the formulae on Linux).

This needs no secrets: the tap only reads public releases and writes to itself with the workflow's own token.
To publish a new version of an app, release it in its own repository (bump its version and push). The tap
follows within a day, or straight away if you run *Update formulae and casks* from the Actions tab.

### Adding an app

Add an entry to `apps.json` (copy an existing one), push, and the update workflow generates its file.
Desktop apps need a universal `.dmg` in their releases; terminal tools need one `.tar.gz` per platform,
containing the binary.

```sh
scripts/update.py --dry-run   # see what would change
scripts/update.py --force     # regenerate every file
```
