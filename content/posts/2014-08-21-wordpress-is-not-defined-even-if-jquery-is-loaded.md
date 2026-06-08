---
title: WordPress $ is not defined
slug: wordpress-is-not-defined-even-if-jquery-is-loaded
author: Haozhe Xie
type: post
date: 2014-08-21T04:29:54+00:00
readingTime: 2
featureImg: /2014/08/wordpress-jquery-thumbnail.webp
categories:
  - Web Development
tags:
  - PHP
  - jQuery
  - WordPress
---

Many times while using WordPress, if we try to use "$” to access jQuery, we get an error the "$ is not defined”. This happens because the jQuery library which is included in WordPress loads in "no conflict” mode. In the no conflict mode jQuery returns the control of "$”, and it is no longer accessible as a function, variable, or alias for jQuery. WordPress does this in order to prevent compatibility problems with other JavaScript libraries that can be loaded.

To solve this we can use "jQuery” instead of "$”. So, instead of using the standard code with "$”

```js
$(document).ready(function(){
    $("#selector") ...
});
```

we can use the following code, which uses "jQuery” instead of "$”

```js
jQuery(document).ready(function(){
    jQuery("#selector") ...
});
```

If you want to use the default "$” symbol, it can be done by wrapping the code within a function

```js
(function($) {
    // You can use $() inside of this function
    $("#selector") ...
})(jQuery);
```

If you want to execute the jQuery code on document ready you can use the following instead of the above code:

```js
jQuery(document).ready(function($) {
    // You can use $() inside of this function
    $("#selector") ...
});
```