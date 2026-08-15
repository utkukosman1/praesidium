# Security Glossary

Plain-language definitions for every term of art used in this repository. One paragraph
each; deeper treatment lives in the linked modules and standards.

## A–C

**AEAD (Authenticated Encryption with Associated Data)** - Encryption that welds
confidentiality and integrity together: tampered ciphertext is *rejected*, not decrypted
into garbage you might trust. The only mode of symmetric encryption this repo permits
(AES-GCM, ChaCha20-Poly1305). See [module 4](04-cryptography-basics.md).

**ABAC (Attribute-Based Access Control)** - Authorization by rules over attributes
("authors may edit their own unpublished drafts") rather than fixed roles. More
expressive than RBAC, harder to audit.

**argon2id** - The recommended password-hashing function: deliberately slow and
memory-hungry so offline guessing is expensive. See
[authentication](../standards/authentication.md).

**ASVS (Application Security Verification Standard)** - OWASP's checklist of verifiable
security requirements; a primary source behind these standards.

**Attack surface** - Everything an attacker can reach and try: endpoints, inputs,
dependencies, accounts, agent tools. Smaller is safer; deletion is the strongest control.

**Audit log** - An append-only record of who did what, when - the anti-repudiation
evidence during incidents. See [logging-monitoring](../standards/logging-monitoring.md).

**Authentication (authn)** - Proving *who* a principal is. [Module 2](02-authentication-basics.md).

**Authorization (authz)** - Deciding *what* a principal may do. The #1 web bug class.
[Module 3](03-authorization-basics.md).

**Bearer credential/token** - Anything that grants access to whoever presents it - no
further questions asked (session cookies, API keys, JWTs). Possession = power, which is
why theft equals compromise.

**Blameless post-mortem** - Incident review that hunts system causes ("no pre-commit
hook") rather than character flaws ("I was careless"), because only system causes
produce fixes. [Module 9](09-incident-response-basics.md).

**Blast radius** - Everything a compromised credential/component could reach. Least
privilege is the act of shrinking it in advance.

**CORS (Cross-Origin Resource Sharing)** - Browser rules for which *other* websites may
read responses from your API. Misconfigured-wide CORS leaks authenticated data to any
site. Not an authentication mechanism.

**Credential stuffing** - Automated login attempts using username/password pairs leaked
from *other* sites, exploiting password reuse. The #1 account-takeover vector; defeated
by MFA and rate limiting.

**CSP (Content-Security-Policy)** - A response header telling browsers which scripts/
resources your pages may load - the structural backstop that defangs XSS.

**CSPRNG (Cryptographically Secure Pseudo-Random Number Generator)** - Randomness safe
for security use (`crypto.randomBytes`, Python `secrets`). `Math.random()` is not this.

**CSRF (Cross-Site Request Forgery)** - A malicious site making a victim's browser send
authenticated requests to your app, riding the auto-attached cookie.
[Module 5](05-web-vulnerabilities.md).

**CVE (Common Vulnerabilities and Exposures)** - The public catalog of known
vulnerabilities; "a CVE" = one published, identifiable vulnerability.

## D–I

**DAST (Dynamic Application Security Testing)** - Scanning a *running* app from outside
(e.g. OWASP ZAP). Complements SAST.

**Defense in depth** - Two or three independent controls on the same risk, so one
silent failure isn't a breach. [Module 1](01-security-mindset.md).

**Denial of service (DoS) / denial of wallet** - Making a system unavailable by
overload - or, on pay-per-use services (LLM APIs!), unaffordable. Rate limits, quotas,
and billing alerts are the counters.

**DPA (Data Processing Agreement)** - The contract governing a third party processing
personal data on your behalf. See [privacy](../standards/privacy-data-protection.md).

**Encryption at rest / in transit** - Protecting stored data (disk/field encryption)
versus moving data (TLS). Different threats; you generally need both.

**Enumeration** - Extracting facts by probing response differences ("email not found"
vs "wrong password" maps your user base). Uniform responses are the counter.

**Fail closed / fail open** - What a control does when it *errors*: deny (safe) or
allow (a bypass hiding in every bug). Security code must fail closed.

**Hash** - A one-way fingerprint of data. Fast hashes (SHA-256) for integrity; slow
hashes (argon2id) for passwords. [Module 4](04-cryptography-basics.md).

**HMAC** - A keyed hash: only key-holders can produce valid ones. How webhook
signatures work. Compare in constant time.

**HSTS (Strict-Transport-Security)** - Header instructing browsers to only ever use
HTTPS for your domain.

**HttpOnly** - Cookie flag making it invisible to JavaScript - the reason XSS can't
simply read a well-configured session cookie.

**IAM (Identity and Access Management)** - The cloud's permission system: principals,
policies, roles. Identity is the real perimeter. [Module 7](07-cloud-and-infrastructure.md).

**IDOR (Insecure Direct Object Reference)** - Fetching object N+1 by changing an ID,
because the endpoint checked login but not ownership. The canonical authz bug.
[Module 3](03-authorization-basics.md).

**Infostealer** - Commodity malware that harvests browser passwords, cookies, and
credential files from a machine. The main source of stolen session cookies (which
bypass MFA).

**Injection** - The whole family of "data interpreted as code" bugs: SQLi, XSS, command
injection, prompt injection. [Module 5](05-web-vulnerabilities.md).

## J–P

**JWT (JSON Web Token)** - A signed (not encrypted!) claims payload enabling stateless
authentication - at the cost of easy revocation. [Module 2](02-authentication-basics.md).

**KMS (Key Management Service)** - Cloud service holding cryptographic keys that never
leave it; your app asks it to encrypt/decrypt.

**Least privilege** - Every identity gets the minimum access its job needs, pre-limiting
the blast radius of its compromise. The most load-bearing principle in this repository.

**Lethal trifecta** - An AI agent combining private-data access + untrusted content +
an outbound channel: exploitable by design via prompt injection. Remove or gate a leg.
[Module 8](08-ai-security.md).

**Lockfile** - The exact-versions record (`package-lock.json`, `uv.lock`) making builds
reproducible and dependency incidents scopable.

**Magic bytes** - The first bytes of a file identifying its real format - what upload
validation checks instead of the (attacker-controlled) extension or Content-Type.

**Man-in-the-middle (MitM)** - An attacker between two parties, relaying and reading
traffic. TLS certificate verification is the defense; `verify=False` is the surrender.

**Mass assignment** - Binding a request body straight onto a model so attackers set
fields you never offered (`"role": "admin"`). Allowlist writable fields.

**MFA (Multi-Factor Authentication)** - A second, independent proof of identity.
Passkeys > TOTP apps > SMS. Defeats credential stuffing outright.

**Metadata endpoint (169.254.169.254)** - The link-local address where cloud instances
fetch their credentials - and the classic SSRF escalation target.

**Nonce** - A number used once: per-message value AEAD modes require to never repeat
under the same key. Reuse breaks the scheme.

**OAuth 2.0 / OIDC** - The delegation protocols behind "Sign in with Google" and API
authorization. Use the authorization-code+PKCE flow via a maintained library.

**OWASP** - The Open Worldwide Application Security Project: Top 10, ASVS, Cheat
Sheets - this repository's most-cited source family.

**Parameterized query** - Sending SQL structure and values through separate channels so
values can't become grammar. *The* SQL injection fix.

**Passkey** - Phishing-resistant credential (WebAuthn): the browser signs the site's
real origin, so fake sites get useless answers.

**PII (Personally Identifiable Information)** - Data identifying a person (emails,
names, IPs). This repo's classes: critical/confidential/internal/public
([privacy](../standards/privacy-data-protection.md)).

**Prompt injection (direct / indirect)** - Adversarial instructions in an LLM's input -
typed by the user (direct) or hidden in content it processes (indirect). Unsolved at
the model level; neutralized architecturally. [Module 8](08-ai-security.md).

## R–Z

**RAG (Retrieval-Augmented Generation)** - Fetching relevant documents into an LLM's
context before answering. Security duties: retrieval-time authorization, poisoning
control.

**Rate limiting** - Capping request frequency per IP/account - the control that makes
guessing, stuffing, scraping, and denial-of-wallet uneconomical.

**RBAC (Role-Based Access Control)** - Permissions attached to roles (user/admin),
roles to users. The right-sized default authz model. [Module 3](03-authorization-basics.md).

**RLS (Row-Level Security)** - Database-enforced per-row access policies - the
defense-in-depth layer under app-level tenant scoping.

**Rotation** - Replacing a credential/key with a new one and revoking the old. The only
real remedy for exposure; drill it before you need it.

**Salt** - Random per-user value mixed into password hashes so identical passwords hash
differently and precomputed cracking tables fail.

**SAST (Static Application Security Testing)** - Scanning source code for vulnerability
patterns (Semgrep, CodeQL). Complements DAST.

**SBOM (Software Bill of Materials)** - A machine-readable inventory of everything in
your build - what lets you answer "am I affected?" in minutes.

**Secret scanning** - Automated detection of credentials in code/commits (gitleaks,
GitHub push protection). The machine that catches what discipline misses.

**Session / session fixation** - Server-side login state referenced by a random cookie
ID; fixation is tricking a victim into using an ID the attacker already knows - fixed
by regenerating the ID at login. [Module 2](02-authentication-basics.md).

**SSRF (Server-Side Request Forgery)** - Making *your server* fetch a URL the attacker
composed, reaching internal networks and the metadata endpoint.
[Module 5](05-web-vulnerabilities.md).

**STRIDE** - The threat-brainstorming mnemonic: Spoofing, Tampering, Repudiation,
Information disclosure, Denial of service, Elevation of privilege.
[Threat modeling](../methodology/threat-modeling.md).

**Supply chain (attack)** - Compromise delivered through something you build with:
dependencies, build pipelines, registries. [Module 6](06-secrets-and-supply-chain.md).

**Threat model** - The written answer to "what are we building, what can go wrong, what
are we doing about it?" - this repo's per-project foundation.

**TLS** - The protocol behind HTTPS: encryption + integrity + server authenticity for
connections. Never disable verification. [Module 4](04-cryptography-basics.md).

**TOCTOU (Time-Of-Check to Time-Of-Use)** - A race where reality changes between
checking a condition and acting on it - why ownership belongs *in the query*, not in a
separate earlier check.

**Trust boundary** - Any line where trust level changes (browser→server, content→LLM).
Attacks live at crossings. [Module 1](01-security-mindset.md).

**Typosquatting / slopsquatting** - Malicious packages named one typo away from real
ones - or pre-registered under names AI models hallucinate.

**XSS (Cross-Site Scripting)** - Attacker JavaScript executing in other users' browsers
on your origin, via unescaped user content. [Module 5](05-web-vulnerabilities.md).

**Zero-day** - A vulnerability exploited before any fix exists. Rarely your realistic
threat; unpatched *known* bugs are.

**Zip slip** - Archive entries named `../../…` escaping the extraction directory during
unpacking. Validate entry paths.
