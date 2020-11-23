# Bibliography

Bibliography is found in a single Excel (XLS) file with 1 entry per row with this layout:

- column A: author
- column B: publication year
- column C: title

## Author

The author has last name followed by comma and first name(s): `last, first`.

Font formatting may vary, but it's not meaningful except eventually for italic, which appears rarely like in `Dacier, _née_ Le Fèvre, Anne` or `Dousa _filius_, Ianus  = Jan van der Does`. At any rate, given that there the italic part of the name essentially is a modern addition to disambiguate it, we can keep it as a part of the name.

Peculiarities:

- some authors have variants and/or birth and death dates in `()` at the end of the name, e.g. `Bentley, Richard (1662 – 1742)`;`Broukhusius, Janus (Jan van Broekhuizen, 1649 – 1707)`. We can just discard all what follows the first `(`.

- some authors are under their Latinized name, which is followed by `=` and their original name, e.g. `Hand, Ferdinand = Handius, Ferdinandus`. Here anyway the usual convention `last, first` does not seem to apply always: e.g. `Colocius, Angelus = Angelo Colocci (1474-1549)`.

- some rows are just links with a name alias; there are 2 kinds of aliases:
  - columns B and C are empty and the format is like `last, first: see under last,first`, like `Bernardus Pisanus: see under Pisanus, Bernardus.`.
  - column C starts with `see` + space and the reference, like A=`Buren, A.W. van`, B=`(1942-43):`, C=`see Van Buren (1942-43).` (note that here B ends with colon rather than comma).

- multiple authors are separated by ` and ` or ` & `: e.g. `Harrison, Stephen J. and Heyworth, Stephen J.`; `Nisbet & Harrison`.

- authors starting with `Ed.` are editions. They are all in italic (e.g. `Ed. Bipontina`).

To sum up:

a) link: split at `: see under` + space, and parse each resulting text; the first is the variant to be attached to the second.

b) true name: to capture the name:

1. split with ` and ` or ` & `.
2. capture each resulting text with this regular expression (`l`=last name, `f`=first name):

```txt
^(?<l>[^,(]+)(?:,\s*(?<f>[^(]+))?
```

## Publication Year

Between `()` (or `[]`), digits or digits connected by `-` (`1942-43`); eventually followed by lowercase letter(s) (`1592ed`), ended by `,` or `:` (see above for the difference).

Peculiarities:

- the year may be followed by suffix space + `ca.` (e.g. `1479 ca.`).
- some other suffixes may appear, after comma (e.g. `(1656, before, a)`).
- two years can be joined with ` & ` (e.g. `(1767 & 1772)`)
- a second year can be added after the first; the first is in `()` and the second in `[]` (e.g. `(1886a) [1887]`).
- rarely a terminus ante is found like `(ante 1784)`.

A reference key (=the abbreviation used in references) should be built as follows:

1. last name.
2. when the same author has more than 1 entry, add the first text in `()`, or, when this is not found, in `[]`. The whole text including brackets is the key.

## Title

Form:

1. title, between U+2018 and U+2019 when it has a container, ended by comma.

2. container if any:

   - journal: journal and number (`‘Nota a Catullo 68, 157’, Maia 62, 53-6.`).
   - other container: `in:` followed by author and work, both ended by comma (`‘Catullo 71, 4: a te oppure autem?’, in: Alfredo Mario Morelli (ed.), Lepos e mores. Una giornata su Catullo. Atti del Convegno Internazionale. Cassino 27 maggio 2010 (Cassino), 137-150.`). Special case: the title starts with `in:`.

3. with containers: comma + pages; else: place in `()` (`Emendationes Catullianae (Lipsiae).`).

4. final stop mark.

Peculiarities:

- sometimes a title is just a link to another record: in this case it starts with `see` + space (`see Ald. (1502)`).
- a ` – ` (U+2013) suffix introduces a comment, usually about the exact passages discussed in the work (`‘Philologische thesen’, Philologus 11, 382-5. – At p. 385 on 2.9 and 3.7.`). Passages are introduced by ` on ` and separated by ` and `, each being a poem number plus dot plus a line number (`At p. 241 on 102.3 and 29.8.`).

## References Detection Strategy

References to bibliography or to codices recentiores are scattered across the whole apparatus. They do not belong to specific regions only, as any type of variant or other annotation can contain them. This is reflected by the chosen Cadmus (MQDQ) apparatus model, where the `authors` or `witnesses` properties can be filled with data in any type of entry.

In the decoded entries, such references are thus usually found nested inside an already detected region. To ensure that they always appear as nested regions, and enable a region-based parsing strategy, the pipeline is configured as follows:

1. first, most regions are detected. All these regions span on the whole entry, or across several of them.
2. then, all the entries not assigned to any region are assigned to a default region `x` (via an unmapped entries region detector).
3. finally, regions for bibliography (`br`) and manuscripts (`ms`) are detected. This ensures that all such regions get nested, either inside a semantic region, or inside the generic default region `x`. Note that should we have placed the unmapped detector after this step, rather than before it, we would end up with a number of fragmented `x` regions, before and after each `ms` or `br`. This would break the semantic unit represented by the parent region where these nested regions are found. Instead, by detecting `x` regions before references, we end up with a single `x` region spanning one or more entries, and including any number of nested reference regions. That's why we place the unmapped entries region detector before references detector: in the pipeline order matters.

This way we will be able to later add region parsers for any of the semantic regions, with the shared ability of handling nested reference regions inside them.

In this context, the reference detector assumes that:

- the Excel file is sorted by author, so that works belonging to the same author follow each other.
- if the author has a single work, it is referenced by his name only, in the form "lastname" or "lastname, firstname" when a first name is specified.
- if the author has many works, it is referenced by his name plus the first full year found in the date's text.

The detection strategy is then:

1. parse the Excel document with bibliographic data, extracting from it only authors and dates into a JSON document.
2. load this document building an in-memory structure (trie) optimized for looking up all the references for each author's work, built as specified above.
3. expand the loaded list with zero or more expanders.
4. in the detector, scan each apparatus entry's text by looking for any of the references in the trie.

### List Expanders

Expanders are components designed to take the loaded list and expand the references built from it. Currently, there are 2 expanders:

- an inflecting expander, which provides the inflected genitive, dative/ablative and accusative forms for any single author ending with `us`. This allows detecting cases like "teste Mureto" besides "Muretus". In this case, the parser will then restore the paradigmatic, nominative form when building the authors list (via `BrReplacements.txt`, which is a generic mechanism to replace any reference with another one).
- an importing expander, which just adds new entries from a manually defined list. This allows detecting corner cases like interpolated references (e.g. "Guarinus (†1503) 1521"), or multiple condensed references (like "Puccio 1502b 1502m 1502p 1502vi"; this latter type will be properly handled by the `br` region parser by multiplying the references, one for each single one).

## Architecture

Bibliography is currently only partially parsed, because at this stage we just need as much information as required to detect references in the apparatus text. Anyway, the more articulated infrastructure you see here is in place to allow a full import of bibliographic information in the future.

The picture below summarizes the current process: we start from the XLS file, and use the `XlsBiblioReader` to parse it, row by row, and get a structured representation of each bibliographic record (`BiblioItem`).

[[/images/biblio.png|CO Bibliography]]

This reader is used by the `XlsBiblioLookup` component to build a JSON-based list of these bibliographic records, so that they can be later loaded in their structured form. This component provides a lookup service into all these records.

The `BiblioReferenceFinder` uses the lookup component to detect all the bibliographic references in the context of a given text. In turn, it’s wrapped into a region detector which gets injected into the apparatus conversion pipeline, the `BiblioRefRegionDetector`. This is one of the many region detectors used there, which has the task of detecting bibliographic references in any text entry.

This pipeline component is configurable: it must get a lookup file, the JSON file saved by the lookup component; optionally, it can get:

- a list of manually-defined references, which integrate the list produced by the lookup component (should any manual reference duplicate an entry already existing in the automatically produced list, it will just be ignored).
- a boolean option to enable inflection of Latin names ending with `-us` (this of course assumes that any name ending in `-us` is a thematic declension Latin name, which might not always be the case; but increasing the list with non-existing references will do no harm anyway).
 
When these options are enabled, the detector component makes use of a set of sibling components whose task is expanding the references list in some way. All these components implement the IBiblioRefExpander interface:

- the `InflectingBiblioRefExpander` expands any reference with an author ending with `-us` into inflected variants ending with `-i`, `-o`, `-um`.
- the `ImportingBiblioRefExpander` adds to the references those read from the manual list of additions.

These expanders get passed to the `XlsBiblioLookup` component, which uses them when loading the parsed list, thus integrating it. Thus, once the this list gets loaded it already includes all the variants coming from inflection and manual additions; the bibliographic references region detector will then be able to detect all the references matching any of the entries found in the lookup list thus built.
