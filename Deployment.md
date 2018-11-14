Deploy Ubuntu 18 LTS on your server.

# Setup environment & Webserver requirement

# Add User
adduser "username"
usermod -aG sudo "username"

> sudo apt-get update

> sudo apt-get install unzip zip

> sudo apt-get install git-core

> sudo apt-get install mysql-server

> sudo apt install apache2

> sudo apt install php-pear php-fpm php-dev php-zip php-curl php-xmlrpc php-gd php-mysql php-mbstring php-xml libapache2-mod-php

> sudo service apache2 restart

## Secure MySQL

> mysql_secure_installation

Put password and set all to yes.

Try to login:
> mysql -u root -p


# Musqito

> sudo apt-get install mosquitto

> sudo apt-get install python-pip python-dev build-essential 

> sudo pip install --upgrade pip 

> sudo pip install paho-mqtt

# Get Source Code

Github page: https://github.com/geoenvo/cbfews/

Get to your home folder then :
mkdir cbfews
cd cbfews
git clone https://github.com/geoenvo/cbfews

Copy all cbfews dir to /var/www/html/

# Deploy database
mysql -u root -p

CREATE DATABASE kalikatir;
CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
FLUSH PRIVILEGES;

mysql -u username -p database_name < /home/path_to/file.sql
mysql -r username -p
use kalikatir
show tables;

# Edit Config
sudo nano /var/www/html/config/db_con.php

$myDBuserName="username";
$myDBpassword="password";
$myDBhostname="localhost";
$myDBname="kalikatir";

check url





