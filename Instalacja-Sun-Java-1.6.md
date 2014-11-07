
JDK: http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

- sprawdzenie czy mamy zainstwalowane (tylko openjdk):

tomek@tomek-ThinkPad-T400:/$ ls /usr/lib/jvm/

default-java        java-1.6.0-openjdk-i386  java-6-openjdk-i386

java-1.5.0-gcj-4.6  java-6-openjdk           java-7-openjdk-i386

java-1.6.0-openjdk  java-6-openjdk-common

- $  sudo vim /etc/apt/sources.list

deb http://ftp.us.debian.org/debian/ squeeze main non-free 

- sudo apt-get update

- sudo apt-get install sun-java6-jre

- sudo apt-get install sun-java6-jdk

- sudo vi /etc/environment
 
JAVA_HOME=/usr/lib/jvm/java-6-sun-1.6.0.26

-  vim ~/.bash_profile 

tomekb@tomekb-Vostro-3500:~$ mcedit .profile

tomekb@tomekb-Vostro-3500:~$ mcedit .bashrc

tomekb@tomekb-Vostro-3500:~$ vim .bashrc
tomekb@tomekb-Vostro-3500:~$ vim .bash_profile 
export JAVA_HOME=/usr/lib/jvm/java-6-sun-1

export PATH=$PATH:/usr/lib/jvm/java-6-sun-1.6.0.26/bin

- sprawdzenie:

tomek@tomek-ThinkPad-T400:/$ echo $JAVA_HOME

/usr/lib/jvm/java-6-sun-1.6.0.26/bin/java

tomek@tomek-ThinkPad-T400:/$ echo $PATH

/usr/lib/lightdm/lightdm:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/lib/jvm/java-6-sun-1.6.0.26/bin



$ sudo update-alternatives --remove "java" /usr/lib/jvm/java-6-openjdk-i386/jre/bin/java
$ update-alternatives --config java 
