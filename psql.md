
$ sudo su - postgres

- logowanie do konkretnej b.d.

$ psql -U postgres -d lportal

- wyświetlanie przyfatnych informacji:

    \list lists all databases

    \dt lists all tables in the current database

- tworzenie nowej b.d.



$ psql -U postgres

postgres=# \l

postgres=# CREATE DATABASE PowerModule WITH OWNER postgres ENCODING 'UTF8';
CREATE DATABASE




