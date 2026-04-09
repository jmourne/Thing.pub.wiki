# Backend Architecture: Rust and Supabase Integration

This document details how the Rust security kernel interacts with Supabase to maintain a hardened environment.

## System Topology
The platform utilizes a Trusted Backend model. The TypeScript frontend handles user interaction, while the Rust backend manages cryptographic operations and database integrity.

### Integration Strategy
We utilize a hybrid connection strategy to meet FedRAMP and NIST standards:

1. **Identity & Auth (IA-2):** The Rust backend intercepts and validates Supabase Auth JWTs. It ensures signatures and expiry claims meet NIST 800-63B standards before allowing content access.
2. **Data Persistence (AC-3):** We use **SQLx** for direct, type-safe database connections. This prevents SQL injection at the compiler level and allows for high-performance telemetry logging.
3. **Forensic Logging (AU-2):** For sensitive audit logs, Rust uses the Supabase `service_role` key to write to protected tables that readers cannot access or modify.

## Cryptographic Operations (SC-28)
Manuscript protection relies on Rust's memory safety to handle sensitive key material:
* **Encryption:** Manuscripts are encrypted using AES-256-GCM before storage.
* **Separation of Duties:** Decryption keys are managed via a dedicated Key Management Service (KMS) logic and are never stored in the primary database.

## Security Safety Nets
* **Row Level Security (RLS):** Supabase RLS policies act as a secondary defense. If application logic fails, the database-level policy prevents unauthorized data access.
* **Environment Isolation:** Distinct development, staging, and production projects are maintained to prevent data cross-contamination.