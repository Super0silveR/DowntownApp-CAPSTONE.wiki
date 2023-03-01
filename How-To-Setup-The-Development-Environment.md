## Contents
1. [Goal](#goal)
2. [Installation](#install)
3. [Docker Setup](#docker-setup)
4. [PgAdmin4 Setup](#pgadmin4-setup)
5. [Run the Backend!](#run-backend)

> Note: These instructions are used under a `Windows OS`.

## Goal<a name="goal"></a>
<div align="justify">

The goal here is to setup the development environment for executing the backend. The development first started with the usage of a local Sqlite Database, which was for initial work with the backend. Since PostgreSQL is our foreseen production database, hosting a docker container for a development database with PostgreSQL is the priority and especially since we need something usable soon, we better be working with a database that will resemble the production one.

</div>

## Installation<a name="install"></a>
<div align="justify">

Some installations are required to start the process correctly. 

1. [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. [PgAdmin4](https://www.pgadmin.org/download/pgadmin-4-windows/)

Once the installations are finished. Open some command shell like `Powershell` or `Git Bash` and type `docker --version`. This should display the current version of docker and confirm the access to docker commands.

While downloading or installing the software, it would be a good idea to **create an account** for the Docker Hub.

</div>

## Docker Setup<a name="docker-setup"></a>
<div align="justify">

From the same (or new) command shell, you'll need to `pull` the Postgres Docker Image on your computer. Try executing these commands in this order.

</div>

***

* `docker login -u [docker-hub-username]` (This **WILL** prompt you for your password)  
* `docker pull postgres`
* `docker run --hostname dtapp.localhost --name dtapp.dbenv --detach --publish 5457:5432 --volume /var/lib/postgresql/data --env POSTGRES_USER=pgsadmin --env POSTGRES_PASSWORD=admin123 --env POSTGRES_DB=dtapp.db --env POSTGRES_SSL_CN=dtapp.ssl postgres`

***
<div align="justify">

Once these commands are completed, you should be able to see the new running `postgres` environment in Docker Desktop, at port `5457:5432`.

</div>

## PgAdmin4 Setup<a name="pgadmin4-setup"></a>
<div align="justify">

Finally, for being able to see and interact with the Database while developing and testing, make sure to follow these steps.

1. Run (optionally as administrator) PgAdmin4.
2. Right Click on `Servers` at the top left and select `Register>Server`.
3. Insert the server name (Personal choice) under `General`.
4. Setup the connection to the Docker Container under `Connection`.
   * Hostname is `localhost`.
   * Port is `5457`.
   * Username is `pgsadmin`.
   * Password is `admin123`.
   * Click `Save`.
5. You should now be able to see the new server and access the database. (Which is empty at the moment)

</div>

## Run the Backend!<a name="run-backend"></a>
<div align="justify">

Just execute the API. Open your IDE and from the terminal, under `~/DowntownApp-CAPSTONE/Api/`, and run `dotnet run` **OR** `dotnet watch --no-hot-reload`. We have some integrated seeding procedures, so the database will get created and filled with dummy data. (Displayed in the terminal at this point)

Once the backend is running successfully, return to PgAdmin4 and refresh the Database. Tables and some data will be available.

Happy hacking.

</div>