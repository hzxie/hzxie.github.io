---
title: Use Internet Explorer in Windows 11
slug: use-internet-explorer-in-windows-11
author: Haozhe Xie
type: post
date: 2022-01-11T12:57:00+00:00
readingTime: 5
featureImg: /2022/01/use-internet-explorer-in-windows-11.webp
categories:
  - Operating System
tags:
  - Internet Explorer
  - Windows 11
---

### Background

With Windows 11, Microsoft has removed several outdated apps and features, including the long-hated Internet Explorer. However, some proprietary apps and legacy sites still require Internet Explorer functionality to run.

Several posts suggest **using the IE mode in Microsoft Edge**. However, it is not working for some websites, such as [the Talent Introduction System for Shenzhen](https://hrsspub.sz.gov.cn/rcyj/).

### Solution

**Step 1.** Create a VB script, named `ie.vbs` with the following content.

```vb
CreateObject("InternetExplorer.Application").Visible = true
```

**Step2.** Run the VB script, and Internet Explorer will be launched as expected.

![IE-in-Windows-11][1]

 [1]: /2022/05/IE-in-Windows-11.jpg