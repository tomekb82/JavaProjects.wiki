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

