---
title: Install Google Pinyin in Ubuntu
slug: install-google-pinyin-in-ubuntu
author: Haozhe Xie
type: post
date: 2013-05-15T07:06:21+00:00
readingTime: 1
featureImg: /2013/05/google-pinyin-thumbnail.webp
categories:
  - Operating System
tags:
  - Ubuntu
---

I have been using Sun Pinyin for quite a long time, but once I used Google Pinyin, I found it great.

So, let me tell you how to install Google Pinyin in ubuntu.

First, you should add a PPA source:

```bash
sudo add-apt-repository ppa:fcitx-team/nightly
sudo apt-get update
```

Then, you should install Fcitx、Fcitx-googlepinyin:

```bash
sudo apt-get install fcitx fcitx-googlepinyin
```

If you want to use "Cloud", you should install fcitx-module-cloudpinyin:

```bash
sudo apt-get install fcitx-module-cloudpinyin
```
