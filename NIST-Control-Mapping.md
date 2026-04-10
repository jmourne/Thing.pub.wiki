This document provides a formal mapping of the Thing.pub architecture to the **NIST 800-53 Rev. 5** security control framework.

## System Topology
The platform utilizes a **Trusted Backend** model. Cryptographic operations and database integrity are managed by the Rust security kernel, while user interactions are handled via a TypeScript frontend, with Supabase serving as the hardened data layer.

## 1. Access Control (AC)
**Goal:** Ensure only authorized human readers can interact with specific beats of a manuscript.
| Control | Status | Technical Implementation (Planned) |
| :--- | :--- | :--- |
| **AC-2: Account Management** | **Partial** | Automated account lifecycle via Supabase Auth with metadata tagging for project roles (Author vs. Reader). |
| **AC-3: Access Enforcement** | **Planned** | PostgreSQL **Row Level Security (RLS)** policies strictly enforce manuscript access based on `manuscript_id` and verified `user_id`. |
| **AC-6: Least Privilege** | **Planned** | The Rust kernel executes database operations using a restricted `service_role` key, limiting visibility to only the data requested for a specific beat. |
| **AC-12: Session Termination** | **Planned** | JWT expiry is set to 1 hour; Rust middleware forces re-authentication if hardware fingerprinting signals a device change. |

## 2. Audit and Accountability (AU)
**Goal:** Create an immutable ledger of interaction with an author's IP.
| Control | Status | Technical Implementation (Planned) |
| :--- | :--- | :--- |
| **AU-2: Event Logging** | **Planned** | Capture successful and failed access attempts, sentiment responses, and "dwell-time" events per manuscript beat. |
| **AU-6: Audit Review** | **Planned** | Author dashboards (Public Registrar) visualize aggregate narrative drop-off trends without exposing individual PII. |
| **AU-9: Protection of Audit Info** | **Planned** | Logs are stored in a dedicated Supabase schema with RLS policies preventing modification of historical records. |

## 3. Identification and Authentication (IA)
**Goal:** Hardened verification of the human behind the screen.
| Control | Status | Technical Implementation (Planned) |
| :--- | :--- | :--- |
| **IA-2: Multi-Factor Auth** | **Planned** | Mandatory Email OTP or TOTP via Supabase Auth for all Author accounts and high-value ARC sessions. |
| **IA-5: Authenticator Mgmt** | **Planned** | Implementation of the `argon2` algorithm (via Rust) for any custom credential management outside of native Supabase flows. |

## 4. System and Communications Protection (SC)
**Goal:** Protect data in transit and ensure IP remains within the secure viewer.
| Control | Status | Technical Implementation (Planned) |
| :--- | :--- | :--- |
| **SC-7: Boundary Protection** | **Inherited** | Network isolation and DDoS protection are inherited from Supabase (AWS/Cloudflare) infrastructure. |
| **SC-28: Protection at Rest** | **Planned** | AES-256 encryption at rest supplemented by line-level dynamic watermarking in the frontend parser to trace potential leaks. |

## 5. System and Information Integrity (SI)
**Goal:** Monitor for automated scraping attempts and ensure software supply chain security.
| Control | Status | Technical Implementation (Planned) |
| :--- | :--- | :--- |
| **SI-4: System Monitoring** | **Planned** | Real-time monitoring for high-frequency requests or abnormal dwell-time patterns indicative of scraping attempts. |
| **SI-7: Information Integrity** | **Planned** | Use of Rust's type-safety and memory management to prevent common vulnerabilities (Buffer overflows, injection) in the kernel. |