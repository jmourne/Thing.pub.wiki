# Thing.pub System Security Plan (SSP)
## Framework Alignment: FedRAMP Moderate (NIST 800-53 Rev. 5)

This document outlines the technical architecture and procedural controls for Thing.pub. By mapping project workflows to the **NIST 800-53 Rev. 5** control families, the platform ensures the integrity, confidentiality, and availability of high-value intellectual property.

---

## 1. Access Control (AC)

### AC-2: Account Management
Thing.pub implements automated account lifecycle management. Author accounts require identity verification, while reader accounts are scoped to specific Distribution Events.
* **Technical Implementation:** Access is granted via Just-In-Time (JIT) provisioning. Reader access tokens are time-bound and automatically deactivated upon manuscript completion or expiration of the review window.

### AC-3: Access Enforcement
The system employs Attribute-Based Access Control (ABAC) rather than simple role-based access.
* **Technical Implementation:** The Rust backend evaluates a multi-variable policy before rendering content. This includes validating the User ID, Hardware Fingerprint (Device Lock), and the document’s global "kill-switch" status.

### AC-12: Session Termination
* **Technical Implementation:** The system enforces automatic session invalidation after 15 minutes of inactivity. Furthermore, if browser "Developer Tools" are detected during a session, the connection is immediately severed to prevent DOM inspection.

---

## 2. Audit and Accountability (AU)

### AU-2: Event Logging
The platform logs all significant security events to ensure a forensic trail is available for every manuscript.
* **Logged Events:**
    * Successful and failed authentication attempts.
    * Metadata modifications.
    * Content access (specific chapter/page views).
    * Detection of unauthorized actions (attempted right-clicks or copy commands).

### AU-9: Protection of Audit Information
* **Technical Implementation:** Logs are written to an append-only PostgreSQL instance. The architecture utilizes a cryptographic hashing process where each log entry contains an HMAC linked to the previous entry, creating an immutable chain of custody.

---

## 3. Identification and Authentication (IA)

### IA-2 (1): Multi-Factor Authentication (MFA)
* **Technical Implementation:** Authors are required to use TOTP or FIDO2 hardware keys. Readers are authenticated via Secure Magic Links combined with hardware fingerprinting, satisfying the requirement for multi-factor verification (Email access + Unique hardware profile).

---

## 4. System and Communications Protection (SC)

### SC-7: Boundary Protection
* **Technical Implementation:** Thing.pub utilizes a Micro-Enclave architecture. The TypeScript-based viewer communicates with the Rust security kernel through a strictly defined API Gateway. All non-essential ports are closed by default (Deny-All traffic policy).

### SC-28: Protection of Information at Rest
* **Technical Implementation:** Each manuscript is encrypted using AES-256-GCM. Keys are managed via a dedicated Key Management Service (KMS) and are logically separated from the encrypted data volumes to maintain Separation of Duties.

---

## 5. System and Information Integrity (SI)

### SI-4: System Monitoring
* **Technical Implementation:** * **Heuristic Analysis:** The system monitors for rapid-fire page requests or automated scraping behavior.
    * **Integrity Checks:** The TypeScript frontend performs periodic self-checks to ensure the DOM has not been tampered with by browser extensions or print-to-PDF injectors.

### SI-7: Software, Firmware, and Information Integrity
* **Technical Implementation:** All frontend assets utilize Subresource Integrity (SRI) hashes. Backend deployment uses signed container images to ensure that only authorized code is executed in the production environment.

---

## Summary of Compliance Mapping

| NIST Control | Requirement Name | Thing.pub Application |
| :--- | :--- | :--- |
| **AC-3** | Access Enforcement | ABAC via Rust security kernel and device fingerprinting. |
| **AU-12** | Audit Generation | Real-time telemetry capturing dwell-time and reader behavior. |
| **IA-5** | Authenticator Management | Cryptographically secure, time-bound access tokens. |
| **SC-8** | Transmission Confidentiality | Forced TLS 1.3 with HSTS (HTTP Strict Transport Security). |
| **SI-2** | Flaw Remediation | Automated vulnerability scanning (cargo audit / npm audit). |
