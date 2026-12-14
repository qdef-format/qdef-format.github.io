# Draft: Record Labels with Field References

**Status:** experimental draft, **not normative**. Proposes an amendment to
QDEF-SPEC §3.6 (key `1`). Normative keywords below describe the *proposed*
behaviour only. Background: [`self-describing-labels.md`](./self-describing-labels.md).

## 1. Purpose

A scan should yield a human-readable label and a parseable structure from a
**single copy of the data**. A Record's label is derived from its own fields,
so it cannot disagree with them, and the field map keeps its shape for
applications that expect one.

## 2. Label

Key `1` of a Record's map is its **label** (already: "payload descriptor", an
optional, never-load-bearing human-readable hint). This draft lets a label
reference the Record's own fields.

A label MUST be one of:

- **String form** (Option F): a CBOR text string. `{N}` (N a decimal map-key
  integer, no sign, no leading zeros except `0`) is a **reference**; `{{` and
  `}}` are literal `{` and `}`. A string with no `{` or `}` is plain text, so
  every existing label is unchanged.
- **Segmented form** (Option G): a CBOR array. A text-string element is
  literal text; an unsigned-integer element is a **reference** to that map key.
  This form needs no escape rules.

> **Open:** adopt F, G, or both (see §7). Implementations must in any case
> accept whichever is adopted as a value of key `1`; today key `1` is
> specified as a plain value, and the JS reference implementation already
> round-trips both as opaque values.

## 3. Resolution

For each reference to key K in the same Record's map:

1. If K is absent, the reference is **unresolved**.
2. If the value is a text string, use it verbatim.
3. If the value is an integer, use its base-10 form.
4. Any other type (byte string, array, map, float, tag, simple value) is
   **unresolved**.
5. K MUST NOT be `1` (self-reference). Such a reference is unresolved.

Resolution is a single pass; resolved text is never rescanned for references.

An unresolved reference MUST NOT cause the Record, its siblings, or the
container to be rejected, and MUST NOT alter parsing of the field map. A
renderer MAY show the unresolved reference literally (e.g. `{9}`) or omit it.

## 4. Non-load-bearing

The label, referenced or not, MUST NOT be used for routing, type
identification, criticality, or any parse-time decision (as §3.6/§3.1
already say of key `1`). Applications read **fields**, never the rendered
label.

## 5. Rendering and fallback

A scanner SHOULD present, in order:

1. the rendered label, if key `1` is present and renders non-empty;
2. otherwise a label supplied by the Record Type's registry entry, if the type
   is known (registry support is out of scope here);
3. otherwise a generic listing of the fields (`key: value`).

## 6. Security considerations

The rendered label is **untrusted text**. A scanner MUST NOT interpret it as
markup or a URI to be opened, SHOULD strip control and bidirectional-override
characters, and SHOULD bound its rendered length. Referencing only the same
Record's own fields, with no recursion, keeps rendering O(label length).

## 7. Open choices

1. String (F) or segmented array (G) or both. Measured: G is 5 bytes smaller
   on the example below; F reads as plain text on the wire.
2. Text keys for ad-hoc objects (references would take a name, not an
   integer). Not specified here.
3. Whether references may be nested paths (`{3.1}`); excluded for now.
4. Unit/number formatting; excluded.

## 8. Test vectors

Hypothetical global type `30` ("Item"); fields
`{2: 4, 3: 20, 4: "pan", 5: "phillips", 6: "zinc"}`. Bytes include the 4-byte
magic and were produced and round-tripped with the JS reference encoder
(`encodeContainer` / `decodeContainer`).

| # | Label (key `1`) | Rendered | Bytes | Hex |
|---|---|---|---|---|
| V1 | `"M{2}x{3} {4} {5} {6}"` (F) | `M4x20 pan phillips zinc` | 55 | `5144454682181ea601744d7b327d787b337d207b347d207b357d207b367d02040314046370616e05687068696c6c69707306647a696e63` |
| V2 | `["M",2,"x",3," ",4," ",5," ",6]` (G) | `M4x20 pan phillips zinc` | 50 | `5144454682181ea6018a614d0261780361200461200561200602040314046370616e05687068696c6c69707306647a696e63` |

Vectors still to author (rendering behaviour, not yet implemented anywhere):

- reference to an absent key; to a byte-string value; to key `1`;
- `{{`/`}}` escapes (F only);
- a reference whose value contains `{N}` text (must not re-expand);
- label containing control and bidi-override characters;
- label present but all references unresolved.
