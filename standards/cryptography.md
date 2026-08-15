# Standard: Cryptography & Key Management

> **Purpose:** which cryptographic tools to use for which job - and the absolute rule that
> none of them are ever built, modified, or composed by hand.
> **Consult when:** encrypting/decrypting anything, hashing, signing, verifying webhooks,
> generating tokens/IDs that must be unguessable, choosing TLS settings, handling keys.
> **Background:** [learning/04-cryptography-basics.md](../learning/04-cryptography-basics.md)
> **Last reviewed:** 2026-08-15

## Threat addressed

Data exposure in transit (eavesdropping) and at rest (stolen DB/backup/disk), tampering,
forgery (faked webhooks, tokens, signatures), and predictable "random" values that let
attackers guess session IDs or reset tokens. Plus the meta-threat responsible for most
real-world crypto failures: **well-intentioned homemade cryptography**.

## Why it matters

Crypto failures are silent - encrypted-looking data that an attacker can read doesn't
crash, doesn't log, doesn't fail tests. Errors as small as reusing a nonce or comparing
MACs with `==` can fully break a scheme. The field's track record is unambiguous: schemes
designed by non-specialists fall to known attacks. That's why this standard is mostly a
lookup table plus prohibitions.

## Requirements

### The prime directive

- **MUST NOT** design, implement, or modify cryptographic algorithms, protocols, token
  formats, or "obfuscation" schemes. This includes: composing primitives yourself
  (encrypt-then-MAC by hand), tweaking library defaults you can't justify, XOR/base64
  "encryption", and inventing signed-token formats when JWT/PASETO exist.
- **MUST** use the highest-level API a vetted library offers (see table). Dropping to raw
  primitives (`node:crypto` cipher objects, `cryptography.hazmat`) requires a
  [decision record](../methodology/security-decision-records.md) naming why.

### The lookup table - what to use for each job

| Job | Use | Notes |
|---|---|---|
| Data in transit | TLS 1.2+ (prefer 1.3), platform-managed certs (Let's Encrypt / your PaaS) | Everywhere, including service-to-service and DB connections |
| Password storage | argon2id (bcrypt acceptable) | Details in [authentication](authentication.md) - passwords are *hashed*, never encrypted |
| Encrypting data at rest (app layer) | AEAD: XChaCha20-Poly1305 or AES-256-GCM via libsodium `secretbox`/Python `Fernet`/`AESGCM` | AEAD = encryption + integrity in one; never unauthenticated modes (ECB, bare CBC/CTR) |
| Integrity/fingerprint of data | SHA-256 / SHA-512 | Fine for checksums & IDs; never for passwords or secrets |
| Authenticated integrity (webhooks, signed URLs) | HMAC-SHA-256 | Verify with constant-time compare; use the provider's verification lib when offered |
| Digital signatures | Ed25519 | Via libsodium / `cryptography` |
| Unguessable tokens & IDs | CSPRNG: `crypto.randomBytes`/`crypto.randomUUID` (Node), `secrets` (Python) | ≥128 bits; **never** `Math.random()` or `random` |
| Signed session/API tokens | Established formats only: JWT via `jose`/`joserfc` (per [authentication](authentication.md)) or PASETO | Never a homemade `payload.signature` format |
| Key derivation from a password | argon2id (or scrypt) | e.g. deriving an encryption key from a user passphrase |

### Key management

- **MUST** generate keys with a CSPRNG at full strength (256-bit symmetric; Ed25519/P-256
  asymmetric) - never derive from human-chosen strings without a KDF.
- **MUST** store keys as secrets per [secrets-management](secrets-management.md) - never
  in code, config in git, or alongside the data they protect (an encryption key in the
  same DB as the ciphertext protects nothing).
- **MUST** use distinct keys per purpose and per environment (dev/prod, signing vs
  encryption). One leaked multi-purpose key is a full compromise.
- **MUST** design for rotation before you need it: store a key ID/version with every
  ciphertext and signature so old data remains readable while new data uses the new key.
  Rotation triggers: suspected leak (immediately), personnel/vendor change, or ~yearly.
- **SHOULD** use a cloud KMS for high-value keys once on a cloud platform - keys never
  leave the KMS; your app asks it to encrypt/decrypt.

### Usage rules

- **MUST** never reuse a nonce/IV with the same key. Use the library's "generate nonce
  for me" API; prefer XChaCha20 (24-byte nonces make random generation safe).
- **MUST** compare secrets, MACs, and tokens in constant time
  (`crypto.timingSafeEqual` / `hmac.compare_digest`).
- **MUST** treat decryption/verification failure as a hard stop (reject, log per
  [logging-monitoring](logging-monitoring.md)) - never "try the legacy path".
- **MUST NOT** log keys, plaintext of encrypted fields, or full tokens.
- **SHOULD NOT** disable or weaken TLS verification anywhere, including dev against
  self-signed certs - use `mkcert`-style local CAs instead ([AGENTS.md](../AGENTS.md)
  rule 7).

## Implementation guidance

- **TypeScript/Node:** `libsodium-wrappers` (`crypto_secretbox_easy` for symmetric,
  `crypto_sign` for Ed25519); `node:crypto` for `randomBytes`, `randomUUID`, `createHmac`,
  `timingSafeEqual`; `jose` for JWT/JWS/JWE.
- **Python:** `cryptography` package - `Fernet` for "encrypt this blob" (AEAD +
  versioning built in), `AESGCM`/`ChaCha20Poly1305` when you need AAD; `PyNaCl` for
  libsodium; stdlib `secrets`, `hmac`, `hashlib`.
- Webhook verification (Stripe, GitHub, etc.): use the provider's official verification
  helper and its timestamp tolerance - replay protection is part of the scheme.
- Encrypting a DB field: encrypt in the app with an AEAD key from the secret manager,
  store `key_version:nonce:ciphertext`, and accept that the field is no longer queryable.

## Common mistakes

- SHA-256(password) - fast hashes are the *opposite* of password hashing.
- AES-GCM with a random 12-byte nonce at high volume, or worse, a fixed IV "for
  determinism" - nonce reuse in GCM leaks the auth key.
- `Math.random()` / `random.random()` for anything security-relevant.
- Encrypting without authentication (bare CBC), then trusting the decrypted bytes.
- Keys committed to git "temporarily" (see the
  [leaked-credentials playbook](../incident-response/playbooks/leaked-credentials.md)).
- Comparing HMACs with `==`.
- "We encrypt at rest" meaning only the cloud disk encryption checkbox - which protects
  against stolen hardware, not against SQL injection or a leaked DB credential.
- Homemade license-key / signed-URL schemes.

## Testing & verification

- Tamper test: flip one byte of a ciphertext/signature/webhook payload → assert rejection.
- Assert the code path for verification failure doesn't fall through to success (this is
  a unit test, write it).
- Secret scanning (per [secrets-management](secrets-management.md)) covers "keys in git".
- Grep-audit: any import of `hazmat`, raw `createCipheriv`, or `Math.random` near
  security code is a review flag ([security-review checklist](../checklists/security-review.md)).
- Check your deployed TLS grade at ssllabs.com occasionally (should be A on any modern
  PaaS without effort).

## Trade-offs

- **App-layer field encryption vs relying on platform disk/DB encryption:** field
  encryption protects against app-level and credential leaks but kills queryability and
  adds key-management burden. Reserve it for *critical*-class fields (see
  [privacy-data-protection](privacy-data-protection.md)); don't encrypt everything.
- **KMS vs secret-manager-held key:** KMS gives non-exportable keys and audit logs at
  slight cost/latency/lock-in. Secret-manager-held keys are fine at small scale.
- **libsodium vs stdlib crypto:** an extra dependency vs misuse-resistant APIs. This
  standard prefers misuse-resistance.

## When this is / isn't necessary

- TLS, CSPRNG tokens, and correct password hashing: **always** - they're free.
- App-layer encryption: only for critical data (tokens/keys for other services, sensitive
  personal data). Encrypting routine data adds risk (key loss = data loss) for little gain.
- Signatures: when a third party must verify origin (webhooks you *send*, license files);
  otherwise HMAC is simpler.

## Sources

- OWASP Cryptographic Storage & Key Management Cheat Sheets - https://cheatsheetseries.owasp.org/
- NIST SP 800-57 Part 1 (Key Management) - https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final
- NIST SP 800-175B (Guideline for Using Cryptographic Standards) - https://csrc.nist.gov/pubs/sp/800/175/b/r1/final
- libsodium documentation - https://doc.libsodium.org/
- Mozilla Server Side TLS guidelines - https://wiki.mozilla.org/Security/Server_Side_TLS
