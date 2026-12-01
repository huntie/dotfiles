# Homebrew (macOS)

Packages managed with [Homebrew](https://brew.sh/). Each Brewfile is the full list for one kind of machine:

- `Brewfile`: A full Mac, the default.
- `Brewfile.mac-worker`: A managed dev worker Mac, with minimal apps and a headless Android SDK.

## Installation

    brew bundle                               # Full Mac
    brew bundle --file=Brewfile.mac-worker    # Worker

See [bundle [subcommand]](https://docs.brew.sh/Manpage#bundle-subcommand).

Note: Run `brew bundle` only to set up a new machine. On an existing machine, install packages added to its Brewfile individually with `brew install`. A package both kinds of machine need goes in both files.
