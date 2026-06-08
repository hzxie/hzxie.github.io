---
title: Integrate Spring MVC with Log4j
slug: integrate-spring-mvc-with-log4j
author: Haozhe Xie
type: post
date: 2014-06-10T04:46:09+00:00
readingTime: 3
featureImg: /2014/06/spring-log4j-thumbnail.webp
categories:
  - Web Development
tags:
  - Java
  - Spring MVC
---
It’s quite straightforward to integrate Log4j into the Spring MVC application. First, include Log4j.jar library into your project dependency, then create a log4.properties file to define the Log4j’s appender and put this file into the project classpath, Done.

In the tutorial, we show you how to integrate the Log4j 1.x logging framework into the Spring MVC application.

### Add Log4j Library to Your Project

Download the Log4j library from the [official website](http://logging.apache.org/log4j/), or via Maven :

```xml
<dependency>
    <groupId>log4j</groupId>
    <artifactId>log4j</artifactId>
    <version>1.2.17</version>
</dependency>
```

### Create log4j.properties

Create a Log4j properties file (log4j.properties), put it into the project class path. see figure :

![Log4j][1] 

File : log4j.properties – Define how log4j handles the logged message, in this example, it will redirect all the logged messages into a text.

```plain
# LOG4J configuration
log4j.rootLogger=INFO, console, file

# Console Logger
log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=[%p] %d %c %x - %m%n

# File Logger
log4j.appender.file=org.apache.log4j.DailyRollingFileAppender
log4j.appender.file.File=${catalina.home}/logs/oes
log4j.appender.file.DatePattern='-'yyyy-MM-dd'.log'
log4j.appender.file.layout=org.apache.log4j.PatternLayout
log4j.appender.file.layout.ConversionPattern=[%p] %d %c %x - %m%n
```

### Use Log4j in Spring MVC

In Controller, you can use Log4j as follows:

```java
package org.verwandlung.voj.web.controller;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpSession;

import org.apache.log4j.Logger;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.servlet.ModelAndView;

import org.verwandlung.voj.web.model.User;
import org.verwandlung.voj.web.service.UserService;

@Controller
@RequestMapping(value = "/accounts")
public class AccountsController {
    @RequestMapping(value = "/login.action", method = RequestMethod.POST)
    public @ResponseBody HashMap<String, Boolean> loginAction(
            @RequestParam(value="username", required=true) String username,
            @RequestParam(value="password", required=true) String password,
            HttpServletRequest request,
            HttpSession session,
            Model model) {
        String ipAddress = request.getRemoteAddr();
        HashMap<String, Boolean> result = getLoginResult(username, password);
        logger.info(String.format("User: [Username=%s] tried to log in at %s", new Object[] {username, ipAddress}));
        if ( result.get("isSuccessful") ) {
            getSession(request, session, this.user);
        }
        return result;
    }

    ...

    private User user = null;

    @Autowired
    UserService userService;

    private Logger logger = Logger.getLogger(AccountsController.class);
}
```

### Disable Log4j in Test Environment

Add a Plugin called **maven-surefire-plugin** in pom.xml (If you're using Maven)

```xml
<plugin>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>2.17</version>
    <configuration>
        <systemPropertyVariables>
            <log4j.configuration>file:${project.build.testOutputDirectory}/log4j-silent.properties</log4j.configuration>
        </systemPropertyVariables>
    </configuration>
</plugin>
```

Then create `log4j-silent.properties` as follows

```plain
log4j.rootLogger=OFF
```

 [1]: /2014/06/Log4j.webp