This document details the hardened Supabase database architecture for Thing.pub. The system utilizes siloed schemas and rigorous **Row Level Security (RLS)** to separate primary application logic, binary storage, real-time events, and asynchronous networking. 

## System Topology
The database serves as the high-integrity data layer. By utilizing custom schemas alongside inherited hardened schemas, the platform enforces **NIST SC-7 (Boundary Protection)**. Access to these tables is strictly mediated by the Rust security kernel and authenticated sessions, with RLS policies providing the final layer of defense for **NIST AC-3 (Access Enforcement)** compliance.

## Core Schema Architecture
The architecture is organized into functional domains. To satisfy security audits, schemas containing sensitive functions (`api`, `vault`) utilize fixed `search_path` configurations to prevent schema-hijacking and search-path shadowing.

| Schema | Domain | Hardening Status | Purpose |
| :--- | :--- | :--- | :--- |
| **api** | App Logic | Hardened (RLS + Indices) | Identity profiles, chapters, engagement, and security logs. |
| **auth** | Identity | System Hardened | Manages user credentials, MFA factors, and sessions. |
| **landing** | Lead DMZ | Hardened (One-Way Valve) | Captures invitation requests from anonymous users. |
| **storage** | Assets | Hardened (Siloed) | Metadata for file buckets and encrypted object versions. |
| **net** | Async Net | **LOCKDOWN** | Orchestrates outbound HTTP requests; restricted to Admin. |
| **cron** | Automations | **LOCKDOWN** | Manages automated background jobs; restricted to Admin. |

## Row Level Security (RLS) Policies

### API Schema: Content and Engagement
| Table | Policy Name | Command | Logic (NIST AC-3) |
| :--- | :--- | :--- | :--- |
| `chapters` | Readers can read assigned chapters | SELECT | Valid access code + fingerprint check |
| `chapters` | Authors manage own chapters | ALL | `author_id` match |
| `profiles` | Users manage own profile | ALL | `id = auth.uid()` |
| `security_logs` | System can insert logs | INSERT | Field integrity check (`event_type` NOT NULL) |
| `reader_progress` | Readers update own progress | INSERT | `reader_id = auth.uid()` |

### Landing Schema: Public DMZ
| Table | Policy Name | Command | Logic (NIST SI-7) |
| :--- | :--- | :--- | :--- |
| `invitation_requests` | Enable public request submission | INSERT | Regex validation (Valid Email Format check) |
| `invitation_requests` | Authors view own requests | SELECT | Project ownership check |

### System Schemas: Net & Cron (NIST AC-6)
Access to `net` and `cron` schemas has been strictly revoked for `public` and `authenticated` roles. Only the `postgres` admin role (and `security definer` functions) may access these silos to prevent unauthorized external requests or task scheduling.

## Technical Specifications
* **Search Path Integrity:** Security functions (e.g., `get_vault_secret`) are bound to specific search paths (`api`, `vault`) to prevent search-path shadowing attacks.
* **Performance Optimization:** Foreign key columns in the `api` schema are explicitly indexed to prevent "Table Scan" Denial of Service (DoS) vectors.
* **Identity & Hardening:** Profiles are linked to `auth.users` for NIST IA-2 compliance.
* **Auditability:** `api.security_logs` and `cron.job_run_details` maintain a tamper-evident record of all system events.

## Implementation Strategy
All operational schemas have Row Level Security (RLS) enabled. The Rust security kernel remains the primary bridge for high-privilege operations, ensuring that all access—whether from the frontend or internal tasks—is validated against both a valid session and the platform's hardware locking logic.