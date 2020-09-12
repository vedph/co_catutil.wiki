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

The easiest way to restore it in MySql is using MySQL Workbench (or any other UI for managing MySql). You will then use it for inspecting the MySql database contents, too.

You can download Workbench from [this page](https://dev.mysql.com/downloads/workbench/). Note that you don't have to install MySql in your system: if going with a Docker image, just install Workbench, which simply acts as a client. In your case, it will connect to the Docker container with a running MySql service.

1. ensure your MySql Docker container is running.
2. launch MySql Workbench.
3. connect to server `localhost` (or `127.0.0.1`) with user name=`sa` and password=`P4ss-W0rd!` (unless you created the container with a different password; this refers to the above sample).
4. under `Administration`, pick `Data Import/Restore`, select `Import from Self-Contained File`, choose the `catullus.sql` file (as unzipped from `catullus-sql.zip`), and click `Start Import`:

[[/images/workbench-import.png|MySql Workbench Import]]

Once you have restored the database, move to the `Schemas` tab and double click the `catullus` database which should have appeared in the list of available schemas. You can now expand the tables and see the content of each.

Some useful queries to start with:

1. see the text lines in the `line` table:

```sql
SELECT * FROM line
ORDER BY poem,ordinal;
```

There should be 1 record for each line, in the order chosen by the editor. In each row, `id` is a unique ID for the line, which just corresponds to the edition's numbering (alphanumeric); `poem` is the poem number, in the form `NNN` where each `N` is a digit (e.g. `001`=poem 1); `ordinal` is the ordinal position of each line in the context of its poem (so it restarts from 1 at each new poem); `value` is the line's text value, as copied from the Excel source. Finally, `itemId` is the ID of the Cadmus item which will contain the whole poem, or a portion of it for those poems which are rather long. As far as lines belong to the same item, they should have the same item's ID.

All the text lines for all the poems should be found here, distributed into Cadmus items as required by each poem's length. When a poem is split into several items, usually this should happen at a line where end of line and end of sentence coincide.

2. see the apparatus fragments in the `fragment` table. For each of the poem's verse, you have 1 or more fragments, i.e. groups of apparatus entries, which originally were separated by ` | ` in the whole apparatus text. You can get them using a query like this (here we're asking for the fragments linked to the first verse):

```sql
SELECT id,value FROM fragment
WHERE lineId='1.1' ORDER BY ordinal
```

Every fragment gets an arbitrary number as its ID (here 1-3), and a value with its text. In that value, each italic span is included between underscores (`_`). Also, in the fragment's text semicolons surrounded by whitespaces separate each single apparatus entry.

3. see the apparatus fragments entries. The apparatus entries have been extracted into the `entry` table, by splitting each fragment's text into entries at each divider (` : `). We can get the entries related to the above fragment 1 with this query:

```sql
SELECT id,value FROM entry
WHERE fragmentId=1
ORDER BY ordinal;
```

Thus, every line with an apparatus should have at least 1 fragment; and each fragment should have at least 1 entry. Usually they have more than 1, and you can easily check whether they have been correctly extracted from the original text, by looking at its dividers (` | ` and ` : `).

## (2) Parse Text

TODO: complete
