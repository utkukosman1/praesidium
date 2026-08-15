# Standard: File Uploads & Downloads

> **Purpose:** accepting files from users and serving files back without turning storage
> into an attack vector.
> **Consult when:** building any upload (avatars, attachments, imports, AI document
> ingestion) or any download/serving of user-provided files.
> **Last reviewed:** 2026-08-15

## Threat addressed

Uploaded files as attack payloads: executable code that gets run by the server (webshells),
HTML/SVG that executes script in your origin (stored XSS), path traversal writing files
outside the upload area (`../../etc/cron.d/x`), decompression bombs and oversized files
(resource exhaustion), malware distributed to other users through you, and content-type
confusion (a "PNG" that browsers sniff as HTML). Downloads add: serving files the
requester isn't authorized for (see [authorization](authorization.md)) and path traversal
on read (`GET /files?name=../../.env`).

## Why it matters

Upload handlers are a classic remote-code-execution path - historically the #1 way PHP
apps were compromised, and still routine in CTFs and real breaches because every mistake
(trusting the filename, trusting the Content-Type header, storing under the web root) is
individually easy to make. AI apps have quietly reintroduced the risk: "upload a document
for the assistant" is a file upload *plus* a prompt-injection channel
([ai-llm-security](ai-llm-security.md)).

## Requirements

### Accepting uploads

- **MUST** allowlist accepted types per feature (e.g. avatars: png/jpeg/webp only) and
  verify by **content inspection** (magic bytes / image decode), not by filename
  extension or the client-sent `Content-Type` header - both are attacker-controlled.
- **MUST** enforce size limits at the web-server/platform layer *and* in the app (per
  file, per request, and per user/tenant quota).
- **MUST** discard the client filename for storage: generate a random name
  (UUID + your own extension from the *verified* type); store the original name as
  display metadata only, treated as untrusted text (encode on output).
- **MUST** never build filesystem paths from client input. If unavoidable, resolve
  the canonical path and assert it's inside the intended directory.
- **MUST** limit archive handling: if you unpack zips/tars, cap entry count, per-entry
  and total decompressed size, and reject entries with absolute paths or `..`
  ("zip-slip").
- **SHOULD** re-encode images (decode → re-render via sharp/Pillow) - kills polyglot
  files and embedded payloads, and strips EXIF (location data - see
  [privacy-data-protection](privacy-data-protection.md)).
- **SHOULD** malware-scan when files are shared *between* users (ClamAV or a scanning
  API); unnecessary when files are only ever shown back to their uploader.

### Storing

- **MUST** store user files outside the web root / app directory - object storage
  (S3/R2/GCS) is the default answer; it structurally eliminates "server executes an
  uploaded file".
- **MUST** keep buckets private; no public listing; public access only as a deliberate,
  recorded choice for genuinely public assets.
- **MUST** apply the same protection to files as to the data they contain - an uploaded
  CSV of customer data is *confidential*-class data
  ([privacy-data-protection](privacy-data-protection.md)).

### Serving / downloads

- **MUST** authorize every file access object-level, exactly like an API resource
  ([authorization](authorization.md)) - the standard pattern is short-lived signed URLs
  (S3 presigned, ≤15 min) issued *after* an authz check, or streaming through an
  authz-checked endpoint.
- **MUST** serve user content with the correct verified `Content-Type`,
  `X-Content-Type-Options: nosniff`, and `Content-Disposition: attachment` for anything
  not explicitly safe to render inline.
- **MUST** treat SVG as active content: serve as attachment, or sanitize, or render only
  from a sandboxed/separate origin - an inline SVG on your origin is XSS.
- **SHOULD** serve user content from a **separate origin/domain** (e.g.
  `usercontent.yourapp-files.com` or the bucket's domain) so that even a
  rendered-as-HTML file can't touch your app's cookies or DOM. This is the structural
  defense; adopt it early, it's nearly free with object storage + CDN.

## Implementation guidance

- **TypeScript/Node:** `file-type` (magic bytes) + `sharp` (image re-encode); platform
  body-size limits plus `multer`/framework limits; S3 presigned URLs via
  `@aws-sdk/s3-request-presigner`. Prefer presigned *upload* URLs too - the file then
  never transits your server.
- **Python:** `python-magic` / Pillow `Image.open()+verify()` then re-save; Django
  `FileField` with `upload_to` callables generating random names; `boto3`
  `generate_presigned_url`.
- Direct-to-bucket uploads: constrain the presigned POST/PUT (content-type, max size,
  key prefix per tenant) and validate/scan asynchronously after upload before marking the
  file "ready".
- AI ingestion pipelines: same rules apply *before* the file reaches a parser or model;
  parsers themselves (PDF, office formats) are attack surface - keep them updated, run
  them with least privilege, and treat extracted text as untrusted content per
  [ai-llm-security](ai-llm-security.md).

## Common mistakes

- Trusting `req.file.mimetype` (client-controlled) as "validation".
- Storing under `./public/uploads` - one nginx/framework misconfig from serving it as
  code, and instant stored-XSS for HTML/SVG.
- Sanitizing the filename but still using it ("we strip `../`") instead of replacing it.
- Allowing "any image" and forgetting SVG is scriptable.
- Public bucket + guessable keys (`/uploads/1.pdf`, `/uploads/2.pdf`) as the only "authz".
- Signed URLs with 7-day expiry pasted into emails - that's a capability token in
  cleartext; keep expiry short and re-issue on click.
- Per-request size limit but no per-user quota (one user fills your storage bill).
- Unpacking user zips with library defaults (zip-slip, bombs).

## Testing & verification

- Upload a text file renamed `.png`, a PHP/HTML file renamed `.jpg`, an SVG with
  `<script>`, a 1-byte-under and 1-byte-over-limit file, and a filename of
  `../../evil.sh` - assert each is rejected or neutralized (random name, attachment
  disposition).
- Fetch another user's file by ID/URL-guessing - assert 404/403
  (cross-user negative test per [authorization](authorization.md)).
- Confirm an expired signed URL fails.
- Check response headers on a served upload: correct type, `nosniff`, disposition.
- If unpacking archives: test a zip-slip sample and a small zip bomb.

## Trade-offs

- **Through-server vs direct-to-bucket uploads:** through-server is simpler to validate
  synchronously but costs bandwidth and adds your server to the attack path;
  direct-to-bucket scales and isolates but pushes validation async. Either is fine -
  don't skip the validation step in the async case.
- **Separate origin for user content:** minor DNS/config work, structural XSS
  containment. Skippable only when users can upload nothing renderable (e.g. CSV import
  that is parsed, never served back).
- **Malware scanning:** adds a dependency and latency; required only when users receive
  other users' files.

## When this is / isn't necessary

- No upload/download features: not applicable - but check for hidden ones (profile
  images via URL fetch is [SSRF](api-web-security.md) surface; AI document ingestion
  counts fully).
- Uploader-only-sees-own-files (e.g. private notes): skip malware scanning; everything
  else stands.
- Import-and-discard pipelines (CSV parsed then deleted): storage/serving rules collapse;
  parsing limits and type verification remain.

## Sources

- OWASP File Upload Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- OWASP ASVS V12 (Files and Resources) - https://owasp.org/www-project-application-security-verification-standard/
- Snyk: Zip Slip vulnerability write-up - https://security.snyk.io/research/zip-slip-vulnerability
- AWS S3 presigned URLs & security best practices - https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html
