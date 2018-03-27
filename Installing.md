# Installing MOAManager

> [Distributions](ss)<br>
> &nbsp;&nbsp;&nbsp;&nbsp;[Mac OS X]()<br>
> &nbsp;&nbsp;&nbsp;&nbsp;[Unix (and Unix-like)]()<br>
> &nbsp;&nbsp;&nbsp;&nbsp;[Windows]()<br>
> [Required packages]()<br>
> [Installing MOAManager]()<br>
> [Setting environment]() <br>
> [Checking the installed]()<br>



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

# Steps for installation and configuration.




# Installing Java on Ubuntu

***
`sudo apt-get install ppa-purge -y`<br>
`sudo apt-get install python-software-properties`<br>
`sudo add-apt-repository ppa:webupd8team/java`<br>
`sudo apt-get update`<br>
`sudo apt-get install oracle-java8-installer`<br>
`sudo apt-get install oracle-java8-set-default`<br>

***
To define another versions use the command:<br>

`sudo update-alternatives --config java`

More informations about Java installation can be found at: https://www.digitalocean.com/community/tutorials/como-instalar-o-java-com-apt-get-no-ubuntu-16-04-pt



# Installing Apache2 on Ubuntu

***
Install apache2:

`sudo apt-get install apache2`<br>

edit file /etc/apache2/sites-enabled/000-default.conf:<br>

`sudo nano /etc/apache2/sites-enabled/000-default.conf`<br>

Add the following lines:

php_value upload_max_filesize 100M

php_value post_max_size 100M

php_value memory_limit 512M

Deve ficar algo próximo a isso:

<VirtualHost *:80>

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

php_value upload_max_filesize 100M

php_value post_max_size 100M

php_value memory_limit 512M


< / VirtualHost>

sudo service apache2 restart


# Installing cURL on Ubuntu

***

sudo apt-get install curl

***


# Installing MySQL on Ubuntu

***

sudo apt-get update

***

sudo apt-get install mysql-server

***

For fresh installations, you'll want to run the included security script. This changes some of the less secure default options for things like remote root logins and sample users. On older versions of MySQL, you needed to initialize the data directory manually as well, but this is done automatically now. Run the security script.

***

mysql_secure_installation

***

This will prompt you for the root password you created. You can press Y and then ENTER to accept the defaults for all the subsequent questions, with the exception of the one that asks if you'd like to change the root password - tip: Set password for 123. You set and don't have to change it now.


This tutorial will explain how to install MySQL version 5.7 on a Ubuntu 16.04 server. However, if you're looking to update an existing MySQL installation to version 5.7, you can read this MySQL 5.7 update guide instead.


Database creation

***

mysql -uroot -p123 -e "create database moam"
***

mysql -uroot -p123 moam < /var/www/html/moam/app/install/dump-moam.sql

***


# Installing PHP 7.0 on Ubuntu

Since PHP 7.0 comes as the default version starting with Ubuntu 16.04, all one has to do is run the commands below to install it.


To install related PHP packages that are important to running dynamic PHP based applications with Apache2 Webserver support, run the commands below:


sudo apt-get install python-software-properties<br>
sudo add-apt-repository ppa:ondrej/php-7.0<br>

***

sudo apt-get update<br>

***

sudo apt-get purge php5-fpm<br>

***

sudo apt-get install php7.0 libapache2-mod-php7.0 php7.0-cli php7.0-common php7.0-mbstring php7.0-gd php7.0-intl php7.0-xml php7.0-mysql php7.0-mcrypt php7.0-zip php7.0-curl<br>

***


# Installing GCC 7.1 on Ubuntu

***

sudo apt-get update -y && \
sudo apt-get upgrade -y && \
sudo apt-get dist-upgrade -y && \
sudo apt-get install build-essential software-properties-common -y && \
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && \
sudo apt-get update -y && \
sudo apt-get install gcc-7 g++-7 -y && \
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 60 --slave /usr/bin/g++ g++ /usr/bin/g++-7 && \
sudo update-alternatives --config gcc

***
More information at https://gcc.gnu.org/install/


# Installing Boost on Ubuntu

***

sudo apt-get install libboost-all-dev

***

g++ friedman_run.cpp -std=c++11 -o3 -o friedman_run



# Installing MOAManager on Ubuntu

In /var/www/html/ create a directory named moam -> /var/www/moam/

sudo mkdir /var/www/moam

modify permissions for 0777

sudo chmod 0777 -R /var/www/moam/

create directory for MOAManager files.

sudo mkdir /var/www/moam/app/

paste the MOA files into this directory.

create directory to temp files.

sudo mkdir /var/www/moam/output/

create directory to users files

sudo mkdir /var/www/moam/workspace/



# Installing MOA on Ubuntu

Create a directory in -> /opt/ named moa -> /opt/moa

sudo mkdir /opt/moa/

modify permissions for 0777

sudo chmod 0777 -R /opt/moam/

create bin directory

sudo mkdir /opt/bin/

paste the moa.jar files into this directory.

create lib directory

sudo mkdir /opt/moa/lib

paste the .jar libs into this directory.

create the datasets directory

sudo mkdir /opt/datasets

paste the .arff files into this directory.

change permissions for 0777

sudo chmod 0777 -R /opt/moam/

