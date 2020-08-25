# Overview

## Concept

The legacy CO ([Catullus Online](http://www.catullusonline.org)) edition by Daniel Kiss is based on a RDBMS database which in turn gets populated from a set of flat Excel files (legacy XLS format).

These files essentially have a very simple structure, where the atomic unit is the single line. Each line usually corresponds to a row in the spreadsheet document; this row has just 3 columns, including:

- poem and line number;
- line's text;
- apparatus' text. This is the full text for all the apparatus entries referred to that line. This apparatus also includes italic and non italic text regions.

Starting from this core resource (and other easy-to-port data like bibliography), we want to:

- **transform** the apparatus text into structured data, using a more abstract and granular model.
- **edit** in a web-based, multiple-user context the resulting database, by adding new data and new data types, and fixing issues.
- **generate** at least these outputs:
  - a TEI-based, MQDQ-compliant output to insert the new edition of Catullus into MQDQ.
  - legacy XLS files to feed the legacy CO software.

To this end, the general plan is:

- **refactor** the text from XLS files into a full-fledged, highly structured Cadmus database, ready for editing.
- **edit** the database in Cadmus.
- **export** data from the database into MQDQ TEI files (text and standoff apparatus).
- **export** data from the database into CO XLS files, to feed the legacy software with up-to-date data.

MQDQ is already following a similar flow: it imports TEI documents (text and standoff apparatus), and remodels data into a higher abstraction level structure; data is edited in Cadmus; finally, data is exported back into TEI. So, we are essentially going to use the same modeling for both MQDQ and CO.

The main issue here is posed by the low structuring level of the original (XLS-based) CO apparatus, which is just a typographically formatted text, and should rather be semantically remodeled, with higher granularity. We thus have to focus on importing CO data into a Cadmus-based database.

## XLS CO Source Files

At the source of the current CO edition, text and apparatus are originated in a number of Excel files (XLS format).

Each of these files has a single sheet each, including 3 columns for each line's ID, text, and apparatus text. Usually each row corresponds to a single line; but sometimes a line row is followed by other rows lacking the line's ID and text, and representing the continuation of the apparatus text.

As for the text patterns, these indications (slightly reworked for practical purposes) are from Daniel Kiss:

- conjectures and manuscript readings are in plain type, while manuscript sigla, bibliographical references and editorial explanations and comments are in italics. One should note the use of inverse italics (i.e. plain type) for the titles of works quoted within an editorial note. Thus (in these samples I represent italic between underscores) 1.1 `Cui _OGR_` (i.e. this is the reading of manuscripts OGR); 6.13 `nec tu _damn. A. Guarinus 1521 (quod fort. ipse coniecerat_)`, with editorial comment in cursive; also 1.4 `nostras _male Plinio_ (N.H. _praef. 1_) _attribuit Marcilius 1604 5 et Vossius 1684_`, with the title `N.H.` in inverse italics (i.e. plain type).
- different variant readings for the same passage are separated by `:` (see the 1.4 sample quoted above). Thus 1.4 `meas _OGR_ : nostras _male Plinio_ (N.H. _praef. 1_) _attribuit Marcilius 1604 5 et Vossius 1684_`.
- variant readings on different passages are separated by `|` (two spaces on each side of the pipe in the Excel tables, which have become a single space on either side in Catullus Online). Thus 1.3 `Corneli? tibi codd. plerique teste Ellis 1867 | uolebas Pleitner 1876 100`.
- variants that offer a minor modification to another variant are sometimes added within brackets. Thus 6.13 `non tam OGR (non? tam Spengel 1827 7)`.
- each conjecture or variant is added, inevitably, besides one verse of Catullus. Those conjectures or variants that affect several verses are added at the start of the entry on the first of those verses, the longest passage coming first.

This configures a hierarchy which in terms of the Cadmus MQDQ apparatus model can be represented as follows:

- variants on different passages (separated by pipes) correspond to fragments in the apparatus part.
- variants for the same passage (separated by colons) correspond to entries in a single fragment.

The `import-text` command can be used to create a MySql database filled with these entities.

### Importing CO Data

The CO import flow is composed of several different parts, as schematized in the picture below:

[[/images/flow.png|CO Import Flow]]

1. the original XLS files with text and apparatus are first remodeled by an *XLS text importer* component into a simple RDBMS database (here MySql). This allows analyzing and searching data with ease, thus providing a tool for detecting patterns. This first step splits the apparatus into groups of entries (corresponding to Cadmus layer part fragments) and single entries (each corresponding to a fragment's entry). This can be done easily, as the apparatus follows some conventions (pipes and colons) for signaling text divisions. Also, the typographic formatting (italic vs non-italic) is read and rewritten into Markdown conventions (underscores wrapping italic text).

2. the text imported in the MySql database is parsed by an *SQL text parser*, which outputs a set of JSON dumps with the Cadmus items and tiled text parts representing it. For each Catullus poem an item is generated with its text part, unless the poem is long; in this case, its text gets split into a number of different items, belonging to the same group. Splitting happens following an algorithm which privileges breaks when verse end and sentence end fall together, thus minimizing the probability of apparatus entries crossing the item's boundaries, which would not be allowed. Anyway, most of the poems are short enough and thus do not undergo splitting. The output JSON files are ready to be imported into a Cadmus database.

3. the original CO bibliography in its own Excel (XLS) file is parsed and remodeled into a lookup list by the *XLS biblio lookup* component. This list, exported into a JSON file, can then be loaded and used by another component, the *bibliographic references finder*, which can detect bibliographic references inside a text (see [bibliography](https://github.com/vedph/co_catutil/wiki/Bibliography) for more).

4. the apparatus imported in the MySql is parsed by a *Proteus pipeline* (see below), which according to how it's defined either dumps the results into a set of Excel files, or remodels and saves data into JSON files (representing apparatus layer parts), ready to be imported into a Cadmus database. Here, semantic roles in the original text can be inferred from a combination of typographic formatting, text content, and context. The pipeline includes an initial reader, which reads one entry at a time from its source (in this case the MySql database); a set of entry filters; a set of region detectors; and a set of region parsers. Region parsers accumulate their models into a shared context, which whenever an apparatus part is completed flushes it to a set of JSON files. This context is also responsible of temptatively [locating fragments](https://github.com/vedph/co_catutil/wiki/Locating-Fragments) inside each apparatus part, using a specialized component. This location is just a very rough approximation, useful only to provide an easier starting point for revisors during editing.

5. at this stage, we can use a *JSON importer* to import into a Cadmus database both the items and their apparatus parts.

To sum up, focusing on the data and their processes we can summarize this flow in the following picture:

[[/images/processes.png|CO Processes]]

1. starting from the source XLS files with text and apparatus in 3 columns, these data are split up to their explicitly defined minimum unit, and *imported* into a more manageable relational database (MySql). Text lines are saved with their separate poem and line IDs; apparatus texts are split into "fragments" and "entries" (using Cadmus terminology), i.e. into groups of apparatus entries, where each group refers to the same lemma. Still, these entries are just unstructured rich text.

2. as for text, lines and their poem and line IDs get *remodeled* into a set Cadmus tiled text parts, each included in its Cadmus item. Longer texts are split into several parts and items.

3. the bibliography XLS file gets *parsed* and remodeled into a bibliographic references lookup resource, to be used in the apparatus parsing pipeline.

4. a Proteus pipeline (built of entry reader, entry filters, region detectors, region filters, and region parsers) is used to *parse* each apparatus entry's text into a set of Proteus entries.

5. at the end of the pipeline, each set of Proteus entries is used as the source for *modeling* an apparatus entry, in the context of its fragment and apparatus layer part. An important process inside this modeling is represented by fragments *location*: the parser attempts to [locate](https://github.com/vedph/co_catutil/wiki/Locating-Fragments.md) each group of apparatus entries representing an apparatus layer part's fragment with reference to the corresponding line of text. We thus end up with a set of Cadmus items, each including a tiled text part and an apparatus layer part "stacked" on top of that text part.

6. finally, all these items with their parts get imported into a Cadmus MongoDB database, ready to be edited in the Cadmus system.

## Introducing Proteus

The most complex issue in the import process is posed by the apparatus text, which has very little structure, but should be remodeled into a more fine-grained semantic model.

As for apparatus parsing, I adopted a framework of mine, named Proteus. This solution has the advantage of leveraging a proven framework, built for scenarios like this.

Proteus was created for other projects, requiring to remodel heavily typographically marked texts into semantic structures. This framework has been applied to real-world projects related to big bilingual or monolingual dictionaries, documental archives, and paper-based critical editions (see D. Fusi, *Recovering Legacy in the Digital World: Tales and Tools*, «Rationes Rerum» 12 (2018) 203-262). Its main purpose is providing a framework to compose an incrementally built parsing pipeline, especially fit to complex texts where scarce or no documentation is available. In these cases, one usually starts with a few hypotheses about the most evident semantic roles inside the original text; then, he goes on by progressively refining and adding new detection rules, using a number of prebuilt or custom built modules which can chained at will. This allows to heuristically define a full parsing process, when you can examine the results at each single repetition pass, from the very beginning up to the end.

The Proteus-based parsing *pipeline* includes any number of different types of modular software components; it is fully defined in a JSON file, where types, order and parameters of each component are specified.

Essentially, Proteus reduces any source into a common model, represented by a flat list of "entries". A Proteus entry is either a piece of plain text, or a formatting property (e.g. italic), or more complex metadata conveyed by what I call "commands" with their arguments. You can imagine all this as the set of instructions to some rendering device, where you tell it to print some text (text), switch to italic (property), move to the next sheet (command), etc. So, there are just 3 types of entries: text, property, and command. Source data, whatever its format (word processor, spreadsheet, database, etc.) is reduced to a list of such entries.

  Please notice that the term _entry_ here is used in two very different contexts: in the context of Cadmus layer models, an entry is the item of an array of models in a layer part's fragment; in turn, a fragment is a set of models referred to the same portion of the base text. In the context of Proteus transformations, an _entry_ is an atomic piece of data from a text, whether it's just a text, a formatting property, or a more complex command.

The typical strategy is looking at the list and defining *regions* inside it, i.e. sequences of entries belonging to the same semantic unit. For instance, a region might be the list of witnesses (manuscripts) like the italic "OGR"; another the lemma in a variant; another a comment; etc. We want to define all the regions required to build the target Cadmus models for the apparatus.

Once we have these regions, we can take a specialized action for each of them, which allows the software to extract the data, remodel them, and store the result in the target database. That's the task of components named region *parsers*. Each region can be handled by a specific parser.

We thus have a [pipeline](https://github.com/vedph/co_catutil/wiki/Apparatus-Pipeline) where several different components take their place: we start from reading a source entry by entry; we can then eventually filter these entries; then we detect regions; we can then filter these regions; and finally we parse the result.

The concept is building this pipeline since the very beginning of our analysis, and then progressively enrich it by adding new components and refining their configuration. We can thus explore the data at the same time we are transforming it. This is why we are using two variants of the same pipeline, different only in their last part (the parsers):

- in the *first pipeline* (dump), we just have a dump parser, i.e. something which does not effectively remodel and store data, but just dumps the list of entries got from executing the pipeline up to that point. These dumps are in form of a set of Excel files.

- in the *second pipeline* (save) we use a number of different parsers, one for each region. All the parsers share a context object which accumulates data for each apparatus part, and flushes it when required into a set of JSON files. These files will then be imported into a Cadmus database.

### Dump Pipeline Results

The results of the dump pipeline are a set of Excel (XLSX) files, each including at most about 10,000 entries. Splitting the dump into smaller files has the obvious advantage of making them easier to handle.

Each CO apparatus entry is decoded as a set of Proteus entries, and each set gets dumped into these Excel files. Sets are never split across different files, even when the file's entries count exceeds the defined treshold.

[[/images/proteus-dump.png|Proteus Dump]]

In a Proteus Excel dump, each set beginning is marked by a yellow-background row with the set's ordinal number; columns are:

- `A`=index: the index of the entry in the set.
- `B`=type: the type of the entry: `txt`=text, `prp`=property, `cmd`=command.
- `C`=text value. Filled only for `txt` entries.
- `D`, `E`=property name and value. Filled only for `prp` entries.
- `F`=command. Filled only for `cmd` entries.
- `G`=regions. Filled from data by region detectors in the pipeline. Every row included into a region has that region's extent and name listed here. The extent is represented by a pair of coordinates where the first number is the entry's index in its set, and the second is the character index in the text entry (this is 0 for non text entries). Both pairs are inclusive.

In the above image sample you can see a portion of this dump:

- the first set is 7. As for all the sets, it starts with a set-ids command entry, which lists various IDs of the source data (as got from the MySql database). Its corresponding region is `ids`.
- the text `lepidum <et>` is the lemma. As such, it has been included into a `lem` region.
- for commodity reasons, all the other entries not included in any region are included in a default `x` region.
- the second set, 8, has some nested regions: in this sample they are `br` regions, i.e. bibliographic references. For instance, at 8.3 you find the text entry `Postgate 1893a in contextu`, where `Postgate 1893a` is the reference. As such, it is included into a nested `br` region ranging from character 0 to character 13.
- the third set provides samples of some other regions types, like `wit` for the main manuscript witnesses.

The whole file is generated with colors for better reading. As you can see, each type of entry has its own color.
