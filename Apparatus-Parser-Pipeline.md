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

```json
"EntryRegionDetectors": [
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
  },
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
]
```

### Region wit

Witnesses region. This contains manscripts sigla. Its pattern is an italic text including only letters `TOGR` in any order.

### Region lem

Lemma for a variant apparatus entry. This is anchored to the text beginning, and is defined by the `set-ids` command followed by italic=0 and a text including no digits. A variant of this pattern does not include the italic=0 property.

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

## Entry Region Filters

## Entry Region Parsers