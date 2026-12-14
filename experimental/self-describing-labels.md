# Self-describing objects: one copy of the data, a label derived from it

**Status:** exploratory, not normative. Byte counts below were computed by
hand-encoding the records (RFC 8949 deterministic form, 4-byte magic
included) using a hypothetical global type `30` ("Item"); no such type exists.

## Motivating case: a wall of screws

Each bin carries a code. On scan we want:

1. a **human-readable label** (`M4x20 pan phillips zinc`) on any scanner, with
   no special app;
2. the same content as a **parseable structure**, so an inventory app that
   expects a given shape reads it unchanged;
3. **no duplicated data**, so the label can never disagree with the fields;
4. a way to tell **what kind of thing it is** (the meaning ID), so an app can
   decide whether it understands the record.

## Principle

Store the data once, as an ordinary map. The label is a *view* of that map:
text with references to its keys. The map's shape never depends on the label,
and a failed or missing label never affects parsing.

## Candidate shapes

| | Shape | Bytes |
|---|---|---|
| A | Text label only | 33 |
| B | Text keys (`"d":4,"l":20,…`), no label | 50 |
| C | Int keys, type known to the reader | 33 |
| D | Int keys + label template in a new header key (`-3`) | 55 |
| E | Label **and** fields, duplicated | 58 |
| F | Int keys + template string in existing key `1` | 55 |
| G | Int keys + segmented array in existing key `1` | 50 |

All are far below a QR code's capacity (~2.9 KB). Duplication (E) is rejected
for **drift**, not size: the label saying M4 while the data says M5.

### F: template string in key 1

```
[30, {1: "M{2}x{3} {4} {5} {6}", 2: 4, 3: 20, 4: "pan", 5: "phillips", 6: "zinc"}]
```

Key `1` is already the optional, never-load-bearing human label (QDEF-SPEC
§3.6). A label with no `{}` is plain text, so existing labels are unchanged.
Needs an escape for literal braces (`{{`).

### G: segmented array in key 1

```
[30, {1: ["M", 2, "x", 3, " ", 4, " ", 5, " ", 6], 2: 4, 3: 20, 4: "pan", 5: "phillips", 6: "zinc"}]
```

Pure CBOR, no mini-syntax, no escape rule. This is the approach
`docs/IMPLEMENTATION-NOTES.md` ("URI Records that reference companion Record
fields") already recommends for URIs. Here it is also 5 bytes **smaller** than
the string form, contrary to that section's expectation that templates win on
compactness. Cost: key 1 would be either a string or an array, so a reader
must accept both.

## Meaning ID

Use the hierarchical typeId (§3). `[30]` is a generic Item, `[30, 2, 1]` a
screw. A scanner that knows only `30` still renders a sensible generic view;
prefix fallback is what the hierarchy is for. Registered types can supply a
default label in the registry, so the code carries none.

## Fallbacks, in order

1. Label present: render it, substituting referenced fields.
2. No label, type known: use the registry's label.
3. Neither: generic `key: value` listing (best with text keys).

A reference to a missing key renders as raw text or is omitted. It must never
abort the parse.

## Open questions

- **String or segmented array** for key 1 (F vs G)? Is "string or array" an
  acceptable cost on a field that is a plain string today?
- **Int keys vs text keys** for ad-hoc objects. Ints are compact but opaque to
  a scanner without the type; text keys (+17 bytes here) read anywhere.
  Allow both?
- **Enums vs words** (`"pan"` vs `3`): words read anywhere but vary by
  language; enums need a registry.
- **Units and number formatting** in labels.
- **Localisation:** a registry-held label can carry several languages; an
  inline label is one.
- **Nested references** (`{3.1}`): defer until a real case needs them.
- Standard designations (e.g. `ISO 4017 M8x40-8.8`) are already both a label
  and parseable by convention. Useful fallback, brittle as a mechanism.
