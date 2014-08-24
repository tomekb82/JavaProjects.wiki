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