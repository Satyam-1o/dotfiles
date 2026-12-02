# dotfiles

My Linux rice — niri on CachyOS. Configs live here as [stow](https://www.gnu.org/software/stow/)-compatible
packages; each one is symlinked into place, so editing the real config edits the repo.

## Layout

| Package     | Symlinked to                     |
| ----------- | -------------------------------- |
| `niri/`     | `~/.config/niri`                 |
| `kitty/`    | `~/.config/kitty`                |
| `alacritty/`| `~/.config/alacritty`            |
| `fish/`     | `~/.config/fish`                 |
| `nvim/`     | `~/.config/nvim`                 |
| `btop/`     | `~/.config/btop`                 |
| `fastfetch/`| `~/.config/fastfetch`            |
| `rofi/`     | `~/.config/rofi`                 |
| `noctalia/` | `~/.config/noctalia`             |
| `shell/`    | `~/.bashrc`, `~/.zshrc`, …       |
| `git/`      | `~/.gitconfig`                   |

## Usage

Commit and push after changing anything:

```bash
cd ~/dotfiles
git add -A && git commit -m "update" && git push
```

## Restore on a new machine

```bash
git clone git@github.com:Satyam-1o/dotfiles.git ~/dotfiles
cd ~/dotfiles
stow -t ~ niri kitty alacritty fish nvim btop fastfetch rofi noctalia shell git
```

No stow? Add the package dir contents manually, e.g. `ln -s ~/dotfiles/niri/.config/niri ~/.config/niri`.

## Secrets

API keys and machine-local state are git-ignored on purpose
(`fish/.config/fish/conf.d/tokenharbor.fish`, `fish_variables`, …).
Never commit them — recreate them locally instead.