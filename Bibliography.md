# Bibliography

Bibliography is found in a single Excel (XLS) file with 1 entry per row with this layout:

- column A: author
- column B: publication year
- column C: title

## Author

The author has last name followed by comma and first name(s): `last, first`. font Formatting may vary, but it's not meaningful except eventually for italic, which appears rarely like in `Dacier, _née_ Le Fèvre, Anne` or `Dousa _filius_, Ianus  = Jan van der Does`.

Peculiarities:

- some authors have variants and/or birth and death dates in `()` at the end of the name, e.g. `Bentley, Richard (1662 – 1742)`;`Broukhusius, Janus (Jan van Broekhuizen, 1649 –1707)`. We can just discard all what follows the first `(`.

- some authors are under their Latinized name, which is followed by `=` and their original name, e.g. `Hand, Ferdinand = Handius, Ferdinandus`. Here anyway the usual convention `last, first` does not seem to apply always: e.g. `Colocius, Angelus = Angelo Colocci (1474-1549)`.

- some rows are just links with a name variant; in this case, columns B and C are empty and the format is like `last, first: see under last,first`, like `Bernardus Pisanus: see under Pisanus, Bernardus.`.

- multiple authors are separated by ` and ` or ` & `: e.g. `Harrison, Stephen J. and Heyworth, Stephen J.`; `Nisbet & Harrison`.

- authors starting with `Ed.` are editions. They are all in italic (e.g. `Ed. Bipontina`).

## Publication Year

Between `()` (or `[]`), digits or digits connected by `-` (`1942-43`); eventually followed by lowercase letter(s) (`1592ed`), ended by `,`. 

Peculiarities:

- the year may be followed by suffix ` ca.` (`1479 ca.`).
- some other suffixes may appear, after comma (`(1656, before, a)`).
- two years can be joined with ` & ` (`(1767 & 1772)`)
- a second year can be added after the first; the first is in `()` and the second in `[]` (`(1886a) [1887]`).
- rarely a terminus ante is found like `(ante 1784)`.

## Title

TODO:
