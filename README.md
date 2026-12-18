# dotfiles
Tailored for me, use at your own risks

## Install

The repo *is* the home directory: files live at their real paths and
`.gitignore` is `*`, so new files have to be added with `git add -f`.

```sh
cd ~
git init
git remote add origin https://github.com/aperfectcypher/dotfiles.git
git fetch origin
git checkout -f -t origin/master   # overwrites existing dotfiles of the same name
~/bin/dotfiles-bootstrap
```

## Bootstrap

`~/bin/dotfiles-bootstrap` installs what the dotfiles expect but do not ship:

- **oh-my-zsh**, cloned into `~/.oh-my-zsh` (the upstream installer is not used,
  so `~/.zshrc` is left alone and the login shell is not changed)
- the **spaceship-prompt** submodule (`git submodule update --init`)
- **eza**, which `ls` is aliased to, through pacman, apt, dnf, zypper, apk or brew,
  falling back to `cargo install eza`. It uses `sudo` when not run as root.

It is idempotent: run it again at any time and it skips whatever is already in
place. Pass `--no-eza` to skip the eza step.

Afterwards, if needed:

```sh
chsh -s "$(command -v zsh)"   # make zsh the login shell
touch ~/.no-tmux-autostart    # don't start tmux automatically on this host
```

Machine-specific git settings go in `~/.gitconfig.local` (untracked).
