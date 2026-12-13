# Business Associate Agreement

**HIPAA Business Associate Agreement ("BAA")**

This Business Associate Agreement ("Agreement") is entered into as of \_\_\_\_\_\_\_\_\_\_\_\_ ("Effective Date") by and between:

**[COVERED ENTITY]** ("Covered Entity"), and

**[BUSINESS ASSOCIATE]** ("Business Associate"),

collectively referred to as the "Parties."

---

## 1. Definitions

Terms used but not otherwise defined in this Agreement shall have the same meaning as those terms in the HIPAA Rules (45 CFR Parts 160 and 164).

**a.** "HIPAA Rules" means the Privacy, Security, Breach Notification, and Enforcement Rules at 45 CFR Parts 160 and 164.

**b.** "Protected Health Information" or "PHI" means any information, whether oral or recorded in any form or medium, that (i) relates to the past, present, or future physical or mental health or condition of an individual, the provision of health care to an individual, or the past, present, or future payment for the provision of health care to an individual; and (ii) identifies the individual or with respect to which there is a reasonable basis to believe the information can be used to identify the individual, and shall have the same meaning as the term "protected health information" in 45 CFR 160.103.

**c.** "Electronic Protected Health Information" or "ePHI" means PHI that is transmitted or maintained in electronic media, as defined in 45 CFR 160.103.

**d.** "Breach" means the acquisition, access, use, or disclosure of PHI in a manner not permitted under the HIPAA Rules which compromises the security or privacy of the PHI, as defined in 45 CFR 164.402.

**e.** "Security Incident" means the attempted or successful unauthorized access, use, disclosure, modification, or destruction of information or interference with system operations in an information system, as defined in 45 CFR 164.304.

**f.** "PHI Shield Service" means the reverse-filter proxy service operated by Business Associate that pseudonymizes PHI before transmitting data to third-party Large Language Model (LLM) providers and restores the original PHI upon return.

---

## 2. Obligations of Business Associate

Business Associate agrees to:

**a.** Not use or disclose PHI other than as permitted or required by this Agreement or as required by law.

**b.** Use appropriate safeguards and comply with the HIPAA Security Rule with respect to ePHI, to prevent use or disclosure of PHI other than as provided for by this Agreement.

**c.** Report to Covered Entity any use or disclosure of PHI not provided for by this Agreement of which it becomes aware, including any Breach of Unsecured PHI as required by 45 CFR 164.410, and any Security Incident of which it becomes aware.

**d.** In accordance with 45 CFR 164.502(e)(1)(ii) and 164.308(b)(2), ensure that any subcontractors that create, receive, maintain, or transmit PHI on behalf of Business Associate agree to the same restrictions, conditions, and requirements that apply to Business Associate with respect to such information.

**e.** Make available PHI in a Designated Record Set to Covered Entity as necessary to satisfy Covered Entity's obligations under 45 CFR 164.524.

**f.** Make available PHI for amendment and incorporate any amendments to PHI in a Designated Record Set as directed or agreed to by Covered Entity pursuant to 45 CFR 164.526.

**g.** Maintain and make available the information required to provide an accounting of disclosures to Covered Entity as necessary to satisfy Covered Entity's obligations under 45 CFR 164.528.

**h.** To the extent Business Associate is to carry out one or more of Covered Entity's obligations under Subpart E of 45 CFR Part 164, comply with the requirements of Subpart E that apply to Covered Entity in the performance of such obligations.

**i.** Make its internal practices, books, and records available to the Secretary of the U.S. Department of Health and Human Services for purposes of determining compliance with the HIPAA Rules.

---

## 3. Permitted Uses and Disclosures

**a.** Business Associate may use or disclose PHI only as necessary to perform the PHI Shield Service for Covered Entity, specifically:

   - Receiving PHI from Covered Entity for pseudonymization
   - Applying allowlist-based filtering and identifier detection to replace PHI with non-reversible pseudonymized tokens
   - Transmitting only pseudonymized (de-identified) data to LLM providers
   - Maintaining encrypted token-to-PHI mappings in the secure vault for the duration of the session
   - Restoring original PHI from pseudonymized tokens upon return from LLM providers
   - Returning restored text to Covered Entity

**b.** Business Associate may use or disclose PHI as required by law.

**c.** Business Associate may use PHI for the proper management and administration of Business Associate or to carry out the legal responsibilities of Business Associate, provided that:

   - The disclosures are required by law; or
   - Business Associate obtains reasonable assurances from the person to whom the information is disclosed that the information will remain confidential and used or further disclosed only as required by law or for the purposes for which it was disclosed, and the person notifies Business Associate of any instances of which it is aware in which the confidentiality of the information has been breached.

**d.** Business Associate shall not use or disclose PHI in a manner that would violate Subpart E of 45 CFR Part 164 if done by Covered Entity.

---

## 4. Safeguards

Business Associate shall implement and maintain the following safeguards to protect ePHI:

**a. Encryption.** All PHI stored in the token vault is encrypted using AES-256-GCM with authenticated encryption. Encryption keys are 256-bit, with 96-bit nonces and GCM authentication tags to ensure data integrity.

**b. Customer Managed Encryption Keys (CMEK).** Covered Entity may supply its own encryption key material. Business Associate supports local AES-256-GCM key wrapping, AWS KMS, and GCP Cloud KMS for customer-managed key operations.

**c. Transport Security.** All data in transit between Covered Entity and the PHI Shield Service, and between the PHI Shield Service and LLM providers, is encrypted using TLS 1.2 or higher.

**d. PHI Isolation.** The core architectural guarantee of the PHI Shield Service is that no original PHI is transmitted to any LLM provider. Only pseudonymized tokens leave the proxy boundary. Original PHI remains within the encrypted vault under the sole control of Business Associate (or Covered Entity, when CMEK is used).

**e. Session Isolation.** Token mappings are scoped to individual sessions. One session's tokens cannot be used to restore PHI from another session.

**f. Time-to-Live (TTL).** Token-to-PHI mappings expire automatically after a configurable TTL period (default 24 hours), after which the original PHI is permanently deleted from the vault.

**g. Audit Logging.** All vault operations (store, lookup, expiry, deletion) are logged with timestamps. The audit chain uses tamper-evident SHA-256 hash linking, where each entry's hash includes the hash of the previous entry, making unauthorized modification detectable.

**h. Access Controls.** API access is controlled via authentication keys. Rate limiting prevents abuse. Failed authentication attempts trigger automatic lockout after a configurable threshold.

**i. Multi-Tenant Isolation.** When serving multiple Covered Entities, Business Associate maintains separate encrypted vault instances per tenant with independent encryption keys and configurable geographic data residency.

---

## 5. Reporting

**a. Breach Notification.** Business Associate shall report to Covered Entity any Breach of Unsecured PHI without unreasonable delay and in no case later than 60 calendar days after discovery of such Breach. Such report shall include, to the extent possible:

   - The nature of the PHI involved, including the types of identifiers and the number of individuals affected
   - The identity of the unauthorized person who used the PHI or to whom the disclosure was made (if known)
   - Whether the PHI was actually acquired or viewed (if known)
   - The extent to which the risk of damage has been mitigated

**b. Security Incidents.** Business Associate shall report to Covered Entity any Security Incident of which it becomes aware within 30 calendar days of discovery. The Parties acknowledge that unsuccessful attempts at unauthorized access (such as pings, port scans, failed authentication attempts logged by the rate-limiting and lockout system) occur routinely and do not constitute reportable Security Incidents. Business Associate shall provide a summary of such unsuccessful attempts upon request.

**c. Compliance Reporting.** Business Associate shall make available SOC 2 Type II and/or HITRUST CSF compliance reports upon Covered Entity's written request, subject to confidentiality obligations.

---

## 6. Term and Termination

**a. Term.** This Agreement shall be effective as of the Effective Date and shall terminate when all PHI provided by Covered Entity to Business Associate, or created or received by Business Associate on behalf of Covered Entity, is destroyed or returned to Covered Entity. If it is infeasible to return or destroy PHI, protections are extended to such information in accordance with Section 6(c).

**b. Termination for Cause.** Either Party may terminate this Agreement if it determines that the other Party has violated a material term of this Agreement, provided that the breaching Party is given 30 days written notice and an opportunity to cure. If the breach is not cured within 30 days, the non-breaching Party may terminate this Agreement.

**c. Obligations of Business Associate Upon Termination.** Upon termination of this Agreement, Business Associate shall:

   - Return or destroy all PHI received from Covered Entity, or created or received by Business Associate on behalf of Covered Entity. This includes purging all token vault entries, encryption keys (unless CMEK is used, in which case keys are under Covered Entity's control), and audit logs containing PHI references.
   - Retain no copies of PHI except as necessary for Business Associate's legal obligations.
   - If return or destruction is infeasible, extend the protections of this Agreement to the PHI and limit further uses and disclosures of the PHI to those purposes that make the return or destruction infeasible, for so long as Business Associate maintains the PHI.

---

## 7. Return of PHI

**a.** At Covered Entity's request, Business Associate shall provide Covered Entity with access to any PHI maintained in the token vault for active sessions, in a readable and usable electronic format.

**b.** Business Associate shall certify in writing the destruction of PHI when requested by Covered Entity, specifying the method of destruction and the date of completion.

**c.** The automatic TTL expiration mechanism ensures that PHI is not retained beyond the configured retention period absent affirmative action to extend it.

---

## 8. Miscellaneous

**a. Regulatory References.** A reference in this Agreement to a section in the HIPAA Rules means the section as in effect or as amended.

**b. Amendment.** The Parties agree to take such action as is necessary to amend this Agreement from time to time as is necessary for compliance with the requirements of the HIPAA Rules and any other applicable law.

**c. Survival.** The respective rights and obligations of Business Associate under Sections 4 and 6(c) shall survive the termination of this Agreement.

**d. Interpretation.** Any ambiguity in this Agreement shall be interpreted to permit compliance with the HIPAA Rules.

**e. No Third-Party Beneficiaries.** Nothing express or implied in this Agreement is intended to confer, nor shall anything herein confer, upon any person other than the Parties and the respective successors or assigns of the Parties, any rights, remedies, obligations, or liabilities.

---

## Signatures

**COVERED ENTITY:**

Name: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Title: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Signature: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**BUSINESS ASSOCIATE:**

Name: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Title: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Signature: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
