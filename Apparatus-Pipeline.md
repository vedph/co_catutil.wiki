# Pipeline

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
      "txt$^[TOGRm12]+(,\\s*corr\\.\\s*[TOGRm12]?)?,?\\s*$",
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

## Region auth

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


TODO: pipeline end
