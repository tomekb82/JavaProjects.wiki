sudo apt-get -y install alien

cd Downloads

ls sqldev*

sudo alien -ic sqldeveloper-4.0.2.15.21-1.noarch.rpm

ls /opt/sqldeveloper

ls -l $(which sqldeveloper)

a=$(which sqldeveloper)

ls -l /opt/java/jdk

sudo sed -i "1 i unset GNOME_DESKTOP_SESSION_ID" $a

sudo sed -i "1 i export JAVA_HOME=/opt/java/jdk" $a

cat $a