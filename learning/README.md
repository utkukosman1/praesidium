# Learning - Your Security Curriculum

This directory teaches the concepts behind the [standards](../standards/). The standards
tell you (and AI agents) *what to do*; these documents explain *why that works*, from
first principles, assuming you're a competent programmer with no security background.

**Division of labor:** if you need the rule, read the standard. If a standard's rule
feels arbitrary, its linked learning doc is where the reasoning lives. Standards change
when best practice changes; these fundamentals mostly don't.

Each important concept is examined through six questions:

1. **What is it?**
2. **Why does it matter?**
3. **What can go wrong?**
4. **How do we protect against it?**
5. **How do we verify the protection?**
6. **What happens if protection fails?**

## Reading order

Designed to be read front-to-back once (each builds on the previous), then used as
reference. One module per sitting is the right pace.

| # | Module | You'll understand |
|---|---|---|
| 1 | [Security mindset](01-security-mindset.md) | Assets, threats, risk, trust boundaries - the thinking everything else hangs on |
| 2 | [Authentication](02-authentication-basics.md) | Why password storage is hashing, how sessions/tokens actually work, what MFA really defends against |
| 3 | [Authorization](03-authorization-basics.md) | Why "who can do what" is the #1 bug class, and the IDOR walkthrough |
| 4 | [Cryptography](04-cryptography-basics.md) | Symmetric/asymmetric, hashing, signatures, TLS - enough to use crypto correctly and know why you never build it |
| 5 | [Web vulnerabilities](05-web-vulnerabilities.md) | XSS, SQL injection, CSRF, SSRF - the injection family, with tiny code examples |
| 6 | [Secrets & supply chain](06-secrets-and-supply-chain.md) | How keys leak and get found in minutes; why dependencies are trust decisions |
| 7 | [Cloud & infrastructure](07-cloud-and-infrastructure.md) | The IAM mental model, shared responsibility, why misconfiguration beats hacking |
| 8 | [AI security](08-ai-security.md) | Why prompt injection is unsolved, and how to build safely anyway |
| 9 | [Incident response](09-incident-response-basics.md) | Why preparation beats reaction, evidence, and communicating a breach |
| - | [Glossary](glossary.md) | Every term used across this repository, in plain language |

## How to actually learn this

- **Pair modules with practice:** after module 3, do the two-browser IDOR exercise from
  the [security-review checklist](../checklists/security-review.md) on any app you have.
  After module 5, try the free [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
  or [PortSwigger Web Security Academy](https://portswigger.net/web-security) labs -
  exploiting a vulnerability once teaches more than reading about it five times.
- **Revisit after incidents:** the [production checklist](../checklists/production.md)
  suggests re-reading whatever felt shaky during the year - that's this directory.
- **Go deeper when a module hooks you:** each module ends with further-reading pointers
  to the authoritative sources the standards cite.
