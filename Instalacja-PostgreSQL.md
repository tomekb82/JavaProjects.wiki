Installing PostgreSQL Database

1. Install PostgreSQL using the apt-get command in gnome-terminal:
   `sudo apt-get install postgresql libpq-dev`

2. after installation is complete, change user to the PostgreSQL user:
    `sudo su - postgres`

3. You are now working as the PostgreSQL user. Now, let’s change your database password to be more robust. In this example, I’m setting the password as “s0meth1ng”:
    `$: psql -d postgres -U postgres`

    `psql (9.1.3) Type "help" for help.`

    `postgres=# alter user postgres with password 's0meth1ng'; ALTER ROLE`

    `postgres=# q`
 
4. Restart the PostgreSQL database to let the changes take effect:	
    `sudo /etc/init.d/postgresql restart`

5. Run client: `pgadmin3`
