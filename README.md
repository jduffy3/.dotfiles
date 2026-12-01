# dotfiles

macOS config for zsh, Neovim, tmux, AeroSpace, git, gh and mise, linked into
`$HOME` with [GNU Stow](https://www.gnu.org/software/stow/).

## What's here

| Repo path                | Linked to             | Notes                                          |
| ------------------------ | --------------------- | ---------------------------------------------- |
| `dot-zshrc`              | `~/.zshrc`            | Oh My Zsh (no plugins), aliases, fzf, mise     |
| `dot-zprofile`           | `~/.zprofile`         | Homebrew env, `~/.local/bin` on `PATH`         |
| `dot-gitconfig`          | `~/.gitconfig`        |                                                |
| `dot-gitignore`          | `~/.gitignore`        | global git ignores (`core.excludesfile`)       |
| `dot-config/nvim`        | `~/.config/nvim`      | based on kickstart.nvim                        |
| `dot-config/tmux`        | `~/.config/tmux`      |                                                |
| `dot-config/aerospace`   | `~/.config/aerospace` |                                                |
| `dot-config/gh`          | `~/.config/gh`        |                                                |
| `dot-config/mise`        | `~/.config/mise`      | global tool versions (`mise use -g` edits it)  |

Files are named `dot-<name>` and Stow's `--dotfiles` flag links them as
`.<name>`. `.stow-local-ignore` keeps repo files such as this README out of
`$HOME`.

## Setup on a new Mac

The [dev-setup](https://github.com/jduffy3/dev-setup) Ansible playbook does
the whole setup: it installs the Homebrew packages, clones this repo to
`~/Developer/jduffy3/.dotfiles`, links it with Stow, installs Oh My Zsh, and
installs mise and the tools in `dot-config/mise/config.toml`. See its README.

## Day to day

- Edit files in `~/Developer/jduffy3/.dotfiles`; the links mean changes apply immediately.
- After adding a new file or folder, run `stow --dotfiles -t ~ .` again from the
  repo to link it.
- Change a global tool version with `mise use -g <tool>@<version>`. It writes to
  `dot-config/mise/config.toml`, so commit the change.
- Projects pick their own versions from `mise.toml` or `.tool-versions`.
