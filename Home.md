# Installation

```
git clone --separate-git-dir=$HOME/.dotfiles https://github.com/imba3r/dotfiles.git $HOME/dotfiles-tmp
cp -ir $HOME/dotfiles-tmp/* $HOME/
dotfiles config status.showUntrackedFiles no
```
Then do the following:
1. Install scripts to `/usr/local/bin`
2. Copy ssh keys to `.ssh` (with correct permissions)
3. Copy keepassx database and credentials file to `~/.passwords.kdbx` and `~/.passwords.kdbx.credentials`
4. Copy / link wallpaper to `~/.wallpaper`.