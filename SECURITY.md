# Security Policy

## Reporting a vulnerability

Please report security problems privately. Do not open a public issue.

Use GitHub's private reporting: https://github.com/HumanjavaEnterprises/nostr-zpub-utils/security/advisories/new

Please include what is affected, how to reproduce it, and the version you used.

## What to expect

- We acknowledge reports within **3 business days**.
- We give an initial assessment within **7 business days**.
- We agree a disclosure timeline with you before anything is made public, and credit you
  if you wish once a fix is released.

## Supported versions

Security fixes go into the latest published version on npm. Please update before
reporting.

| Version | Supported |
|---|---|
| 0.3.x | Yes |
| Older | No, please update |

## Threat model — the seed boundary is the whole safety of this library

`nostr-zpub-utils` derives PUBLIC receiving keys from a BIP39 seed. Its safety rests on one boundary:

- **Seed-side functions (`mnemonicToZpub`, `seedToZpub`, `mnemonicToIdentity`) are ENCLAVE/CLIENT-ONLY.**
  They touch the seed and MUST run only where the seed is allowed to live — a browser, a hardware enclave,
  an offline signer — **never on a shared server, a receiving rail, or any host the seed shouldn't reach.**
  They output PUBLIC material only (`zpub`/`vpub`/`npub`) and never return, log, persist, or transmit the
  seed, the mnemonic, or any private/extended-private key byte. A conforming caller keeps the seed in the
  enclave and hands only the resulting `zpub` to the outside world.

- **The public side is watch-only and rejects private material twice.** `assertPublicOnly`, `inspectZpub`,
  `zpubToAddress`, and `zpubToAddressForAsset` accept extended PUBLIC keys only. Any input carrying private
  key material (`xprv`/`yprv`/`zprv`/`tprv`/`uprv`/`vprv`/`Ltpv`/`Mtpv`/`ttpv`, an `nsec`, a WIF, a mnemonic,
  a raw 32-byte scalar) is refused — once on the human-readable prefix / known private version byte, and once
  on the decoded serialization's key byte (a BIP32 extended PRIVATE key has `0x00` where a public key has
  `0x02`/`0x03`). This second, exhaustive check is what catches a real `zprv` re-serialized to *wear* a
  `zpub` prefix: the string looks public, the decoded key byte does not.

- **This library never spends.** It is not a wallet, signer, or PSBT builder. There is no code path that
  signs a chain transaction or moves funds.

## Audited stack

Runtime dependencies are limited to the estate's audited set, pinned exact: `@scure/bip32`, `@scure/bip39`,
`@scure/base`, `@noble/hashes`. `nostr-nsec-seedphrase` is an optional peer used only by
`mnemonicToIdentity`; the core derivation has no Nostr dependency. The public-side address derivation mirrors
`hj-pay` byte-for-byte and is pinned to it (and to the published BIP84 vectors) by the test suite.
