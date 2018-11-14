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

> sudo apt-get install mosquitto-clients

> sudo apt-get install python-pip python-dev build-essential 

> sudo apt-get install libmysqlclient-dev

> sudo pip install --upgrade pip 

> sudo pip install requests

> sudo pip install paho-mqtt

> sudo pip install MySQL-python

Test Mosquitto client
> mosquitto_sub -h [host] -p 1883 -u [username] -P [pass] -t [topic_name]

Create Mosquitto user and password
> sudo mosquitto_passwd -c /etc/mosquitto/passwd [username]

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

# Setup MQTT Client
> Rename /cbfews/mqtt/kalikatir_mqtt_sub.py --> /cbfews/mqtt/kalikatir_mqtt_sub.py.orig

> Rename /cbfews/mqtt/kalikatir_send_alarm.py --> /cbfews/mqtt/kalikatir_send_alarm.py.orig

> Edit /cbfews/mqtt/kalikatir_mqtt_sub.py

> broker = 'broker_host'

> broker_topic = 'topicname'

> mysql_username = 'username'

> mysql_passwd = 'password'

> mysql_db = 'dbname

> mqttc.reinitialise(client_id="CLIENT_ID", clean_session=True, userdata=None)

Client ID must be unique

> mqttc.username_pw_set("username", password="password")

Broker host unsername and password

# Add cronjob
crontab -e
*/5 * * * * /bin/bash /home/geo/cbfews/cbfews/mqtt/handler.sh
run handler every 5 minutes
