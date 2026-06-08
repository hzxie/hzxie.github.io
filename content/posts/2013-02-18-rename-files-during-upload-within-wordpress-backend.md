---
title: Generate a Random File Name when Uploading Files in WordPress
slug: rename-files-during-upload-within-wordpress-backend
author: Haozhe Xie
type: post
date: 2013-02-18T10:00:37+00:00
readingTime: 1
featureImg: /2013/02/wordpress-rnd-filename-thumbnail.webp
categories:
  - Web Development
tags:
  - PHP
  - WordPress
---

The passage is telling you how to rename the file name automatically by WordPress (without using any plugins).

**Warning**: To apply this hack, you'll have to edit one of WordPress's core files. Keep in mind that it is never recommended. This hack should be redone if you upgrade WordPress.

open the wp-admin/includes/files.php file, and go to line 324 (approximately here). You'll see the following:

```php
$filename = wp_unique_filename( $uploads['path'], $file['name'], $unique_filename_callback );
```

Change it as follows:

```php
$time_filename = "";
if ($time) {
    $time_filename = $time;
    $time_filename = str_replace(["-", " ", ":"], "", $time_filename);
} else {
    $time_filename = date("YmdHis");
}
$filename = $time_filename . dechex(mt_rand(65536, 1048575)) . "." . $ext;
```

And the file you upload will automatically be renamed as 20130218180064x268c.ext.