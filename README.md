# Open ASN.1 Test Suite

A test suite for ASN.1 compilers and codecs.  It holds ASN.1 modules that use every part of the
notation, test values with their encodings in each standard encoding rule, and modules and encodings
that a compiler or decoder must reject.

Every module is original.  Every type is about fruit, orchards, markets and kitchens.  The comments
cite the clauses of the ITU-T Recommendations that each case tests:

| Recommendation | Subject |
|---|---|
| X.680 | Basic notation |
| X.681 | Information object classes, objects and object sets |
| X.682 | Constraint specification (table constraints, component relations, user-defined constraints) |
| X.683 | Parameterization |
| X.690 | Basic, Canonical and Distinguished Encoding Rules (BER, CER, DER) |
| X.691 | Packed Encoding Rules, aligned and unaligned (APER, UPER) |
| X.693 | XML Encoding Rules (XER) |
| X.696 | Octet Encoding Rules (OER) |
| X.697 | JSON Encoding Rules (JER) |
| X.208 | The notation of 1988, superseded but still in use |

Licensed under the Apache License, Version 2.0.  See `LICENSE` and `NOTICE`.

This suite is not affiliated with or endorsed by ITU, ISO or IEC.  Passing it does not certify
conformance with any Recommendation.

## Layout

| Folder | Contents |
|---|---|
| `modules/` | Valid ASN.1, grouped by Recommendation.  A compiler must accept every unit. |
| `invalid/` | ASN.1 that breaks one rule per unit.  A compiler must reject every unit. |
| `values/` | Values chosen by hand for the types of `modules/`, on the edges that each unit's comments name. |
| `vectors/` | Values and their encodings for the types of `modules/`, plus encodings a decoder must accept and encodings it must refuse. |

The suite holds no compiled code.  A runner for a compiler compiles the modules, runs the vectors,
and lists the cases that compiler is excused from (see "Exclusions" below).

## Units

A unit is what a compiler reads as one source.  Most units are a single `.asn` file.  A unit that
needs several files (imports across files, or two modules with the same name) is a folder, and its
files are read together.  `modules/units.tsv` and `invalid/units.tsv` list every unit with the clauses
it tests, and `modules/types.tsv` the clauses of X.680 to X.683 (or X.208) that each type tests.

Units do not import from other units.  A compiler can run any one of them alone.

The units of X.680 to X.683 test the notation, so their values have vectors in every
encoding.  A unit in the folder of an encoding Recommendation (`x690`, `x691`, `x693`, `x696`,
`x697`) tests encoding rules, so its values have vectors only in the encodings of the
Recommendations that its row of `modules/units.tsv` names: X.690 gives `der` and `cer` (and `ber` in
`decode-only/` and `reject/`), X.691 `uper` and `aper`, X.693 `cxer` (and `exer` in `decode-only/`), X.696 `oer`, and X.697 the
JER of the values.  For example, `x693/cxer-escapes` has only `cxer` rows, so it has nothing for a
codec without XER, and `x690/lengths`, which names X.690, X.691 and X.696, has `der`, `uper`,
`aper` and `oer` rows.

The units of X.208 test a notation that is older than PER, OER, XER and JER, which encode the types of
X.680.  Their values have vectors only in BER, the encoding of its time: only `der` rows.  The rows
cite only X.208, so a compiler that doesn't read the old notation fails no clause of a later
Recommendation.

## Using the suite

1. Compile each unit of `modules/`.  Each must compile without error.
2. Compile each unit of `invalid/`.  Each must fail.  `invalid/units.tsv` gives the rule each unit
   breaks.
3. For each row of `vectors/<unit>.tsv`, encode the value and compare the octets, then decode the
   octets and compare the value.  Where `octets` lists several encodings with `|` between them, any one
   of them is right to write, and each must be read ("Vector format" below).  Skip a row whose
   `octets` is `-`: the clauses leave its octets open.
4. Decode each row of `vectors/decode-only/`, and compare the value.
5. Decode each row of `vectors/reject/`.  Each must fail.  A row whose `octets` is `-` gives in `jer`
   a value that breaks a constraint of its type: the encoder must refuse to write it.

## Vector format

Tab-separated, UTF-8, with one header line:

```
module	type	label	encoding	octets	jer	clause
```

- `module` and `type` name the ASN.1 type.
- `label` names the value, and is unique within its type.
- `encoding` is one of `uper`, `aper`, `oer`, `der`, `cer`, `cxer`, and in `decode-only/` and `reject/` also
  `ber`, and in `decode-only/` `exer`.  A `decode-only` row of `uper` or `aper` may be basic PER that is not canonical, and one of
  `oer` basic OER.
  - `uper` and `aper` are the canonical PER of X.691 (clauses 19.5 and 22.1 among others): a DEFAULT
    given its default value is left out, and a SET OF is sorted.  Canonical PER is also valid basic PER.
  - `oer` is Canonical OER (X.696 clause 31).  Canonical OER is also valid basic OER.
  - `cer` is the canonical encoding rules of X.690 clause 9, which is also valid BER.  Only the
    units of `modules/x690/` have `cer` rows.
  - `cxer` is Canonical XER (X.693 clause 9).
  - `exer` is EXTENDED-XER (X.693 clauses 10 to 39), with the XER encoding instructions of the
    module.  It has no canonical form, so its rows are only in `decode-only/`: an XML document that a
    decoder reads as the value.
  - `jer` is only on a row whose `label` is `*` and whose `octets` is `-`, for a type of a unit of X.208:
    the `jer` of its values only says what the value is.  Reading it is no test.
- `octets` is the encoding, in uppercase hexadecimal.  For `cxer` and `exer`, it is the XML text itself, whose
  UTF-8 is the octets.  Three characters a cell can't hold are escaped: TAB as `\t`, LINE FEED as
  `\n` and a backslash as `\\`.  Nothing else in the text is escaped, and its XML escapes, such as
  `&lt;`, are part of the encoding.

  Where the clauses let the sender choose between encodings, the cell lists each of them, with `|`
  between them, first the one that `jer` names.  An encoder must write one of them.  A decoder must
  read every one, and since the choice is no part of the value, it may give another choice than `jer`
  does: encode what was read, and the result must be one of them.  Only hexadecimal is listed so, never
  the text of `cxer` or `exer`, where a `|` stands for itself.
- `jer` is the value, in the JSON of X.697 on one line.  It names the value; it is not a JER encoding
  to match.  In `decode-only/` it is empty for a value that its type gives no name, such as an item that a
  later version added to an extensible ENUMERATED: the decoder must read the octets without an error, and
  what it gives is not compared.
- `clause` says where the octets come from:
  - the clauses they were worked out from by hand, such as `X.691 13.2.4, 11.8; X.696 10.4 e`;
  - `confirmed by independent implementations` for a value made up for its type, whose octets at
    least two independent implementations of the encoding rules write alike, and none writes
    otherwise, and after it the clauses that encode the types the value holds, but in a unit of X.208;
  - `unsettled: ` and why, for such a value whose octets only two implementations write, where no
    row of its type worked out by hand shows the rule they follow.  The row is uncertain: a test
    harness counts it as neither a pass nor a failure until the clauses settle it;
  - why the clauses leave the octets open, on a row whose `octets` is `-`.  Its `label` is `*` when
    the case is every value of the type, and then its `jer` is empty.

  In a unit that is tested in JER, every row also cites the clauses of X.697 for its `jer`.

  A row cites the clauses of encodings.  Those of the notation of its type are in `modules/types.tsv`
  (`modules/README.md`), so that wrong octets don't count against the notation.  Three kinds of row
  cite clauses of X.680 to X.683 as well, since they test those rules themselves: a `cxer` row, whose
  text is XML value notation, a row of `decode-only/` and a row of `reject/`.

A row of `vectors/<unit>.tsv` means that the encoder writes exactly these octets and the decoder reads
them back as the same value.

Comparing two values means comparing their abstract values, not their JSON text.  The member order
of a JSON object does not matter, and a DEFAULT may be absent or present with its default value.

## Value format

`values/<unit>.tsv` is tab-separated, UTF-8, with one header line:

```
module	type	label	jer
```

Each row is one value, in the JSON of X.697.  The label says what edge the value tests, such as
`upper-bound` or `first-long-length`.  A vector row of the same module, type and label holds the
encodings of the value.

## Exclusions

A compiler seldom passes every case at first.  A runner may keep a file of the cases its compiler is
excused from, so that the rest of the suite still runs, and so that each excuse is tracked until it
is fixed.  The suite itself is never changed to suit a compiler.

The file is tab-separated, with one header line:

```
gap	scope	target	unit	module	type	label	encoding	match	note
```

- `gap` is the runner's own id of the problem, for its own tracking.
- `scope` is one of:
  - `compile`: a unit of `modules/` that fails to compile;
  - `build`: a unit of `modules/` whose generated code fails to build;
  - `invalid`: a unit of `invalid/` that compiles;
  - `vector`, `decode-only` or `reject`: a row of `vectors/` that fails.
- `target` is the language or the build of the compiler that fails.
- `unit` is the path of the unit under `modules/` or `invalid/`, such as `x680/integer.asn`.
- `module`, `type`, `label` and `encoding` pick rows of `vectors/`.
- `match` is a regular expression of the runner's report of the failure: the compiler's message for
  the `compile` scope, and the runner's own line for the others.
- `note` says in a few words what fails.

Any field but `gap`, `scope`, `unit` and `note` may be `*`, which matches anything, or a list of
values separated by commas, which matches any of them.  A runner may add scopes of its own, for cases
that are not in the suite, such as values its compiler makes up.

A runner reports the excluded cases apart from the failures, by gap.  It fails when an exclusion
matches no failing case, so that a fixed problem does not stay excused.
