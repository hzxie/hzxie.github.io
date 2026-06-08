---
title: 'How To Convert Byte[] Array To String in Java'
slug: how-to-convert-byte-array-to-string-in-java
author: Haozhe Xie
type: post
date: 2013-11-03T08:00:51+00:00
readingTime: 2
featureImg: /2013/11/java-byte-array-thumbnail.webp
categories:
  - Programming
tags:
  - Java

---
In some cases, we have to convert the String variable into a Byte array format, for example, JCE encryption. However, how do we convert a Byte[] array to a String afterward?  
Simple toString() function like the following code is not a working property. It will not display the original text but the byte value.

```java
String s = bytes.toString();
```

In order to convert the Byte array into String format correctly, we have to explicitly create a String object and assign the Byte array to it.

```java
String s = new String(bytes);
```

And here's a sample code:  


```java
public class TestByte {
    public static void main(String[] argv) {
        String example = "This is an example";
        byte[] bytes = example.getBytes();

        System.out.println("Text : " + example);
        System.out.println("Text [Byte Format] : " + bytes);
        System.out.println("Text [Byte Format] : " + bytes.toString());

        String s = new String(bytes);
        System.out.println("Text Decryted : " + s);
    }
}
```

### Output

```plain
Text : This is an example
Text [Byte Format] : [B@70fccc53
Text [Byte Format] : [B@70fccc53
Text Decryted : This is an example
```
