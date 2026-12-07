# Vectors

Values of the types of `modules/` and their encodings.  The format is in the README at the top of the
suite.

| Path | Meaning |
|---|---|
| `<unit>.tsv` | The encoder writes exactly these octets, and the decoder reads them back as the value. |
| `decode-only/<unit>.tsv` | The decoder reads these octets as the value.  They are valid but not canonical, such as BER with indefinite lengths. |
| `reject/<unit>.tsv` | The decoder must refuse these octets, or the encoder must refuse the value because it breaks a constraint. |

`<unit>` is the path of the unit under `modules/`, with `/` written as `-` and no extension: the
vectors of `modules/x680/integer.asn` are in `x680-integer.tsv`.

## How the vectors are checked

Every vector follows the encoding rules as written, and a row is in the suite only where its octets
are known with good confidence.  The octets of every value of `values/` were worked out by hand from
the clauses, and the row's `clause` cites them.  The other rows are values made up for each type, at
its bounds and at random.  Their `cxer` is worked out from X.693 clause 9 and cites it.  Their other
encodings are kept only where at least two independent implementations of the encoding rules read
the value and write the same octets, and no implementation writes others; their `clause` is
`confirmed by independent implementations`.  Where implementations disagree, the row is left out
until the clauses settle it.  A confirmed row is settled when a row of the same type and encoding
worked out by hand shows the rule its octets follow, or when at least three implementations write
those octets and every other one that writes the value is shown wrong by a clause.  Any other
confirmed row has a `clause` that starts with `unsettled: ` and says why; a test harness counts it as
uncertain, neither a pass nor a failure, until the clauses settle it and its row cites them.  The hand-worked rows were checked the same way, and where an
implementation disagreed with one, the clauses decided.

Each unit of `modules/x680/` to `modules/x683/` has its vectors in `uper`, `aper`,
`oer`, `der` and `cxer`.  The `cxer` rows are the Canonical XER of X.693 clause 9: the XML value
notation of X.680, with the root element named for the type, no white space, an empty-element tag
wherever one is allowed, and each DEFAULT written.  The `octets` of a `cxer` row is that XML text, not its hex, as the format in the suite's
README says.

`decode-only/` and `reject/` hold octets that no encoder writes, so every row is worked out by hand.
A `decode-only` row is valid octets that a canonical encoder would not write: BER with long-form or
indefinite lengths, a string in pieces, the components of a SET in another order, a DEFAULT written
out in basic PER, a value of a later version of an extensible type, or an EXTENDED-XER document
(`exer`, which has no canonical form) with the attributes, lists and other forms that the XER
encoding instructions of the module call for, and the encoder's options of X.693.  Its `jer` is the
value read.
A `reject` row is octets that are no encoding of a value of the type: a length past the end, a
reserved length octet, an INTEGER in more octets than it needs, a number that is no item of an
ENUMERATED, a choice index past the last alternative, or a value out of its constraints.  Its `jer`
is empty, but where `octets` is `-`: then the `jer` is a value outside the constraints of the type,
which the encoder must refuse.

## Where the clauses leave a choice

Each case is also a row of its unit whose `octets` is `-`, with the reason as its `clause`.

- X.696 12.1 d makes the constraints of a union of REAL values the hull of those of its members.  It
  does not say whether -0 or a special value widens them, so `Float-With-Specials` of
  `x680/real.asn` has no `oer` rows.
- X.680 29.5 puts the automatic tag of an alternative on the type of the alternative, and 30.4
  makes a selection type "that of the selected alternative".  Whether `Count-Only ::= count < Produce`,
  assigned by itself, keeps the tag `[1]` is not plain, so `x680/selection.asn` has no `der` rows for
  the selection types assigned by themselves, nor for `Counts`, a list of one.
- X.691 10.3.21 has PER ignore an EXCEPT and the set after it.  Whether that holds inside the
  constraint of FROM, which says which characters there are, is not plain: the effective alphabet of
  10.3.12 is the characters that some value can hold.  The values of `No-Q-Letters` in
  `x680/constraints.asn` use only letters before "q", whose indexes are the same either way.
- X.696 8.2.1 g has OER see a contained subtype whose type carries a constraint that OER sees.  It
  does not say what holds when that constraint is extensible, which OER does not see (8.2.2 g), while
  the subtype takes only its root (X.680 51.3.3).  `Fixed-Crate` has no `oer` rows.
- X.690 8.18.7 lets the sender of an EXTERNAL write data of whole octets as `octet-aligned` or
  `arbitrary`, and DER adds no rule, so `x680/external.asn` has `der` rows only for values with no data
  of whole octets: data of bits, which 8.18.8 writes as `arbitrary`, and a crate with no record.
- X.690 8.16 gives the BER of INSTANCE OF, but X.691 10.6.1 and X.696 8.4.1 do not name it among
  the types they encode, and X.681 C.5 gives its associated sequence type for values and subtypes
  only.  `x681/instance-of.asn` has `der` and `cxer` rows, and no `uper`, `aper` or `oer` rows.
- X.691 10.3 does not say whether a constraint on the items of a list (`WITH COMPONENT`) is
  PER-visible.  The values of `x680/lists.asn` are chosen to have the same octets either way.
- In X.691 32.3.7 and 32.3.8, the comments say that minutes and seconds take 5 bits, and the notes
  say that the type takes 15.  The types themselves, `INTEGER (0..59)` and `INTEGER (0..60)`, take 6
  bits each, and the note of 32.4.2, 32 bits for a date and a time, agrees with 6.  The vectors
  follow the types.
- X.680 21.8 has the XML notation of a number, the `realnumber`, denote a base 10 value, or a base 2
  value where the type is constrained to base 2.  A base 2 value of a REAL that is not, such as 0.5 of
  `Sugar-Content`, has no XML notation, so it has no `cxer` rows.  The base 10 values, the special
  values and zero have them.
- X.693 9.2 gives the canonical form of zero and of the other numbers, but not of minus zero, so
  minus zero has no `cxer` rows.
