# Apparatus Parsing Result

The result of parsing the apparatus using a [Proteus pipeline](https://github.com/vedph/co_catutil/wiki/Apparatus-Pipeline) is represented by a set of JSON files, each with a root array having any number of apparatus layer parts.

The details of the parsing process are listed in the log produced during that operation. The log file can be found in the application's directory, named like `catutil-logYYYYMMDD.txt`.

In this log:

- each item is preceded by a timestamp and a 3-letters category between `[]`, where e.g. `INF`=information, `WRN`=warning, `ERR`=error, etc.
- the start of each Proteus entries set (=a single CO apparatus entry) is marked by an item like `--set #N` where `N` is the ordinal number of the set.
- each region is listed with its index between `[]` followed by its tag.
- the essential data stored into the target models are listed in item(s) beginning with `>` plus the region tag and the relevant properties modified for the model.

For instance (omitting the initial date and time stamps for brevity):

```txt
[INF] PARSE APPARATUS
[INF] --set #1
[INF] [0] ids
[INF] >ids: new entry from @0×49: [Y] set-ids3e188435, l=1.1, y=1, f=1, e=1)
[INF] [1] lem
[INF] >lem: Value=[Cui] NormValue=[cui]
[INF] [2] wit
[INF] >wit: Witness=O
[INF] >wit: Witness=G
[INF] >wit: Witness=R
[INF] [3] x
[INF] [4] auth
[INF] >auth: Author=:Scholia Veronensia in Verg, Ecl, 6.1
[INF] [5] x
[INF] [6] auth
[INF] >auth: Author=:Caesius Bassus, GL, 6.261.21
...
```

Here you can see that:

1. in the first set (`--set #1`) the initial `ids` region triggers a new apparatus entry using the `set-ids` command arguments;
2. the `lem` region parser extracts the lemma from it, and stores it in the entry's `Value`, plus its normalized form in the entry's `NormValue`;
3. the `wit` region parser extracts the list of witnesses storing each of them separately into the entry's `Witnesses` property;
4. the `x` region parser just drops this region, as it contains only punctuation and whitespace;
5. the `auth` region parser extracts the ancient author citation, storing it in the entry's `Authors` property. Each citation is prefixed by `:` (a convention to easily distinguish between ancient and modern citations), and contains author, work, and location separated by comma.

The corresponding portion of the output entry, shown below, is in a fragment located at `1.1` (=1st line of text, 1st "word" of that line). The location is possible here because of the `Cui` lemma found in the apparatus text, which is matched (in its normalized form, `normValue`) in the poem's text at the corresponding line.

The fragment's tag is conventionally filled with the ID of the fragment in the source MySql database, followed by `@` and the ID of the line in the same database. This allows for faster comparisons when checking the transformation process, and can be discarded later when no more needed.

In the same way, each entry's tag is equal to the ID of that entry in the MySql database. Fragments and entries IDs are arbitrary numbers, while line IDs are strings.

```json
{
  "fragments": [
    {
      "location": "1.1",
      "tag": "1@1.1",
      "entries": [
        {
          "type": 0,
          "tag": "1",
          "value": "Cui",
          "normValue": "cui",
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
          "authors": [
            {
              "value": ":Scholia Veronensia in Verg, Ecl, 6.1",
              "note": null
            },
            {
              "value": ":Caesius Bassus, GL, 6.261.21",
              "note": null
            }
          ],
          "note": null
        }
      ]
    }
  ],
  "id": "c39e16a7-c347-4d59-b760-c521222b1ac0",
  "itemId": "9ef8a79d-4146-4905-96cf-d7b83e188435",
  "typeId": "net.fusisoft.tiled-text-layer",
  "roleId": "fr.net.fusisoft.apparatus",
  "thesaurusScope": null,
  "timeCreated": "2020-08-16T13:13:16.1093562Z",
  "creatorId": "zeus",
  "timeModified": "2020-08-16T13:13:16.1093562Z",
  "userId": "zeus"
}
```

As for the details, the first entry has 3 witnesses (`OGR`) and 2 ancient authors.

Of course, this does not reflect the full text of the apparatus linked to the corresponding line. It just reflects the data got from its parsing up to that point in time. Each parser keeps accumulating data into entries and fragments in an apparatus part, until that part is complete. Then, the part gets saved and another one is created. This way, each text part has its corresponding apparatus layer part, with any number of fragments and entries in each fragment.
