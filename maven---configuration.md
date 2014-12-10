- local repo:
$ vim /home/tomek/apache-maven-3.2.2/conf/settings.xml
...
<localRepository>/home/tomek/apache-maven-3.2.2/repo</localRepository>
...

- maven home:
$ cat /home/tomek/.profile 
...
export MAVEN_HOME=/home/tomek/apache-maven-3.2.2
export PATH=$PATH:/home/tomek/apache-maven-3.2.2/bin

- compile
$ sudo mvn clean package -s /home/tomek/apache-maven-3.2.2/conf/settings.xml


