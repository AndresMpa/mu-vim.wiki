# [Lua Core](https://github.com/AndresMpa/mu-vim#lua-core-version)

As plugin manager [packer](https://github.com/wbthomason/packer.nvim#quickstart), you will also need [Lua language](https://www.lua.org/download.html), also for Windows users packer is available through [choco](https://learn.hashicorp.com/tutorials/packer/get-started-install-cli)

#### Linux

##### Ubuntu (apt)
```
sudo apt-get update && sudo apt-get install packer
```

##### CentOS (yum)
```
sudo yum -y install packer
```

##### Fedora (dnf)
```
sudo dnf -y install packer
```

##### Arch Linux (AUR)
```
yay packer
```

#### macOS
```
brew tap hashicorp/tap
brew install hashicorp/tap/packer
brew upgrade hashicorp/tap/packer
```

#### Windows
```
choco install packer
```

## Optional dependencies

### Search engine

For adding complete support for the search engine:
- [ripgrep](https://github.com/BurntSushi/ripgrep#installation)
- [fd](https://github.com/sharkdp/fd#installation)

#### Linux

##### Ubuntu (apt)
```
sudo apt-get update && sudo apt-get install ripgrep fd-find
```

##### CentOS (yum)
```
sudo yum -y install ripgrep fd
```

##### Fedora (dnf)
```
sudo dnf install ripgrep fd
```

##### Arch Linux (AUR)
```
sudo pacman -S ripgrep fd
```

#### macOS
```
brew install ripgrep fd
```

#### Windows
```
choco install ripgrep fd
```

### Markdown support

Follow these steps on your init.lua

```
:source %
<Space> + p + i
:call mkdp#util#install()
```

### Bash support

For OS maintenance, Bash scripting is a good tool that's why this configuration
have support for it to make code easy to read, if you want support for that language
dependecy, you need:

- [shfmt](https://diarioinforme.com/como-usar-shfmt-para-formatear-mejor-los-scripts-de-shell/)

#### Linux
```
sudo snap install shfmt
```

##### Arch Linux (AUR)
```
yay shfmt
```

#### macOS & Windows
```
No supported
```

***

# [VimScript LTS](https://github.com/AndresMpa/mu-vim#vimscript-lts-version) & [Sigle init.vim (Mini config)](https://github.com/AndresMpa/mu-vim#sigle-initvim-mini-config)

Both implementations use [plug](https://github.com/junegunn/vim-plug#installation) as plugin manager

## Optional dependencies

### Search engine

To check line by line what you are looking on a file, this configuration use a
"search engine", it means that you will need some extra software to make it works

- [the_silver_search](https://github.com/ggreer/the_silver_searcher)
- [Ack](https://beyondgrep.com/install/)

### Live server like plugin

This is pretty useful for those who make web apps; follow step 1; if it doesn't
work, by default

- [Installation](https://github.com/turbio/bracey.vim#installation)

### Markdown support

Follow these steps on your init.vim or .vimrc

```
:source %
<Space> + p + i
:call mkdp#util#install()
```

### Bash support

For OS maintenance, Bash scripting is a good tool that's why this configuration
have support for it to make code easy to read, if you want support for that language
dependecy, you need:

- [shfmt](https://diarioinforme.com/como-usar-shfmt-para-formatear-mejor-los-scripts-de-shell/)

### R support

This project has R support, for those cases when R is needed has been added an R plugin

- [R language](https://linuxize.com/post/how-to-install-r-on-ubuntu-20-04/)
- [Some utils](https://github.com/jamespeapen/Nvim-R/wiki/Installation)