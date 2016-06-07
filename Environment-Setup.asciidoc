**VM Environment**

1.	Installation of Ubuntu 14.04 on virtual box.
2.	Set static ip 172.28.1.XX (whichever available)
3.	Install MySQL workbench using following command :
a)	wget http://dev.mysql.com/get/mysql-apt-config_0.3.5-1ubuntu14.04_all.deb
b)	sudo dpkg -i mysql-apt-config_0.3.5-1ubuntu14.04_all.deb
c)	sudo apt-get update –y
d)	sudo apt-get install mysql-workbench
e)	mysql-workbench –version
f)	sudo update-rc.d mysql enable
g)	sudo apt-get install mysql-server

Note: In case port 3306 is not enabled, use following command:
a)	sudo iptables -L -v --line-numbers
b)	sudo ufw status verbose
c)	sudo ufw allow 3306
d)	sudo service mysql restart

4.	Install RabbitMQ for Ubuntu 14.04 using following command :
a)	sudo add-apt-repository 'deb http://www.rabbitmq.com/debian/ testing main'
b)	wget -O- https://www.rabbitmq.com/rabbitmq-signing-key-public.asc
c)	sudo apt-key add rabbitmq-signing-key-public.asc
d)	sudo apt-key add –
e)	sudo apt-get update
f)	sudo apt-get install rabbitmq-server
g)	sudo rabbitmqctl status
h)	sudo rabbitmq-plugins enable rabbitmq_management

5.	Install Java using following command :
a)	sudo apt-get update
b)	java -version
c)	sudo apt-get install default-jdk
d)	sudo apt-get install default-jre
e)	sudo apt-get install openjdk-7-jre
f)	sudo apt-get install python-software-properties
g)	sudo add-apt-repository ppa:webupd8team/java
h)	sudo apt-get update
i)	sudo apt-get install oracle-java6-installer
j)	sudo apt-get install oracle-java7-installer
k)	sudo apt-get install oracle-java8-installer
l)	sudo update-alternatives --config java
m)	exit
n)	export JAVA_HOME=/usr/lib/jvm/java-8-oracle
6.	Install Jetty8 using following command :
a)	sudo apt-get install jetty8
b)	sudo service jetty8 start * Not starting jetty - edit /etc/default/jetty8
c)	To enable Jetty so that we can start the service, edit /etc/defaults/jetty8
Change NO_START=1 to NO_START=0 
d)	Let's check where Jetty 8 listens :
sudo netstat -naptu | grep 8080 tcp6 0 0 127.0.0.1:8080 :::* LISTEN 8409/java
e)	Open file vi /etc/jetty8/jetty.xml. Find line below (line 39):
<Set name="host"><Property name="jetty.host" /></Set>
f)	sudo service jetty8 start
g)	sudo service jetty8 restart
