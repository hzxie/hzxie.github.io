---
title: 'Zend Framework 2: Get Parameters'
slug: zend-framework-2-get-parameters
author: Haozhe Xie
type: post
date: 2014-02-10T03:49:35+00:00
readingTime: 3
featureImg: /2014/02/zend-get-param-thumbnail.webp
categories:
  - Web Development
tags:
  - PHP
  - Zend Framework
---

The easiest way to read request parameters in a Zend Framework 2 controller is the [Params plugin][1], introduced in beta5. It has utility methods to make it easy to access different types of parameters. As always, reading [the tests][2] can prove valuable to understand how something is supposed to be used.

> **Note:** Zend Framework 2 has been deprecated. The project moved to the Linux Foundation in 2019 and lives on as [Laminas](https://getlaminas.org/); the `Zend\` namespace became `Laminas\`, so the plugin shown here is now `Laminas\Mvc\Controller\Plugin\Params` (in the `laminas/laminas-mvc` package). The API is unchanged, so the examples below still apply after that rename.

### Get a single value

To get the value of a named parameter in a controller, you will need to select the appropriate method for the type of parameter you are looking for and pass in the name.

```php
$this->params()->fromPost('paramname'); // From POST
$this->params()->fromQuery('paramname'); // From GET
$this->params()->fromRoute('paramname'); // From RouteMatch
$this->params()->fromHeader('paramname'); // From header
$this->params()->fromFiles('paramname'); // From file being uploaded
```

#### Default values

All of these methods also support default values that will be returned if no parameter with the given name is found.

```php
$orderBy = $this->params()->fromQuery('orderby', 'name');
```

When visiting <http://example.com/?orderby=birthdate>, _$orderBy_ will have the value **_birthdate_**.  
When visiting <http://example.com/>, _$orderBy_ will have the _default_ value **_name_**.

### Get all parameters

To get all parameters of one type, just don't pass in anything and the Params plugin will return an array of values with their names as keys.

```php
$allGetValues = $this->params()->fromQuery(); // empty method call
```

When visiting <http://example.com/?orderby=birthdate&filter=hasphone> _$allGetValues_ will be an array-like

```php
array(
    'orderby' => 'birthdate',
    'filter' => 'hasphone',
);
```

### Not using the Params plugin

If you check the [source code][3] for the Params plugin, you will see that it's just a thin wrapper around other controllers to allow for more consistent parameter retrieval. If you for some reason want/need to access them directly, you can see in the source code how it's done.

```php
$this->getRequest()->getQuery('name', 'default'); // From GET
$this->getEvent()->getRouteMatch()->getParam('name', 'default'); // From RouteMatch
```

**NOTE:** You could have used the superglobals $\_GET, $\_POST, etc., but that is discouraged.

**References**

  * [How to access route, post, get etc. parameters in Zend Framework 2 (Stack Overflow)](https://stackoverflow.com/questions/12077126/how-to-access-route-post-get-etc-parameters-in-zend-framework-2)

 [1]: https://github.com/laminas/laminas-mvc/blob/master/src/Controller/Plugin/Params.php
 [2]: https://github.com/laminas/laminas-mvc/blob/master/test/Controller/Plugin/ParamsTest.php
 [3]: https://docs.laminas.dev/laminas-mvc/plugins/