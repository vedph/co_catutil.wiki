# Procedure

The general procedure to port data into the Cadmus system is summarized here.

## Prerequisites

- have in some directory the XLS files with text and apparatus (`*Repertory*.xls` files) and the XLS file with bibliography (`4_1 Bibliography.xls`). In the following samples, the directory is `c:\users\dfusi\desktop\co\`.
- ensure your MySql server is available. If needed, you can change the connection string to that server in the `appsettings.json` file in the `Catutil` folder.

## (1) Import CO Text

Import the XLS files (text and apparatus) into a *MySql database*, e.g. (the first pass with `-d` is just a dry run for test):

```ps1
.\Catutil.exe import-text c:\users\dfusi\desktop\co\ 1_*.xls catullus -d
.\Catutil.exe import-text c:\users\dfusi\desktop\co\ 1_*.xls catullus
```

This creates the target database (named `catullus`), seeds it, and imports data from the Excel files. This database is not only used for data inspection, but it also serves as the base for most of the next steps.

## (2) Parse Text

Parse the poems text lines in the MySql database saving a dump of *Cadmus items* with their tiled text parts into a set of JSON files. Also, the `itemId` column in the `line` table of the *MySql database* is updated so that it reflects the mapping between lines and their Cadmus items.

```ps1
.\Catutil.exe parse-txt catullus c:\users\dfusi\desktop\co\items\
```

## (3) Build Bibliography Lookup

Build a bibliography *JSON lookup data file* from the source XLS bibliography file, and also dump all the bibliographic references which can be built from that data. The JSON data file will be named `biblio-lookup.json`; the dump file will be named `biblio-lookup-dump.txt`.

```ps1
.\Catutil.exe build-biblio "c:\users\dfusi\desktop\co\4_1 Bibliography.xls" c:\users\dfusi\desktop\co\
```

These lookup data will be required in parsing the apparatus, in order to detect bibliographic references in the text.

## (4) Parse Apparatus

Parse the apparatus text from each fragment entry in the MySql database, using a specified Proteus pipeline.

This command is used twice: for dumping Proteus entries into sets of *Excel (XLSX) files*, and for providing *JSON files* with the dump of all the Cadmus apparatus layer parts, to be later imported into a database.

```ps1
.\Catutil.exe parse-app catullus c:\users\dfusi\desktop\co\ProteusDump.json
.\Catutil.exe parse-app catullus c:\users\dfusi\desktop\co\ProteusSave.json
```

Please refer to the `Catutil` solution for that JSON file.

## (5) Import JSON

Import the JSON files representing text and apparatus into a newly created Cadmus database.

```ps1
.\Catutil.exe import-json c:\users\dfusi\desktop\co\items\ *.json c:\users\dfusi\desktop\co\app\ *.json c:\users\dfusi\desktop\co\co-profile.json co -d
.\Catutil.exe import-json c:\users\dfusi\desktop\co\items\ *.json c:\users\dfusi\desktop\co\app\ *.json c:\users\dfusi\desktop\co\co-profile.json co
```
