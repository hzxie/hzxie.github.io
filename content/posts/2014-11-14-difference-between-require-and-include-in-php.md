---
title: Difference Between require and include in PHP
slug: difference-between-require-and-include-in-php
author: Haozhe Xie
type: post
date: 2014-11-14T06:33:06+00:00
readingTime: 4
featureImg: /2014/11/php-require-include-thumbnail.webp
categories:
  - Programming
tags:
  - PHP
---

One of the most common questions I get from PHP beginners is: why are there four different ways to pull one file into another?

There is [include](https://www.php.net/manual/en/function.include.php), [include_once](https://www.php.net/manual/en/function.include-once.php), [require](https://www.php.net/manual/en/function.require.php), and [require_once](https://www.php.net/manual/en/function.require-once.php). They look almost interchangeable, but picking the wrong one can either hide a fatal bug or crash a page that should have kept running.

The four are really just combinations of two independent choices:

* **`include` vs `require`**: what happens when the file is missing. `include` emits a warning and keeps going; `require` stops the script with a fatal error.
* **plain vs `_once`**: how many times the file may be loaded. The plain form loads the file on every call; the `_once` form loads it at most once per request.

One note before we start: despite the parentheses you often see, `include` and `require` are *language constructs*, not functions. Both `require 'core.php';` and `require('core.php');` work, but the manual recommends the parenthesis-free form, which is what I'll use throughout.

### include

`include` pulls a file into the current script and executes its code at the point where the statement appears. It takes a single argument: the path to the file you want to include.

A typical use is a templating system where the header and footer are the same on every page. You put that markup in its own file and pull it in where needed:

```php
<?php include "header.php"; ?>
<div id="content">
<p>Content goes here</p>
</div> <!-- #content -->
<?php include "footer.php"; ?>
```

Because `include` runs every time it is called, you can use it inside a loop to render the same template repeatedly:

```php
foreach ($products as $product) {
    // renders product.php once per product
    include 'product.php';
}
```

If the file can't be found, `include` raises an `E_WARNING` and the script continues. That makes it the right choice when a missing file should degrade gracefully rather than take down the page.

### include_once

`include_once` behaves exactly like `include`, except PHP loads the file at most once per request. If the same file has already been included, the second call is silently skipped:

```php
foreach ($products as $product) {
    // runs only on the first iteration
    include_once 'product.php';
}
```

The main reason to reach for `_once` is to avoid re-running code that must not run twice, most commonly a file that defines functions or classes. Including such a file a second time would trigger a fatal "cannot redeclare" error, and `include_once` guards against exactly that.

### require

`require` is identical to `include` with one difference: if the file is missing, it halts the script with a fatal error instead of a warning. As the name suggests, the file is required for the application to work.

Since PHP 8.0 that failure is an `Error` exception (it was an `E_COMPILE_ERROR` before then); either way, execution stops. Use `require` for files your code genuinely cannot run without:

```php
require 'core.php';
```

### require_once

`require_once` combines `require` and `include_once`: the file must exist (or the script dies), and it is loaded at most once. It's the strictest of the four, and the one I reach for most when wiring up a page.

Going back to the template example, `require_once` is what you usually want for a site's header and footer. They always need to be present, so a fatal error on failure is correct, and they should appear exactly once on the page:

```php
<?php require_once "header.php"; ?>
<div id="content">
<p>Content goes here</p>
</div> <!-- #content -->
<?php require_once "footer.php"; ?>
```

### Summary

Here is the whole picture at a glance:

| | Continues on missing file (warning) | Halts on missing file (fatal) |
| --- | --- | --- |
| **Loads on every call** | `include` | `require` |
| **Loads at most once** | `include_once` | `require_once` |

As a rule of thumb:

* Use **`require_once`** for dependencies your application can't run without (config, bootstrap files, files that define functions or classes). It's the safest default.
* Use **`include`** only when a missing file should be non-fatal, such as an optional template or a best-effort widget.
* Reach for the plain, non-`_once` forms when you deliberately want the file to run on every call, like rendering a template inside a loop.

When in doubt, prefer `require_once`: failing loudly and loading once is almost always what you want.

### Reference

* [include (PHP Manual)](https://www.php.net/manual/en/function.include.php)
* [require (PHP Manual)](https://www.php.net/manual/en/function.require.php)
* [Difference between include and require in PHP (Stack Overflow)](https://stackoverflow.com/questions/3633900/difference-between-include-and-require-in-php)
