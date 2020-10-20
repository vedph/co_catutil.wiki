# Pipeline

Parsing apparatus starts at the most atomic level we can attain from the input text as imported in the MySql database, i.e. the single entry (in the meaning defined above) in an apparatus. Thus, the input for the pipeline is just the MySql database got from the previous step in our flow.

A first pipeline is built to provide as its output a detailed dump of the text being analyzed, in the form of a number of Excel files (XLSX). The dump is split into several Excel files only to avoid making them too big; at about 10,000 lines a new file is created, yet taking care not to split the dump of a single entry.

If you open an Excel dump of these, you can see that each source text starts with a row with its ordinal number (#1, #2, etc.), in a yellow background.

Inside each of these sets (each corresponding to a Cadmus entry), each Proteus entry is found in a row:

- the `type` column tells you the entry type (text, property, command); if it's a text, the `txt` column contains it. If it's a property, the `pn`/`pv` columns tell you the property name and value (e.g. `italic=1`). If it's a command, the `cmd` column contains it with its arguments
- the `rgn` column tells the name(s) of all the regions including that entry.

For instance, consider this apparatus' entry:

```txt
Cui _OGR_, _Scholia Veronensia in Verg._ Ecl. _6.1_, _Caesius Bassus_ GL _6.261.21_, _Aphthonius_ GL _6.148.22, Terentianus Maurus_ De Metris _2562, Isid._ Orig. _6.12.3, Auson._ Ecl. _1.1_
```

This is the first entry of the group of entries in the apparatus text related to Catullus poem 1 line 1. Underscores here toggle italic, as per Markdown. This entry is the result of importing the XLS files into a RDBMS.

The first Proteus entries got from the pipeline for the above sample text are like those:

```txt
cmd set-ids(f=1, e=1)
txt Cui
prp italic=1
txt OGR
prp italic=0
txt ,
prp italic=1
txt Scholia Veronensia in Verg.
prp italic=0
...
```

Here we start with a command (`cmd`) which sets the IDs of this set (f=fragment ID, e=entry ID, both in the RDBMS).

We then have an initial text (`Cui`) followed by the italic text `OGR` (wrapped in two properties -`prp`- entries, which set the italic property on and off); then a comma follows, and then another italic piece of text.

As you can see, the input text is now represented by a list of Proteus entries (text, properties, and commands).

In our workflow, a first, almost empty Proteus pipeline was set up to just spit out some Excel dumps, which list such entries. This pipeline contains these components (applied in this order):

1. **entry reader**: a component which reads the imported RDBMS database entry by entry, and outputs a Proteus entry at a time. This is at the start of the pipeline, as each entry being output feeds the next modules in it.

2. **entry filters**: a number of components used to filter the list of entries got from the entry reader (one at a time); in this case, we use a couple of escape filters to extract the database IDs (required to later provide the basis for a real data import) and convert Markdown underscores into property entries which toggle italic.

3. **region detectors**: a number of components used to detect semantically marked regions inside the list of Proteus entries. For instance, to start with the easiest region, consider the text representing manuscript witnesses: it is italic, and it should contain only the letters of 1 or more manuscripts, which in our case are just `O`, `G`, and `R`. Thus, we can define this pattern for detecting it:

- italic on;
- text including only any letter from `OGR`;
- italic off.

This is right what is done by this fragment in the Proteus pipeline definition:

```json
  "EntryRegionDetectors": [
    {
       "Id": "region-detector.pattern",
       "Options": {
          "Tag": "wit",
          "IsWholeRegionInA": true,
          "PatternEntriesA": [
            "prp italic=1",
            "txt$^[OGR]+$",
            "prp italic=0"
          ]
        }
    }
  ],
```

Here you can see that we are using a pattern-based region detector, which detects a region called "wit" (=witnesses) when the above pattern gets matched. The result is that any occurrence of these 3 Proteus entries get wrapped inside a `wit` region.

The concept here is adding as many region detectors required to split the list of Proteus entries into semantically distinct subsets; later, a set of parser components will be able to parse each of these regions according to their nature and content, producing the data to be imported in Cadmus. This could be thought similar to text markup, but here we are not changing the text in any way, and our regions can freely nest and even overlap. This is only a way of segmenting text to later apply context-specific parsing to each detected region.

4. **region filters**: a number of components used to refine the detected regions by filtering them. For instance, here we are filtering any subset of entries not wrapped into a region (in our sample, every entry except those under `wit`, which is the only region being detected) to wrap it into an "unknown" region named `x`. Here is the corresponding pipeline definition:

```json
  "EntryRegionFilters": [
    {
      "Id": "region-filter.unmapped",
      "Options": {
        "UnmappedRegionTag": "x"
      }
    }
  ],
```

Thus, after this stage we expect that every Proteus entry either belongs to a `wit` or an `x` region. We do this because the region-based pipeline ends with a set of parsers targeting regions, so that any portion of text we want to take into account should be wrapped inside some region.

5. **region parsers**: a number of components used to parse each detected region, providing the adequate actions for extracting and remodeling data from it as required by the target format. In the sample pipeline, we are using a parser component which does not really do any parsing, and gets applied to any region. Its only purpose is dumping the entries into Excel files, so that users can look at them to empirically define patterns and check the outcome of the pipeline:

```json
  "EntryRegionParsers": [
    {
      "Id": "entry-region-parser.excel-dump",
      "Options": {
        "MaxEntriesPerDumpFile": 10000,
        "OutputDirectory": "c:\\users\\dfusi\\desktop\\co\\dump\\"
      }
    }
  ]
```

Thus, executing this Proteus pipeline produces a set of Excel dumps from a MySql database. These dumps are an extremely useful tool for defining patterns, and thus building a parser capable of deducing the semantic role of each portion of text, whatever its original form and content.

Once the pipeline has been completed and tested, we can just replace the dump parser with the parsers required for our regions to effectively import structured apparatus data into a Cadmus database.

This defines a way of transforming data which can easily be approached by non specialists, in a heuristic, progressively refined processing flow. Proteus provides a lot of prebuilt modules for the pipeline, but being a modular framework it allows you to add your own modules wherever required, thus covering any complex input text. In most cases anyway you just end up defining the pipeline in a JSON file, and configuring its modules as needed.

In the following sections, you will find a description of each part of the pipeline designed for processing CO apparatus.

## Entry Reader

The entry reader reads entries from the MySql database imported from XLS files in the previous stage, prefixing each text with an escape representing the entry and fragment IDs in the database. This escape has format `«#IID.FID.EID|LID»` where `IID`=item ID (GUID), `FID`=fragment ID (number), `EID`=entry ID (number), `LID`=line ID (string).

```json
"EntryReader": {
  "Id": "entry-reader.co-sql"
}
```

## Entry Filters

### Escapes Filter

```json
"EntryFilters": [
  {
    "Id": "entry-filter.escape",
    "Options": {
      "EscapeDecoders": [
        {
          "Id": "escape-decoder.co-entry-id"
        },
        {
          "Id": "escape-decoder.co-italic"
        }
      ]
    }
  }
]
```

An escape filter with 2 escape decoders is used to decode text escapes into non textual entries:

- a decoder targets the ID escape added by the reader, producing a `set-ids` command from it.
- another decoder targets the `_` Markdown escape, which toggles italic, producing a property entry from it.

### References Interpolated with Death Date Filter

This filter handles the case of bibliographic references interpolated with a death date. Bibliographic references are in italic, but when a death date is interpolated between the author's name and his date, this produces a number of unnecessary splits in the sequence of entries, due to the fact that for aesthetic purposes the brackets and the dagger are not in italic.

Thus, the filter looks for this sequence:

1. italic=1
2. text starting with a non-digit
3. italic=0
4. optional whitespace(s) + `(` + dagger + optional whitespace(s)
5. italic=1
6. text starting with a digit
7. italic=0
8. text including only `)` eventually surrounded by whitespace(s)
9. italic=1
10. text starting with a digit

When this sequence is found, its whole text gets extracted and becomes a unique txt entry which replaces the whole sequence found, except for the initial italic=1. We thus get a result like this:

```txt
prp italic=1
txt Parthenius 1485 et B. Guarinus (†1503) 1521 e Seruio
prp italic=0
```

### Text Splitter Filter

```json
{
  "Id": "entry-filter.txt-splitter",
  "Options": {
    "ContextPattern": [
      "prp italic=1",
      "txt$^[A-Z]",
      "prp italic=0",
      "txt$^[^0-9]",
      "prp italic=1",
      "txt$^\\s*[0-9][-.0-9a-z]*\\s*,\\s+[^\\s]"
    ],
    "ContextOffset": 5,
    "IsTxtMergeEnabled": true,
    "RepeatCount": -1,
    "DividerPattern": ",\\s+",
    "InsertedEntries": ["txt , ", "prp italic=1"]
  }
}
```

This filter splits a text in the context of an author specification (see below about the `auth` region). By virtue of this filter, a sequence like:

```txt
prp italic=1
txt Aphth.
prp italic=0
txt GL
prp italic=1
txt 6.148.22, Ter.Maur.
prp italic=0
txt De Metris
prp italic=1
txt 2562, Isid.
prp italic=0
txt Orig.
prp italic=1
txt 6.12.3
```

becomes:

```txt
prp italic=1
txt Aphth.
prp italic=0
txt GL
prp italic=1
txt 6.148.22,
prp italic=1
txt Ter.Maur.
prp italic=0
txt De Metris
prp italic=1
txt 2562,
prp italic=1
txt Isid.
prp italic=0
txt Orig.
prp italic=1
txt 6.12.3
```

where 2 text entries have been split (`6.148.22, Ter.Maur.` and `2562, Isid.`) to provide a more regular pattern for identifying the authors region.

## Entry Region Detectors

The primary target of detecting regions here is delimiting spans of text to be parsed in different ways.

Given that even the most detailed documentation provided by an author must be faced with typing and digital-format-related artifacts, and also with unavoidable errors, we proceed empirically, detecting the most evident regions first. We thus have:

- `ids`: this is the text introduced by the entry reader when reading the source database. It is used to get the IDs of the fragment and entry records.
- `wit`: witnesses: the main manuscripts.
- `lem`: the lemma is an important region, because it is the entry's value in the target model, and also defines its type. In general, an entry with a lemma is a variant (insertion, replacement, or deletion), whereas one without it is either a deletion (when the whole verse is being deleted) or a comment.
- `lem-var`: a variant of the lemma, e.g. `arida uel arrida`, where the `arida` is the lemma and `arrida` its alternative variant.
- `del-lem`: a deletion annotation following a lemma.
- `del-txt-rng`: a deletion of a text range, with references to the first and last words.
- `del-rng`: a deletion of a text range without textual references.
- `del-ln`: a deletion of the whole line.
- `auth`: part of an annotation with reference to ancient author and work.
- `x`: unmapped region. This is the region assigned to all the entries not mapped to any region up to this point in the pipeline.
- `ms`: references to codices recentiores. These are nested inside another region.
- `br`: bibliographic references. These are nested inside another region.

The idea is that once all the most evident regions have been defined, all what remains should be treated as an annotation entry. The only structure we need in addition of its text is extracting eventual bibliographic references from it. This being a requirement of all the regions, it will be done once at the parser level.

For instance, take these entries at #198:

```txt
cmd set-ids(f=60, e=198)
txt credit
prp italic=1
txt Postgate 1886 433 et 1886a, iterum coni.
prp italic=0
txt
prp italic=1
txt Powell 1998
prp italic=0
```

Here, apart from `credit`, which gets detected as a `lem` (lemma) region, all what follows is an annotation. Inside it, formatting like in this case can be misleading: here, a space was typed without italic between two italic spans of text, thus disrupting the semantic unit. In this context, trying to define patterns for every case of anomaly in the usage of italic would be painful and useless, as too many things could change. Rather, we keep all these entries without a region, and just assume it's an annotation. Later, a general purpose function inside the parser will be able to detect all the bibliographic references, and structure them into Cadmus apparatus entry authors.

### Region ids

IDs region. This contains a single `cmd` entry, opening the set, with the fragment and entry IDs in the source database.

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "ids",
    "IsWholeRegionInA": true,
    "IsAnchoredAtStart": true,
    "PatternEntriesA": ["cmd set-ids"]
  }
}
```

### Region wit

Witnesses region. This contains manuscripts sigla.

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "wit",
    "IsWholeRegionInA": true,
    "PatternEntriesA": [
      "prp italic=1",
      "txt$^[TOGRm12]+(,\\s*corr\\.\\s*[TOGRm12]*)?,?\\s*$",
      "prp italic=0"
    ]
  }
}
```

The pattern is an italic text including only letters `TOGRm` in any order, where each letter can be followed by `1` or `2`; also, the letters are eventually followed by `, corr.` and the same letters: e.g. `R, corr. R2`.

Example:

```txt
cmd set-ids(i=ea755a5a-950d-4766-93ac-e43298e39a04, l=1.1, f=3, e=9)
txt nouum
prp italic=1
txt OGR
prp italic=0
```

Here the last text entry with its surrounding italic property entries is inside the `wit` region.

TODO: there are some cases where italic is 0 rather than 1 for those sigla. This happens e.g. at #40 libelli. If this is by mistake, but happens a fair number of times, we could widen the above expression so that we just look for `prp italic` entries before and after the sigla, without setting an explicit value for it.

### Region lem

Lemma for a variant apparatus entry.

```json
({
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "lem",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 2,
    "PatternEntriesA": ["cmd set-ids", "prp italic=0", "txt$^[^0-9]+$"]
  }
},
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "lem",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 1,
    "PatternEntriesA": ["cmd set-ids", "txt$^[^0-9]+$"]
  }
})
```

The lemma is anchored to the text beginning, and is defined by the `set-ids` command followed by `italic=0` and a text including no digits. A variant of this pattern does not include the `italic=0` property.

In both cases, the no-digits condition is there to avoid marking as lemmata texts like #97:

```txt
cmd set-ids(f=17, e=33)
prp italic 0
txt 1.8-9
prp italic 1
txt  habe tibi quicquid hoc libelli; / qualecumque, quod
prp italic 0
txt ita interpungendum esse censuit Piernavieja 1974
```

Here, the text `1.8-9` would otherwise be misinterpreted as a lemma.

Example:

```txt
cmd set-ids(i=ea755a5a-950d-4766-93ac-e43298e39a04, l=1.1, f=1, e=1)
txt Cui
prp italic=1
txt OGR
prp italic=0
```

Here `Cui` is the lemma.

Also, a variant of this pattern is the lemma preceded by the verse number, which is covered by these other two entries:

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "lem",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 3,
    "PatternEntriesA": [
      "cmd set-ids",
      "txt$^[0-9]",
      "prp italic=1",
      "txt$^[^0-9]+$"
    ]
  }
},
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "lem",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 4,
    "PatternEntriesA": [
      "cmd set-ids",
      "prp italic=1",
      "txt$^[0-9]",
      "prp italic=0",
      "txt$^[^0-9]+$"
    ]
  }
},
```

Examples (number in italic):

```txt
cmd set-ids(i=d3489f23-db51-4d60-8c5f-423537a40bd5, l=1.8, y=8, f=17, e=33)
prp italic 1
txt 1.8-9
prp italic 0
txt habe tibi quicquid hoc libelli; / qualecumque, quod
```

where "habe tibi..." etc. is `lem`, and (number not in italic):

```txt
cmd set-ids(i=d3489f23-db51-4d60-8c5f-423537a40bd5, l=1.8, y=8, f=18, e=34)
txt 1.8
prp italic 1
txt habe tibi
```

where "habe tibi" is `lem`.

### Region lem-var

Variant of lemma, introduced by an italic `uel` immediately after the lemma.

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "lem-var",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 3,
    "PatternEntriesA": [
      "cmd set-ids",
      "prp italic=0",
      "txt$^[^0-9]+$",
      "prp italic=1",
      "txt$^\\s*uel\\s*$",
      "prp italic=0",
      "txt$^[^0-9]+$"
    ]
  }
},
```

Example:

```txt
cmd set-ids(i=2939fa53-26d6-4f71-9091-fdf520ae1b1f, l=1.2, y=2, f=4, e=11)
txt arida
prp italic=1
txt uel
prp italic=0
txt arrida
```

Here `arida` is the lemma, detected by its own detector; `arrida` is its variant. There is also a variant pattern, where italic=0 is missing after the initial `cmd`:

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "lem-var",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 2,
    "PatternEntriesA": [
      "cmd set-ids",
      "txt$^[^0-9]+$",
      "prp italic=1",
      "txt$^\\s*uel\\s*$",
      "prp italic=0",
      "txt$^[^0-9]+$"
    ]
  }
},
```

### Region del-lem

Deletion of the lemma. This region follows the `lem` region with a deletion annotation.

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "del-lem",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 3,
    "PatternEntriesA": [
      "cmd set-ids",
      "txt$^[^0-9]+$",
      "prp italic=0",
      "txt$^del\\.\\s+"
    ]
  }
}
```

Example:

```txt
cmd set-ids(i=bfaac598-d3b6-4df3-9eaa-738a2aa9b909, l=2.2, f=36, e=103)
txt in
prp italic=0
txt del. Dousa filius 1592 19
prp italic=1
```

### Region del-txt-rng

Deletion of a range, expressed with the initial and final verse numbers in italic, separated by dash, and the initial and final words of the text span, separated by dash.

For instance:

```txt
cmd set-ids(f=22, e=47)
prp italic=1
txt 1.9-10
prp italic=0
txt quod - saeclo
prp italic=1
txt del. Hand 1809 26, at eum ambo uersus integros deleuisse refert male Schwabe 1866
```

The corresponding pattern is defined as:

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "del-txt-rng",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 1,
    "PatternEntriesA": [
      "cmd set-ids",
      "prp italic=1",
      "txt$[0-9]-[0-9]+$",
      "prp italic=0",
      "txt$[^-]+-[^-]",
      "prp italic=1",
      "txt$^del\\.\\s+"
    ]
  }
}
```

Anyway, this does not seem to be the only wording for expressing a text span deletion: cf. e.g. `2.5-7 del. Trappes-Lomax 2012 634`.

### Region del-rng

Deletion of a range, without textual references.

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "del-rng",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 2,
    "PatternEntriesA": [
      "cmd set-ids",
      "prp italic=1",
      "txt$^\\d+\\.\\d+-\\d+\\s+del\\.\\s+"
    ]
  }
}
```

Example:

```txt
cmd set-ids(i=bfaac598-d3b6-4df3-9eaa-738a2aa9b909, l=2.5, f=43, e=125)
prp italic=0
txt 2.5-7 del. Trappes-Lomax 2012 634
prp italic=1
```

### Region del-ln

Deletion of the whole verse targeted by the entry.

```json
({
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "del-ln",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 2,
    "PatternEntriesA": [
      "cmd set-ids",
      "prp italic=1",
      "txt$^hunc\\s+uersum\\s+del\\."
    ]
  }
},
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "del-ln",
    "IsAnchoredAtStart": true,
    "IsWholeRegionInA": true,
    "OffsetA": 1,
    "PatternEntriesA": ["cmd set-ids", "txt$^hunc\\s+uersum\\s+del\\."]
  }
})
```

Example:

```txt
cmd set-ids(i=bfaac598-d3b6-4df3-9eaa-738a2aa9b909, l=2.7, f=51, e=157)
prp italic=1
txt hunc uersum del. Tartara 1881 16
prp italic=0
```

### Region auth

Part of an annotation with reference to an ancient author's work. This is just a first attempt at detecting this region:

```json
{
  "Id": "region-detector.pattern",
  "Options": {
    "Tag": "auth",
    "IsWholeRegionInA": true,
    "OffsetA": 1,
    "PatternEntriesA": [
      "prp italic=1",
      "txt$^[A-Z]",
      "prp italic=0",
      "txt$^[^0-9]",
      "prp italic=1",
      "txt$^\\s*[0-9]"
    ]
  }
}
```

A first issue here is the case where another author follows, in the same text entry with the ending citation of the first (because both the author name and the citation are printed in italic), e.g.:

```txt
prp italic=1
txt Aphthonius
prp italic=0
txt GL
prp italic=1
txt 6.148.22, Terentianus Maurus
prp italic=0
txt De Metris
prp italic=1
txt 2562, Isid.
...
```

Here we have a first regular pattern Aphthonius GL 6.148.22, followed by a second author (`, Terentianus Maurus`) in the same ending text entry. This issue should be mostly resolved by the application of the text splitter entry filter cited above, which splits an entry like `6.148.22, Terentianus Maurus` into `6.148.22,`, `prp italic=1`, and `Terentianus Maurus`, thus reducing this scenario to the more general one.

### Region x

Any entry or portion of entry not assigned to any region up to this point in the pipeline gets assigned to a default `x` region.

```json
{
  "Id": "region-detector.unmapped",
  "Options": {
    "UnmappedRegionTag": "x",
    "IsExcludePartialEnabled": true
  }
}
```

### Region ms

Reference to codices recentiores, nested inside another region.

```json
{
  "Id": "region-detector.co-ms-ref"
}
```

Example:

```txt
cmd set-ids(i=ea755a5a-950d-4766-93ac-e43298e39a04, l=1.1, f=1, e=3)
txt Quoi
prp italic=1
txt MS. 98 a. 1450 ca., MS. 122 a. 1460
prp italic=0
```

### Region br

Bibliographic reference (see [bibliography](https://github.com/vedph/co_catutil/wiki/Bibliography)), nested inside another region.

```json
{
  "Id": "region-detector.co-biblio-ref",
  "Options": {
    "LookupFilePath": "c:\\users\\dfusi\\desktop\\co\\biblio-lookup.json"
  }
}
```

This detector has more logic than usual, as it relies on the bibliography found in the source Excel file, as extracted by Catutil `build-biblio` command. The bibliographic data is specified as the `LookupFilePath` property in its configuration. The longest possible sequence of characters matching any of the bibliographic references is assumed as a `br` region.

## Entry Region Filters

No entry region filter is currently used.

## Entry Region Parsers

### Dump

When just dumping the pipeline results, we use a single dump parser for all the regions:

```json
{
  "Id": "entry-region-parser.excel-dump",
  "Options": {
    "MaxEntriesPerDumpFile": 10000,
    "OutputDirectory": "c:\\users\\dfusi\\desktop\\co\\dump\\"
  }
}
```

This parser just dumps the entries at the end of the pipeline, saving them into Excel files in the specified directory.

### Save

When we are required to model and save the parser results into Cadmus apparatus parts serialized into JSON files, we rather use a set of region parsers, one for each region. While the dump parser requires no context object to store its results, each parser here targets the current apparatus part in a parser context object (`ApparatusParserContext`). This context is designed to comply with the way we accumulate data up to their completion for each apparatus part.

As we have seen, we parse a single Excel apparatus entry at a time, which results into a set of Proteus entries. These entries are sent through the Proteus pipeline, up to the parsers. Each region gets parsed, and the results get accumulated into the currently parsed entry. In turn, this is contained in the currently parsed fragment, which is one of the fragments of the apparatus part.

The current apparatus entry and fragment are determined by reading their IDs (together with their item ID) from the head Proteus entry (`cmd set-ids`) of each set. Whenever the entry ID changes, we add a new entry, which becomes the current one. Whenever the fragment ID changes, we add a new fragment, which becomes the current one.

Whenever starting a new set of decoded entries (which corresponds to a single CO apparatus entry), the parser (in our case, the `IdsRegionEntryParser`, as the `ids` region is granted to be the first region in each set) lends to the context also the current item ID. When the item ID changes, the current part (if any) can be considered as complete, and thus it gets saved. The parser context manages the output files by saving the current apparatus part whenever it is completed, or when the parsing process ends.

The first parser to be considered is thus the `ids` region parser: this assumes that the only content of this region is a single command entry, with an argument for each ID. Its job is reading these arguments, and setting the corresponding IDs in the target context. It is this parser which adds each apparatus entry (with its container fragment) to the apparatus part, setting that entry as the current one:

```json
{
  "Id": "entry-region-parser.co-ids"
}
```

The `lem` region parser just assigns the (trimmed) lemma read from the single text entry in that region to the current entry value:

```json
{
  "Id": "entry-region-parser.co-lem"
}
```

Also, a normalized form of the lemma is saved in the corresponding apparatus entry field. Normalization is here targeted to comparing and searching text, and follows these principles:

- any character different from whitespace, apostrophe, or letter is removed.
- all the sequences of whitespaces are flattened into a single space. Initial or final spaces are removed.
- all the letters are lowercased and any diacritic is removed.

TODO: pipeline end
