https://stackoverflow.com/questions/26441873/starting-postgresql-and-pgadmin-in-windows-without-installation

to start postgres sql database from zip file download and unzip in program files:

initdb.exe -D C:\Users\costco\pgdata -U postgres -W -E UTF8 -A md5

from 
C:\Program Files\postgresql-10.1-3-windows-x64-binaries\pgsql\bin>


---------------
Download the ZIP file from https://www.enterprisedb.com/products-services-training/pgbindownload
Unzip the archive into a directory of your choice (the archive is created such that unzipping it, it will create a directory pgsql with everything else below that)
Run initdb (this can be found in the subdirectory pgsql\bin)

initdb -D c:\Users\Arthur\pgdata -U postgres -W -E UTF8 -A md5
This will create the postgres "data directory" (aka the "cluster") in c:\Users\Arthur\pgdata. You need to make sure that the user running this command has full read/write privileges on that directory.

-U postgres creates the superuser as postgres, -W will prompt you for the password of the superuser, -E UTF8 will create the database with UTF-8 encoding and -A md5 enables the password authentication.

To start Postgres, run:

pg_ctl -D c:\Users\Arthur\pgdata start
this has(!) to be done as the user who ran initdb to avoid any problems with the access to the data directory.

To shutdown Postgres, run:

pg_ctl -D c:\Users\Arthur\pgdata stop
psql.exe (the command line client) is located in the bin directory. Starting with Postgres 9.6 the pgAdmin executable pgAdmin4.exe is located in the sub-directory "pgAdmin 4\bin".


Then to get postgres.sql prompt use psql.exe