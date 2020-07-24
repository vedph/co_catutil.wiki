# Pipeline

## Entry Reader

The entry reader reads entries from the MySql database imported from XLS files in the previous stage, prefixing each text with an escape representing the entry and fragment IDs in the database. This escape has format `«#FID.EID»` where `FID`=fragment ID and `EID`=entry ID.

```json
"EntryReader": {
  "Id": "entry-reader.co-sql"
}
```

## Entry Filters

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

## Entry Region Detectors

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
        "txt$^[TOGR]+$",
        "prp italic=0"
      ]
    }
}
```

The pattern is an italic text including only letters `TOGR` in any order.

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

Authors (ancient or modern).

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
