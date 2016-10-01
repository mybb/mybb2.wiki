## Great! You are going to install MyBB 2.0!
1. [Prepare your system](#1-prepare-your-system)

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
apt-get install libapache2-modsecurity
apt-get install unzip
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
wget Official-File
unzip Official-File
mv Official-Folder* .
rm -rf Official-Folder
```
# CentOS / Red Hat Enterprise Linux
soon
# Fedora
soon