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

1. Install [Homebrew](https://brew.sh), then the tools this config expects:

   ```sh
   brew install stow fzf neovim tmux gh
   brew install --cask nikitabobko/tap/aerospace
   ```

2. Install [mise](https://mise.jdx.dev) (it installs to `~/.local/bin/mise`):

   ```sh
   curl https://mise.run | sh
   ```

3. Clone and link. Create `~/.config` first so Stow links each app's folder
   inside it instead of replacing `~/.config` itself with a link:

   ```sh
   git clone git@github.com:jduffy3/.dotfiles.git ~/Developer/jduffy3/.dotfiles
   mkdir -p ~/.config
   cd ~/Developer/jduffy3/.dotfiles && stow --dotfiles -t ~ .
   ```

   Stow refuses to overwrite existing files. Move any conflicting files it
   reports (e.g. a default `~/.zshrc`) out of the way and run it again.

4. Install Oh My Zsh without letting it replace the linked `~/.zshrc`:

   ```sh
   RUNZSH=no KEEP_ZSHRC=yes sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
   ```

5. Install the global tools from `dot-config/mise/config.toml`:

   ```sh
   mise install
   ```

Open a new terminal to load everything.

## Day to day

- Edit files in `~/Developer/jduffy3/.dotfiles`; the links mean changes apply immediately.
- After adding a new file or folder, run `stow --dotfiles -t ~ .` again from the
  repo to link it.
- Change a global tool version with `mise use -g <tool>@<version>`. It writes to
  `dot-config/mise/config.toml`, so commit the change.
- Projects pick their own versions from `mise.toml` or `.tool-versions`.
