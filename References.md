# References

Types of references in notes:

1. manuscript readings.
2. manuscript readings from codices recentiores.
3. readings of testimonia (ancient and medieval sources).
4. readings of printed editions and commentaries or put forward in scholarly publications or put forward by scholars, but not published.
5. miscellaneous references to lost, unidentified or misinterpreted sources. Free text form.
6. editorial comments and qualifications (by D. K.), usually attached to another reference.

The majority of references belong to types 1,3,4.

You can also have composite references that combine several of the above.

## Manuscript Readings (wit)

Form: any combination of `TOGRm`, each eventually with superscript 2 to represent another hand.

## Manuscript Readings for Recentiores (ms)

`MS. <number>` followed by the age expressed like:

```txt
(fere\s+)?
[as]\.\s*
(?:([0-9]+)|([IVX]+))
(?:-(?:([0-9]+)|([IVX]+)))?
(\s+ca\.)?
```

e.g. `a. 1460` for `anni 1460`; `a. 1460 ca.` for `anni 1460 circa` (eventually preceded by `fere`); `s. XVI` for `saeculi XVI`. Second and further hands: `secunda manus in MS... scribens`.

## Testimonia (auth)

Commonest form: `author work location` all in italic except for work (`_Caesius Bassus_ GL _6.261.21_`).

## Bibliographic References

General form: `author yearkey+`, italic (e.g. `Scaliger 1577a`). Both are from bibliography.

Peculiarities:

- multiple works from the same author: e.g. `Puccius 1502b 1502m 1502v 1502vi`; `Scaliger 1577 7 et 1577a` (separated by ` et `).

- eventually followed by location (e.g. `praeter ire L. Mueller 1870 xv`; `Vossius 1684 in comm.`; `scr. Riese 1884 in contextu et in lemmate`).

- proper names and other terms of reference with Latin endings are conjugated: `Pontanus teste Mureto 1554` (against `Muretus 1554`) and `Dousa pater teste Dousa filio 1592 19` (against `Dousa filius 1592`).

Detection strategy: use a `BiblioReferenceFinder` to detect the basic pattern `author year`. Whenever such pattern is detected:

- eventually extend to other years if matching pattern `\s+[12][0-9]{3}[a-z]*` right after the detected reference.
- when loading the index, expand selected entries with inflected counterparts, e.g. `Dousa pater` gets added also `Dousa patre`, etc.

This should catch most of the bibliographic references, excluding their locations (which are not useful in searching), but including also cases like `Puccius 1502b 1502m 1502v 1502vi`. Eventually, we could provide additional patterns for cases like `Scaliger 1577 7 et 1577a`, but here we would require further analysis.
