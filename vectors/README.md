# Vectors

Values of the types of `modules/` and their encodings.  The format is in the README at the top of the
suite.

| Path | Meaning |
|---|---|
| `<unit>.tsv` | The encoder writes exactly these octets, or one of the encodings listed, and the decoder reads them back as the value. |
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
`confirmed by independent implementations`, and then the clauses that encode the types the value
holds.  Where implementations disagree, the row is left out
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

Each unit of `modules/x208/` has its vectors only in `der`, and its rows cite only X.208.  The octets were
worked out from X.690, which gives BER now.  A `jer` row of each type says that the JER of its values is
no check.

`decode-only/` and `reject/` hold octets that no encoder writes, so every row is worked out by hand.
A `decode-only` row is valid octets that a canonical encoder would not write: BER with long-form or
indefinite lengths, a string in pieces, the components of a SET in another order, a DEFAULT written
out in basic PER, a value of a later version of an extensible type, or an EXTENDED-XER document
(`exer`, which has no canonical form) with the attributes, lists and other forms that the XER
encoding instructions of the module call for, and the encoder's options of X.693.  Its `jer` is the
value read.  Where it is empty, the type has no name for the value: an item, an alternative or an object of
a later version, or an open type that nothing constrains.  The decoder must read the octets without an error,
and what it gives is not compared.
A `reject` row is octets that are no encoding of a value of the type: a length past the end, a
reserved length octet, an INTEGER in more octets than it needs, a number that is no item of an
ENUMERATED, a choice index past the last alternative, or a value out of its constraints.  Its `jer`
is empty, but where `octets` is `-`: then the `jer` is a value outside the constraints of the type,
which the encoder must refuse.

## Where the clauses can be read two ways

The vectors follow one reading of each of these, and the rows cite its clauses.

- X.696 12.1 d makes the constraints of a union of REAL values the hull of those of its members.  The
  special values and minus zero are no values of the associated type (X.680 21.5 NOTE 2), so they don't
  widen it, just as the zero in the example of X.696 12.4 doesn't: `Float-With-Specials` of `x680/real.asn` is
  written in the 4 octets of 12.2.
- X.680 29.5 puts the automatic tag of an alternative on the type of the alternative, and 30.4
  makes a selection type "that of the selected alternative".  C.3.2.3 applies the automatic tags
  before it replaces the selection types, so `Count-Only ::= count < Produce` of
  `x680/selection.asn`, assigned by itself, keeps the tag `[1]`, and so do the items of `Counts`, a list
  of one.
- X.691 10.3.21 has PER ignore an EXCEPT and the set after it, and B.2.3.3 and B.2.3.7 work out the
  effective alphabet after that.  So the EXCEPT inside the FROM of `No-Q-Letters` in
  `x680/constraints.asn` leaves an alphabet of 26 letters in UPER: "q" is in no value, but it counts in the
  index of the letters after it, though 10.3.12 speaks of the characters that some value can hold.
- X.696 8.2.1 g has OER see a contained subtype whose type carries a constraint that OER sees, and
  8.2.2 g hides an extensible constraint.  A contained subtype takes only the root of an extensible type,
  with no extension marker (X.680 51.3.3, 52.4), so `Fixed-Crate` of `x680/constraints.asn` has the
  constraint 2..12, which OER sees, though it doesn't see that of the type it is taken from.
- X.690 11.7 and 11.8, which X.691 10.6.5 and X.696 31.11 take over, and X.693 9.10 and 9.11 give a
  GeneralizedTime and a UTCTime one canonical form: in UTC, with seconds, a point, and no trailing zeros.  A
  value given in another form is the same time, and a canonical encoder writes it in that form, as the
  example of X.690 11.7.3 does with a fraction and 11.7.5 with midnight.  So in `x680/useful-types.asn` the
  `jer` of some rows is a time with an offset or with no seconds, and the octets are those of the time in
  UTC.  A local time without its offset has no such form, and is in no row.
- X.681 12.9 lets a sender use an object that an extensible object set doesn't have.  X.691 8.4 and X.696
  7.5 have a decoder read what a conforming sender may write, and the length of an open type says where it
  ends, so the rows of `x681/extensible-sets.asn` in `decode-only/` with such an object must be read.
- X.690 8.18.7 lets the sender of an EXTERNAL write data of whole octets as `octet-aligned` or
  `arbitrary`, and DER adds no rule.  The `der` rows of `x680/external.asn` list both encodings.  Data of
  bits that are no whole octets has one, `arbitrary` (8.18.8).
- X.690 8.16 gives the BER of INSTANCE OF as that of its associated sequence type.  X.691 10.6.1 and
  X.696 8.4.1 do not name it among the types they encode, and X.681 C.5 gives the associated type for
  values and subtypes only.  PER and OER encode it here as that sequence type (X.681 C.7) too, as they do
  EXTERNAL, which has the same tag: `x681/instance-of.asn`.
- X.691 11.2.2 speaks of an open type as a field of the value it is embedded in.  An open type in the
  contents constraint of a string is the outermost type of what the string holds (X.691 11.1.1), and it
  keeps the length of its own (X.691 11.2; X.696 30), inside that of the string:
  `x682/contained-open-type.asn`.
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
- X.693 9.2 gives the canonical form of zero and of the other numbers, but does not name minus zero.
  X.680 21.6 and 21.8 write it as a hyphen and a zero, and it has no digit that X.693 9.2.3 could
  normalize, so its `cxer` is `-0`.
