---
title: 'Zend Framework 2: Redirect to 404 page in Controller'
slug: zend-framework-2-redirect-to-404-page-in-controller
author: Haozhe Xie
type: post
date: 2014-02-07T10:15:43+00:00
readingTime: 1
featureImg: /2014/02/zend-404-thumbnail.webp
categories:
  - Web Development
tags:
  - PHP
  - Zend Framework
---
 
I've been getting into trouble for several hours with redirecting to the 404 page in Zend Framework 2.

The question in StackOverflow: <a rel="noopener" href="http://stackoverflow.com/questions/21622849/use-the-same-error-handler-in-different-modules-in-zend-framework-2" target="_blank">http://stackoverflow.com/questions/21622849/use-the-same-error-handler-in-different-modules-in-zend-framework-2</a>

Before that, I'm using the following code:

```php
$this->getResponse()->setStatusCode(404);
return;
```

It works fine.

However, after I create the 404 error page. I found it won't redirect you to the error page with the code above.

If you want to redirect to the 404 error page, you should use the following code:

```php
return $this->notFoundAction();
```