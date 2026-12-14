# Experimental

Exploratory design notes and proposals for QDEF. **Nothing in this folder is
normative.** The only normative text is [`docs/QDEF-SPEC.md`](../docs/QDEF-SPEC.md).

Files here are not built into the published site and are not covered by
`scripts/lint-docs.js`. A proposal graduates by being folded into the spec
(and removed or marked superseded here); one that is rejected stays, with the
reason, so the question isn't re-litigated.

| File | Question |
|---|---|
| [`self-describing-labels.md`](./self-describing-labels.md) | How can one scan give a human-readable label *and* a parseable structure without storing the data twice? |
| [`record-shape.md`](./record-shape.md) | Can the Record grammar be flatter (`[typeId, map?, sub*]`, namespace and annotations as header keys)? |
| [`layering-and-scope.md`](./layering-and-scope.md) | What belongs in QDEF core versus the stdlib versus applications? |
| [`lessons-from-other-formats.md`](./lessons-from-other-formats.md) | What do MicroPython ROMFS, NZCP and TagDrop show? |
| [`credential-profile.md`](./credential-profile.md) | Sketch of a signed-credential profile with test vectors. |
| [`LABEL-SPEC-DRAFT.md`](./LABEL-SPEC-DRAFT.md) | Draft amendment: labels (key `1`) that reference the Record's own fields, with test vectors. |
| [`DISCUSSION.md`](./DISCUSSION.md) | Record of the design conversation: what was read, what changed, what is decided and open. |
