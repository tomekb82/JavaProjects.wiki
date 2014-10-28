(wykonuj backup o 4 i 16 kazdego dnia)

$ cat /home/tomekb/.pgpass 
localhost:5432:*:postgres:postgres

$ crontab -e

* 4,16 * * * /home/tomekb/pg_backup.sh