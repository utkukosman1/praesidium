# 04 - Cryptography from First Principles

> Enough cryptography to *use* it correctly, recognize misuse, and understand - rather
> than take on faith - why [the standard](../standards/cryptography.md) forbids building
> it yourself. No math required; the concepts carry the weight.

## The three properties everything reduces to

Cryptography industrializes three guarantees: **confidentiality** (only intended parties
can read it), **integrity** (any tampering is detectable), and **authenticity** (you can
verify who produced it). Every tool below delivers some combination - and most classic
mistakes are using a tool that delivers the *wrong subset* (encrypting without
integrity, hashing when you needed authenticity).

## Symmetric encryption - one shared key

**What:** the same secret key encrypts and decrypts (AES, ChaCha20). Fast, the workhorse
for data at rest.

**What can go wrong (the instructive failures):**
- **ECB mode** - encrypting each block independently - leaks patterns (the famous "ECB
  penguin": an encrypted image whose outline is still visible). Lesson: a correct
  *algorithm* in a wrong *mode* protects nothing; "AES" alone is an incomplete spec.
- **Nonce reuse** - modern modes need a never-repeated per-message number; repeat one
  with the same key (a fixed IV "for simplicity") and, in GCM, attackers can forge
  messages. Lesson: the sharp edges are in the parameters, not the cipher.
- **Encryption without integrity** - bare CBC/CTR ciphertext can be *modified
  meaningfully* without the key (bit-flipping attacks). Decrypting attacker-tampered
  data and trusting it caused a generation of padding-oracle exploits.

**How we protect:** use **AEAD** modes (AES-GCM, ChaCha20-Poly1305) - authenticated
encryption that welds confidentiality + integrity together and rejects any tampered
ciphertext - through misuse-resistant APIs (libsodium `secretbox`, Python `Fernet`)
that pick modes and nonces for you. That single choice retires every failure above,
which is exactly why the standard's answer is a lookup table, not guidance on building.

## Hashing - one-way fingerprints

**What:** fixed-size digest; infeasible to reverse or to find two inputs colliding
(SHA-256). Delivers integrity *against accident*, not against attackers - anyone can
hash their own tampered file. Uses: dedup, change detection, content addressing (git),
and - with the slow variants argon2id/bcrypt - password storage
([module 2](02-authentication-basics.md) explains the slow/salt reasoning).

**HMAC** upgrades a hash with a key: only key-holders can *produce* valid MACs, giving
integrity + authenticity. This is how webhook signatures work (Stripe signs the payload;
you recompute and compare - constant-time, because `==` bails at the first differing
byte and the *timing* leaks how close a forgery is; a deeply non-obvious failure mode
that libraries handle via `timingSafeEqual`).

## Asymmetric cryptography - the key that splits

**What:** a key *pair* - public (shareable) and private (never leaves you). Two
superpowers: anyone can encrypt **to** your public key (only you decrypt), and you can
**sign** with your private key (anyone verifies with the public). Signing is the basis
of JWTs ([module 2](02-authentication-basics.md)), code/release signing, and
certificates.

**Why it matters:** it solves the bootstrap problem symmetric crypto can't - establishing
secure communication with a party *you've never shared a secret with*. That's the
internet's situation with every website, which brings us to TLS.

**What can go wrong:** private key leakage (it's a credential -
[secrets-management](../standards/secrets-management.md) applies fully); and trusting a
public key without knowing *whose it is* - the man-in-the-middle problem: an attacker
between you and the server substitutes their own public key and re-encrypts traffic both
ways, reading everything. You can't detect it cryptographically without an authenticity
anchor for the key itself.

## TLS - all of it, assembled

TLS (the S in HTTPS) composes everything above: **certificates** - a Certificate
Authority your OS/browser already trusts *signs* "this public key belongs to
example.com" - anchor authenticity and defeat the man-in-the-middle; an asymmetric
handshake establishes a fresh symmetric session key; AEAD symmetric encryption carries
the data. You get confidentiality, integrity, and server authenticity on every
connection, free (Let's Encrypt/PaaS-managed certs), designed by the people who fixed
each historic break (protocol versions *are* the patch history - which is why old
versions are forbidden, not just unfashionable).

The one way to lose all of it: `verify=False` / `rejectUnauthorized: false` - those
flags mean "accept any key from anyone", reintroducing the man-in-the-middle by
choice. That's why disabling verification is an [AGENTS.md](../AGENTS.md)-level
never-rule, dev environments included (`mkcert` exists).

## Randomness - the load-bearing foundation

Every key, session ID, and reset token is only as unguessable as its randomness.
`Math.random()`/`random.random()` are *statistical* generators - seeded small,
reconstructible from outputs; attackers have recovered "random" tokens from them in
practice. **CSPRNGs** (`crypto.randomBytes`, Python `secrets`) are designed so outputs
reveal nothing about past or future outputs. The rule costs nothing: security-relevant
randomness comes from the CSPRNG, always. 128 bits of it makes guessing a
heat-death-of-the-universe problem.

## Why "never build your own" - the honest argument

Not gatekeeping - a track record with a mechanism behind it:

1. **Failure is silent.** Broken crypto encrypts, decrypts, and passes tests; the flaw
   is only visible to the attack you didn't know about. Normal engineering feedback
   loops - does it work? - measure nothing here.
2. **The attacks are non-obvious by construction:** timing side channels, padding
   oracles, nonce-reuse algebra, ECB structure. Each looks paranoid until you've seen
   it exploited; several were found *in professionally designed systems* years after
   deployment.
3. **The asymmetry is total:** you must avoid every known and future attack; the
   attacker needs one. Vetted primitives have survived decades of the world's best
   adversarial attention - your scheme has survived you.

Corollary: the *skill* to develop is not building crypto but **selecting and wiring**
it - using the [standard's lookup table](../standards/cryptography.md), keeping keys
managed ([key management section](../standards/cryptography.md#key-management)), and
recognizing the review flags (raw primitives, `Math.random`, `==` on MACs, fixed IVs).

## What happens when it fails anyway

Crypto incidents are usually key incidents: a leaked key turns ciphertext into
plaintext retroactively - so the response is the
[leaked-credentials playbook](../incident-response/playbooks/leaked-credentials.md)
plus honest scoping of what the key protected
([user-data-exposure](../incident-response/playbooks/user-data-exposure.md) noting that
*well-encrypted data with an unexposed key* is the one case that can downgrade breach
notifications). Algorithm-level breaks (MD5, SHA-1, old TLS) arrive as public research
with years of migration warning - the maintenance sweep in the
[production checklist](../checklists/production.md) is how you catch the memo.

## Further reading

- *Serious Cryptography* (Aumasson) - the approachable-but-real next step
- libsodium docs (read how a misuse-resistant API is shaped) - https://doc.libsodium.org/
- The Cryptopals challenges - implement the attacks; nothing teaches "why not DIY" faster - https://cryptopals.com/
- The ECB penguin - https://words.filippo.io/the-ecb-penguin/
