# Pipeline

## Entry Reader

The entry reader reads entries from the MySql database imported from XLS files in the previous stage, prefixing each text with an escape representing the entry and fragment IDs in the database. This escape has format `«#FID.EID»` where `FID`=fragment ID and `EID`=entry ID.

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
    "InsertedEntries": [
      "txt , ",
      "prp italic=1"
    ]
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

### Region ids

IDs region. This contains a single `cmd` entry, opening the set, with the fragment and entry IDs in the source database.

```json
{
    "Id": "region-detector.pattern",
    "Options": {
      "Tag": "ids",
      "IsWholeRegionInA": true,
      "IsAnchoredAtStart": true,
      "PatternEntriesA": [
        "cmd set-ids"
      ]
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
        "txt$^[TOGRm2]+(,\\s*corr\\.\\s*[TOGRm2]?)?$",
        "prp italic=0"
      ]
    }
}
```

The pattern is an italic text including only letters `TOGRm` in any order, where each letter can be followed by `2`; also, the letters are eventually followed by `, corr.` and the same letters: e.g. `R, corr. R2`.

### Region ms

Further manuscripts witnesses.

```json
{
    "Id": "region-detector.pattern",
    "Options": {
      "Tag": "ms",
      "IsWholeRegionInA": true,
      "PatternEntriesA": [
        "txt$^MS\\."
      ]
    }
}
```

### Region lem

Lemma for a variant apparatus entry.

```json
{
    "Id": "region-detector.pattern",
    "Options": {
      "Tag": "lem",
      "IsAnchoredAtStart": true,
      "IsWholeRegionInA": true,
      "OffsetA": 2,
      "PatternEntriesA": [
        "cmd set-ids",
        "prp italic=0",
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
      "OffsetA": 1,
      "PatternEntriesA": [
        "cmd set-ids",
        "txt$^[^0-9]+$"
      ]
    }
}
```

The lemma is anchored to the text beginning, and is defined by the `set-ids` command followed by italic=0 and a text including no digits. A variant of this pattern does not include the italic=0 property.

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

## Region auth

Authors (ancient or modern). This is just a first attempt at detecting this region:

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

Here we have a first regular pattern Aphthonius GL 6.148.22, followed by a second author (`, Terentianus Maurus`) in the same ending text entry. This issue should be mostly resolved by the application of the text splitter entry filter cited above, which splits an entry like `6.148.22, Terentianus Maurus` into `6.148.22, `, `prp italic=1`, and `Terentianus Maurus`, thus reducing this scenario to the more general one.

## Entry Region Filters

### Unmapped Regions Filter

Maps to region `x` any sequence of entries not belonging to a region.

```json
{
  "Id": "region-filter.unmapped",
  "Options": {
    "UnmappedRegionTag": "x"
  }
}
```

## Entry Region Parsers

Dump parser:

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
