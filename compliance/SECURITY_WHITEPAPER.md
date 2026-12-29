# PHI Shield Security Overview

Describes version 0.2.5. Updated December 29, 2026.

## Summary

PHI Shield is software you run yourself. It replaces patient identifiers it detects with tokens before text goes to an AI provider, stores the original values in an encrypted vault, and can restore them in the reply.

It lowers the chance that identifiers reach an AI provider. **It does not guarantee it.** Detection can miss identifiers, and anything missed is sent. Review text before sending it, and test with fictional notes that resemble your own.

Using PHI Shield does not by itself make a workflow HIPAA compliant, and its output should not be treated as de-identified under 45 CFR 164.514 without your own review.

## How detection works

PHI Shield combines three methods:

1. Patterns for identifiers such as phone numbers, email addresses, Social Security numbers and record numbers.
2. Name detection.
3. A vocabulary of about 174,000 allowed terms. Words outside it are usually replaced, even when no pattern matches.

Known limits:

- An identifier can be made of ordinary words. "Lives near the old mill" may pass through unchanged.
- Some formats are missed. Short dates such as "3/14" are usually replaced, but one that looks like a score, such as "patient called 3/5", can pass through.
- Words that are not identifiers may be replaced, which can change meaning.
- Image handling covers image data and patient photo file names found in text. PHI Shield does not examine pictures.

## Data flow

1. Your application sends text to the PHI Shield proxy.
2. Detected identifiers are encrypted and stored in the vault, and tokens take their place.
3. The resulting text goes to the AI provider you chose, including anything detection missed.
4. Tokens in the reply are replaced with the original values and the reply returns to your application.

You need your own agreement with the AI provider. Decide whether that agreement must cover PHI, given that detection can miss identifiers.

## Storage

- Original values are encrypted with AES-256-GCM using a 256-bit key and a random 96-bit nonce.
- Token mappings belong to one session and expire after 24 hours by default. The period is configurable.
- Anyone who has both the vault file and its key can read the stored values. Protect both, including in backups.
- Customer-managed keys can wrap the vault key. Test the AWS KMS or Google Cloud KMS integration in your own account before relying on it.

## Network

- The proxy listens on this computer only (127.0.0.1) by default and uses plain HTTP there.
- If other computers will connect to it, put it behind a gateway that provides TLS. PHI Shield does not do this for you.
- Requests to the supported AI providers use HTTPS with certificate checks.

## Access

- The `/v1` text processing endpoints require an API key.
- Requests are rate limited, and repeated failed sign-ins lead to a temporary lockout.
- Tenants can have separate vault files and keys. The tenant is chosen by a request header, so your gateway must control who can set it.

## Audit records

Vault events are logged by session and token, without the original value. A separate hash-chained log, which holds a hash of each original value, makes edits to earlier entries detectable. It does not stop someone with file access from replacing the whole log. Keep your own copies for as long as your policy requires.

## Certifications

PHI Shield has no SOC 2 report, HITRUST certification or third-party security assessment. Product screens and documents that refer to those frameworks describe a mapping, not an audit result.

## Contact

Report a security problem to support@phishield.dev. Do not include patient data.
