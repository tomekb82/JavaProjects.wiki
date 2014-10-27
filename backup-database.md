(wykonuj backup o 4 i 16 kazdego dnia)

$ crontab -e

* 4,16 * * * /home/tomekb/pg_backup.sh