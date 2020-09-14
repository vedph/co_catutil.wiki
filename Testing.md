# Testing Procedure

This page contains some hints to help testers in their validation of the conversion process.

These tests reflect the steps described in the [conversion procedure](https://github.com/vedph/co_catutil/wiki/Procedure).

Prerequisite: have Docker installed in your system. If you are new to Docker, you can follow [these instructions](https://github.com/vedph/cadmus_doc/blob/master/deploy/docker-setup.md).

## MySql

You need to have a MySql service at hand. The easiest way is just running it from a Docker container. In Windows, this can be done with this command (ensure you have created an empty folder in `C:\data\mssql`):

```ps1
docker run --name mssql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=P4ss-W0rd!" -p 1433:1433 -v c:/data/mssql:/var/opt/mssql/data -d mcr.microsoft.com/mssql/server:2017-latest-ubuntu
```

On **Linux** (<https://phoenixnap.com/kb/mysql-docker-container>):

```bash
mkdir -p /storage/docker/mysql-data
docker run \
--detach \
--name=mysql \
--env="MYSQL_ROOT_PASSWORD=P4ss-W0rd!" \
--publish 6603:3306 \
--volume=/root/docker/mysql/conf.d:/etc/mysql/conf.d \
--volume=/storage/docker/mysql-data:/var/lib/mysql \
mysql
```

On **Mac** (Docker can be downloaded from <https://docs.docker.com/docker-for-mac/install/>), create a folder to hold your data, under the `Users/YOURUSERNAME/` folder, e.g. `Users/YOURUSERNAME/mysql/`, and run:

```bash
docker run --name mysql -v /Users/YOURUSERNAME/mysql:/var/lib/mysql -p 3306:3306 -d -e MYSQL_ROOT_PASSWORD=P4ss-W0rd! mysql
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

2. see the apparatus fragments in the `fragment` table. For each of the poem's verse, you have 1 or more fragments, i.e. groups of apparatus entries, which originally were separated by `|` in the whole apparatus text. You can get them using a query like this (here we're asking for the fragments linked to the first verse):

```sql
SELECT id,value FROM fragment
WHERE lineId='1.1' ORDER BY ordinal
```

Every fragment gets an arbitrary number as its ID (here 1-3), and a value with its text. In that value, each italic span is included between underscores (`_`). Also, in the fragment's text semicolons surrounded by whitespaces separate each single apparatus entry.

3. see the apparatus fragments entries. The apparatus entries have been extracted into the `entry` table, by splitting each fragment's text into entries at each divider (`:`). We can get the entries related to the above fragment 1 with this query:

```sql
SELECT id,value FROM entry
WHERE fragmentId=1
ORDER BY ordinal;
```

Thus, every line with an apparatus should have at least 1 fragment; and each fragment should have at least 1 entry. Usually they have more than 1; you can easily check whether they have been correctly extracted from the original text by looking at its dividers (`|` and `:`).

## (2) Parse Text

In this step the MySql database gets parsed into a set of JSON files, representing the Cadmus items with their text parts. This is also when the `itemId` column in the `line` table of the _MySql database_ is updated so that it reflects the mapping between lines and their Cadmus items.

To open a JSON file you just need the plain text editor of your choice. Several of them have syntax coloring and other special capabilities for formats like JSON. You can also use online editors like [this one](https://jsoneditoronline.org/#).

In the output, each _item_ has a single tiled text part, representing a whole poem or any of its parts, when it's long enough to be split into several items.

You should see that each item has a set of properties: the `id` corresponds to the `itemId` in the `line` table of the MySql database; `title` and `description` reflect the item's content (the title is worded so that items are sorted as desired: e.g. `001 01...` means poem=001 and text part=01; in most cases there is a single text part, except for longer poems).

Among the item's parts, you will find only a single tiled text part, having some metadata, a citation, and a set of rows. Each row corresponds to a verse, has an `y` coordinate (1=verse 1, etc.), and a set of `tiles`. Here the tile is just a graphical word (numbered from 1 as found in its `x` property). Both rows and tiles may carry additional metadata. In our case, we add `_id` and `_ord` to each row, to reflect the line ID in the MySql database, and its ordinal number in the poem (as defined by the `ordinal` field in the database).

Notice that having to preserve line-related metadata like its "number" is one of the reasons why we choose the tiled text part (another being that MQDQ too relies on this to preserve its own legacy metadata).

## (3) Build Bibliography Lookup

This step builds the bibliography JSON lookup data file from the source XLS bibliography file, and also dump all the bibliographic references which can be built from that data.

The JSON data file is named `biblio-lookup.json`; the dump file is named `biblio-lookup-dump.txt`. These lookup data will be required in parsing the apparatus, in order to detect bibliographic references in the text.

Parsing relies on the most common patterns, but it might happen that some details (or eventually mistakes) cause issues here.

The JSON file is the data file used in detecting references. It is contains a list of entries, each with authors, date, editor date, and target reference (used for cross-reference entries), like this:

```json
[
  {
    "Authors": [
      {
        "LastName": "Agar",
        "FirstName": "T.L.",
        "Note": null
      }
    ],
    "Date": "1925",
    "EditorDate": null,
    "TargetRef": null
  },
  {
    "Authors": [
      {
        "LastName": "Agnesini",
        "FirstName": "Alex",
        "Note": null
      }
    ],
    "Date": "2009",
    "EditorDate": null,
    "TargetRef": null
  }
]
```

From this file, the dump is generated to allow users check all the possible citations that the parser will try to find in the context of the apparatus' text. For instance:

```txt
Agar
Agnesini
Ahlwardt
Akbar Khan 1967
Akbar Khan 1969
Albini
Ald. 1502
Ald. 1515
Allen 1892
Allen 1972
Allen 1972a
Allen 1974
Allen 1983
Allen 1989
...
```

As you can see, here the underlying convention is referencing an author by its last name, followed by the year when required to distinguish between several works. This is just a dump file, and can be used to diagnose cases where a bibliographic reference is not caught properly in the following steps.

## (4) Parse Apparatus

The apparatus text of each entry gets parsed from the MySql database into:

- a set of XLSX (Excel) files, used for diagnostic purposes as they dump all the Proteus entries handled by the pipeline.
- a set of JSON files, with the apparatus parts to be injected in the corresponding items.

The XLSX files are detailed dumps. You should refer to them to inspect how each apparatus entry gets parsed into a set of Proteus text, property, and command entries, and how semantically defined regions are detected on them.

[[/images/proteus-dump.png|Proteus Dump]]

In a Proteus Excel dump, each set beginning is marked by a yellow-background row with the set's ordinal number; columns are:

- `A`=index: the index of the entry in the set.
- `B`=type: the type of the entry: `txt`=text, `prp`=property, `cmd`=command.
- `C`=text value. Filled only for `txt` entries.
- `D`, `E`=property name and value. Filled only for `prp` entries.
- `F`=command. Filled only for `cmd` entries.
- `G`=regions. Filled from data by region detectors in the pipeline. Every row included into a region has that region's extent and name listed here. The extent is represented by a pair of coordinates where the first number is the entry's index in its set, and the second is the character index in the text entry (this is 0 for non text entries). Both pairs are inclusive.

To start with, you should pick an apparatus entry from the MySql database (in the `entry` table), and examine it against the dump:

1. get the entry's ID from the MySql table.

2. locate the corresponding set in the Excel files. These follow the order of the entries, and contain about 10,000 rows per file. Each set starts with a set-ids command entry, whose arguments include several IDs. For instance, `set-ids(i=2939fa53-26d6-4f71-9091-fdf520ae1b1f, l=1.1, y=1, f=1, e=1)` lists the item ID (`i`), the line ID (`l`), the ordinal number of the line in the context of the poem (`y`), the fragment ID (`f`), and the apparatus entry ID (`e`).

3. examine how the text was rendered into Proteus entries, remembering that in the source text `_` toggles italic.

4. examine how sequences of entries were included into semantic regions. Regions marked with `x` are semantically unmarked; they can represent just connective text (e.g. spaces or punctuation), or be included in the currently parsed content, usually as notes. There might be parts which are mis-detected as the wrong region, mistakenly delimited, etc.

To better understand the behavior of the pipeline, you can also inspect the log, which is full of information about this parsing process. Each entry in the log appears in a line, with its category: INF=information, WRN=warning, ERR=error. There should be no error; if any is present, we should trace it back to the offending context and understand its reason. Also, there should be no warning, unless for clearly defined patterns. For instance:

```txt
2020-09-11 13:06:35.466 +02:00 [INF] --set #9
2020-09-11 13:06:35.470 +02:00 [INF] [0] ids
2020-09-11 13:06:35.471 +02:00 [INF] >ids: new entry from @0×49: [Y] set-ids(i=2939fa53-26d6-4f71-9091-fdf520ae1b1f, l=1.1, y=1, f=3, e=9)
2020-09-11 13:06:35.471 +02:00 [INF] [1] lem
2020-09-11 13:06:35.471 +02:00 [INF] >lem: Value=[nouum] NormValue=[nouum]
2020-09-11 13:06:35.471 +02:00 [INF] [2] wit
2020-09-11 13:06:35.471 +02:00 [INF] >wit: Witness=O
2020-09-11 13:06:35.471 +02:00 [INF] >wit: Witness=G
2020-09-11 13:06:35.471 +02:00 [INF] >wit: Witness=R
```

This details the processing of set number 9, i.e. the 9th apparatus entry handled by the pipeline. The `ids` command at index 0 is followed by a lemma region, which sets the `lem` property of the target apparatus entry (both in its literal and normalized form); then, 3 witnesses are set in a single `wit` region: `O`, `G`, `R`.

This is the resulting JSON: an apparatus entry structure, with type=replacement (0), lemma `nouum`, and 3 witnesses (this JSON code is from the JSON output of the pipeline):

```json
{
    "type": 0,
    "tag": "9",
    "value": "nouum",
    "normValue": "nouum",
    "isAccepted": false,
    "groupId": null,
    "witnesses": [
    {
        "value": "O",
        "note": null
    },
    {
        "value": "G",
        "note": null
    },
    {
        "value": "R",
        "note": null
    }
    ],
    "authors": [],
    "note": null
},
```

A first class of issues can arise with **region detection**: should any region appear in the wrong place, or with the wrong extent, the possible reasons in theory are:

1. the pattern used to define the region is not valid for this case.
2. the pattern used to define the region is valid, but its implementation is faulty. This happens much less often, but can be possible in corner cases.

When reason (1) is detected, we have two options according to the scenario: if this is really a corner case (either because it's difficult to define a non ambiguous pattern, or because it's too complex to be worth it), we can take no action and leave the error to be manually fixed during edit. If instead we can improve the definition, we should examine all the possible cases of the issue, and determine a pattern for it. Once this is done, we can collect the evidence, formulate a pattern, and execute the pipeline again to get new results. This will progressively improve the conversion process, up to the point where it no more convenient trying to enhance it, but it's rather more efficient to leave issues to manual fix.

Another, rather common issue would instead probably arise with **fragments location**: each apparatus fragment (i.e. a set of related apparatus entries) must be referred to a specific portion of its verse. There are a number of strategies to try to best guess its location, but when ambiguity rises beyond a certain treshold they are discarded, and we just give up finding a location. In this case, the fragment will be located at an X value greater than or equal to 1000, thus signaling that there is an issue, often to be fixed by manual edit.

## (5) Import JSON

Finally, items with their text parts on one side, and their apparatus parts on another side, gets imported into a newly created Cadmus DB.

Apart from inspecting the DB, you will then be able to browse its content from the Cadmus editor.
