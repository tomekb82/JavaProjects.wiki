http://johnjianfang.blogspot.com/2011/04/freetds-linux-client-for-ms-sql-server.html
1) Download freetds

wget http://ibiblio.org/pub/Linux/ALPHA/freetds/stable/freetds-stable.tgz

2) Compile and install freetds as root

tar zxvf freetds-stable.tgz
cd freetds-0.82/
./configure --prefix=/usr/local/freetds --enable-msdblib
make
make install

3) Edit configuration file. I added the following portion to
/usr/local/freetds/etc/freetds.conf.

[MSSQL1]
host = MSSQL1.telluriumsource.org
port = 1433
tds version = 8.0

[MSSQL2]
host = MSSQL2.telluriumsource.org
port = 1433
tds version = 8.0

4) Add environment variables by adding the following lines
to /etc/profile.

export TDSVER=8.0
export FREETDS_HOME=/usr/local/freetds
export PATH=$FREETDS_HOME/bin:$PATH

5) Use tsql tool to connect to Database. For the databases I
registered in /usr/local/freetds/etc/freetds.conf, you can use
-S servername to specify the database, for example,

tsql -S MSSQL1 -U 'NTDomain\jfang' -D databaseName 

$ tsql -S qualent -U 'sa' -D DATABASENAME
1> select * from Users;
2> go

sqsh -S1.2.3.4 -Ppasswd -Uuser -DdatabaseName
select top 1 * from tableName 
===================================================================

- install

    sudo apt-get install freetds
    
    sudo apt-get install sqsh

- configure:

/etc/freetds/freetds.conf

    [MSuck]
    host = msuckserver
    port = 1433
    tds version = 8.0

$ cat ~/.sqshrc

    \set username=msqlloginname
    \set password=msqlloginpassword  
    \set database=msqldbname
    \set style=vert

$ sqsh -SMSuck

`sqsh-2.1 Copyright (C) 1995-2001 Scott C. Gray`
`This is free software with ABSOLUTELY NO WARRANTY`
`For more information type '\warranty'`
`1> select field1, field2, field3 from table where field1 = 'test';`
`2> go`
`field1: test`
`field2: other data`
`field3: `

`(1 row affected)`
`1> exit`
`user@laptop:~$`


$ cat /etc/freetds/freetds.conf
#   $Id: freetds.conf,v 1.12 2007/12/25 06:02:36 jklowden Exp $
#
# This file is installed by FreeTDS if no file by the same 
# name is found in the installation directory.  
#
# For information about the layout of this file and its settings, 
# see the freetds.conf manpage "man freetds.conf".  

# Global settings are overridden by those in a database
# server specific section
[global]
        # TDS protocol version
;	tds version = 4.2

	# Whether to write a TDSDUMP file for diagnostic purposes
	# (setting this to /tmp is insecure on a multi-user system)
;	dump file = /tmp/freetds.log
;	debug flags = 0xffff

	# Command and connection timeouts
;	timeout = 10
;	connect timeout = 10
	
	# If you get out-of-memory errors, it may mean that your client
	# is trying to allocate a huge buffer for a TEXT field.  
	# Try setting 'text size' to a more reasonable limit 
	text size = 64512

# A typical Sybase server
[egServer50]
	host = symachine.domain.com
	port = 5000
	tds version = 5.0

# A typical Microsoft server
[egServer70]
	host = ntmachine.domain.com
	port = 1433
	tds version = 7.0



$ telnet IP_OR_MSSQL_SERVER_NAME 1433

http://richbs.org/post/43142767072/connecting-to-microsoft-sql-server-from-unix-linux-mac


----------------------------------------------------------------------
 FreeTDS, a Linux client for MS SQL server
Here are the steps to install and run FreeDTS in Linux.

1) Download freetds

wget http://ibiblio.org/pub/Linux/ALPHA/freetds/stable/freetds-stable.tgz

2) Compile and install freetds as root

tar zxvf freetds-stable.tgz
cd freetds-0.82/
./configure --prefix=/usr/local/freetds --enable-msdblib
make
make install

3) Edit configuration file. I added the following portion to
/usr/local/freetds/etc/freetds.conf.

[MSSQL1]
host = MSSQL1.telluriumsource.org
port = 1433
tds version = 8.0

[MSSQL2]
host = MSSQL2.telluriumsource.org
port = 1433
tds version = 8.0

4) Add environment variables by adding the following lines
to /etc/profile.

export TDSVER=8.0
export FREETDS_HOME=/usr/local/freetds
export PATH=$FREETDS_HOME/bin:$PATH

5) Use tsql tool to connect to Database. For the databases I
registered in /usr/local/freetds/etc/freetds.conf, you can use
-S servername to specify the database, for example,

tsql -S MSSQL1 -U 'NTDomain\jfang' -D databaseName 
