# Signed-credential profile (sketch)

**Status:** exploratory, not normative; an outline, not a design.

A profile on top of QDEF, not a core feature, so the core stays small for the
inventory, contact and link cases.

## To define

1. Fixed record shape using CWT claim keys (`iss`, `exp`, `nbf`, `cti`).
2. Signature algorithms: ES256 and Ed25519 (COSE IDs `-7` and `-8`).
3. A numbered verification algorithm, end to end.
4. Issuer trust: how a scanner learns a trusted signer offline; `kid` and
   rotation.
5. Required Open/Hint URI fallback so a plain camera shows something useful.
6. Version policy for breaking changes.

## Conformance test vectors (must ship with the profile)

valid; bad public key; public key not found; modified signature; modified
payload; expired; not yet valid; unknown critical key; trailing bytes after the
container.

## Acceptance check

Can the profile carry an NZCP-equivalent pass (issuer, expiry, unique ID,
offline-verifiable signature) in no more bytes than NZCP's CWT?
