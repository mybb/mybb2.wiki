## Great! You are going to install MyBB 2.0!
1. Prepare your system

Try our experimental automatic requirements installer (no need to be root). This will try to find the packages that should be installed on your system to build and run MyBB.

# Debian / Ubuntu
```
sudo su
cd /
```
Downloading Updates
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
```
Installing Essential Packages
```
sudo apt-get install build-essential
sudo apt-get install libapache2-modsecurity
sudo apt-get install apache2
sudo apt-get install unzip
```
Installing MySQL
```
sudo apt-get install mysql-server php5-mysql
```
Install PHP
```
sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt
```
Configure MySQL
```
sudo mysql_install_db
```
MySQL Installation
```
sudo mysql_secure_installation
```
Database 
```
mysql -u root -p
CREATE DATABASE NAME-YOUR-DB;
CREATE USER 'YOUR-DB-USER'@'localhost' IDENTIFIED BY 'YOUR-DB-USER-PASSWORD';
GRANT ALL PRIVILEGES ON NAME-YOUR-DB.* TO 'YOUR-DB-USER'@'localhost' IDENTIFIED BY 'YOUR-DB-USER-PASSWORD';
FLUSH PRIVILEGES;
exit
```
Cleanup
```
sudo apt-get autoremove
```
Enabling Basic Stuff
```
sudo a2enmod rewrite
mv /etc/modsecurity/modsecurity.conf{-recommended,}
```
Rebooing Apache
```
service apache2 restart
```
Changing Directories
```
cd var/www/html
rm index.html
```
Downloading MyBB
```
wget https://github.com/mybb/mybb2.git
unzip mybb2
mv upload/* .
```
# CentOS / Fedora
```
sudo su
cd /
```
Downloading Updates
```
sudo yum update
sudo yum upgrade
sudo yum dist-upgrade
```
Installing Essential Packages
```
sudo yum install build-essential
sudo yum libapache2-modsecurity
sudo yum unzip
sudo yum httpd mod_ssl
```
Installing MySQL
```
sudo yum install mysql-server php5-mysql
```
Install PHP
```
sudo yum install php5 libapache2-mod-php5 php5-mcrypt
```
Configure MySQL
```
sudo mysql_install_db
```
MySQL Installation
```
sudo mysql_secure_installation
```
Database 
```
mysql -u root -p
CREATE DATABASE NAME-YOUR-DB;
CREATE USER 'YOUR-DB-USER'@'localhost' IDENTIFIED BY 'YOUR-DB-USER-PASSWORD';
GRANT ALL PRIVILEGES ON NAME-YOUR-DB.* TO 'YOUR-DB-USER'@'localhost' IDENTIFIED BY 'YOUR-DB-USER-PASSWORD';
FLUSH PRIVILEGES;
exit
```
Cleanup
```
sudo yum autoremove
```
Enabling Basic Stuff
```
sudo a2enmod rewrite
mv /etc/modsecurity/modsecurity.conf{-recommended,}
```
Rebooing Apache
```
 sudo /usr/sbin/apachectl restart
```
Starting Apache
```
sudo /usr/sbin/apachectl start
```
Changing Directories
```
cd var/www/html
rm index.html
```
Downloading MyBB
```
wget https://github.com/mybb/mybb2.git
unzip mybb2
mv upload/* .
```
---