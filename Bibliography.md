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

- some rows are just links with a name variant; in this case, columns B and C are empty and the format is like `last, first: see under last,first`, like `Bernardus Pisanus: see under Pisanus, Bernardus.`.

- multiple authors are separated by ` and ` or ` & `: e.g. `Harrison, Stephen J. and Heyworth, Stephen J.`; `Nisbet & Harrison`.

- authors starting with `Ed.` are editions. They are all in italic (e.g. `Ed. Bipontina`).

To sum up:

a) link: split at `: see under ` and parse each resulting text; the first is the variant to be attached to the second.

b) true name: to capture the name:

1. split with ` and ` or ` & `.
2. capture each resulting text with this regular expression:

```txt
^(?<l>[^,(]+)(?:,\s*(?<f>[^(]+))?
```

## Publication Year

Between `()` (or `[]`), digits or digits connected by `-` (`1942-43`); eventually followed by lowercase letter(s) (`1592ed`), ended by `,`.

Peculiarities:

- the year may be followed by suffix ` ca.` (`1479 ca.`).
- some other suffixes may appear, after comma (`(1656, before, a)`).
- two years can be joined with ` & ` (`(1767 & 1772)`)
- a second year can be added after the first; the first is in `()` and the second in `[]` (`(1886a) [1887]`).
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

TODO:

- a paper or otherwise contained title is in U+2018 and U+2019 (`‘Catullus 66.1: dispexit or despexit?’, RhM 125, 135-7.` or `‘Casp. BarthI ad Cl. Claudiani quae exstant Animadversiones’, in: id., ClaudI Claudiani Poetae praegloriosissimi quae exstant (Hanoviae), as part II.`).

Peculiarities:

- sometimes a title is just a link to another record: in this case it starts with `see` + space (`see Ald. (1502)`).
- a ` – ` (U+2013) suffix introduces a comment, usually about the exact passages discussed in the work (`‘Philologische thesen’, Philologus 11, 382-5. – At p. 385 on 2.9 and 3.7.`). Passages are introduced by ` on ` and separated by ` and `, each being a poem number plus dot plus a line number (`At p. 241 on 102.3 and 29.8.`).
