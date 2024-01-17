---
title: Migrating from WordPress to Hugo
slug: migrate-from-wordPress-to-hugo
author: Haozhe Xie
type: post
date: 2024-01-01T21:58:45+00:00
readingTime: 20
draft: true
categories:
  - Network
tags:
  - WordPress
  - Hugo
  - Markdown
---

```python
import logging
import re
import sys

with open(sys.argv[1]) as fp:
    markdown = fp.read()

markdown = markdown.replace("https://static.infinitescript.com/wordpress/wp-content/uploads", "")
markdown = markdown.replace("https://infinitescript.com/wordpress/wp-content/uploads", "")
markdown = markdown.replace("//static.infinitescript.com/wordpress/wp-content/uploads", "")
markdown = markdown.replace("//infinitescript.com/wordpress/wp-content/uploads", "")
markdown = markdown.replace(" {}", "")
markdown = markdown.replace("&nbsp;", " ")
markdown = markdown.replace("&lt;", "<")

# url -> slug
attr_url = re.search(r"url: \/[0-9]{4}\/[0-9]{2}\/[A-Za-z0-9\-]+", markdown).group()
assert attr_url is not None
attr_slug = attr_url[attr_url.rfind("/") + 1:]
markdown = markdown.replace("%s/" % attr_url, "slug: %s" % attr_slug)

# Tailing comments after heading
markdown = re.sub(" \{[#A-Za-z0-9\-]*\.wp-block-heading\}", "", markdown)

# <a>
hyperlinks = re.findall(r"<a [A-Za-z0-9= :#&_\"\/\.\-\?]+>[A-Za-z0-9@:_ \-\.\(\)\+]+</a>", markdown)
for hl in hyperlinks:
    href = re.search(r"href=\"[A-Za-z0-9= :#&_\/\.\-\?]+\"", hl).group()
    text = re.search(r">[A-Za-z0-9@:_ \-\.\(\)\+]+</a>", hl).group()
    markdown = markdown.replace(hl, "[%s](%s)" % (text[1:-4], href[6:-1]))

# <figure>
figures = re.findall(r"<figure [A-Za-z0-9= :#&_\"\/\.\-\?]+>", markdown)
markdown = markdown.replace("</figure>", "")
for f in figures:
    markdown = markdown.replace(f, "")

# Partial converted image
md_images = re.findall(r"\[<img [A-Za-z0-9= ,:#&_\(\)\"\/\.\-\?]+>\]", markdown)
for mi in md_images:
    img_src = re.search(r"src=\"[A-Za-z0-9_\/\-\.]+\"", mi).group()
    img_alt = img_src[img_src.rfind("/") + 1 : img_src.rfind(".")]
    markdown = markdown.replace(mi, "![%s]" % img_alt)

# <img>
# images = re.findall(r"<img [A-Za-z0-9= ,:#&_\(\)\"\/\.\-\?]+>", markdown)
# for i in images:
#     img_src = re.search(r"src=\"[A-Za-z0-9\/\-\.]+\"", i).group()
#     img_alt = img_src[img_src.rfind("/") + 1 : img_src.rfind(".")]
#     markdown = markdown.replace(i, "![%s](%s)" % (img_alt, img_src[5:-1]))

# <pre>
codes = re.findall(r"<pre [A-Za-z0-9:;= \"\-]+>", markdown)
markdown = markdown.replace("</pre>", "\n```")
for c in codes:
    language = re.search(r"language=\"[A-Za-z]+\"", c)
    if language is None:
        language = "plain"
        logging.warning("Unknown language: %s" % c)
    else:
        language = language.group()[10:-1]
        language = "plain" if language in ["generic", "raw"] else language

    markdown = markdown.replace(c, "```%s\n" % language)

# LaTeX
markdown = markdown.replace("\displaystyle", "")
latex = re.findall(r"<span class='MathJax_Preview'>[A-Za-z0-9&!_^=,;<> \[\]\|\\\(\)\{\}\+\-\*\/\.]+</span>", markdown)
if latex:
    for l in latex:
        equation = l[32:-9]
        markdown = markdown.replace(l, "$%s$" % equation.strip())

    markdown = markdown.replace("\n$", "\n$$").replace("$\n", "$$\n")

# Dump
with open(sys.argv[1], "w") as fp:
    fp.write(markdown)
```