# PostgreSQL

- object-relational database management system (RDBMS)
- open-source
- stable release:  12.3


### 1. Installation

```
apt-get install postgresql-12
```



All the postgres tools and programs live inside these two directories:

```
/usr/bin/
/usr/lib/postgresql/12/bin
```

- insert screenshots



The programs we will be using in this tutorial include:

- pg_lsclusters
- pg_ctlcluster
- psql
- postgres
- pg_createcluster



To be able to use the programs in `/usr/lib/postgres/12/bin`, we must add this directory to our environment.



`vim /etc/environment`

```
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/lib/postgresql/12/bin"
```





### 2. Connecting to a Database

#### 2.1 Database Clusters

After installation, postgres automatically creates a **database cluster** located at `/var/lib/postgresql/12/main`. A database cluster is a database storage area on disk. It is a collection of databases that is managed by a single instance of a running database server.

To see all database clusters on your system, run `pg_lsclusters`

- insert screenshot

I have two clusters, one for PostgreSQL 11 and one for PostgreSQL 12, as I have both versions on my system. The first runs on port 5432 - the default port for PostgreSQL connections - and the second runs on port 5433. Later when we create another cluster in a custom directory, we will have to change it's port number to one not currently in use.



If the cluster is down, we need to start the postgres server:

`pg_ctlcluster 12 main start`



#### 2.2 Database Roles

- Database access permissions are managed using the concept of roles. 
- A role can be thought of as a database user, or a group of database users.
- Database roles are conceptually separate from operating system users.
- A role can have a number of attributes that define its privileges, such as the ability to login, create databases, or create other users.
- Every connection to a database is made using the name of some particular role.



*Some of the following may only be relevant to UNIX-based systems*

A postgres *superuser* is a database role which bypasses all permission checks. Each database cluster that is created is created with a superuser role. For the default cluster that was created with the installation of PostgreSQL, the superuser is called 'postgres'. This is the only role that exists in that cluster, and therefore the role that we must connect as. Once connected, we may choose to create other roles.

We will be using the terminal based client `psql` to connect to this cluster as as the role 'postgres'.

psql connects over UNIX sockets using *peer authentication*, which requires that the current UNIX user have the same name as the connecting psql user. Therefore, in order to connect to this default cluster, we must be signed in as the UNIX user `postgres`.

When PostgreSQL was installed, it created a new UNIX user by the name of *postgres*. This can be verified by looking at the file `/etc/passwd`.

Therefore, to connect we must preface our command with something like the following:

`sudo -u postgres`



In addition to the role, we need two more pieces of information - the database in the cluster we wish to connect to, and the port the cluster is running on.

During the cluster initialization, two databases are automatically created:

1. *postgres*
2. *template1*



The port of the database cluster can be found by running `pg_lsclusters` as we did earlier. If you only have one version of PostgreSQL installed, it will be `5432`.





#### 2.3 Connecting to the *postgres* Database

Now we can put all of these pieces together to connect to the postgres database.

`sudo -u postgres psql -p 5433 -d postgres`

Note that psql will connect to port 5432 by default if the port flag is omitted, and psql will connect to the database postgres by default if the database flag is omitted.



To verify the connection information once inside the interactive terminal, run `\conninfo`



### 3. Creating a Database


Our goal will be to create a database with this schema:

```sql
create table team_members (
    team_member_student_id CHAR(9) NOT NULL,
    team_member_name VARCHAR(100) NOT NULL,
    team_member_role CHAR(6) NOT NULL CHECK (team_member_role IN (‘leader’, ‘liason’, ‘member’)),
    PRIMARY KEY(team_member_student_id)
);
```



Since I don't want to keep having to use the postgres role, I am going to define a new role called `marcus`, which is the name of my UNIX account. To create this role you must be connected to a database, as demonstrated in section 2.3.

 ```
postgres=# create role marcus;
postgres=# alter role marcus with login;
postgres=# alter role marcus with createdb;
postgres=# alter role marcus with createrole;
 ```

To see a list of all roles and their attributes in the cluster, run `\du` in psql.



Now we can connect to the `postgres` database with the role `marcus`

`psql -U marcus -p 5433 -d postgres`



Next, let's create a new database!

```
postgres=> CREATE DATABASE afcc;
CREATE DATABASE
```



Connect to the database:

`psql -U marcus -d afcc -p 5433`

We can either write out the table schema for `team_members` in the interactive console, or we can save it in a file and pass it to psql on the command line:

`psql -U marcus -d afcc -p 5433 -f team_members.sql`



To test out the new table in this new database, let's connect to the afcc database and run the following commands:

```
afcc=>INSERT INTO team_members ('101615861', 'Marcus Valentino', 'leader');

afcc=>SELECT * FROM team_members;
```





### 4. Creating  a Database Cluster

-- TODO





# Psycopg2

created by Marcus Valentino
last modified: 21/5/20 7:22 PM

