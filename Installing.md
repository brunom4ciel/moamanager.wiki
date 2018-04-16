> # Table of Contents
> [Distributions](#distributions)<br>
> [Required components](#required)<br>
> [Installing MOAManager](#install)<br>
> [Setting environment](#environment) <br>
> [Checking the installed](#checking)<br>
> [Configuration](#configuration)<br>

The quickest way to install MOAManager is through a distribution or using the  available installer. If not available, then we recommend the required packages.

Note that MOAManager requires MOA 2014 customized with moa.tasks.EvaluationPrequential.java modified. The setup install on linux-x86-installation.tar.gz below will automatically install MOAManager for you. In case they do not, read the “Installing MOAManager” section below.

## Distributions
<a name="distributions"></a>
The preferred option for installing MOAManager is with the automatic setup install on operating system Ubuntu.

## Required components
<a name="required"></a>
Links to software dependencies downloads:

* [Apache 2 Web Server - Download Site](https://httpd.apache.org/download.cgi)
* [MySQL - Community Server Download Site](https://dev.mysql.com/downloads/mysql/)  
* [PHP 7 - Download Site](http://php.net/downloads.php)
* [Java - Download Site](https://java.com/en/download/)
* [GCC: GNU Compiler Collection - Download Site](https://gcc.gnu.org/install/download.html)
* [Boost portable C++ source libraries - Download Site](http://www.boost.org/)
* [MOA: Massive Online Analysis - Download Site](https://moa.cms.waikato.ac.nz/downloads/)
* [MOAManager - Download Site](https://github.com/brunom4ciel/moamanager/)
* [Firefox Browser - Download Site](http://www.mozilla.org/en-US/firefox/new/)


## Installing MOAManager
<a name="install"></a>

Decompress all files from linux-x86-install.tar.gz in /home/[user folder]/moamanager/

> cd /home/[user folder]/moamanager/<br>
> sudo sh install-setup.sh

## Setting environment
<a name="environment"></a>

Required directory and permission 0777:<br>

/var<br>
---/www<br>
------/html<br>
---------/moamanager<br>
------/moamanagerdata<br>
---------exec<br>
---------workspace<br>

Decompress all files from MOAManager in /var/www/html/moamanager

<br>
/opt<br>
---/moamanager<br>
------/moa<br>
---------/bin<br>
---------/src<br>
---------/lib<br>
---------/datasets<br>
------/friedman<br>
---------bin<br>
---------src<br>

Decompress all files from MOA in /opt/moamanager/moa

and 

Decompress all files from Friedman in /opt/moamanager/friedman

## Checking the installed
<a name="checking"></a>

Open http://localhost/moamanager/  in browser. If installed without problems, should appearance the welcome page.

![image](https://image.ibb.co/cjNDKn/Screen_Shot_2018_03_27_at_12_26_46.png)

## Configuration
<a name="configuration"></a>

Configuration parameters:

* [Plivo API](https://github.com/brunom4ciel/moamanager/wiki/Plivo-API)
* [MySQL](https://github.com/brunom4ciel/moamanager/wiki/MySQL)  
* [PHPMailer](https://github.com/brunom4ciel/moamanager/wiki/PHPMailer)  
