# Thing.pub System Security Plan (SSP)
## Framework Alignment: FedRAMP Moderate (NIST 800-53 Rev. 5)

This document outlines the technical architecture and procedural controls for Thing.pub. By mapping project workflows to the **NIST 800-53 Rev. 5** control families, the platform ensures the integrity, confidentiality, and availability of high-value intellectual property.

## 1. Access Control (AC)

### AC-2: Account Management
Thing.pub implements automated account lifecycle management for both authors and readers. 
* **Technical Implementation:** All users maintain persistent profiles and private dashboards. Access to manuscripts is granted via specific distribution logic, but dashboard access remains active regardless of current assignments. Account provisioning is managed via Supabase Auth with strict identity verification.

### AC-3: Access Enforcement
The system employs Attribute-Based Access Control (ABAC) rather than simple role-based access.
* **Technical Implementation:** The Rust backend evaluates a multi-variable policy before rendering content. This includes validating the User ID, Hardware Fingerprint (Device Lock), and the document’s global "kill-switch" status.

### AC-12: Session Termination
* **Technical Implementation:** The system enforces inactivity timeouts to protect sensitive author and reader environments. 
* **Current Baseline:** 15-minute timeout for Authors; 30-minute timeout for Readers.
* **User Feedback & Community Governance:** We recognize that rigid timeout windows can create significant friction in the creative workflow. This control is currently **Open for Community Discussion.** We are exploring "Keep-Alive" heartbeats and Biometric Quick-Resume (WebAuthn) to balance FedRAMP alignment with real-world usability.

## 2. Audit and Accountability (AU)

### AU-2: Event Logging
The platform logs all significant security events to ensure a forensic trail is available for every manuscript.
* **Logged Events:** Successful/failed logins, metadata changes, content access (page views), and unauthorized action detection (e.g., DOM tampering).

### AU-9: Protection of Audit Information
* **Technical Implementation:** Logs are written to an append-only PostgreSQL instance. The architecture utilizes a cryptographic hashing process where each log entry is linked to the previous, creating an immutable chain of custody.

## 3. Identification and Authentication (IA)

### IA-2 (1): Multi-Factor Authentication (MFA)
To meet FedRAMP Moderate standards (AAL2), the platform enforces MFA for all persistent user profiles. Users can choose the method that best fits their device capabilities:
* **Mobile TOTP (Primary Method):** Support for industry-standard authenticator apps (e.g., Google Authenticator, Authy).
* **WebAuthn/Passkeys:** Support for biometric-capable hardware (TouchID, FaceID, Windows Hello).
* **Cryptographic Magic Links:** Used for secure login and account recovery, ensuring control over the registered email identity.

## 4. System and Communications Protection (SC)

### SC-7: Boundary Protection
* **Technical Implementation:** Thing.pub utilizes a Micro-Enclave architecture. The TypeScript-based viewer communicates with the Rust security kernel through a strictly defined API Gateway. All non-essential ports are closed by default (Deny-All traffic policy).

### SC-28: Protection of Information at Rest
* **Technical Implementation:** Each manuscript is encrypted using AES-256-GCM. Keys are managed via a dedicated Key Management Service (KMS) and are logically separated from the encrypted data volumes.

## 5. System and Information Integrity (SI)

### SI-4: System Monitoring
* **Technical Implementation:** Heuristic analysis monitors for scraping behavior, while the TypeScript frontend performs periodic self-checks to ensure the DOM has not been tampered with.

### SI-7: Software, Firmware, and Information Integrity
* **Technical Implementation:** All frontend assets utilize Subresource Integrity (SRI) hashes. Backend deployment uses signed container images to ensure only authorized code executes in production.

## Summary of Compliance Mapping

| NIST Control | Requirement Name | Thing.pub |
| :--- | :--- | :--- |
| **AC-3** | Access Enforcement | ABAC via Rust security kernel and device fingerprinting. |
| **AU-12** | Audit Generation | Real-time telemetry capturing dwell-time and reader behavior. |
| **IA-2 (1)** | MFA Implementation | Support for TOTP and WebAuthn for all user profiles. |
| **AC-12** | Session Termination | 15/30m timeouts (Subject to Community Review). |
| **SI-2** | Flaw Remediation | Automated vulnerability scanning (cargo audit / npm audit). |
