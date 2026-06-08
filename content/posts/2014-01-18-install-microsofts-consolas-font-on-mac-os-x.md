---
title: Install Microsoft’s Consolas Font on Mac OS X
slug: install-microsofts-consolas-font-on-mac-os-x
author: Haozhe Xie
type: post
date: 2014-01-18T09:21:30+00:00
readingTime: 2
featureImg: /2014/01/macos-consolas-thumbnail.webp
categories:
  - DevOps
tags:
  - macOS
---

With the introduction of Windows Vista and Office 2007 Microsoft included some new fonts, which became the defaults in Office. Their names all start with ‘C’ and they are quite attractive. In particular there is a monospaced font called [Consolas][1] that is nice to use as a text editor font and Terminal font. The problem is they aren’t technically free, although Microsoft does include them in a number of freely available updaters. What follows is how I went about installing the fonts on my Mac.

### Installation

  1. Download the [Open XML File Format Converter for Mac](http://www.microsoft.com/en-us/download/confirmation.aspx?id=26342).
  2. Double click the disk image if it wasn’t automatically mounted. You will see an Open XML File Format Converter meta package (.mpkg).
  3. Right click (or Control-click) the meta package and choose “Show Package Contents”.
  4. In the Finder window that opens, click “Contents”, then “Packages”.
  5. Double click “OpenXML\_all\_fonts.pkg”, which will run the installer.

![Show-Package-Contents][2]

![OpenXML_all_fonts][3]

 [1]: http://en.wikipedia.org/wiki/Consolas
 [2]: /2014/01/Show-Package-Contents.webp
 [3]: /2014/01/OpenXML-All-Fonts.webp