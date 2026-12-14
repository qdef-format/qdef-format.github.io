# Record shape: a flatter grammar

**Status:** exploratory, not normative. A breaking change to §2/§3/§3.5; only
worth considering while QDEF is "early" and nothing is deployed.

## Observation

A Record is one CBOR array whose items play roles chosen by CBOR major type:
`namespace?, ns_annotation?, typeId*, type_annotation?, map?, subrecord*`
(QDEF-SPEC §3). The *semantics* of namespaces are simple (a negative typeId
resolves against the nearest namespace, counting the record's own). The
*shape* is what is heavy: two optional strings live in fixed positions, a text
string anywhere else is malformed, and the map is "the first item that is not a
bstr, uint or tstr". Adding anything new to the array means extending a grammar.

## Proposal

1. Move the namespace and both annotations out of the array into reserved
   common-header keys (§3.6 already reserves keys <= -2 for this, with even/odd
   criticality). E.g. `-2` namespace (even, critical), `-3` type annotation
   (odd, optional).
2. A Record becomes `[typeId, map?, sub*]`: an integer, an optional map, then
   arrays. Roles come from three major types.
3. Keep CBOR, deterministic encoding and signing unchanged.

## Byte effect

| Today | Proposed | Delta |
|---|---|---|
| `[5, {0: "https://…"}]` | unchanged | 0 |
| `[h'deadbeef', -100, {2: "x"}]` | `[-100, {-2: h'deadbeef', 2: "x"}]` | +1 |
| Bundle `[[…],[…]]` | `[0, […], […]]`, or keep typeId absent | 0 to +1 |

## Not solved by this

- Skipping still needs a CBOR walker with a bounded stack.
- No record-level "must understand this typeId" flag; an unknown typeId is
  skipped per record. A header key (e.g. `-4`) could mean "abort if unknown".
- How §4 uses multi-element typeIds was not reviewed; they may need to become a
  single nested array.

## Cost

Touches §2/§3/§3.5, `docs/EXAMPLES.md`, `registry.rec`, `standard-types.rec`,
the JS and Rust cores and tests. Effort not measured.
