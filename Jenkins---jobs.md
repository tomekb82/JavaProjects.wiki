# Jenkins configuration
JDK->	JDK installations:
    Name: jdk1.7
    JAVA_HOME: /opt/java/jdk1.7.0_67

Maven-> Maven installations
    Name: maven 3.2.2
    MAVEN_HOME : /opt/apache-maven-3.2.2/

Maven Project Configuration-> Local Maven Repository: Default (.m2 repository)

Jenkins Location->Jenkins URL: http://localhost:8888/
Jenkins Location->System Admin e-mail address: tomcio.palucj@domena.pl

CVS:
    Default Compression Level: 3			
    Private Key Location: /home/jenkins/.ssh/id_rsa			
    Private Key Password			
    Known Hosts Location: /home/jenkins/.ssh/known_hosts			
    Authentication

Subversion-> Subversion Workspace Version: 1.6


## build project

Set radiobox: Maven project

Set checkbox: Discard Old Builds
Strategy: Log rotation
Max # of builds to keep: 2

Source Code Management:  Subversion 
Repository URL: https://svn....
Local module directory (optional): .
Repository depth: infinity

Check-out Strategy: Emulate clean checkout ...
Repository browser: Auto

Build->Root POM: pom.xml
Build->Goals and options: clean install -Dmaven.test.skip=true

Post Steps: Run only if build succeeds 

## copy package (war/ear)

Source Code Management: None
Build->Execute shell: cp /.../src/target/*.ear /opt/jboss6/jboss-eap-6.1/standalone/deployments/

## create tunnel

set checkbox 'This build is parameterized'
add 2 String parameters:
    - Name: uzytkownik
      Default Value:
      Description: uzytkownik
    - Name: haslo
      Default Value:
      Description: haslo

Source Code Management: None 

Build->Execute shell:

    BUILD_ID=dontKillMe
export BUILD_ID  
cp /opt/jenkins/vpn.txt /opt/jenkins/vpn.conf
echo "XAuth username ${uzytkownik}">>/opt/jenkins/vpn.conf
echo "XAuth password ${haslo}">>/opt/jenkins/vpn.conf
echo "Rozlaczam istniejace tunele ssh"                                                                                                  
killall ssh || true                                                                                                                     
echo "Stopuje VPN.\n";                                                                                                                  
sudo /sbin/vpnc-disconnect || true                                                                                                      
cp /opt/jenkins/vpn.conf /etc/vpnc/vpn.conf                                                                                       
echo "Startuje VPN\n";                                                                                                        
sudo /sbin/vpnc vpn;                                                                                                                 
sudo /sbin/route del default                                                                                                            
sudo /sbin/route add default gw 10.0.0.1                                                                                                
sudo /sbin/route add -net 10.232.244.22 netmask 255.255.255.0 gw 10.44.22.1                                                              
echo "Tworze tunele ssh\n";                                                                                                             
nohup ssh -N -L \*:1234:10.11.33.44:4444 user@10.22.33.44 2>&1 &                                                                 
nohup ssh -N -L \*:6655:10.33.11.66:5566 user@10.22.33.44 2>&1 & 
nohup ssh -N -L *:2233:10.22.44.11:1122 user@10.22.33.44 2>&1 &                                                                  
echo "Proces wystartowany\n";                                               

## close tunnel

Source Code Management: None
Build -> Execute shell: 
Command: 
echo "Rozlaczam istniejace tunele ssh";                                                                                             
killall ssh || true
echo "Stopuje VPN.\n";                                                                                                             
## deploy script

Source Code Management: None

Build-> Execute shell->Command:
    rm -f /opt/jboss6/jboss-eap-6.1/standalone/deployments/*ear.deployed 
    sleep 10 
    rm -f /opt/jboss6/jboss-eap-6.1/standalone/deployments/* || true 

Post-build Actions-> Build other projects -> Projects to build: <JenkinsProjectName>
Set radiobox: Trigger only if build is stable

Post-build Actions->Join Trigger 
Projects to build once, after all downstream projects have finished: copy ear/war

	 



