# Modules

Valid ASN.1.  A compiler must accept every unit.

Each folder holds the units for one Recommendation:

| Folder | Recommendation |
|---|---|
| `x680/` | X.680, basic notation |
| `x681/` | X.681, information object classes |
| `x682/` | X.682, constraint specification |
| `x683/` | X.683, parameterization |
| `x690/` | X.690, cases chosen for BER, CER and DER |
| `x691/` | X.691, cases chosen for PER |
| `x693/` | X.693, cases chosen for XER |
| `x696/` | X.696, cases chosen for OER |
| `x697/` | X.697, cases chosen for JER |
| `x208/` | The notation of X.208, superseded in 1994 but still found in specifications, tested only in BER |

A unit in an encoding folder is valid notation like any other.  It sits there because its types
test that encoding most.

`units.tsv` lists every unit, the clauses it tests, and a summary.

`types.tsv` (`unit module type clause`) gives the clauses of X.680 to X.683, or of X.208, that each type
tests: those whose rule its notation uses, not each one that it merely contains.  A type of `*` has the
clauses that no type shows, such as those of the header of a module, which only the compiling of the
unit tests.  A clause of `-` says that the type is there for another one.  A type that uses a notation
that compilers may lack has few other clauses, so that a failure says what failed.

Some units hold several modules, to test imports, tag defaults, or rules that apply to a whole
module.  A unit never imports from another unit.
