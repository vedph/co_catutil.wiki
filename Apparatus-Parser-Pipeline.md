## Entry Reader

The entry reader reads entries from the MySql database imported from XLS files in the previous stage, prefixing each text with an escape representing the entry and fragment IDs in the database. This escape has format `«#FID.EID»` where `FID`=fragment ID and `EID`=entry ID.

```json
"EntryReader": {
  "Id": "entry-reader.co-sql"
}
```

## Entry Filters

TODO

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

## Entry Region Detectors

## Entry Region Filters

## Entry Region Parsers