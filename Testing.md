# Testing Procedure

This page contains some hints to help testers in their validation of the conversion process.

These tests reflect the steps described in the [conversion procedure](https://github.com/vedph/co_catutil/wiki/Procedure).

Prerequisite: have Docker installed in your system. If you are new to Docker, you can follow [these instructions](https://github.com/vedph/cadmus_doc/blob/master/deploy/docker-setup.md).

## MySql

You need to have a MySql service at hand. The easiest way is just running it from a Docker container. In Windows, this can be done with this command (ensure you have created an empty folder in `C:\data\mssql`):

```ps1
docker run --name mssql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=P4ss-W0rd!" -p 1433:1433 -v c:/data/mssql:/var/opt/mssql/data -d mcr.microsoft.com/mssql/server:2017-latest-ubuntu
```

## (1) Import CO Text

This step imports XLS files into a MySql database, so the input is a set of XLS (legacy Excel format) files, and the output is a MySql database.

The database dump can be found in the materials folder, with name `catullus-sql.zip`.

The easiest way to restore it in MySql is using MySQL Workbench (or any other UI for managing MySql). You can download it from [this page](https://dev.mysql.com/downloads/workbench/). Note that you don't have to install MySql in your system: if going with a Docker image, just install Workbench, which simply acts as a client. In your case, it will connect to the Docker container with a running MySql service.

1. ensure your MySql Docker container is running.
2. launch MySql Workbench.
3. connect to server `localhost` (or `127.0.0.1`) with user name=`sa` and password=`P4ss-W0rd!` (unless you created the container with a different password; this refers to the above sample).
4. under `Administration`, pick `Data Import/Restore`, select `Import from Self-Contained File`, choose the `catullus.sql` file (as unzipped from `catullus-sql.zip`), and click `Start Import`:

[[/images/workbench-import.png|MySql Workbench Import]]

TODO: complete
