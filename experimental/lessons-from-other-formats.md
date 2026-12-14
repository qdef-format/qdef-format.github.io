# Lessons from other formats

**Status:** exploratory, not normative. Read from primary sources: MicroPython
`extmod/vfs_rom.c` and `mpremote/romfs.py`; the NZ COVID Pass spec
(`minhealthnz/nzcovidpass-spec`, `spec/main.md`); the TagDrop `SPEC.md`.

## MicroPython ROMFS

Records are `varuint kind | varuint length | payload`; the root record's kind
is chosen so it encodes to `D2 CD 31` ("RM1" with high bits set). Unknown kinds
are skipped. Worth comparing QDEF against:

- **No integrity data** (a hash is only a listed future extension). QDEF has
  QR error correction plus an optional Signature type.
- **No way to mark an extension as required.** QDEF's even/odd key rule covers
  fields, but not whole records (see `record-shape.md`).
- **Odd total size is repaired by a redundant `0x80` length byte**, and padded
  varuints give multiple encodings of one value. QDEF adopts CBOR deterministic
  encoding, which avoids this.
- **Uniform record shape** (`kind | len | payload`) is the thing worth borrowing;
  see `record-shape.md`.

## NZ COVID Pass (NZCP)

`NZCP:/1/<base32 of a COSE_Sign1 CWT>`, ES256, issuer via `did:web`. Created as
an emergency response from proven parts and since discontinued, so it is a
requirements checklist, **not** a design precedent. Its choice of alphanumeric
mode does not apply: QDEF is byte-mode by intent.

What a crisis-scale credential team would likely need (inference):

- ES256 as well as Ed25519 (§4.7 defines only Ed25519 today).
- A short numbered verification procedure.
- Published test vectors including failures (bad key, unknown key, modified
  payload/signature, expired, not yet valid), as NZCP ships.
- Offline issuer trust and key rotation.
- A hard version switch for a breaking change (QDEF has no version byte).
- Reuse of existing claim names (CWT `iss`, `exp`, `nbf`, `cti`).
- A useful result on a plain phone camera (Open/Hint URI fallback).

See `credential-profile.md`.

## TagDrop

See `layering-and-scope.md`. Its "paper as floppy disk" model (directory of
slugs, `root_hash`, files spanning codes) is the closest real use of QDEF as a
file container, and is app-defined, not QDEF-defined.
