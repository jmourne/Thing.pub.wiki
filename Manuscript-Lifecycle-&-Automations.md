# Manuscript Lifecycle & Automations

## Overview
This document defines the automated state machine and data retention policies for the [Thing.pub](https://github.com/jmourne/Thing.pub) platform. The system utilizes an immutable snapshot pattern and automated garbage collection to maintain storage efficiency within the database limit. _(Supabase Pro 8gb)._

## 1. Database Schema Extensions

### manuscript_snapshots
This table stores point-in-time metrics captured at every phase transition (Alpha → Beta → ARC).

| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| id | uuid | PRIMARY KEY | Unique snapshot identifier. |
| manuscript_id | uuid | REFERENCES manuscripts | The parent manuscript identifier. |
| phase | text | NOT NULL | The phase being concluded (e.g., 'Alpha'). |
| metrics | jsonb | NOT NULL | Aggregated data including comments, invites, and completion rates. |
| captured_at | timestamptz | DEFAULT now() | Timestamp of the phase conclusion. |

## 2. Automated Lifecycle State Machine
Manuscripts transition through defined states managed via Postgres triggers to ensure metric accuracy prior to record modification.

### Transition Logic
* **Phase Transitions:** Upon a status change in the manuscripts table, a trigger function aggregates reader data (total comments, average hangtime, etc.) and inserts a record into the `manuscript_snapshots` table.
* **Closed Status:** Entry into the 'Closed' state initiates an Edge Function to compile all historical snapshots into a final report for the registered author.
* **Archived Status:** A read-only state initiated 30 days following the transition to 'Closed'.

## 3. Data Retention & Cleanup
Automated deletion processes are implemented via `pg_cron` to manage database disk usage.

### Retention Policies
1. **Auto-Archive:** Manuscripts in 'Closed' status for 30 days are updated to 'Archived'.
2. **Hard Delete:** Manuscripts in 'Archived' status for 90 days are purged. This operation includes a `CASCADE DELETE` of all associated comments, progress data, and snapshots.

### Implementation (pg_cron)
```sql
-- 1. Nightly Archive
-- Moves 'Closed' to 'Archived' after 30 days of no changes
SELECT cron.schedule('archive-closed-manuscripts', '0 0 * * *', $$
  UPDATE api.manuscripts SET status = 'Archived' 
  WHERE status = 'Closed' 
  AND updated_at < now() - interval '30 days'
$$);

-- 2. Nightly Purge. Permanently deletes 'Archived' books after 90 days
SELECT cron.schedule('purge-archived-manuscripts', '0 1 * * *', $$
  DELETE FROM api.manuscripts 
  WHERE status = 'Archived' 
  AND updated_at < now() - interval '90 days'
$$);