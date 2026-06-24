---
title: 'C# - Run Application as Administrator Automatically'
slug: c-run-application-as-administrator-automatically
author: Haozhe Xie
type: post
date: 2012-08-21T14:46:13+00:00
featureImg: /2012/08/c-sharp-admin-thumbnail.webp
readingTime: 1
categories:
  - Programming
tags:
  - Windows
---

In this tutorial, you will learn how you can run your application as an administrator automatically using Visual C#2012.

### Adding an Application Manifest

Start by opening your C# Windows forms application.

Right click on your project name in the solution explorer and add a new item...

Select an application manifest file:

![Create-App-Mainfest][1] 

Click add.

### Requiring Administrator Privileges

A new tab should open up, most of the codes in it are not important to us.  
There is one line however that we need to change:

```xml
<requestedExecutionLevel level="asInvoker" uiAccess="false" />
```

Change **asInvoker** to **requireAdministrator** as follows:

```xml
<requestedExecutionLevel level="requireAdministrator" uiAccess="false" />
```

### Building and Running

Save your application and rebuild it.

You can only open your executable when using Administrator rights.

 [1]: /2012/08/Create-App-Mainfest.webp