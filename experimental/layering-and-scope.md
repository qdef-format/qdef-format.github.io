# Layering: what belongs in QDEF core

**Status:** exploratory, not normative.

## Goal (from the maintainer)

An interchangeable QR code for self-describing objects (inventory), contacts,
links, small file transfer and other practical uses, without the technical
overhead of older systems. Byte mode is the intended carrier.

## Observation

TagDrop's spec shows QDEF's stdlib (Split, Compress, Signature, Media Payload,
Media Preview) originated as TagDrop's envelope, generalised before a second
consumer existed. TagDrop v16-v18 were largely responses to QDEF changes
(namespace semantics, NFC magic, `payload_hash`). Every TagDrop code is a root
Bundle carrying a 5-byte namespace and negative child typeIds; on its main
`tagdrop:` path QDEF's magic header is not used at all.

## Proposed layers

| Layer | Owner | Contents |
|---|---|---|
| Dispatch | QDEF core | magic, type identifier, even/odd criticality |
| Byte transforms | QDEF stdlib | Split, Compress, Encrypt, Sign (format-agnostic) |
| Object / file models | Applications (TagDrop's Paper, inventory items, contacts) | defined by the app, or by the registry for shared types |

## Consequences

- Namespaces become an optional extension for third parties; shared practical
  types (contact, item, link, file) get registered global typeIds instead.
- TagDrop could drop the mandatory root Bundle + namespace on every code.
- Whether TagDrop-specific types belong in QDEF's registry is a separate
  question from QDEF's core.

## Timing

QDEF is "early" and TagDrop is "Draft, no real-world deployments"; its freeze
point is the first printed code. Breaking changes are cheapest now.

## Open

Is QDEF one standard, or is the thin dispatch header the standard and the
transforms optional profiles?
