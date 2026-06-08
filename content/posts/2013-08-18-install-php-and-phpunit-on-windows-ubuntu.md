---
title: Install PHP and PHPUnit on Windows/Ubuntu
slug: install-php-and-phpunit-on-windows-ubuntu
author: Haozhe Xie
type: post
date: 2013-08-18T12:20:05+00:00
readingTime: 4
featureImg: /2013/08/php-phpunit-thumbnail.webp
categories:
  - DevOps
tags:
  - PHP
---

### Download PHP

Windows downloads of PHP [are available here][1]. If you are not sure of which version to get, check out [this Stack Overflow page][2]. I used the VC11 thread-safe PHP 5.5.0 download.

### Install PHP

Once you’ve downloaded the installer, run it and install PHP in `C:php` (or wherever you like, but remember that the path should not contain spaces). Choose your webserver (or none if you don’t have a webserver installed) and select any additional components as needed, including PEAR.

Once PHP is installed open a command prompt. Check that PHP is set up correctly by running

```bash
php --version
```

It should give you output something like

```plain
PHP 5.5.0 (cli) (built: Jun 19 2013 16:13:16)
Copyright (c) 1997-2013 The PHP Group
Zend Engine v2.5.0-dev, Copyright (c) 1998-2013 Zend Technologies
```

If you don’t get this output something has gone wrong with the PHP install or in the modification of your environment variables. Get this fixed before proceeding with the guide.

### Install Pear

In the command prompt, switch to the directory that you installed PHP to by running

```bash
cd PHP_PATH
```

Then install PEAR by running

```bash
go-pear
```

Press Enter to accept the default when it asks you “Are you installing a system-wide PEAR or a local copy?”  
Press Enter again to accept the file layout.  
Press Enter to finish.

### Install PHPUnit

Run the following commands (they may take a while to update, be patient):

```bash
pear channel-update pear.php.net
pear upgrade-all
pear channel-discover pear.phpunit.de
pear channel-discover components.ez.no
pear channel-discover pear.symfony-project.com
pear update-channels
```

To install PHPUnit:

**On Windows:**

```bash
pear install --alldeps --force phpunit/PHPUnit
```

**On Ubuntu:**

```bash
pear config-set auto_discover 1
pear install pear.phpunit.de/PHPUnit
```

To test that PHPUnit was successfully installed, run

```bash
phpunit --version
```

If all is fine, it should print out something like `PHPUnit 3.7.24 by Sebastian Bergmann` followed by the help contents.

### Problems?

If you get a problem with PEAR refusing to install the dependencies for PHPUnit, try running this command:

```bash
pear clear-cache
```

If the underlying problem is this error `SECURITY ERROR: Will not write to C:\php\...rest.cacheid as it is symlinked to C:\php\...rest.cacheid - Possible symlink attack` then clearing the cache should fix it.

If you get stuck with no helpful error messages while installing PHPUnit, check the PHP error log. To locate it, open your `php.ini` file (`c:\php\php.ini`) and look for a line like `error_log="C:\Windows\temp\php-errors.log"`. Open the log file at the location specified and look at the bottom of the log for any recent errors. Copy the error message and Google for solutions.

 [1]: http://windows.php.net/download
 [2]: http://stackoverflow.com/questions/5793751/which-version-of-php-should-i-install