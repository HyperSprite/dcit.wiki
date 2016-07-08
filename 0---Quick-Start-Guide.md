##Setting up Node, MongoDB and DCIT 

This is an example to setup a fresh install of Nodejs and MongoDB on a single host. At the heart of it, DCIT is just a Nodejs application that uses MongoDB 3.2 as a back end so there are certainly many other ways you could get this up and running.

>The following assumes RHEL/CentOS/OEL linux 6.5 or 7 and you are logged in as a normal user with sudo access.

####Prerequisits 
```bash
# switch to root user
sudo -i

#install pre-reqs
yum update -y
yum install git -y

#setup app directories
mkdir -p /var/appjs/{dcit,userdata,log}
# mongodb data files          
mkdir -p /space/db/{mongodb,backup}
# app directories                  
mkdir /opt/{nodejs,mongodb,bin,config}              

#add non priv user for nodejs and mongodb
useradd -mrU appjs

chown appjs -R /var/appjs
chgrp appjs -R /var/appjs
chown appjs -R /opt/nodejs
chgrp appjs -R /opt/nodejs

useradd -M -r --home-dir /opt/mongodb mongodb
chown mongodb -R /opt/mongodb
chgrp mongodb -R /opt/mongodb
chown mongodb:mongodb -R /space/db/

groupadd logwriters
usermod -aG logwriters mongodb
usermod -aG logwriters appjs
chgrp -R logwriters /var/appjs/log
chmod -R 774 /var/appjs/log
```
#### Downlaod and install nodejs server binaries
```bash
# switch to appjs user
su appjs
cd ~/
mkdir ~/download
cd download
wget https://nodejs.org/dist/v6.2.2/node-v6.2.2-linux-x64.tar.xz    
#adjust this line and later lines with correct version
unxz node-v6.2.2-linux-x64.tar.xz
tar -xf node-v6.2.2-linux-x64.tar
# cleanup
rm node-v6.2.2-linux-x64.tar                        
cd /opt/nodejs/
# move contents of node download to /opt/nodejs
mv /home/appjs/download/node-v6.2.2-linux-x64/* .
ls   #Should read $ bin  CHANGELOG.md  include  lib  LICENSE  README.md  share
export PATH=/opt/nodejs/bin:$PATH
export NODE_PATH=opt/nodejs/lib/node_modules
# add autocomplete to shell
npm completion >> ~/.bashrc
# refresh shell                         
source ~/.bashrc                                    
cd ~
# check node version $ v6.2.2 (or whatever version you are installing)
node -v
#cleanup                                       
rm -r /home/appjs/download/node-v6.2.2-linux-x64
# switch back to root user
exit                                                
```
#### Downlaod and install mongodb server binaries
```bash
#switch to mongodb user 
su mongodb
cd ~ # should be in /opt/mongodb                                             
wget http://fastdl.mongodb.org/linux/mongodb-linux-x86_64-rhel62-3.2.7.tgz
tar -zxf mongodb-linux-x86_64-rhel62-3.2.7.tgz
rm mongodb-linux-x86_64-rhel62-3.2.7.tgz
mv mongodb-linux-x86_64-rhel62-3.2.7/* .
rm -r mongodb-linux-x86_64-rhel62-3.2.7
exit
```
####Setup Mongodb files
```bash
#as root
```
Here we are creating new files and adding the code. You can use whatever text editor you like. If you are new to text editors in linux, I recomend Nano. To start nano and create/edit a file, the command would look like this.
```bash
nano /opt/bin/mongodb-start
```
Once you are done adding your contents, you can press CTRL + O to save and CTRL + X to exit that file. Create the following files and paste the commands shown:

**/opt/bin/mongodb-start**
```bash
#!/bin/sh

/opt/mongodb/bin/mongod --config /opt/config/mongodb \
## --upgrade \ ##runs a database upgrade option if needed \

```
**/opt/bin/mongodb-stop**
```bash
#!/bin/bash

pid=`ps -o pid,command ax | grep mongod | awk '!/awk/ && !/grep/ {print $1}'`;
if [ "${pid}" != "" ]; then
    kill -2 ${pid};
fi

```
**/opt/config/mongodb**
```bash
# Configuration Options for MongoDB
#
# For More Information, Consider:
# - Configuration Parameters: http://www.mongodb.org/display/DOCS/Command+Line+Parameters
# - File Based Configuration: http://www.mongodb.org/display/DOCS/File+Based+Configuration

dbpath = /space/db/mongodb
logpath = /var/appjs/log/mongodb.log
logappend = true

bind_ip = 127.0.0.1
port = 27017
fork = true

# auth = true
noauth = true
```
**/etc/init.d/mongodb**
```bash

#! /bin/sh
#
# mongodb – this script starts and stops the mongodb daemon
#
# chkconfig: - 85 15
# description: MongoDB is a non-relational database storage system.
# processname: mongodb
# config: /opt/config/mongodb
# pidfile: /opt/mongodb/mongo.pid

PATH=/opt/mongodb/bin:/sbin:/bin:/usr/sbin:/usr/bin
NAME=mongodb

test -x $DAEMON || exit 0

set -e

case "$1" in
  start)
        echo -n "Starting MongoDB... "
        su - mongodb -c "/opt/bin/mongodb-start"
        ;;
  stop)
        echo -n "Stopping MongoDB"
        /opt/bin/mongodb-stop
        ;;
      *)
            N=/etc/init.d/$NAME
            echo "Usage: $N {start|stop}" >&2
            exit 1
            ;;
    esac

    exit 0

```
**/etc/init.d/disable-transparent-hugepages**
```bash

#!/bin/sh
### BEGIN INIT INFO
# Provides:          disable-transparent-hugepages
# Required-Start:    $local_fs
# Required-Stop:
# X-Start-Before:    mongod mongodb-mms-automation-agent
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Disable Linux transparent huge pages
# Description:       Disable Linux transparent huge pages, to improve
#                    database performance.
### END INIT INFO

case $1 in
  start)
    if [ -d /sys/kernel/mm/transparent_hugepage ]; then
      thp_path=/sys/kernel/mm/transparent_hugepage
    elif [ -d /sys/kernel/mm/redhat_transparent_hugepage ]; then
      thp_path=/sys/kernel/mm/redhat_transparent_hugepage
    else
      return 0
    fi

    echo 'never' > ${thp_path}/enabled
    echo 'never' > ${thp_path}/defrag

    unset thp_path
    ;;
esac

```

#####Fix Hugepages
MongoDB needs hugepages disabled, see [this] (https://docs.mongodb.com/manual/tutorial/transparent-huge-pages/) for more information. 
```bash
chmod 755 /etc/init.d/disable-transparent-hugepages
chkconfig --add disable-transparent-hugepages
```
#####Set MongoDB as a service
```bash
chmod +x /opt/bin/*
chmod +x /etc/init.d/mongodb
chkconfig --add mongodb
chkconfig mongodb on
# start mongodb
service mongodb start
#switch to mongodb user
su mongodb
cd ~/
echo 'export PATH=/opt/mongodb/bin/:$PATH' >> ~/.bashrc
. ~/.bashrc

mongodb # returns "MongoDB shell version: 3.2.7"
# set the log rotate from the mongo prompt >
```
```js
use admin
db.runCommand({logRotate:1})
```
```bash
# switch to root
exit
```
####Install DCIT
```bash
# switch to apppjs
su appjs
echo 'export PATH=/opt/nodejs/bin/:$PATH' >> ~/.bashrc
echo 'export NODE_PATH=opt/nodejs/lib/node_modules' >> ~/.bashrc
. ~/.bashrc
cd /var/appjs
git clone https://github.com/HyperSprite/dcit.git

cd /dcit
npm install --production
```
Create and edit the credentials.js file. Use the ```credentials-file-example.js``` as an example. See [this](https://github.com/HyperSprite/dcit/wiki/1.---Install) for more information.

####Install PM2, this is a process manager for Node applications. 
```bash
npm install pm2@latest -g

pm2 start pm2env.json --env production
pm2 save
exit
# as root
env PATH=$PATH:/opt/nodejs/bin pm2 startup redhat -u appjs --hp /home/appjs
```

####Setup port forward to 80 and 443 on 6.5
Edit the ```/etc/sysctl.conf``` and update the following line to =1
```net.ipv4.ip_forward = 1```
Then apply them
```bash
sysctl -p
sysctl --system
```
Add the rules to port forward to iptables
```bash
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j REDIRECT --to-port 3000
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 3080
service iptables save # saved in /etc/sysconfig/iptables
service iptables restart
chkconfig --level 345 iptables on
```

####Setup port forward to 80 and 443 on 7.0
```bash
yum install firewalld -y
systemctl restart firewalld
firewall-cmd --zone=public --add-masquerade --permanent
firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-service=https --permanent
firewall-cmd --zone=public --add-forward-port=port=80:proto=tcp:toport=3080 --permanent
firewall-cmd --zone=public --add-forward-port=port=443:proto=tcp:toport=3000 --permanent
systemctl restart firewalld
firewall-cmd --state
firewall-cmd --get-zones
# check ports
ss -antlup | grep
```

####Backup and Restore

Earlier we created a directory ```/space/db/backup```, replace this with an NFS mount or other remote storage option if you want to have these backups land on a filer.
#####Backup
Create a file called ```/opt/bin/dcit-backup.sh``` and add the following.
```bash
#!/bin/sh
su mongodb -c "cd /space/db/backup&& mkdir `date +%m%d%y` && /opt/mongodb/bin/mongodump -h localhost -d dcit -o `date +%m%d%y`"
```
This will: 
 - su to mongodb user
 - switch to the backup location
 - make a new directory with the date
 - run mongodump on the local host instance of dcit and put it in that date directory

Set the script as an executable and open up crontab and add the job
```bash
chmod +x /opt/bin/dcit-backup.sh
crontab -e
# put this in crontab
45 1 * * * /opt/bin/dcit-backup.sh
# verify the job
crontab -l
```
#####Restore
> Note: This assumes you are restoring a file from today's date. If you are restoring an older file, change the ````date +%m%d%y```` to the folder name.
```bash
su mongodb
cd /space/db/backup
rm `date +%m%d%y`/dcit/sessions*
rm `date +%m%d%y`/dcit/fileinfo*
mongorestore --host localhost --port 27017 --db dcit --drop /space/db/backup/`date +%m%d%y`/dcit
exit
su appjs
pm2 status dcit
```

 - su to mongodb user
 - switch to ```/space/db/backup``` directory
 - delete the sessions file
 - delete the file upload file
 - restore the database to the 

> Delete the sessions.bson files before restoring, a new one will be created on startup. If you notice strange issues, such as only one user can log in at a time, this is due to a corrupt sessions db.

####Update DCIT to the latest code
When you want to update DCIT to the latest code, run the following commands
```bash
git pull origin master
pm2 restart dcit
pm2 status
```
This will:

 - Pull down the latest code
 - Restart DCIT web service
 - Show the web service status
>Look at the web service status and see that the application is running for more than a few seconds. Also, look at the **restarts** and make sure it has only restarted once. If it looks like it is looping through restarts, there may be an issue.
