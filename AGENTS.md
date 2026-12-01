# dotfiles

Personal configuration for macOS and Linux, one directory per tool. This is a public repo: nothing private belongs here.

## Applying changes

- `brew/Brewfile` lists a full Mac and `brew/Brewfile.mac-worker` a managed worker Mac. Each stands alone, so a package both need goes in both.
- Treat the Brewfile for the machine as a reference of what it should have, not a script to replay. Never run `brew bundle` or reinstall from it wholesale on an existing machine; a fresh worker runs `brew bundle --file=brew/Brewfile.mac-worker` once.
- When pulling dotfiles and applying changes, apply only what changed: diff that Brewfile against the previous revision and `brew install` just the newly added packages.
