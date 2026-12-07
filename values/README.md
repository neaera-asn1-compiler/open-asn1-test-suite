# Values

Values chosen by hand for the types of `modules/`, one file per unit, named for its folder and file:
`x680-integer.tsv` holds the values of `modules/x680/integer.asn`.  Each value sits on an edge that
the unit's comments name, such as the bounds of a range, the first length that needs another octet,
or the first extension addition past 64.  The format is in the suite's README, under "Value format".
Every unit of `modules/x680/` to `modules/x683/` has a file here.

## What a value is

A row is an abstract value of an ASN.1 type, such as "the `Seed-Count` 7".  It is written in the JSON
of X.697 because that is a plain text notation that a compiler can read, not because JER is under
test.  What the suite tests is what each encoding makes of the value.

```
module        type        label    jer
FruitInteger  Seed-Count  unnamed  7
```

The label says what the value tests.  It is unique within its type, and with the module and type it
names the value in `vectors/`.

## Values and vectors

The values are the cases; the vectors are the answers.  Each value is encoded in UPER, APER, OER, DER
and CXER, with octets worked out by hand from the clauses.  `vectors/` has a row for each value and
encoding, with the same module, type and label:

```
module        type        label    encoding  octets                      jer  clause
FruitInteger  Seed-Count  unnamed  uper      0107                        7    X.691 13.2.4, 11.8; ...
FruitInteger  Seed-Count  unnamed  aper      0107                        7    X.691 13.2.4, 11.8; ...
FruitInteger  Seed-Count  unnamed  oer       0107                        7    X.691 13.2.4, 11.8; ...
FruitInteger  Seed-Count  unnamed  der       020107                      7    X.691 13.2.4, 11.8; ...
FruitInteger  Seed-Count  unnamed  cxer      <Seed-Count>7</Seed-Count>  7    X.693 8.3, 9; ...
```

The octets are in hex, except for `cxer`, which holds the XML text; its UTF-8 is the octets.  The
clause names the clauses the octets were worked out from.

Each vector repeats the JER of its value, so a runner needs only `vectors/`.  It can read the JER as
a value, encode it, and compare the octets with the row, then decode the row's octets and compare
the result with the value.  This folder still matters:

- It is the list of cases, and shows what each unit means to test.
- It holds the values that have no octets in some encoding, where the clauses leave them open.  A
  base 2 value of a REAL that is not constrained to base 2 has no XML notation, so its `cxer` row
  has `-` as its octets and the reason as its clause.  The README of `vectors/` lists these cases
  under "Where the clauses leave a choice".

`vectors/` also has rows that are not here, labeled `sample-minimal`, `sample-full` and
`sample-random-<n>`.  A compiler made those values up for each type, at its bounds and at random.
The README of `vectors/` says how they are checked.

## JER itself

The JER of a value is only its notation.  The suite has no vectors yet that test JER as an encoding,
that is, the exact text an encoder writes for a value.
