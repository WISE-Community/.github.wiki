## Description
This page contains the instructions on how to install WISE on your production server. These specific instructions are for installing WISE onto an Ubuntu server, but WISE should work on other types of Linux servers.

### Update Ubuntu
```
sudo apt update -y
```
```
sudo apt upgrade -y
```

### Install MySQL

```
sudo apt install mysql-server -y
```

Connect to mysql so you can run mysql commands.
```
sudo mysql
```

While in mysql, run these commands. Make sure to replace replace-this-with-a-password and remember the password for later.
```
create database wise_database;
CREATE USER 'wiseproduser'@'%' IDENTIFIED BY 'replace-this-with-a-password';
GRANT ALL PRIVILEGES ON wise_database.* TO 'wiseproduser'@'%';
FLUSH PRIVILEGES;
```

### Install Redis

```
sudo apt install redis-server -y
```

```
sudo vim /etc/redis/redis.conf
```

With the redis.conf file open, change
```supervised no```
to
```supervised systemd```


### Install Nginx

```
sudo apt install nginx -y
```

### Install Java

```
sudo apt install openjdk-11-jdk-headless -y
```

### Create Tomcat group
```
groupadd -g 1001 tomcat
```

### Create tomcat user
```
useradd -u 1001 -g tomcat -c "Apache Tomcat" -d $CATALINA_HOME -s /usr/sbin/nologin tomcat
```

### Add ubuntu user to tomcat group
```
usermod -a -G tomcat ubuntu
```

### Create Tomcat directory
```
mkdir /opt/tomcat
```

### Make tomcat user the owner of the tomcat directory
```
chown tomcat:tomcat /opt/tomcat
```

### Download Tomcat 9
```
wget -P /tmp https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.82/bin/apache-tomcat-9.0.82.tar.gz
```

### Unpack Tomcat 9
```
tar xzvf /tmp/apache-tomcat-9.0.82.tar.gz -C /opt/tomcat --strip-components=1
```

### Give tomcat user ownership of the tomcat directory contents
```
chown -R tomcat:tomcat /opt/tomcat
```

### Give tomcat user execute permission on tomcat bin folder
```
chmod -R u+x /opt/tomcat/bin
```

### Create the Tomcat service file

Open the tomcat.service file for editing. This file does not exist yet.
```
sudo vim /etc/systemd/system/tomcat.service
```

Paste the text below into the tomcat.service file.
```
[Unit]
Description=Tomcat
After=network.target

[Service]
Type=forking

User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-1.11.0-openjdk-amd64"
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
Environment="CATALINA_OPTS=-Xms512M -Xmx2048M -server -XX:+UseParallelGC"

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```

### Remove the default Tomcat ROOT folder
```
rm -rf /opt/tomcat/webapps/ROOT
```

### Add https to the Tomcat server.xml file
```
sed 's/<Connector port="8080"/<Connector port="8080" scheme="https"/' -i $CATALINA_HOME/conf/server.xml
```

### Reload the daemon
```
systemctl daemon-reload
```

### Start Tomcat
```
systemctl start tomcat
```

### Enable Tomcat on startup
```
systemctl enable tomcat
```

### Create Tomcat curriculum and studentuploads folders
```
sudo -u tomcat -g tomcat mkdir /opt/tomcat/webapps/curriculum
sudo -u tomcat -g tomcat mkdir /opt/tomcat/webapps/studentuploads
```