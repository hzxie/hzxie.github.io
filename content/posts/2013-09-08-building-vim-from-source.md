---
title: Building Vim from Source
author: Haozhe Xie
type: post
date: 2013-09-08T14:45:38+00:00
slug: building-vim-from-source
readingTime: 2
featureImg: /2013/09/vim-from-src-thumbnail.webp
categories:
  - DevOps
tags:
  - Vim
---

Compiling Vim from the source is actually not that difficult. Here's what you should do:

### Install all the prerequisite libraries

```bash
sudo apt-get install libncurses5-dev libgnome2-dev libgnomeui-dev libgtk2.0-dev libatk1.0-dev libbonoboui2-dev libcairo2-dev libx11-dev libxpm-dev libxt-dev python-dev ruby-dev mercurial
```

### Remove vim if you have it already

```bash
sudo apt-get remove vim vim-runtime gvim vim-tiny vim-common vim-gui-common
```

### Compile source code

#### Download source code

You can get the source code here: <http://www.vim.org/sources.php>

#### Set Configuration

```bash
cd vim
./configure \
  --with-features=huge \
  --enable-rubyinterp \
  --enable-pythoninterp \
  --enable-luainterp \
  --enable-perlinterp \
  --enable-multibyte \
  --enable-sniff \
  --enable-fontset \
  --enable-cscope \
  --enable-gui=gtk2 \
  --prefix=/usr
make VIMRUNTIMEDIR=/usr/share/vim/vim74
```

#### Install Vim

```bash
sudo make install
```

If you don't get gvim working (on ubuntu 12.04 LTS), try changing `--enable-gui=gtk2` to `--enable-gui=gnome2`

These `configure` and `make` calls assume a Debian-like distro where Vim's runtime files directory is placed in `/usr/share/vim/vim74/`, which is not Vim's default. The same thing goes for `--prefix=/usr` in the `configure` call. Those values may need to be different with a Linux distro that is not based on Debian. In such a case, try to remove the `--prefix` variable in the `configure` call and the `VIMRUNTIMEDIR` in the `make` call (in other words, go with the defaults).

Besides, if you can't use backspace in Vim, please add the following lines to `.vimrc`.

```plain
set nocompatible
set backspace=indent,eol,start
```
