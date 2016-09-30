# Follow The Steps
1. Basic Stuff,
```
Sudo su
cd /
```
2. Downloading Updates
```
sudo apt-get update
sudo apt-get upgrade
```
3. Installing Essential Packages
```
sudo apt-get install build-essential
sudo apt-get install git
```
4. Installing MySQL

```
sudo apt-get install mysql-server php5-mysql
```
5. Install PHP
```
sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt
```
6. Configure MySQL
```
sudo mysql_install_db
```
7. MySQL Installation
```
sudo mysql_secure_installation
```
7. Database 
```
mysql -u root -p
CREATE DATABASE NAME-YOUR-DB;
CREATE USER 'YOUR-DB-USER'@'localhost' IDENTIFIED BY 'YOUR-DB-USER-PASSWORD';
GRANT ALL PRIVILEGES ON NAME-YOUR-DB.* TO 'YOUR-DB-USER'@'localhost' IDENTIFIED BY 'YOUR-DB-USER-PASSWORD';
FLUSH PRIVILEGES;
exit
```
8. Cleanup
```
sudo apt-get autoremove
```
9. Changing Directories
```
cd var/www/html
rm index.html
```
10. Downloading MyBB
```
$ git clone https://github.com/mybb/mybb2.git
mv mybb2* .
rm -rf mybb2
```
