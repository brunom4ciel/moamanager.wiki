> # Table of Contents
> [Distributions](#distributions)<br>
> [Required components](#required)<br>
> [Installing MOAManager](#install)<br>
> [Update latest code MOAManager](#update)<br>
> [Setting up environment](#environment) <br>
> [Checking the software](#checking)<br>
> [Configuration](#configuration)<br>

The quickest way to install MOAManager is through a distribution or using the available installer. If not available, then we recommend the required packages.

Note that MOAManager requires MOA 2014 customized with he modified moa.tasks.EvaluationPrequential.java. The setup installs on setup.sh below will automatically install MOAManager for you. In case they do not, read the “Installing MOAManager” section below.

## Distributions
<a name="distributions"></a>
The preferred option for installing MOAManager is using the automatic setup installing on Ubuntu operating system.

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

enter the command below into the terminal.

> git clone https://github.com/brunom4ciel/moamanager/

![](https://image.ibb.co/gcCutK/Selection_001_2018082010_58_58.png)

enter the command below into the terminal.

> sudo sh moamanager/setup/setup.sh

![](https://image.ibb.co/eL7Nfz/bruno_android_s2309_001_2018082011_01_01.png)

## Update latest code MOAManager
<a name="update"></a>

> git clone https://github.com/brunom4ciel/moamanager/

![](https://image.ibb.co/gcCutK/Selection_001_2018082010_58_58.png)

enter the command below into the terminal.

> sudo sh moamanager/setup/update-latest.sh

![](https://image.ibb.co/e3oHVz/bruno_android_s2309_tmp_001_2018082011_51_16.png)

## Setting up environment
<a name="environment"></a>

Required directory and permission 0777:<br>

/var<br>
---/www<br>
------/html<br>
---------/moamanager<br>
------/moamanagerdata<br>
---------exec<br>
---------workspace<br>

MOAManager in /var/www/html/moamanager

<br>
/opt<br>
---/moamanager<br>
------/moa<br>
---------/bin<br>
---------/src<br>
---------/lib<br>
---------/datasets<br>
------/statistical<br>
---------/friedman-test<br>
------------bin<br>
------------src<br>


Apache settings

sudo nano /etc/apache2/sites-enabled/000-default.conf 

php_value upload_max_filesize 200000M

php_value post_max_size 200000M

php_value memory_limit 999M



## Checking the software
<a name="checking"></a>

Open http://localhost/moamanager/ in a browser. If successful it will present the welcome page.

![image](https://image.ibb.co/cjNDKn/Screen_Shot_2018_03_27_at_12_26_46.png)

## Configuration
<a name="configuration"></a>

Configuration parameters:

* [Plivo API](https://github.com/brunom4ciel/moamanager/wiki/Plivo-API)
* [MySQL](https://github.com/brunom4ciel/moamanager/wiki/MySQL)  
* [PHPMailer](https://github.com/brunom4ciel/moamanager/wiki/PHPMailer)  
