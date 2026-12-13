# PHI Shield Security Whitepaper

## Executive Summary

PHI Shield is a reverse-filter proxy that ensures no Protected Health Information (PHI) reaches third-party Large Language Model (LLM) providers. It uses an allowlist-first architecture: only known-safe medical vocabulary passes through to the LLM. Everything else is pseudonymized with cryptographically generated tokens, stored in an encrypted vault, and restored after the LLM responds.

This document describes the security architecture, encryption controls, access management, and compliance posture of the PHI Shield system.

---

## 1. Architecture Overview

### 1.1 Allowlist-First Design

PHI Shield inverts the traditional approach to PHI detection. Rather than attempting to find and redact PHI (a process prone to false negatives), PHI Shield maintains a curated allowlist of 143,000+ known-safe medical and clinical terms sourced from:

- ICD-10-CM diagnosis codes
- SNOMED CT clinical terminology
- LOINC laboratory and observation codes
- CPT procedure codes
- RxNorm drug vocabulary
- Anatomical terms
- Medical devices and equipment

Any word or phrase not on the allowlist is treated as potentially identifying and is pseudonymized. This eliminates the risk class of unrecognized PHI formats passing through to external services.

### 1.2 Identifier Detection

In addition to the allowlist filter, PHI Shield applies dedicated regex-based detection for all 18 HIPAA Safe Harbor identifiers:

1. Names (first and last, with context-aware disambiguation)
2. Geographic data (addresses, cities, states, ZIP codes)
3. Dates (birth, admission, discharge, death)
4. Phone numbers
5. Fax numbers
6. Email addresses
7. Social Security Numbers
8. Medical Record Numbers
9. Health plan beneficiary numbers
10. Account numbers
11. Certificate/license numbers
12. Vehicle identifiers and serial numbers
13. Device identifiers and serial numbers
14. Web URLs
15. IP addresses (IPv4 and IPv6)
16. Biometric identifiers
17. Full-face photographs and comparable images
18. Any other unique identifying number or code

### 1.3 Proxy Architecture

PHI Shield operates as a transparent proxy between the healthcare application and LLM providers. The data flow is:

1. Application sends text containing PHI to PHI Shield
2. PHI Shield tokenizes the text: PHI is replaced with deterministic pseudonymized tokens
3. Only the pseudonymized text is forwarded to the LLM provider
4. The LLM response (containing tokens, not PHI) returns through PHI Shield
5. PHI Shield restores the original PHI from the encrypted vault
6. The restored response is returned to the application

At no point does original PHI cross the network boundary to any LLM provider.

---

## 2. Encryption

### 2.1 Encryption at Rest

All PHI stored in the token vault is encrypted using **AES-256-GCM** (Galois/Counter Mode), which provides both confidentiality and authenticity:

- **Key size:** 256 bits (32 bytes)
- **Nonce:** 96 bits (12 bytes), randomly generated per encryption operation
- **Authentication tag:** 128 bits, included with ciphertext
- **Storage format:** `nonce (12 bytes) || ciphertext + GCM tag`

AES-256-GCM is an AEAD (Authenticated Encryption with Associated Data) cipher that detects any tampering with the ciphertext, providing integrity guarantees beyond confidentiality alone.

### 2.2 Encryption in Transit

All network communications are encrypted using TLS 1.2 or higher:

- Client-to-proxy communication uses HTTPS
- Proxy-to-LLM-provider communication uses HTTPS
- Certificate validation is enforced on all outbound connections

### 2.3 Customer Managed Encryption Keys (CMEK)

PHI Shield supports customer-managed encryption keys, giving organizations full control over their encryption key material:

- **Local CMEK:** The customer provides an AES-256-GCM key encryption key (KEK) that wraps the vault's data encryption key (DEK). Suitable for self-hosted and development deployments.
- **AWS KMS:** The vault DEK is wrapped using an AWS KMS customer master key (CMK). Key operations are performed server-side by AWS KMS; the plaintext DEK never leaves the PHI Shield process boundary.
- **GCP Cloud KMS:** The vault DEK is wrapped using a Google Cloud KMS key. Same isolation guarantees as AWS KMS.

When CMEK is enabled, the customer can revoke access to their PHI at any time by disabling or deleting their KEK, rendering all vault data permanently unrecoverable.

---

## 3. Token Vault

### 3.1 Storage

The token vault uses SQLite with the following properties:

- Each token mapping is stored as an encrypted blob (AES-256-GCM)
- The vault database file resides on local disk or persistent volume
- No plaintext PHI is stored at rest

### 3.2 Token Format

Pseudonymized tokens follow the format `[TYPE-xxxx]` where:
- `TYPE` indicates the identifier category (NAME, SSN, PHONE, EMAIL, etc.)
- `xxxx` is the first 8 characters of a SHA-256 hash
- Tokens are deterministic within a session: the same PHI produces the same token

Photographs and comparable images are replaced with the fixed token `[IMAGE-BLOCKED]`.

### 3.3 Session Isolation

Token mappings are scoped to individual sessions. A token generated in one session cannot be used to look up PHI from another session, even if the original PHI values are identical.

### 3.4 Time-to-Live (TTL)

Token mappings expire automatically after a configurable TTL period (default: 24 hours). Expired entries are deleted from the vault on the next lookup attempt. This ensures PHI is not retained beyond the operationally necessary window.

---

## 4. Audit Chain

### 4.1 Tamper-Evident Logging

PHI Shield maintains a tamper-evident audit chain using SHA-256 hash linking. Each audit entry contains:

- Timestamp
- Event type (store, lookup, lookup_miss, lookup_expired, deletion)
- Actor identifier
- Resource identifier
- Action performed
- Outcome
- SHA-256 hash of the previous entry

The hash of each entry is computed as: `SHA-256(timestamp | event | actor | resource | action | outcome | previous_hash)`.

Any modification to a historical audit entry breaks the hash chain, making tampering detectable by the `verify_audit_chain()` function.

### 4.2 Audit Retention

Audit records are retained for a configurable period (default: 7 years) to meet HIPAA retention requirements. Audit data does not contain plaintext PHI; it references token IDs and session IDs only.

---

## 5. Access Controls

### 5.1 Authentication

API access to PHI Shield requires an authentication key passed via the `Authorization` header. All `/v1/*` endpoints enforce authentication.

### 5.2 Rate Limiting

A token bucket rate limiter protects against abuse and denial-of-service:

- Configurable requests-per-minute (default: 60 RPM)
- Configurable burst allowance (default: 10)
- Per-API-key rate tracking
- HTTP 429 response when limits are exceeded

### 5.3 Authentication Lockout

The compliance engine tracks failed authentication attempts per actor. After a configurable number of consecutive failures (default: 5), the actor is locked out for a configurable duration. This mitigates brute-force and credential-stuffing attacks.

### 5.4 Session Timeout

Active sessions are subject to configurable inactivity timeouts. Expired sessions can no longer be used for token restoration, limiting the window of exposure.

---

## 6. Multi-Tenancy

### 6.1 Tenant Isolation

PHI Shield supports multi-tenant deployments with the following isolation guarantees:

- **Separate vault databases:** Each tenant's token mappings are stored in a physically separate SQLite database file
- **Independent encryption keys:** Each tenant has its own vault encryption key; compromise of one tenant's key does not expose another tenant's data
- **Per-tenant rate limits:** Rate limiting is applied independently per tenant
- **Tenant identification:** Tenants are identified via the `X-PHI-Shield-Tenant` header

### 6.2 Data Residency

Per-tenant geographic vault residency allows organizations to specify where their encrypted PHI is stored. The vault database path incorporates the tenant's configured region, enabling compliance with data residency requirements.

---

## 7. LLM Provider Isolation

### 7.1 Supported Providers

PHI Shield supports four LLM providers:
- OpenAI
- Anthropic
- Azure OpenAI
- Google Vertex AI (Gemini)

### 7.2 Zero-PHI Guarantee

The core security property of PHI Shield is that **no original PHI is transmitted to any LLM provider**. This is enforced architecturally:

1. The tokenizer processes all text before it reaches the proxy's forwarding logic
2. The forwarding logic only has access to the pseudonymized text
3. There is no code path that bypasses tokenization for `/v1/chat/completions` requests

The only data sent to LLM providers contains pseudonymized tokens (e.g., `[NAME-a1b2c3d4]`) and allowlisted medical vocabulary. Neither constitutes PHI.

### 7.3 Streaming

For Server-Sent Events (SSE) streaming responses, PHI Shield buffers token fragments to ensure complete tokens are restored before forwarding to the client. This prevents partial token leakage during streaming.

---

## 8. Infrastructure Security

### 8.1 Container Security

The Docker image follows security best practices:
- Based on `python:3.12-slim` (minimal attack surface)
- Runs as non-root user (`appuser`)
- Read-only root filesystem capability
- Health check endpoint for orchestrator monitoring

### 8.2 Kubernetes Deployment

The Helm chart enforces:
- `runAsNonRoot: true`
- `readOnlyRootFilesystem: true`
- Resource limits (CPU and memory)
- Liveness and readiness probes
- Secrets managed via Kubernetes Secrets (not environment variables in deployment spec)

### 8.3 Cloud Infrastructure

Terraform modules for AWS and GCP implement:
- Private networking (no public IP on compute)
- Internal load balancers
- KMS-managed encryption keys with automatic rotation
- VPC with NAT gateways for outbound-only internet access
- Optional encrypted database (RDS/Cloud SQL) with managed credentials

---

## 9. Compliance Posture

### 9.1 SOC 2 Type II Controls

PHI Shield implements controls mapped to the following SOC 2 Trust Services Criteria:

| Control | Description |
|---------|-------------|
| CC6.1 | Logical and physical access controls (API auth, rate limiting, lockout) |
| CC6.2 | Authentication and authorization (per-key access, tenant isolation) |
| CC6.3 | Access control for system components (non-root containers, RBAC) |
| CC7.2 | System monitoring (audit chain, usage metering, admin dashboard) |
| CC8.1 | Change management (CI/CD pipeline, automated testing) |

### 9.2 HITRUST CSF Controls

| Control | Description |
|---------|-------------|
| 09.06 | Network security management (TLS, private networking, VPC) |
| 09.10 | Monitoring (tamper-evident audit chain, compliance reporting) |

### 9.3 HIPAA Alignment

PHI Shield's architecture directly supports HIPAA compliance by ensuring PHI never reaches third-party processors (LLM providers). The system provides the technical safeguards required by the HIPAA Security Rule, including encryption, access controls, audit logging, and automatic data expiration.

---

## 10. Security Testing

### 10.1 Automated Security Tests

The test suite includes 44 dedicated security tests covering:

- **Injection attacks:** SQL injection, XSS, command injection, path traversal
- **PHI leakage:** Parametrized tests for all 8 PHI categories, multi-PHI texts, roundtrip integrity
- **Authentication bypass:** Malformed JSON, missing fields, oversized payloads
- **Fuzzing:** 15 edge cases including Unicode normalization, null bytes, nested token injection
- **Rate limiting:** 429 response verification
- **Compliance controls:** Audit chain integrity, tamper detection, lockout, encryption checks

### 10.2 Continuous Integration

GitHub Actions CI runs on every push and pull request:
- All Python tests (326+)
- TypeScript SDK tests
- Desktop dependency tests
- Terraform validation
- Docker image build and health check

---

## Contact

For security inquiries or to report a vulnerability, contact the PHI Shield security team at the address provided in your service agreement.
