# dotfiles

This repository contains all the configuration files I use on daily basis.

## How to use it

Do not copy configuration files to its target locations. Create a symbolic link to the files instead:

```bash
ln -sf $HOME/dotfiles/tmux.conf $HOME/.tmux.conf
ln -sf $HOME/dotfiles/vimrc $HOME/.vimrc
ln -sf $HOME/dotfiles/gitconfig $HOME/.config/git/config
```
