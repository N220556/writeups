---
title: PHP Course
description: 
author: z3ncrypt3dBu9
date: 2026-01-24 11:33:00 +0800
categories: [01_Knowledge-Base, 01_Technologies]
tags: [Web2, PHP, Course, Technologies, NotCompleted!!!!]
---

# PHP Course

## Table Of Content
- [Introduction](#introduction)


## Introduction
---

### Defination 

PHP is a **popular general-purpose scripting language** that is especially suited to web development. Fast, flexible and pragmatic, PHP powers everything from your blog to the most popular websites in the world.
- It is used to Dynamic web pages.
- It runs on a **Server**(not in a Browser).
- 70% of Websites still using PHP

PHP is a server-side scripting language embedded in HTML in its simplest from.  PHP allows web developers to create dynamic content and **interact with databases**. PHP is known for its **simpilicity**, **speed**, and **flexibility** - features that have made it a cornerstone in a web development world.
- It was realsed in 1995, Desigined by **Rasmus Lerdorf**.
- PHP is an acronym: **Personal Home Page**.
- later changed into PHP = **PHP HyperText Preprocessor**.

### How Does PHP work?
![How php works](/posts/01_Knowledge-Base/phpBrocode/phpworks.png){: width="972" height="589" }

### Syntax
Along with HTML: 
```html
<html>  
    <h2> Hello World </h2>
</html>
<?php
    $food = "pizza";
    echo "I Like {$food}";
?>
```

### Prerequistes
- HTML, MYSQL

### Requirements
First of all You need a Laptop 😅
- TextEditor(VScode)
  - change in settings `"php.validate.executablePath": "/opt/lampp/bin/php"`
  - install extensions `live server`, `PHP server`, `PHP Intelephense`.
- [XAMPP](https://apachefriends.org) for a Server
  - in **Linux**: `/opt/lampp` (default server folder)
  - add folder for our webpages inside `/opt/lampp/htdocs`

- To conect Server http://localhost/foldername