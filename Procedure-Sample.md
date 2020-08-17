# Procedure Sample

Here I sample the main procedures about text and apparatus, so that users and revisors can get an idea of the concrete data behind the [general procedure](https://github.com/vedph/co_catutil/wiki/Procedure).

## Original Texts

The original texts are found in the Excel files. For instance, these are the 3 columns of the first row, representing line 1.1 (I'm reporting each column in a separate line):

```txt
A=1,1

B=Cui dono lepidum nouom libellum

C=Cui OGR, Scholia Veronensia in Verg. Ecl. 6.1, Caesius Bassus GL 6.261.21, Aphthonius GL 6.148.22, Terentianus Maurus De Metris 2562, Isid. Orig. 6.12.3, Auson. Ecl. 1.1 : Qui Pastrengicus De Originibus Rerum 88v ed. Veneta, MS. 12 a. 1445 ca., MS. 1 a. 1451, prob. Munro 1872a, Ellis 1878 : Quoi MS. 98 a. 1450 ca., MS. 122 a. 1460 : quui MS. 9 a. 1465 ca. : cuoi MS. 13 a. 1474 : quin MS. 'Patavinus alter'  teste Statio 1566, at ego D.K. hunc codicem reperire nequiui  |  lepidum <et> 'poterat ... scripsisse, si nostro more ineptire uoluisset' ita Fruterius (†1566) 1605 341  |  nouom Postgate 1893a in contextu, Friedrich 1908 : nouum OGR : meum MS. 19 a. 1450 ca., MS 45 a. 1465 ca.
```

As you can see, `A` has the poem's ID (here `1,1` instead of `1.1` is a mistake, but the parser is tolerant about it); `B` is the text of line 1.1; `C` is the text of all the apparatus entries referred to line 1.1. This text has some parts in italic, but for simplicity I have not reported them here.

## Importing Texts

Importing text and apparatus text into a MySql database is the first step in the procedure. All the following steps draw their data from this database, except for bibliography, which is directly read from its Excel source.

For instance, this is the query to get poem 1:

```sql
SELECT id,value FROM line
WHERE poem='001' ORDER BY ordinal;
```

Its results are 10 rows with 2 columns (I use `|` as a separator here):

```txt
1.1|Cui dono lepidum nouom libellum
1.2|arida modo pumice expolitum?
1.3|Corneli, tibi: namque tu solebas
1.4|meas esse aliquid putare nugas
1.5|iam tum, cum ausus es unus Italorum
1.6|omne aeuom tribus explicare cartis
1.7|doctis, Iuppiter, et laboriosis.
1.8|quare habe tibi, quicquid hoc libelli <est>,
1.9|qualecumque quidem, <o> patrona uirgo,
1.10|plus uno maneat perenne saeclo.
```

When parsing text in the next step, each of these rows also gets assigned to a specific item (=its `itemId` column is filled); all the lines of a poem belong to 1 or more items, according to the poem's length.

For each of the poem's verse, you have 1 or more fragments, i.e. groups of apparatus entries. You can get them using a query like this (here we're asking for the fragments linked to the first verse):

```sql
SELECT id,value FROM fragment
WHERE lineId='1.1' ORDER BY ordinal
```

The resulting rows are:

```txt
1|Cui _OGR_, _Scholia Veronensia in Verg._ Ecl. _6.1_, _Caesius Bassus_ GL _6.261.21_, _Aphthonius_ GL _6.148.22, Terentianus Maurus_ De Metris _2562, Isid._ Orig. _6.12.3, Auson._ Ecl. _1.1_ : Qui _Pastrengicus_ De Originibus Rerum _88v ed. Veneta_, _MS. 12 a. 1445 ca., MS. 1 a. 1451, prob. Munro 1872a, Ellis 1878_ : Quoi _MS. 98 a. 1450 ca., MS. 122 a. 1460_ : quui _MS. 9 a. 1465 ca._ : cuoi _MS. 13 a. 1474_ : quin _MS. 'Patavinus alter' teste Statio 1566, at ego D.K. hunc codicem reperire nequiui

2|_lepidum <et> '_poterat ... scripsisse, si nostro more ineptire uoluisset' ita Fruterius_ (†_1566_) _1605 341_

3|nouom _Postgate 1893a in contextu_, _Friedrich 1908_ : nouum _OGR_ : meum _MS. 19 a. 1450 ca., MS 45 a. 1465 ca._
```

Every fragment gets an arbitrary number as its ID (here 1-3), and a value with its text. In that value, each italic span is included between underscores (`_`). Also, in the fragment's text semicolons surrounded by whitespaces separate each single apparatus entry.

These apparatus entries have been extracted into the entry table. We can get the entries related to the above fragment 1 with this query:

```sql
SELECT id,value FROM entry
WHERE fragmentId=1
ORDER BY ordinal;
```

The resulting rows are (again, entry IDs are just arbitrary numbers):

```txt
1|Cui _OGR_, _Scholia Veronensia in Verg._ Ecl. _6.1_, _Caesius Bassus_ GL _6.261.21_, _Aphthonius_ GL _6.148.22, Terentianus Maurus_ De Metris _2562, Isid._ Orig. _6.12.3, Auson._ Ecl. _1.1_

2|Qui _Pastrengicus_ De Originibus Rerum _88v ed. Veneta_, _MS. 12 a. 1445 ca., MS. 1 a. 1451, prob. Munro 1872a, Ellis 1878_

3|Quoi _MS. 98 a. 1450 ca., MS. 122 a. 1460_

4|quui _MS. 9 a. 1465 ca._

5|cuoi _MS. 13 a. 1474_

6|quin _MS. 'Patavinus alter' teste Statio 1566, at ego D.K. hunc codicem reperire nequiui
```

Thus, this is the starting point for our process: the original Excel data had a text for each line, and a text for the apparatus of each line. The imported data have been redistributed into 3 tables representing lines, fragments, and entries. We are now able to extract text from the lines table, and apparatus from the entries table (connecting each entry to its corresponding poem's line via the fragments table).

## Parsing Text

Once the text has been imported into MySql we can parse its lines table, outputting a set of JSON files, each with a root array including a number of Cadmus items.

In the output, each _item_ has a single tiled text part, representing a whole poem or any of its parts, when it's long enough to be split into several items.

As a sample, here is the first item, corresponding to Catullus 1.1. This counts 10 verses; for brevity, here I paste only the first and the last ones.

Every item gets a new unique ID (`id`, a GUID), a `title` from its first verse, a description with its first and last verses, and the other usual metadata. Among them, `groupId` is set to the poem ID (`001`, `002`, etc.). This is useful when a poem is split into several items, all belonging to the same group.

The unique part of the item is the _tiled text part_. This refers to the parent item via its `itemId` property, and has its own unique ID (`id`, a GUID). Its content is a citation and a set of rows. Every row (identified by its `y` value) corresponds to a verse; in it, every tile (identified by its `x` value) corresponds to a "word" (=any sequence of characters separated by whitespaces). Rows have as data an `_id` equal to the line ID (a string) in the MySql database (e.g. `1.1`), and an `_ord` equal to its ordinal number in the poem.

```json
{
  "id": "d5be483d-eb88-4c02-85bb-72777cea5007",
  "title": "001 01 Cui dono lepidum nouom libellum",
  "description": "1.1-1.10 Cui dono lepidum nouom libellum - plus uno maneat perenne saeclo",
  "facetId": "default",
  "groupId": "001",
  "sortKey": "001 01 cui dono lepidum nouom libellum",
  "timeCreated": "2020-08-17T15:50:32.4454104Z",
  "creatorId": "zeus",
  "timeModified": "2020-08-17T15:50:32.4454104Z",
  "userId": "zeus",
  "flags": 0,
  "parts": [
    {
      "citation": "1.1-1.10",
      "rows": [
        {
          "y": 1,
          "tiles": [
            {
              "x": 1,
              "data": {
                "text": "Cui"
              }
            },
            {
              "x": 2,
              "data": {
                "text": "dono"
              }
            },
            {
              "x": 3,
              "data": {
                "text": "lepidum"
              }
            },
            {
              "x": 4,
              "data": {
                "text": "nouom"
              }
            },
            {
              "x": 5,
              "data": {
                "text": "libellum"
              }
            }
          ],
          "data": {
            "_id": "1.1",
            "_ord": "1"
          }
        },
        ...{
          "y": 10,
          "tiles": [
            {
              "x": 1,
              "data": {
                "text": "plus"
              }
            },
            {
              "x": 2,
              "data": {
                "text": "uno"
              }
            },
            {
              "x": 3,
              "data": {
                "text": "maneat"
              }
            },
            {
              "x": 4,
              "data": {
                "text": "perenne"
              }
            },
            {
              "x": 5,
              "data": {
                "text": "saeclo."
              }
            }
          ],
          "data": {
            "_id": "1.10",
            "_ord": "10"
          }
        }
      ],
      "id": "d3dac624-8192-4ea8-83b6-a90ac98381f8",
      "itemId": "d5be483d-eb88-4c02-85bb-72777cea5007",
      "typeId": "net.fusisoft.tiled-text",
      "roleId": "base-text",
      "thesaurusScope": null,
      "timeCreated": "2020-08-17T15:50:32.6071237Z",
      "creatorId": "zeus",
      "timeModified": "2020-08-17T15:50:32.6071237Z",
      "userId": "zeus"
    }
  ]
}
```

## Parsing Apparatus

Once the text is in place, and we have extracted bibliographic data so that we are able to use them to lookup references in text, we are ready for the thoughest task: parsing the typographically structured text into the semantic and granular apparatus model of Cadmus' MQDQ.

Parsing happens through a Proteus pipeline, which is fully run for each single apparatus entry. Thus, each apparatus entry (=a row in the entries table) is remodeled into a set of Proteus text-, property- or command-entries. This set flows through the pipeline, up to the parsers in charge of remodeling data and storing them in a set of output JSON files.

We can first dump these sets into Excel files. These provide us with an overview of the pipeline results, which will pass through the final region parsers.

### Fragment 1 - Entry 1

Let us recall the first entry from the apparatus text for line 1.1:

```txt
Cui _OGR_, _Scholia Veronensia in Verg._ Ecl. _6.1_, _Caesius Bassus_ GL _6.261.21_, _Aphthonius_ GL _6.148.22, Terentianus Maurus_ De Metris _2562, Isid._ Orig. _6.12.3, Auson._ Ecl. _1.1_
```

This text is processed by the pipeline by "decomposing" it in a sequence of entries. The first entries in the dump for this text are (in the real dump everything is much more readable as laid on a spreadsheet with different colors):

```txt
#1
0 cmd set-ids(i=9ef8a79d-4146-4905-96cf-d7b83e188435, l=1.1, y=1, f=1, e=1) 0.0-0.0=ids
1 txt Cui 1.0-1.3=lem
2 prp italic 1 2.0-4.0=wit
3 txt OGR 2.0-4.0=wit
4 prp italic 0 2.0-4.0=wit
5 txt ,  5.0-6.0=x
6 prp italic 1 5.0-6.0=x
7 txt Scholia Veronensia in Verg. 7.0-11.2=auth
8 prp italic 0 7.0-11.2=auth
9 txt  Ecl.  7.0-11.2=auth
10 prp italic 1 7.0-11.2=auth
11 txt 6.1 7.0-11.2=auth
...
```

The set starts with a command entry which defines our context (the item ID, line number and ordinal, fragment and entry ID); then, text entries are interspersed across a number of property entries which toggle italic on (`prp italic 1`) or off (`prp italic 0`).

In the dump, the end column of each row contains all the regions which include every entry, with their extent and name. For instance, entry 1 (`1 txt Cui 1.0-1.3=lem`) is a text entry (`Cui`) belonging to a `lem` (=lemma) region. Other relevant regions contain witnesses (`wit`) and ancient authors references (`auth`).

Once the pipeline has defined such regions, the regions parsers get in, and are used extract data from each region, remodel it, and accumulate it in the current apparatus entry, in the context of its fragment and part.

The details of the pipeline can be observed by looking at its log. As for the above entries, the related items in the log are:

```txt
[INF] PARSE APPARATUS
[INF] --set #1
[INF] [0] ids
[INF] >ids: new entry from @0×49: [Y] set-ids(i=9ef8a79d-4146-4905-96cf-d7b83e188435, l=1.1, y=1, f=1, e=1)
[INF] [1] lem
[INF] >lem: Value=[Cui] NormValue=[cui]
[INF] [2] wit
[INF] >wit: Witness=O
[INF] >wit: Witness=G
[INF] >wit: Witness=R
[INF] [3] x
[INF] [4] auth
[INF] >auth: Author=:Scholia Veronensia in Verg, Ecl, 6.1
...
```

As you can see, here the first set starts with set-ids command which provides the current IDs in the source MySql database, followed by a lemma (`lem`) region, which provides the current entry's value and its normalized version. Then, the witnesses region (`wit`) lists 3 manuscripts (O, G and R) and is followed by an author reference (`auth`). These data are stored into the target entry under its `Witnesses` and `Authors` properties, respectively.

The target model is a part having an array of fragments. The first fragment's entry is about `cui`, and thus located (via `location`) at `1.1` (=line 1, "word" 1). The entry tells us about manuscripts (OGR) and other ancient testimonia.

```json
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
        },
        {
            "value": ":Aphthonius, GL, 6.148.22",
            "note": null
        },
        {
            "value": ":Terentianus Maurus, De Metris, 2562",
            "note": null
        },
        {
            "value": ":Isid, Orig, 6.12.3",
            "note": null
        },
        {
            "value": ":Auson, Ecl, 1.1",
            "note": null
        }
        ],
        "note": null
    }
}
```

### Fragment 1 - Entry 2

The second apparatus entry's text for fragment 1 of line 1.1 is:

```txt
Qui _Pastrengicus_ De Originibus Rerum _88v ed. Veneta_, _MS. 12 a. 1445 ca., MS. 1 a. 1451, prob. Munro 1872a, Ellis 1878_
```

This gets parsed into this model, having a lemma and its normalized form, 2 witnesses from codices recentiores, an ancient author's reference, and two modern authors references:

```json
{
    "type": 0,
    "tag": "2",
    "value": "Qui",
    "normValue": "qui",
    "isAccepted": false,
    "groupId": null,
    "witnesses": [
    {
        "value": "MS. 12 a. 1445 ca.",
        "note": null
    },
    {
        "value": "MS. 1 a. 1451",
        "note": null
    }
    ],
    "authors": [
    {
        "value": ":Pastrengicus, De Originibus Rerum, 88v ed. Veneta",
        "note": null
    },
    {
        "value": "Munro 1872a",
        "note": null
    },
    {
        "value": "Ellis 1878",
        "note": null
    }
    ],
    "note": ", MS. 12 a. 1445 ca., MS. 1 a. 1451, prob. Munro 1872a, Ellis 1878"
}
```

Please notice that here data extracted text has been remodeled into a semantic and more granular structure; yet, given that the original text often contains other context information, all the text which belonged to an *undefined* region (`x`) is kept as a whole in the entry's note, unless it contains no letters/digits (which happens when `x` just marks punctuation, whitespaces and similar connective material). This ensures that no information should be lost in this process; it will then be the revisor's job to adjust the target model as he seems fit. In this sample, we could just remove all the text up to `prob. Munro` etc. excluded. This would add the required nuance to the two modern references, which in the original text is represented by `prob.` telling us that these two works do approve the acceptance of `qui`.

### Fragment 1 - Entry 3

The third apparatus entry's text for fragment 1 of line 1.1 is:

```txt
Quoi _MS. 98 a. 1450 ca., MS. 122 a. 1460_
```

This gets modeled as:

```json
{
    "type": 0,
    "tag": "3",
    "value": "Quoi",
    "normValue": "quoi",
    "isAccepted": false,
    "groupId": null,
    "witnesses": [
    {
        "value": "MS. 98 a. 1450 ca.",
        "note": null
    },
    {
        "value": "MS. 122 a. 1460",
        "note": null
    }
    ],
    "authors": [],
    "note": "MS. 98 a. 1450 ca., MS. 122 a. 1460"
}
```

Here we could probably apply a bolder algorithm to get rid of the note, as far as the nested `ms` regions represent all the characters (except whitespaces and punctuation) of the `x` region embracing them; yet, it would probably be wiser to keep this annotation just to be sure that nothing gets lost, and to ease the revisor's task. In this case, he could safely remove the whole note, as all the information it conveys is represented by the `witnesses` structure.

### Fragment 1 - Entry 4

The fourth apparatus entry's text for fragment 1 of line 1.1 is:

```txt
quui _MS. 9 a. 1465 ca._
```

And its model is:

```json
{
    "type": 0,
    "tag": "4",
    "value": "quui",
    "normValue": "quui",
    "isAccepted": false,
    "groupId": null,
    "witnesses": [
    {
        "value": "MS. 9 a. 1465 ca.",
        "note": null
    }
    ],
    "authors": [],
    "note": "MS. 9 a. 1465 ca."
}
```

As for the note, see the remark about the previous entry.

### Fragment 1 - Entry 5

The fifth apparatus entry's text for fragment 1 of line 1.1 is like the preceding one:

```txt
cuoi _MS. 13 a. 1474_
```

Its target model:

```json
{
    "type": 0,
    "tag": "5",
    "value": "cuoi",
    "normValue": "cuoi",
    "isAccepted": false,
    "groupId": null,
    "witnesses": [
    {
        "value": "MS. 13 a. 1474",
        "note": null
    }
    ],
    "authors": [],
    "note": "MS. 13 a. 1474"
}
```

### Fragment 1 - Entry 6

Finally, the sixth apparatus entry's text for fragment 1 of line 1.1 is:

```txt
quin _MS. 'Patavinus alter' teste Statio 1566, at ego D.K. hunc codicem reperire nequiui
```

Its target model has no structured data except for the lemma, as expected, because here we have a textual annotation quoting an otherwise unindentified manuscript:

```json
{
    "type": 0,
    "tag": "6",
    "value": "quin",
    "normValue": "quin",
    "isAccepted": false,
    "groupId": null,
    "witnesses": [],
    "authors": [],
    "note": "MS. 'Patavinus alter' teste Statio 1566, at ego D.K. hunc codicem reperire nequiui"
}
```
