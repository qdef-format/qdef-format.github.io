# Discussion record

**Status:** a record of one design conversation, not a decision log of the
project. "Maintainer" below means the person who raised each point.

## Starting point

The maintainer was dissatisfied with QDEF and asked for a comparison with
MicroPython ROMFS.

## What was read (primary sources)

QDEF spec §1-3.6 and its implementation notes; MicroPython `vfs_rom.c` and
`romfs.py`; TagDrop `SPEC.md`; the NZ COVID Pass spec (`spec/main.md`). Not
read: QDEF §3.5's neighbours in full, §4-7, the Rust core, TagDrop §3/§5/§10.

## Positions that changed

| Earlier claim | Outcome |
|---|---|
| Byte mode is a weakness; make a text carrier the default | **Withdrawn.** Maintainer: byte mode is right; NZCP was an emergency design from proven parts and is discontinued. |
| Namespace/typeId-sign system is "the most complex part" | **Revised.** The rule is simple (negative typeId resolves against the nearest namespace, own included); the prose and the positional slot are what is heavy. |
| New header key `-3` for a label template | **Replaced** by reusing existing key `1`, so plain labels stay valid. |

## Maintainer goals (stated)

Interchangeable QR codes for self-describing objects (inventory), contact
sharing, links, small file transfer, and other practical use "like the NZCP
effort without the technical overhead of old systems". Worked example: a wall
of screws, wanting a human-readable label **and** a parseable structure
without duplicating data, plus a way to detect what the object is (meaning ID).

## Findings

- ROMFS gaps relevant to QDEF: no integrity data, no required-extension flag,
  parity hack for odd sizes; its uniform record shape is worth borrowing.
- TagDrop is the nearest real file container ("paper as floppy disk"); QDEF's
  stdlib originated as its envelope, and TagDrop v16-v18 largely tracked QDEF
  changes. Its main carrier does not use QDEF's magic.
- NZCP is a requirements checklist (ES256, verification procedure, test
  vectors, offline trust, version switch), not a design precedent.
- Measured sizes (JS encoder): label-only 33 B; text keys 50 B; label template
  string 55 B; segmented array 50 B; duplicated label+fields 58 B. All far
  below QR capacity; duplication is rejected for drift, not size.
- `docs/IMPLEMENTATION-NOTES.md` already compares string templates, segmented
  arrays and mapping fields for URIs; it recommends the segmented array. In
  the measured case the array is also smaller.

## Decided (by the maintainer)

- Byte mode stays.
- Self-description must not mean storing data twice: label as a view of the
  fields, which keep an ordinary map shape.
- Experimental material lives in `experimental/`, outside the normative spec
  and the build.

## Open

1. Label form: string, segmented array, or both. ([`LABEL-SPEC-DRAFT.md`](./LABEL-SPEC-DRAFT.md) §7)
2. Int keys vs text keys for ad-hoc objects.
3. Flatter record grammar. ([`record-shape.md`](./record-shape.md))
4. Namespaces optional; registered global types for shared practical types.
   ([`layering-and-scope.md`](./layering-and-scope.md))
5. Whether QDEF is one standard or a thin dispatch header plus optional profiles.
6. Whether to author a signed-credential profile. ([`credential-profile.md`](./credential-profile.md))
7. Standard types for contact and inventory item (none exist among types 1-8).

## Suggested next steps

- Pick label form (open 1), then implement rendering and the missing vectors in
  the JS reference (the encoder/decoder already round-trips both forms).
- Prototype contact and item types both ways (int keys, text keys) at byte
  level before fixing either.
