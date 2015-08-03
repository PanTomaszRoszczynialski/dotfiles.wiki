## Welcome to the dotfiles wiki!

### howto, whatto

- symlink what system uses with .dotfiles contents:

        $ mv .vimrc .dotfiles/vimrc
        $ ln -s .dotfiles/vimrc .vimrc

- after cloning just do:

        git submodule init
        git submodule update

- to add new module
  
        git submodule add git@git vim/bundle/module_name